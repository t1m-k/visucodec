FROM mcr.microsoft.com/devcontainers/javascript-node:24-bookworm

# Pin emsdk for reproducible builds. Bump deliberately when upgrading.
# Check available tags: https://github.com/emscripten-core/emsdk/tags
ARG EMSDK_VERSION=7.0.3

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt
RUN git clone --depth 1 --branch "${EMSDK_VERSION}" \
        https://github.com/emscripten-core/emsdk.git \
    && cd emsdk \
    && ./emsdk install "${EMSDK_VERSION}" \
    && ./emsdk activate "${EMSDK_VERSION}" \
    && rm -rf /opt/emsdk/.git

ENV EMSDK=/opt/emsdk
ENV EMSDK_NODE=/usr/local/bin/node
ENV PATH="/opt/emsdk:/opt/emsdk/upstream/emscripten:${PATH}"
ENV EM_CONFIG=/opt/emsdk/.emscripten
