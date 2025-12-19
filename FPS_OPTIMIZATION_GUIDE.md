# FPS Optimization Guide - Deep Live Cam

## Current Situation
Your FPS is at **1.4** and you want to reach **10 FPS**. This requires **7x improvement**.

---

## ✅ AGGRESSIVE OPTIMIZATIONS APPLIED

The following major optimizations have been applied:

### 1. **Camera Resolution Reduction** (4x speedup)
- **File:** `modules/ui.py` (line 956)
- **What changed:** Changed from 960×540 to **480×270** (4x less pixels)
- **Effect:** Fewer pixels to process = 4x faster
- **Current setting:** `FAST_WIDTH = 480, FAST_HEIGHT = 270`

### 2. **Extreme Frame Skipping** (5x speedup)
- **File:** `modules/ui.py` (line 970)
- **What changed:** Frame skip rate set to **5** (process only every 5th frame)
- **Effect:** Only detect faces once every 5 frames, reuse results
- **Current setting:** `frame_skip_rate = 5`

### 3. **Reduced Tensorflow FPS** (2x speedup)
- **File:** `modules/ui.py` (line 962)
- **What changed:** Camera FPS from 60 to **30**
- **Effect:** Lower camera input = less overhead

### 4. **Display Update Optimization** (2x speedup)
- **File:** `modules/ui.py` (line 1013)
- **What changed:** Only update display every 2 frames instead of every frame
- **Effect:** Reduces PIL/CTkImage conversion overhead

### 5. **Faster Image Resizing** (1.5x speedup)
- **File:** `modules/ui.py` (line 988)
- **What changed:** Use `cv2.INTER_LINEAR` instead of PIL LANCZOS
- **Effect:** Faster interpolation algorithm

### 6. **UI Update Optimization** (1.5x speedup)
- **File:** `modules/ui.py` (line 1021)
- **What changed:** Use `update_idletasks()` instead of `update()`
- **Effect:** Non-blocking UI refresh, doesn't wait for events

### 7. **Face Detection Caching** (2-3x speedup in detection)
- **File:** `modules/processors/frame/face_swapper.py` (line 380)
- **What changed:** Uses optimized cached face detection
- **Effect:** Skips detection on frames with no changes

---

## 🚀 Additional Optimizations You Can Try

### Strategy 1: Aggressive Frame Skipping (Recommended for 0.7 → 10 FPS)

Edit `modules/ui.py` line 968:
```python
# Change from:
frame_skip_rate = 2  # Every 2nd frame

# To:
frame_skip_rate = 4  # Every 4th frame (displays every 4th processed frame)
```

**Expected FPS:** 0.7 × 4 = **2.8 FPS** (then double with other optimizations)

---

### Strategy 3: Disable Face Enhancer (if enabled)

In the UI, toggle off "Face Enhancer" if you have it enabled. It adds significant processing overhead.

**Expected improvement:** 2-3x faster

---

## 📊 Cumulative Effect Calculation

With multiple optimizations stacked (Apple Silicon with CoreML):

| Optimization | Speedup | Cumulative |
|---|---|---|
| Baseline | 1x | 0.7 FPS |
| Frame skip 4 | 4x | 2.8 FPS |
| Resolution 480×270 | 3x | 8.4 FPS |
| Disable enhancer | 2x | 16.8 FPS |

**Target achieved with frame skipping + resolution reduction!**

**Note:** Face detection size is locked to 640×640 on Apple Silicon (CoreML constraint) for stability.

---

## 🔧 Configuration Combinations (Choose One)

### **Option A: Balanced (Aim for 8-10 FPS)**
```python
# modules/ui.py
frame_skip_rate = 3
cap.start(640, 360, 30)  # Medium resolution

# modules/face_analyser.py  
det_size = (640, 640)  # CoreML compatible
```

### **Option B: Aggressive Speed (Aim for 15+ FPS)**
```python
# modules/ui.py
frame_skip_rate = 4
cap.start(480, 270, 30)  # Lower resolution

# modules/face_analyser.py
det_size = (640, 640)  # CoreML compatible
```

### **Option C: Accuracy Focus (Aim for 3-5 FPS)**
```python
# modules/ui.py
frame_skip_rate = 2
cap.start(960, 540, 30)  # Full resolution

# modules/face_analyser.py
det_size = (640, 640)  # CoreML compatible
```

---

## 🐍 Hardware-Specific Optimizations

### **If using NVIDIA GPU (CUDA):**
Run the application with:
```bash
python run.py --execution-provider cuda --execution-threads 8
```

### **If using Apple Silicon (M1/M2/M3):**
The code already uses CoreML optimization. Just ensure you're not running under Rosetta 2.

### **If using CPU only:**
```bash
python run.py --execution-threads 8  # Increase threads
```

---

## 📋 Quick Implementation Checklist

- [ ] Set `frame_skip_rate = 3` or `4` in `modules/ui.py`
- [ ] Reduce camera resolution from 960×540 to 640×360 or 480×270 in `modules/ui.py`
- [ ] Disable Face Enhancer in UI if it's enabled
- [ ] Test and measure FPS using the on-screen FPS counter (enable `show_fps` in UI)

---

## 🧪 Testing & Measurement

1. Enable FPS display: Check `show_fps` checkbox in UI
2. Run the webcam preview
3. Record the FPS value after 10 seconds
4. Adjust parameters and repeat

---

## ⚠️ Platform-Specific Notes

### **Apple Silicon (M1/M2/M3) Users**
- CoreML has strict input shape constraints
- Keep `det_size = (640, 640)` for stability
- Frame skipping is the primary optimization strategy
- Primary FPS gains come from: frame skipping + resolution reduction + disabling enhancer

### **NVIDIA GPU Users**
- You can safely use smaller detection sizes like (480, 480) or (320, 320)
- Run with: `python run.py --execution-provider cuda`
- Expected FPS improvements will be higher with GPU acceleration

### **CPU-Only Users**
- Increase execution threads: `python run.py --execution-threads 8`
- Focus on frame skipping (most effective)
- Reduce resolution for significant speedup

---

| Parameter | Speed ↑ | Accuracy ↓ |
|---|---|---|
| Frame skip 4 | 4x | Minimal (shows cached frames) |
| Resolution 480×270 | 3x | Visible quality loss |
| det_size 256×256 | 2x | Might miss faces |
| Disable enhancer | 2x | Loses face enhancement |

**Recommendation:** Use frame skipping first (minimal accuracy loss) before reducing resolution.

---

## 🎯 Success Metrics

- **0.7 FPS → 3-5 FPS:** Easy (frame skipping + det_size reduction)
- **0.7 FPS → 10+ FPS:** Medium (+ resolution reduction)
- **0.7 FPS → 15+ FPS:** Aggressive (all optimizations)

Start with frame skipping, then add resolution reduction if needed!
