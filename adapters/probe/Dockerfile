# SPDX-License-Identifier: MIT
# The knx-interop raw KNXnet/IP probe (Python standard library only); its
# licence, this repository's, is under /licenses.
ARG BASE_REGISTRY=docker.io/library
FROM ${BASE_REGISTRY}/python:3.12-slim-bookworm@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2
COPY common/ /adapter/common/
COPY LICENSE /licenses/knx-interop/LICENSE
COPY probe/probe.py /adapter/run
RUN chmod +x /adapter/run && /adapter/run capabilities
LABEL org.opencontainers.image.source="https://github.com/otfabric/knx-interop" \
      org.opencontainers.image.description="knx-interop raw KNXnet/IP probe" \
      org.opencontainers.image.licenses="MIT"
ENTRYPOINT ["/adapter/run"]
