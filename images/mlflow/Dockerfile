FROM ghcr.io/mlflow/mlflow:v3.19.0-full@sha256:12f5b73739987707dd1aad93c2d8b7d6cac0a12afd3562d183ecfc38ac4b216b
SHELL ["/bin/bash", "-eo", "pipefail", "-c"]
WORKDIR /

COPY requirements.txt .

# hadolint ignore=SC1091
RUN <<EOF
pip install --no-cache-dir -r requirements.txt
EOF

USER 65534:65534
