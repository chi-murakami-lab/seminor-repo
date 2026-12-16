FROM nvidia/cuda:12.8.0-cudnn-runtime-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    git \
    libgl1-mesa-glx \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# RTX 5060 Ti (Blackwell / sm_120) 対応 PyTorch
RUN pip3 install --no-cache-dir --upgrade pip && \
    pip3 install --no-cache-dir torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128

# SLPデータセット処理・可視化ライブラリ
RUN pip3 install --no-cache-dir \
    scipy \
    matplotlib \
    opencv-python-headless \
    scikit-image \
    pyyaml \
    tqdm \
    tensorboard

WORKDIR /workspace
