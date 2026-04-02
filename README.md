# Frigate NVR on Dell GB10 — AI Extensions

This repo extends [frigate-gb10](https://github.com/piotr-siedlak/frigate-gb10) with three AI features:

| Feature | Description |
|---|---|
| **Semantic Search** | Search events by natural language ("man in red jacket", "silver car") |
| **License Plate Recognition** | Detect and read license plates on `car` and `motorcycle` objects |
| **Generative AI (Ollama)** | AI-generated descriptions for every tracked object event |

> **Prerequisite:** Complete the base setup from [frigate-gb10](https://github.com/piotr-siedlak/frigate-gb10) first.

---

## Hardware & Software

| Component | Version |
|---|---|
| Hardware | Dell GB10 / NVIDIA DGX Spark |
| Architecture | aarch64 / arm64 |
| CUDA | 13.0, Driver 580.95.05 |
| Frigate | 0.17.1 |
| Ollama | host systemd service (pre-installed on DGX OS) |
| Vision model | `qwen2.5vl:7b` (5.7 GB) |
| Embedding model | Jina CLIP v1 (auto-downloaded by Frigate) |
| LPR models | YOLOv9 + PaddleOCR (auto-downloaded by Frigate) |

---

## Repository structure

```
.
├── README.md
├── docker-compose.yml          # Frigate + MQTT (Ollama runs as host service)
├── config/
│   └── config.yml              # Frigate config with all three features enabled
├── docker/
│   ├── Dockerfile
│   └── onnxruntime_gpu-1.24.4-cp311-cp311-linux_aarch64.whl   # Git LFS
├── mqtt/
│   └── config/
│       └── mosquitto.conf
├── ort-build/
│   ├── Dockerfile.builder
│   ├── build_ort.sh
│   └── eigen.zip               # Git LFS
└── cuda-libs/
    └── cudnn/                  # Copy libcudnn*.so* from host here (see base repo)
```

---

## Step 1 — Ollama setup

### Option A — Ollama already installed as host service (DGX OS default)

Check if Ollama is running:

```bash
systemctl status ollama
curl http://localhost:11434/api/tags
```

Pull the vision model:

```bash
ollama pull qwen2.5vl:7b
```

The Frigate container reaches the host Ollama via `host.docker.internal:11434` (configured in `docker-compose.yml` via `extra_hosts`).

### Option B — Ollama not installed (run as Docker container)

Add this service to `docker-compose.yml`:

```yaml
  ollama:
    container_name: ollama
    image: ollama/ollama:latest
    restart: unless-stopped
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu, compute, utility]
    volumes:
      - ./ollama:/root/.ollama
    ports:
      - "11434:11434"
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=all
      - OLLAMA_FLASH_ATTENTION=1
      - OLLAMA_KEEP_ALIVE=24h
      - OLLAMA_NUM_PARALLEL=2
      - OLLAMA_MAX_LOADED_MODELS=1
```

Then change the `genai.base_url` in `config/config.yml` to:

```yaml
genai:
  base_url: http://ollama:11434
```

And add `depends_on: - ollama` to the `frigate` service.

Pull model after container starts:

```bash
docker exec ollama ollama pull qwen2.5vl:7b
```

---

## Step 2 — Configure cameras

Edit `config/config.yml` and fill in your camera IPs and password in the `go2rtc.streams` section:

```yaml
go2rtc:
  streams:
    camera1_main:
      - rtsp://admin:YOUR_PASSWORD@YOUR_CAMERA_IP:554/Streaming/channels/101
    camera1_sub:
      - rtsp://admin:YOUR_PASSWORD@YOUR_CAMERA_IP:554/Streaming/channels/102
```

See [frigate-gb10 README — Step 4](https://github.com/piotr-siedlak/frigate-gb10#step-4--configure-cameras) for full camera configuration instructions.

---

## Step 3 — Copy cuDNN libraries

```bash
mkdir -p cuda-libs/cudnn
cp /usr/lib/aarch64-linux-gnu/libcudnn*.so* cuda-libs/cudnn/
```

---

## Step 4 — Build and start

```bash
git lfs pull
docker compose build
docker compose up -d
```

On first start, Frigate will automatically download:
- **Semantic Search**: Jina CLIP v1 text + vision models (~150 MB, from HuggingFace)
- **LPR**: YOLOv9 license plate detector + PaddleOCR models (~50 MB total, from GitHub)

---

## Feature reference

### Semantic Search

Configured in `config/config.yml`:

```yaml
semantic_search:
  enabled: true
  reindex: false       # set true once after enabling, then back to false
  model_size: small    # small (~80MB) or large (~300MB)
```

**Usage:** In the Frigate UI, use the search bar to search events by description.  
Example queries: `"person carrying bag"`, `"white van"`, `"cat near door"`

**Notes:**
- Set `reindex: true` once after enabling to index existing events, then set back to `false`
- `small` model is sufficient for most use cases
- Reindexing is CPU-intensive and runs once in background

---

### License Plate Recognition (LPR)

Configured in `config/config.yml`:

```yaml
lpr:
  enabled: true
  detection_threshold: 0.8    # confidence for plate detection (0.0–1.0)
  recognition_threshold: 0.8  # confidence for OCR character recognition (0.0–1.0)
  min_area: 1000               # minimum plate area in pixels² — increase if false positives
```

**How it works:**
1. Frigate detects a `car` or `motorcycle` object
2. LPR crops the vehicle region and runs YOLOv9 license plate detector
3. PaddleOCR reads the characters from the detected plate
4. The plate number appears as `sub_label` on the car event

**Notes:**
- Requires `car` or `motorcycle` to be in the tracked objects list
- Works best with clearly visible plates facing the camera
- Lower `min_area` = more detections but more false positives
- Use `known_plates` to tag specific plates:

```yaml
lpr:
  enabled: true
  detection_threshold: 0.8
  recognition_threshold: 0.8
  min_area: 1000
  known_plates:
    "My Car": ["ABC1234", "ABC 1234"]
    "Delivery Van": ["XYZ9876"]
```

---

### Generative AI — Object Descriptions (Ollama)

Configured in `config/config.yml`:

```yaml
genai:
  provider: ollama
  base_url: http://host.docker.internal:11434   # or http://ollama:11434 if using Docker
  model: qwen2.5vl:7b

objects:
  genai:
    enabled: true
    use_snapshot: true           # use snapshot image (better quality than thumbnail)
    send_triggers:
      tracked_object_end: true   # generate description when object leaves frame
```

**How it works:**
- When a tracked object event ends, Frigate sends the snapshot to Ollama
- Ollama returns a description which is saved as the event description
- Descriptions appear in the event timeline and are searchable

**Changing the model:**

```bash
ollama pull llava-phi3          # lightweight, 2.9 GB, faster
ollama pull qwen2.5vl:7b        # recommended, 5.7 GB, better quality
ollama pull qwen2.5vl:72b       # highest quality, 46 GB, very slow
```

Update `genai.model` in `config/config.yml` to match.

**Custom prompts (optional):**

```yaml
objects:
  genai:
    enabled: true
    use_snapshot: true
    prompt: "Describe what the {label} is doing. Be concise, max 2 sentences."
    object_prompts:
      person: "Describe this person's appearance and activity in 1-2 sentences."
      car: "Describe this vehicle: color, type, and direction of movement."
    send_triggers:
      tracked_object_end: true
```

**Available Ollama models (vision-capable, tested with Frigate):**

| Model | Size | Notes |
|---|---|---|
| `llava-phi3` | 2.9 GB | Fastest, lower quality |
| `qwen2.5vl:7b` | 5.7 GB | Recommended balance |
| `gemma3:4b` | 3.3 GB | Good alternative |
| `qwen2.5vl:72b` | 46 GB | Best quality, very slow |

---

## Verify everything is running

```bash
# Check Frigate is healthy
docker ps
curl http://localhost:5000/api/version

# Check semantic search is active (embedding process)
docker logs frigate 2>&1 | grep -i "embedding\|jina"

# Check LPR models downloaded
docker logs frigate 2>&1 | grep -i "license\|paddle\|yolov9-256"

# Check Ollama responds
curl http://localhost:11434/api/tags | python3 -m json.tool | grep name

# Check GenAI can reach Ollama from inside container
docker exec frigate curl -s http://host.docker.internal:11434/api/tags | python3 -m json.tool | grep name
```

---

## GPU memory usage

With all features enabled + 4 ONNX detectors:

| Process | GPU memory |
|---|---|
| 4× ONNX detectors | 4 × 619 MiB = ~2.4 GB |
| Ollama `qwen2.5vl:7b` | ~5.7 GB |
| ffmpeg hwaccel (10 cameras) | ~2.1 GB |
| **Total** | **~10.2 GB** |

GB10 has 128 GB unified memory — no constraints.

---

## References

- [frigate-gb10 base repo](https://github.com/piotr-siedlak/frigate-gb10) — base Frigate setup for GB10
- [Frigate Semantic Search docs](https://docs.frigate.video/configuration/semantic_search)
- [Frigate LPR docs](https://docs.frigate.video/configuration/license_plate_recognition)
- [Frigate GenAI docs](https://docs.frigate.video/category/generative-ai)
- [Ollama model library](https://ollama.com/library)
