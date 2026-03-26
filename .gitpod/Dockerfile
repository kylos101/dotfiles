FROM gitpod/workspace-base:2026-02-12-23-06-03

ENV TRIGGER_REBUILD 0

RUN curl -fsSL https://github.com/csweichel/oci-tool/releases/download/v0.2.0/oci-tool_0.2.0_linux_amd64.tar.gz | sudo tar xz -C /usr/local/bin \
    && sudo chmod +x /usr/local/bin/oci-tool