# SPDX-License-Identifier: MIT
# calimero-tools 3.0-M2 (GPL-2.0 with the Classpath exception), the official
# multi-arch image pinned by digest — https://github.com/calimero-project
FROM calimeroproject/knxtools:3.0-M2@sha256:5accb25df543b2dcdf9e7f75d0ddfce4fe057982540a68d20524893966d42f74
COPY common/secure/ /adapter/common/secure/
COPY calimero-tools/run.sh /adapter/run
# Since 3.0-M2 the upstream image runs as the user app, which cannot write here.
USER root
RUN echo "3.0-M2" > /adapter/VERSION && chmod +x /adapter/run && /adapter/run capabilities
USER app
LABEL org.opencontainers.image.source="https://github.com/otfabric/knx-interop" \
      org.opencontainers.image.description="knx-interop adapter: calimero-tools 3.0-M2" \
      org.opencontainers.image.licenses="MIT AND GPL-2.0-with-classpath-exception"
ENTRYPOINT ["/adapter/run"]
