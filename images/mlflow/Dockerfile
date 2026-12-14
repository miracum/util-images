FROM ghcr.io/mlflow/mlflow:v3.18.1-full@sha256:ed4e82fb823d9c3c9c99ceeb94c4d5cfcca2d07e968d4b5e29919ee7a8132faf
SHELL ["/bin/bash", "-eo", "pipefail", "-c"]
WORKDIR /

COPY requirements.txt .

# hadolint ignore=SC1091
RUN <<EOF
pip install --no-cache-dir -r requirements.txt
EOF

USER 65534:65534
