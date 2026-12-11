FROM alpine:3.20

RUN apk add --no-cache curl unzip ca-certificates tzdata jq

# Set by the Home Assistant Supervisor when it builds the add-on (aarch64 or amd64)
ARG BUILD_ARCH=aarch64
ARG VIKUNJA_VERSION=2.8.0
ARG VIKUNJA_SHA256_AARCH64=8ef777d1bffaccc7fef2240f6edf93d63be0a49eb5a66b645cf89beff51f45d0
ARG VIKUNJA_SHA256_AMD64=0b6ba2934bd432eefaa4209b0f96d20b7f7cd7f7be0269dd79071979c4363423

RUN case "${BUILD_ARCH}" in \
      aarch64) ARCH=arm64; SHA256="${VIKUNJA_SHA256_AARCH64}" ;; \
      amd64)   ARCH=amd64; SHA256="${VIKUNJA_SHA256_AMD64}" ;; \
      *) echo "Unsupported architecture: ${BUILD_ARCH}" >&2; exit 1 ;; \
    esac \
 && mkdir -p /app/vikunja \
 && curl -fsSL -o /tmp/vikunja.zip \
      "https://dl.vikunja.io/vikunja/v${VIKUNJA_VERSION}/vikunja-v${VIKUNJA_VERSION}-linux-${ARCH}-full.zip" \
 && echo "${SHA256}  /tmp/vikunja.zip" | sha256sum -c - \
 && unzip /tmp/vikunja.zip -d /app/vikunja/ \
 && rm /tmp/vikunja.zip \
 && cd /app/vikunja \
 && BIN=$(ls vikunja-* | grep -Ev '\.(sig|sha256)$' | head -1) \
 && mv "$BIN" vikunja \
 && chmod +x vikunja

COPY run.sh /run.sh
RUN chmod +x /run.sh

WORKDIR /app/vikunja
CMD ["/run.sh"]
