FROM alpine:3.20

RUN apk add --no-cache curl unzip ca-certificates tzdata jq

# Set by the Home Assistant Supervisor when it builds the add-on (aarch64 or amd64)
ARG BUILD_ARCH=aarch64
ARG VIKUNJA_VERSION=2.9.1
ARG VIKUNJA_SHA256_AARCH64=de992579d02043d9500ea6b1b330fc2b2e63ee73646e683b2785e8bee25c7689
ARG VIKUNJA_SHA256_AMD64=9c937b7dc63fcf2edecd1ca5ef95cfa70655580e98228205e16c17f9f4019186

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
