# 🚀 ComfyUI on Akash (RTX 5090 Optimized)

This repository contains a ready-to-deploy `akash.yaml` for running **ComfyUI API** on the Akash Network.  
It is tuned for **NVIDIA RTX 5090** GPUs (CUDA 12.x, PyTorch nightly) but may run on other NVIDIA GPUs that support the required drivers.  

---

## 🔧 Features
- ✅ Preloaded models: **Stable Diffusion XL Base + Refiner**
- ✅ Preloaded VAE: **SDXL FP16 Fix**
- ✅ Preloaded Upscaler: **ESRGAN UltraSharp**
- ✅ Auto-cleanup every 12 hours to free storage
- ✅ API ready: exposed on port `8080` → mapped to public port `80`
- ✅ Optimized for **RTX 5090 performance**

---

## 📋 Requirements
- Akash CLI installed → [Install guide](https://docs.akash.network/guides/cli)  
- A funded Akash wallet with enough AKT to cover deployment  

---

## 🚀 Quick Deploy

### Option 1: Clone Repo
```bash
git clone https://github.com/StormNodeAlpha001/akash-comfyui-template.git
cd akash-comfyui-template
akash tx deployment create akash.yaml --from <your-wallet>

