# SPDX-License-Identifier: MIT
# KNXUltimate 6.4.4 (MIT) — https://github.com/Supergiovane/KNXUltimate
# The licence files of KNXUltimate, of every package the lock installs and of
# this repository are under /licenses.
ARG BASE_REGISTRY=docker.io/library
FROM ${BASE_REGISTRY}/node:22-bookworm-slim@sha256:c88745c2d38bc82ba20d2bdfdb18423b1d2b8968dbcfc6dbae140044ed14b31e
WORKDIR /adapter
COPY knxultimate/package.json knxultimate/package-lock.json /adapter/
RUN npm ci --omit=dev --no-audit --no-fund && npm cache clean --force
COPY knxultimate/copy-licences.js /tmp/copy-licences.js
RUN node /tmp/copy-licences.js /adapter /licenses && rm /tmp/copy-licences.js
COPY LICENSE /licenses/knx-interop/LICENSE
COPY knxultimate/adapter.js /adapter/run
RUN chmod +x /adapter/run && /adapter/run capabilities
LABEL org.opencontainers.image.source="https://github.com/otfabric/knx-interop" \
      org.opencontainers.image.description="knx-interop adapter: KNXUltimate 6.4.4" \
      org.opencontainers.image.licenses="MIT"
ENTRYPOINT ["/adapter/run"]
