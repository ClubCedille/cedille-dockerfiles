FROM hashicorp/vault:2.2.3
USER root

ARG TARGETARCH
RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) plugin_sha="cd7b9ac7f765aeeddad2ad0483b37f8cc05eb37188fa23949987f3f7c02f83b2" ;; \
      arm64) plugin_sha="b61bb44efe2c01d04d0225d72a6548183d3c1d43f8a2f492a6679cf8938f519a" ;; \
      *) echo "unsupported architecture: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    mkdir -p /vault/plugins; \
    for attempt in 1 2 3 4 5; do \
      wget -T 30 -c -O /vault/plugins/vault-plugin-secrets-github \
        "https://github.com/martinbaillie/vault-plugin-secrets-github/releases/download/v2.4.0/vault-plugin-secrets-github-linux-${TARGETARCH}" && break; \
      [ "${attempt}" = 5 ] && exit 1; \
      sleep 2; \
    done; \
    echo "${plugin_sha}  /vault/plugins/vault-plugin-secrets-github" | sha256sum -c -; \
    chmod +x /vault/plugins/vault-plugin-secrets-github

USER vault
