FROM nvidia/cuda:12.8.0-cudnn-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3.10 python3.10-dev python3-pip \
    git libgl1-mesa-glx libglib2.0-0 libsm6 libxext6 libxrender-dev \
    && ln -sf /usr/bin/python3.10 /usr/bin/python \
    && rm -rf /var/lib/apt/lists/*

# システムのpipとの競合を避けるため --ignore-installed でビルドツールを更新
RUN python -m pip install --no-cache-dir --ignore-installed pip setuptools wheel

# RTX 5060 Ti (Blackwell) 対応の PyTorch をインストール
RUN python -m pip install --no-cache-dir torch torchvision --index-url https://download.pytorch.org/whl/cu128

# 科学計算・画像処理ライブラリ
RUN python -m pip install --no-cache-dir \
    numpy==1.26.4 \
    scipy==1.11.4 \
    matplotlib==3.8.4 \
    opencv-python-headless==4.9.0.80 \
    scikit-image==0.22.0

# main.py の実行に必須なパッケージ群
RUN python -m pip install --no-cache-dir \
    plotly==5.20.0 \
    jsonpatch==1.33 \
    dominate==2.9.1 \
    tqdm==4.66.4 \
    configargparse==1.7 \
    yacs==0.1.8

# visdom は古い setup.py を使うため setuptools<70 で導入（失敗しても学習自体は動作可能）
RUN python -m pip install --no-cache-dir "setuptools<70" && \
    (python -m pip install --no-cache-dir --no-build-isolation visdom==0.2.4 || true)

WORKDIR /workspace
