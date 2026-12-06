FROM nvidia/cuda:12.8.0-cudnn-devel-ubuntu22.04

ENV DEBIAN_FRONTED=noninteractive
ENV PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
python3.10 python3.10-dev python3-pip \
git libgl1-mesa-glx libglib2.0-0 libsm6 libxext6 libxrender-dev \
&& ln -sf /usr/bin/python3.10 /usr/bin/pyrhon \
&& rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --upgrade pip
RUN pip install --no-cache-dir torch torchvision --index-url https://download.pytorch.org/whl/cu128

RUN pip install --no-cache-dir \
"numpy<2.0" \
scipy \
matplotlib \
opencv-python-headless \
scikit-image \
visdom \
plotly \
jsonpatch \
dominate \
tqdm \
configargparse \
yacs \
jupyter

WORKDIR /workspace
