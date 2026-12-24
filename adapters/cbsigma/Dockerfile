# SPDX-License-Identifier: MIT
#
# knx-interop adapter for cB-Sigma knx v0.2.1 and knx-sim v0.2.1 (both
# Apache-2.0) — https://github.com/cB-Sigma/knx, https://github.com/cB-Sigma/knx-sim
#
# Build from the repository root (the build context is adapters/):
#   make image-cbsigma
#
# The pins are go.mod and go.sum here, mirrored by the ARGs below and by
# versions.yaml (scripts/check-versions.py). "scripts/candidate.sh cbsigma
# <version>" moves both modules to another release in the working tree.
# The adapter is MIT and links them statically; the image carries their
# LICENSE and NOTICE files, Go's licence and this repository's under /licenses.

ARG BASE_REGISTRY=docker.io/library
ARG GOLANG_DIGEST=sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50
ARG DEBIAN_DIGEST=sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979

FROM ${BASE_REGISTRY}/golang:1.27.5-trixie@${GOLANG_DIGEST} AS build

# The commits of the release tags (go.mod pins the versions).
ARG UPSTREAM_SHA=aa261142f8276473ddd889f3180f815ba52fc91a
ARG SIM_SHA=ef3caa3cbf3b2a1ef50c57f01169ff648e98a2a4

ENV CGO_ENABLED=0 GOFLAGS=-mod=readonly GOTOOLCHAIN=local
WORKDIR /src
COPY cbsigma/go.mod cbsigma/go.sum ./
RUN go mod download && go mod verify
COPY cbsigma/*.go ./
# The tests read the KNX Secure test profile from ../common/secure, as in the
# repository.
COPY common/secure/ /common/secure/
RUN test -z "$(gofmt -l .)" \
    && go vet ./... \
    && CGO_ENABLED=1 go test -race ./... \
    && go build -trimpath -ldflags "-s -w \
         -X main.upstreamRevision=${UPSTREAM_SHA} \
         -X main.simRevision=${SIM_SHA}" \
         -o /out/run . \
    && mkdir -p /out/licenses/knx /out/licenses/knx-sim /out/licenses/go \
    && cp "$(go list -m -f '{{.Dir}}' github.com/cB-Sigma/knx)/LICENSE" \
          "$(go list -m -f '{{.Dir}}' github.com/cB-Sigma/knx)/NOTICE" /out/licenses/knx/ \
    && cp "$(go list -m -f '{{.Dir}}' github.com/cB-Sigma/knx-sim)/LICENSE" \
          "$(go list -m -f '{{.Dir}}' github.com/cB-Sigma/knx-sim)/NOTICE" /out/licenses/knx-sim/ \
    && cp "$(go env GOROOT)/LICENSE" /out/licenses/go/LICENSE

FROM ${BASE_REGISTRY}/debian:trixie-slim@${DEBIAN_DIGEST}
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin interop
COPY --from=build /out/run /adapter/run
COPY --from=build /out/licenses /licenses
COPY LICENSE /licenses/knx-interop/LICENSE
# The KNX Secure test profile of the contract (public test values).
COPY common/ /adapter/common/
RUN /adapter/run capabilities
LABEL org.opencontainers.image.source="https://github.com/otfabric/knx-interop" \
      org.opencontainers.image.description="knx-interop adapter: cB-Sigma knx v0.2.1 and knx-sim v0.2.1" \
      org.opencontainers.image.licenses="MIT AND Apache-2.0"
USER interop
ENTRYPOINT ["/adapter/run"]
