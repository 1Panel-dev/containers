# syntax=docker/dockerfile:1.7

FROM --platform=$BUILDPLATFORM python:3.14-alpine@sha256:9d944bbbe74e157fd2489f44c5217fdf29c5edde90a11f1a99626570ae0ce193 AS backport

RUN apk add --no-cache git
WORKDIR /src

ADD --checksum=sha256:5e15f547762a8d7b433f802f69cdc806d588d7792b356a79f9dff7051a2efc23 \
    https://raw.githubusercontent.com/vllm-project/vllm/e16080dbffc222034c85eb8cc0bcce00a2ef0463/vllm/models/glm5next/common/mtp.py \
    vllm/models/glm5next/common/mtp.py
ADD --checksum=sha256:f622a9b19e787065cb16ca91e375c0f7f8187721f33dd0ecf58cd20657f7737c \
    https://raw.githubusercontent.com/vllm-project/vllm/e16080dbffc222034c85eb8cc0bcce00a2ef0463/vllm/v1/worker/gpu/spec_decode/mtp/speculator.py \
    vllm/v1/worker/gpu/spec_decode/mtp/speculator.py

COPY mtp-post-attention.patch checksums.sha256 ./
RUN git apply mtp-post-attention.patch && \
    sha256sum -c checksums.sha256 && \
    PYTHONPYCACHEPREFIX=/tmp/pycache python3 -m compileall -q vllm

FROM vllm/vllm-openai:v0.35.0@sha256:4f8ede6850009b356bbc25ef0844dbde8fe2583d2b754968ce9776eb4b16e55b

ARG IMAGE_VERSION=0.35.0-optimized-for-4-gb10-glm-5.3-flash-nvfp4

COPY --link --from=backport --chmod=0644 /src/vllm/models/glm5next/common/mtp.py \
    /usr/local/lib/python3.14/dist-packages/vllm/models/glm5next/common/mtp.py
COPY --link --from=backport --chmod=0644 /src/vllm/v1/worker/gpu/spec_decode/mtp/speculator.py \
    /usr/local/lib/python3.14/dist-packages/vllm/v1/worker/gpu/spec_decode/mtp/speculator.py
COPY --link LICENSE /usr/share/licenses/vllm-gb10-glm53/LICENSE

LABEL org.opencontainers.image.title="1Panel vLLM GB10 GLM-5.3-Flash" \
      org.opencontainers.image.description="GLM-5.3-Flash NVFP4 on four NVIDIA GB10 nodes with MTP post-attention row pruning" \
      org.opencontainers.image.source="https://github.com/1Panel-dev/containers" \
      org.opencontainers.image.url="https://github.com/vllm-project/vllm/pull/72523" \
      org.opencontainers.image.vendor="1Panel" \
      org.opencontainers.image.version="${IMAGE_VERSION}" \
      org.opencontainers.image.base.name="vllm/vllm-openai:v0.35.0" \
      org.opencontainers.image.base.digest="sha256:4f8ede6850009b356bbc25ef0844dbde8fe2583d2b754968ce9776eb4b16e55b"
