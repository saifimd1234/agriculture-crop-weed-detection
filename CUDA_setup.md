# Environment Setup Cheat Sheet

## 1. Create & Activate Virtual Environment

Download cuDNN, CUDA Toolkit v13.2 and select the same compute platform from:

```text
https://pytorch.org/get-started/locally/
```

```bash
python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cu132
```

Copy Libraries Files from cuDNN to CUDA location.

**CUDA Location**

```text
C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.2\bin\x64
```

**cuDNN Location**

```text
cudnn-windows-x86_64-9.23.0.39_cuda13-archive\cudnn-windows-x86_64-9.23.0.39_cuda13-archive\bin\x64
```

**CUDA Location**

```text
C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.2\lib\x64
```

**cuDNN Location**

```text
cudnn-windows-x86_64-9.23.0.39_cuda13-archive\cudnn-windows-x86_64-9.23.0.39_cuda13-archive\lib\x64
```

```bash
python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cu132
```


```bash
# Create (.venv)
py -3.12 -m venv .venv

# Activate (Windows)
.venv\Scripts\activate
```

Verify:

```bash
python --version
where python
```

Expected:

```text
Python 3.12.x
...\project\.venv\Scripts\python.exe
```

---

## 2. Upgrade pip

```bash
python -m pip install --upgrade pip
```

Verify:

```bash
python -m pip -V
```

Expected path:

```text
...\project\.venv\Lib\site-packages
```

---

## 3. Install Jupyter & Kernel

```bash
python -m pip install notebook jupyter ipykernel
```

Register kernel:

```bash
python -m ipykernel install --user \
--name crop_segmentation \
--display-name "Crop Segmentation"
```

Verify:

```bash
jupyter kernelspec list
```

---

## 4. Install GPU PyTorch

Remove CPU version (if installed):

```bash
python -m pip uninstall torch torchvision torchaudio -y
```

Install CUDA-enabled version:

```bash
python -m pip install torch torchvision torchaudio \
--index-url https://download.pytorch.org/whl/cu132
```

---

## 5. Verify CUDA

```python
import torch

print("PyTorch:", torch.__version__)
print("CUDA:", torch.cuda.is_available())

if torch.cuda.is_available():
    print(torch.cuda.get_device_name(0))
```

Expected:

```text
PyTorch: 2.x.x+cu128
CUDA: True
GPU: NVIDIA RTX xxxx
```

---

## 6. Install Project Dependencies

```bash
python -m pip install \
ultralytics \
opencv-python \
albumentations \
pycocotools \
jupyter
```

---

# Debugging Guide

## Check NVIDIA Driver

```bash
nvidia-smi
```

If command fails:

```text
❌ NVIDIA Driver not installed or not detected
```

---

## Check Python Used by Notebook

```python
import sys
print(sys.executable)
```

Expected:

```text
...\project\.venv\Scripts\python.exe
```

If not:

```text
❌ Wrong Jupyter kernel selected
```

Select the correct kernel from Jupyter.

---

## Check Where pip Installs Packages

```bash
where pip
python -m pip -V
```

Expected:

```text
...\project\.venv\...
```

If you see:

```text
C:\Python314\
AppData\Roaming\Python\
```

Then packages are being installed globally.

Always use:

```bash
python -m pip install <package>
```

Never rely on:

```bash
pip install <package>
```

---

## Check Torch Location

```bash
python -m pip show torch
```

Expected:

```text
Location:
...\project\.venv\Lib\site-packages
```

If it points elsewhere:

```text
❌ Torch installed outside .venv
```

---

## Rebuild Environment (Fast Fix)

Deactivate:

```bash
deactivate
```

Delete:

```bash
rmdir /s /q .venv
```

Recreate:

```bash
py -3.12 -m venv .venv
.venv\Scripts\activate
```

Then repeat installation steps.

---

# Recommended Stack

```text
Python 3.12
PyTorch CUDA
Jupyter
Ultralytics
OpenCV
Albumentations
pycocotools
```

Avoid:

```text
Python 3.14 (ML ecosystem compatibility still catching up)
```
