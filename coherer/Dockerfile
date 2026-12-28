ARG BUILD_FROM=ghcr.io/home-assistant/base-debian:trixie-2026.11.1@sha256:a7e1db1748f4b3c2d5c01d680f5f85ab32bfd3a0d320d1a9647e6a74e049ed9e
FROM ${BUILD_FROM}

ARG TARGETARCH
ARG CRISPASR_VERSION=0.8.61
ARG CRISPASR_SHA256_ARM64=fb5bf3d8f1e7f31d6975a41fb6d03a27859d27018e195eee296d90b182ffa00c
ARG CRISPASR_SHA256_X86_64=f1ada06d9b60820d5367df9b1b4f53aca3197000c2228821a9faa93cc8de474b
ARG CRISPASR_SHA256_X86_64_LEGACY=5e32e35edb8f986b734e391cc139e1a47e66c32219a1ffde25b98b5b5a9863b2

SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        jq \
        libstdc++6 \
        netcat-traditional \
        python3 \
    && rm -rf /var/lib/apt/lists/*

# CrispASR release packages, checked against pinned checksums. amd64 gets a
# second build for CPUs without AVX2; the run script picks one at start.
RUN install_crispasr() { \
        curl -fsSL --retry 5 -o /tmp/crispasr.tar.gz \
            "https://github.com/CrispStrobe/CrispASR/releases/download/v${CRISPASR_VERSION}/$1.tar.gz"; \
        echo "$2  /tmp/crispasr.tar.gz" | sha256sum -c -; \
        mkdir -p "$3"; \
        tar xzf /tmp/crispasr.tar.gz -C "$3" --strip-components=1 --no-same-owner; \
        rm /tmp/crispasr.tar.gz "$3/crispasr-quantize"; \
    }; \
    case "${TARGETARCH}" in \
        arm64) \
            install_crispasr crispasr-linux-arm64 "${CRISPASR_SHA256_ARM64}" /opt/crispasr ;; \
        amd64) \
            install_crispasr crispasr-linux-x86_64 "${CRISPASR_SHA256_X86_64}" /opt/crispasr; \
            install_crispasr crispasr-linux-x86_64-cpu-legacy "${CRISPASR_SHA256_X86_64_LEGACY}" /opt/crispasr-legacy ;; \
        *) echo "Unsupported architecture: ${TARGETARCH}"; exit 1 ;; \
    esac

COPY rootfs /

HEALTHCHECK --start-period=30m --start-interval=5s --interval=30s \
    CMD echo '{"type":"describe"}' | nc -w 2 localhost 10300 | grep -q Coherer || exit 1

LABEL \
    org.opencontainers.image.title="Home Assistant App: Coherer" \
    org.opencontainers.image.description="Local speech-to-text with Cohere Transcribe 2" \
    org.opencontainers.image.source="https://github.com/stneric/coherer" \
    org.opencontainers.image.licenses="MIT"
