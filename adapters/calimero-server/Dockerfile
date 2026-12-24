# SPDX-License-Identifier: MIT
# calimero-server 3.0-M2 (GPL-2.0 with the Classpath exception), the official
# multi-arch image pinned by digest — https://github.com/calimero-project
FROM calimeroproject/knxserver:3.0-M2@sha256:5b214e8327bf99a8f22eb7053c96b12f8cfa85ba6cdc8f63b31ad7b935e80368
COPY common/secure/ /adapter/common/secure/
COPY calimero-server/run.sh /adapter/run
COPY calimero-server/server-config.xml.in /adapter/server-config.xml.in
# Since 3.0-M2 the upstream image runs as the user app, which cannot write here.
USER root
RUN echo "3.0-M2" > /adapter/VERSION && chmod +x /adapter/run && /adapter/run capabilities
USER app
LABEL org.opencontainers.image.source="https://github.com/otfabric/knx-interop" \
      org.opencontainers.image.description="knx-interop adapter: calimero-server 3.0-M2" \
      org.opencontainers.image.licenses="MIT AND GPL-2.0-with-classpath-exception"
ENTRYPOINT ["/adapter/run"]
