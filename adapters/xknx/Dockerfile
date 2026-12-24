# SPDX-License-Identifier: MIT
# xknx 4.1.1 (MIT) — https://github.com/XKNX/xknx
# requirements.txt locks xknx and its dependencies with their hashes (make
# lock-xknx, from requirements.in); pip installs exactly that, wheels only.
# The licence files of every installed distribution and of this repository
# are under /licenses.
ARG BASE_REGISTRY=docker.io/library
FROM ${BASE_REGISTRY}/python:3.12-slim-bookworm@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2
COPY xknx/requirements.txt xknx/copy-licences.py /adapter/
RUN pip install --no-cache-dir --root-user-action=ignore --require-hashes --only-binary=:all: -r /adapter/requirements.txt \
    && python3 /adapter/copy-licences.py /adapter/requirements.txt /licenses \
    && rm /adapter/copy-licences.py
COPY LICENSE /licenses/knx-interop/LICENSE
COPY common/ /adapter/common/
COPY xknx/adapter.py /adapter/run
RUN chmod +x /adapter/run && /adapter/run capabilities
LABEL org.opencontainers.image.source="https://github.com/otfabric/knx-interop" \
      org.opencontainers.image.description="knx-interop adapter: xknx 4.1.1" \
      org.opencontainers.image.licenses="MIT"
ENTRYPOINT ["/adapter/run"]
