# AI Video Factory - LongCat Video Avatar 1.6 Production Image
# Version: v1.0.2 (Lean single-PyTorch build on nvidia/cuda:12.4.1-cudnn-runtime)
# Pinned stack: CUDA 12.4 + Python 3.10 + PyTorch 2.6.0 + FlashAttention 2.7.4.post1 + LongCat commit 58eb336
FROM nvidia/cuda:12.4.1-cudnn-runtime-ubuntu22.04

LABEL org.opencontainers.image.title="ai-video-factory-longcat-avatar" \
      org.opencontainers.image.version="1.0.2"

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    HF_XET_HIGH_PERFORMANCE=1 \
    PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True \
    LONGCAT_REPO=/opt/longcat-video

RUN apt-get update -qq && \
    apt-get install -y -qq --no-install-recommends \
      ffmpeg libsndfile1 git wget curl gcc g++ ca-certificates openssh-server && \
    rm -rf /var/lib/apt/lists/*

# Single isolated Python 3.10 environment via Miniconda (no duplicate base-image PyTorch)
RUN wget -q https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O /tmp/miniconda.sh && \
    bash /tmp/miniconda.sh -b -u -p /tmp/conda && rm -f /tmp/miniconda.sh && \
    /tmp/conda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main || true && \
    /tmp/conda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r || true && \
    /tmp/conda/bin/conda create -y -q -p /opt/longcat_env python=3.10 && \
    /tmp/conda/bin/conda clean -afy && \
    rm -rf /tmp/conda /root/.conda

ENV PATH="/opt/longcat_env/bin:$PATH"

RUN git clone --single-branch --branch main https://github.com/meituan-longcat/LongCat-Video ${LONGCAT_REPO} && \
    git -C ${LONGCAT_REPO} checkout -q 58eb336edc5c8c63389838727e40b8c18434e54e

RUN pip install --no-cache-dir -q torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 \
      --index-url https://download.pytorch.org/whl/cu124 && \
    ABI=$(python -c "import torch; print('TRUE' if torch._C._GLIBCXX_USE_CXX11_ABI else 'FALSE')") && \
    FA_FILE="flash_attn-2.7.4.post1+cu12torch2.6cxx11abi${ABI}-cp310-cp310-linux_x86_64.whl" && \
    FA_ENC="flash_attn-2.7.4.post1%2Bcu12torch2.6cxx11abi${ABI}-cp310-cp310-linux_x86_64.whl" && \
    curl -fsSL "https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.4.post1/${FA_ENC}" -o "/tmp/${FA_FILE}" && \
    pip install --no-cache-dir -q "/tmp/${FA_FILE}" && rm -f "/tmp/${FA_FILE}"

COPY requirements.txt /tmp/factory_longcat_requirements.txt
RUN pip freeze | grep -iE '^(torch|torchvision|torchaudio)==' > /tmp/torch_constraints.txt && \
    grep -viE '^(torch|torchvision|torchaudio|flash-attn|flash_attn|streamlit)([><=!~]|$)' ${LONGCAT_REPO}/requirements.txt > /tmp/req_base.txt && \
    grep -viE '^(libsndfile1|tritonserverclient)([><=!~]|$)' ${LONGCAT_REPO}/requirements_avatar.txt > /tmp/req_av.txt && \
    pip install --no-cache-dir -q -c /tmp/torch_constraints.txt -r /tmp/req_base.txt -r /tmp/req_av.txt -r /tmp/factory_longcat_requirements.txt && \
    pip install --no-cache-dir -q --force-reinstall --no-deps numpy==1.26.4 && \
    rm -f /tmp/req_base.txt /tmp/req_av.txt /tmp/factory_longcat_requirements.txt /tmp/torch_constraints.txt

RUN python -c "import torch, flash_attn, diffusers, transformers, librosa, numpy; print('LONGCAT_IMAGE_OK', torch.__version__, flash_attn.__version__, numpy.__version__)"

EXPOSE 8188 22
WORKDIR /workspace
CMD ["sleep", "infinity"]
