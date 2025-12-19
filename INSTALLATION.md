# Installation & Configuration Guide

Complete step-by-step setup instructions for Deep Face Live (Optimized FPS Version)

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Troubleshooting](#troubleshooting)
5. [Performance Tuning](#performance-tuning)

---

## System Requirements

### Minimum Requirements

- **OS:** macOS 10.15+, Windows 10+, Ubuntu 18.04+
- **Python:** 3.9 or 3.10
- **RAM:** 4GB minimum
- **Storage:** 2GB free (for models)
- **Camera:** Built-in or USB webcam

### Recommended

- **OS:** macOS 12+ (Intel/Apple Silicon), Windows 11, Ubuntu 20.04+
- **Python:** 3.10 or 3.11
- **CPU:** Intel i7/i9 or Apple M1/M2+
- **RAM:** 8GB or more
- **GPU:** NVIDIA RTX 2080+ or Apple Neural Engine
- **Storage:** NVMe SSD (4GB+)

### Platform-Specific Notes

#### macOS (Apple Silicon - M1/M2/M3)
✅ **Best Performance**
- Uses CoreML acceleration
- Automatic optimization
- 10-12 FPS typical

#### macOS (Intel)
- Works but slower
- Use CPU provider
- 5-8 FPS typical

#### Windows
- NVIDIA GPU recommended (CUDA)
- Or use CPU provider
- 8-15 FPS with GPU

#### Linux
- NVIDIA GPU recommended
- CPU fallback available
- 6-12 FPS typical

---

## Installation

### Step 1: Clone Repository

```bash
git clone https://github.com/SREShubham/deep-face-live.git
cd deep-face-live
```

### Step 2: Create Virtual Environment

**macOS/Linux:**
```bash
python3.10 -m venv venv
source venv/bin/activate
```

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

### Step 3: Upgrade pip

```bash
pip install --upgrade pip setuptools wheel
```

### Step 4: Install Dependencies

**For macOS (Apple Silicon):**
```bash
pip install -r requirements.txt
```

**For macOS (Intel):**
```bash
pip install -r requirements.txt
# Remove onnxruntime-silicon if installed:
pip uninstall onnxruntime-silicon -y
```

**For Windows with NVIDIA GPU:**
```bash
pip install -r requirements.txt
pip install onnxruntime-gpu==1.22.0
```

**For Linux:**
```bash
pip install -r requirements.txt
```

### Step 5: Verify Installation

```bash
python -c "import cv2; import torch; import onnxruntime; print('✅ All dependencies installed!')"
```

Expected output:
```
✅ All dependencies installed!
```

---

## Configuration

### File Structure

```
deep-face-live/
├── modules/
│   ├── ui.py              # Main UI configuration
│   ├── globals.py         # Global settings
│   ├── core.py            # Core functionality
│   ├── face_analyser.py   # Face detection
│   └── processors/
│       └── frame/
│           ├── face_swapper.py
│           └── face_enhancer.py
├── models/                # AI models (auto-downloaded)
├── run.py                 # Entry point
├── requirements.txt       # Dependencies
└── README.md             # Usage guide
```

### Configuration Files

#### 1. Runtime Configuration (modules/globals.py)

Key settings you can modify:

```python
# Resolution for live preview
PREVIEW_DEFAULT_WIDTH = 960
PREVIEW_DEFAULT_HEIGHT = 540

# FPS settings
max_memory = 4  # GB (increase if you have more RAM)
execution_threads = 8  # CPU threads

# Features
poisson_blend: bool = False      # Enable for smoother swaps (slower)
color_correction: bool = False   # Enable for color matching
nsfw_filter: bool = False        # Filter inappropriate content
```

#### 2. Performance Tuning (modules/ui.py)

Key optimization settings:

```python
# In create_webcam_preview() function:

# Camera resolution
cap.start(640, 360, 30)  # Format: (width, height, fps)
# Options:
# - (480, 270, 30)  → Fastest (very low quality)
# - (640, 360, 30)  → Fast (current, good balance)
# - (960, 540, 30)  → Quality (slower)

# Frame skip rate (process every Nth frame)
frame_skip_rate = 2  # Process every 2nd frame
# Options:
# - 2 → Process 50% of frames (2x speedup)
# - 3 → Process 33% of frames (3x speedup)
# - 4 → Process 25% of frames (4x speedup)
```

#### 3. Model Configuration

Models auto-download to `~/.insightface/models/`

To use custom location:
```python
# In modules/face_analyser.py, modify:
FACE_ANALYSER = insightface.app.FaceAnalysis(
    name='buffalo_l',
    providers=modules.globals.execution_providers,
    # root_dir='/path/to/custom/models'  # Optional
)
```

---

## Running the Application

### Basic Usage

```bash
# Activate virtual environment first
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate  # Windows

# Run with default settings
python run.py
```

### With Specific Execution Provider

```bash
# macOS Apple Silicon (recommended)
python run.py --execution-provider coreml

# NVIDIA GPU (Windows/Linux)
python run.py --execution-provider cuda

# CPU only (all platforms)
python run.py --execution-provider cpu --execution-threads 8
```

### Batch Processing

```bash
# Image to image
python run.py -s source.jpg -t target.jpg -o output.jpg

# Image to video
python run.py -s source.jpg -t target.mp4 -o output.mp4

# With options
python run.py \
  -s source.jpg \
  -t target.mp4 \
  -o output.mp4 \
  --keep-fps \
  --keep-audio \
  --many-faces
```

---

## Troubleshooting

### Issue: Import Errors

**Error:** `ModuleNotFoundError: No module named 'cv2'`

**Solution:**
```bash
# Reinstall dependencies
pip install --force-reinstall -r requirements.txt
```

### Issue: Camera Not Found

**Error:** `Failed to open camera`

**Solutions:**

1. **Check camera permissions (macOS):**
   - System Preferences → Security & Privacy → Camera
   - Grant access to Terminal

2. **Check camera availability (Linux):**
   ```bash
   ls /dev/video*
   sudo usermod -a -G video $USER
   ```

3. **Test camera directly:**
   ```python
   import cv2
   cap = cv2.VideoCapture(0)
   ret, frame = cap.read()
   print("Camera works!" if ret else "Camera failed!")
   cap.release()
   ```

### Issue: CUDA Not Found

**Error:** `Could not load dynamic library 'cudart64_12.so'`

**Solution:**
```bash
# Install CPU-only version
pip uninstall onnxruntime-gpu -y
pip install onnxruntime-cpu

# Run with CPU
python run.py --execution-provider cpu
```

### Issue: Out of Memory

**Error:** `CUDA out of memory` or system becomes slow

**Solutions:**
```bash
# Reduce memory usage
# In modules/globals.py:
max_memory = 2  # Instead of 4

# Or increase frame skip
# In modules/ui.py:
frame_skip_rate = 3  # Instead of 2

# Or use CPU instead of GPU
python run.py --execution-provider cpu
```

### Issue: Models Not Downloading

**Error:** `Model file not found`

**Solution:**
```bash
# Create models directory
mkdir -p ~/.insightface/models

# Models will auto-download on first run
# Or download manually from:
# https://huggingface.co/hacksider/deep-live-cam
```

### Issue: App Not Responding

**Solution:**
```bash
# Kill the process
pkill -9 -f python

# Increase frame skip (faster = less blocking)
# In modules/ui.py:
frame_skip_rate = 3  # Instead of 2

# Or reduce resolution
# In modules/ui.py:
cap.start(480, 270, 30)  # Instead of 640, 360
```

---

## Performance Tuning

### FPS Optimization Steps

1. **Check Current FPS**
   - Enable "Show FPS" in UI options
   - Run webcam preview
   - Note FPS counter (top-left)

2. **If FPS < 5:**
   ```python
   # modules/ui.py
   cap.start(480, 270, 30)        # Reduce resolution
   frame_skip_rate = 4            # Increase skipping
   ```
   - Also disable Face Enhancer in UI

3. **If FPS 5-8:**
   ```python
   # modules/ui.py
   cap.start(640, 360, 30)        # Keep current
   frame_skip_rate = 3            # Increase skipping
   ```

4. **If FPS > 12:**
   You're good! Optional improvements:
   ```python
   cap.start(960, 540, 30)        # Increase resolution
   frame_skip_rate = 2            # Standard setting
   ```

### Platform-Specific Tuning

**Apple Silicon:**
```bash
python run.py --execution-provider coreml --execution-threads 8
```

**NVIDIA GPU:**
```bash
python run.py --execution-provider cuda
```

**CPU Only:**
```bash
python run.py --execution-provider cpu --execution-threads 8 --max-memory 4
```

### Memory Management

```python
# modules/globals.py
max_memory = 4  # Set based on your system
# Examples:
# 4GB RAM laptop: max_memory = 2
# 8GB RAM desktop: max_memory = 4
# 16GB+ workstation: max_memory = 8
```

### Feature Impact on Performance

| Feature | FPS Impact | Recommendation |
|---------|-----------|-----------------|
| Face Swapping | Base | Always on |
| Face Enhancement | -50% | Disable for speed |
| Poisson Blend | -20% | Disable for speed |
| Many Faces | -30% | Use for multi-face |
| Color Correction | -10% | Optional |
| Live Mirror | -5% | Minimal impact |

---

## Advanced Configuration

### Custom Model Path

```python
# modules/face_analyser.py
def get_face_analyser():
    FACE_ANALYSER = insightface.app.FaceAnalysis(
        name='buffalo_l',
        providers=modules.globals.execution_providers,
        root_dir=os.path.expanduser('~/.insightface/models/')
    )
    FACE_ANALYSER.prepare(ctx_id=0, det_size=(640, 640))
    return FACE_ANALYSER
```

### Execution Provider Priority

```python
# modules/globals.py
# Order matters - first available is used
execution_providers = [
    'CoreMLExecutionProvider',      # Apple Silicon
    'CUDAExecutionProvider',         # NVIDIA
    'DmlExecutionProvider',          # Windows DirectML
    'CPUExecutionProvider'           # Fallback
]
```

### Multi-GPU Setup

```bash
# Use specific GPU
CUDA_VISIBLE_DEVICES=0 python run.py --execution-provider cuda

# Use both GPUs
CUDA_VISIBLE_DEVICES=0,1 python run.py --execution-provider cuda
```

---

## Environment Variables

```bash
# Disable notifications (Linux)
export DISPLAY=:0

# Set log level
export TF_CPP_MIN_LOG_LEVEL=2

# Override ONNX threads
export OMP_NUM_THREADS=8

# Custom model cache
export INSIGHTFACE_HOME=~/.insightface
```

---

## Verification Checklist

Before using in production:

- [ ] Python 3.10+ installed
- [ ] Virtual environment created and activated
- [ ] All dependencies installed (`pip show cv2 torch onnxruntime`)
- [ ] Camera works and accessible
- [ ] Models downloaded (~/.insightface/models/)
- [ ] FPS counter showing 8+ FPS
- [ ] UI responsive to button clicks
- [ ] Face detection working correctly

---

## Getting Help

1. **Check Logs:** Review terminal output for error messages
2. **Test Individually:** Test camera, models, and processing separately
3. **Check Specs:** Verify system meets minimum requirements
4. **Update:** Try latest version from repository
5. **Report Issues:** Include system info, logs, and reproducible steps

---

## Next Steps

1. Run the application: `python run.py`
2. Select a source image
3. Choose target video/webcam
4. Click "Start" or "Live"
5. Monitor FPS counter for performance
6. Adjust settings if needed (see Performance Tuning)

Enjoy your deep live cam experience! 🎉

---

**Last Updated:** December 2025  
**Version:** 2.0 (Optimized)
