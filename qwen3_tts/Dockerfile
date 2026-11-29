# AI Video Factory - Qwen3-TTS + Whisper QC Batch Worker Image
# Version: v1.0.0
FROM pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime

LABEL org.opencontainers.image.title="ai-video-factory-qwen3-tts" \
      org.opencontainers.image.version="1.0.0"

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    HF_XET_HIGH_PERFORMANCE=1

RUN apt-get update -qq && \
    apt-get install -y -qq --no-install-recommends \
      ffmpeg libsndfile1 sox libsox-fmt-all wget curl ca-certificates && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt /tmp/qwen3_tts_requirements.txt
RUN pip install --no-cache-dir -q -r /tmp/qwen3_tts_requirements.txt && \
    rm -f /tmp/qwen3_tts_requirements.txt

RUN python -c "import torch, qwen_tts, soundfile, faster_whisper; print('QWEN3_TTS_IMAGE_OK', torch.__version__)"

EXPOSE 8188 22
WORKDIR /workspace
CMD ["sleep", "infinity"]
