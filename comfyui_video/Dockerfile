# AI Video Factory - ComfyUI Video Production Image
# Supports: MiniMax H3 (INT8+NVFP4), LTX-2.5 (NVFP4), Wan 2.2 (14B FP8), FLUX.1-dev FP8 + PuLID v0.9.1
# Version: v1.0.2 (PyTorch 2.8.0 + CUDA 12.8 pinned via pip constraint so torchaudio ABI stays intact)
FROM pytorch/pytorch:2.8.0-cuda12.8-cudnn9-runtime

LABEL org.opencontainers.image.title="ai-video-factory-comfyui-video" \
      org.opencontainers.image.version="1.0.3"

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    HF_XET_HIGH_PERFORMANCE=1 \
    COMFY_DIR=/opt/ComfyUI \
    LD_LIBRARY_PATH="/usr/local/cuda/lib64:${LD_LIBRARY_PATH}"

RUN apt-get update -qq && \
    apt-get install -y -qq --no-install-recommends \
      ffmpeg libsndfile1 git wget curl libgl1 libglib2.0-0 ca-certificates openssh-server && \
    rm -rf /var/lib/apt/lists/*

RUN git clone --depth 1 https://github.com/comfyanonymous/ComfyUI.git ${COMFY_DIR} && \
    git clone --depth 1 https://github.com/balazik/ComfyUI-PuLID-Flux.git ${COMFY_DIR}/custom_nodes/ComfyUI-PuLID-Flux

COPY requirements.txt /tmp/comfy_factory_requirements.txt
RUN pip install --no-cache-dir -q --force-reinstall torch==2.8.0 torchvision==0.23.0 torchaudio==2.8.0 --index-url https://download.pytorch.org/whl/cu128 && \
    pip freeze | grep -iE '^(torch|torchvision|torchaudio)==' > /tmp/torch_constraints.txt && \
    grep -viE '^(torch|torchvision|torchaudio)([><=!~]|$)' ${COMFY_DIR}/requirements.txt > /tmp/comfy_reqs_notorch.txt && \
    pip install --no-cache-dir -q -c /tmp/torch_constraints.txt -r /tmp/comfy_reqs_notorch.txt && \
    pip install --no-cache-dir -q -c /tmp/torch_constraints.txt -r /tmp/comfy_factory_requirements.txt && \
    pip install --no-cache-dir -q --no-deps facenet-pytorch>=2.6.0 && \
    rm -f /tmp/comfy_reqs_notorch.txt /tmp/comfy_factory_requirements.txt /tmp/torch_constraints.txt

# Point ComfyUI automatically to persistent Network Volume /workspace/models/ComfyUI/models
RUN printf "factory_volume:\n  base_path: /workspace/models/ComfyUI/\n  checkpoints: models/checkpoints\n  clip: models/clip\n  clip_vision: models/clip_vision\n  text_encoders: models/text_encoders\n  diffusion_models: models/diffusion_models\n  unet: models/unet\n  loras: models/loras\n  vae: models/vae\n  pulid: models/pulid\n  upscale_models: models/upscale_models\n  latent_upscale_models: models/latent_upscale_models\n  insightface: models/insightface\n  facexlib: models/facexlib\n" > ${COMFY_DIR}/extra_model_paths.yaml

RUN python -c "import sys; sys.path.insert(0, '/opt/ComfyUI'); import torch, torchaudio, comfy.utils, cv2, insightface, facexlib, onnxruntime, facenet_pytorch, timm, ftfy; from facexlib.parsing import init_parsing_model; from facexlib.utils.face_restoration_helper import FaceRestoreHelper; from insightface.app import FaceAnalysis; sys.path.insert(0, '/opt/ComfyUI/custom_nodes/ComfyUI-PuLID-Flux'); import encoders_flux; print('COMFY_VIDEO_IMAGE_OK', torch.__version__)"

EXPOSE 8188 22
WORKDIR /workspace
CMD ["sleep", "infinity"]
