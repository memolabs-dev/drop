FROM node:24-bookworm-slim@sha256:873f586f3794f52281bd039bf02c048a0be08fde619338f9941bad1eb6b34530
RUN apt-get update && apt-get install -y --no-install-recommends tcpdump iproute2 && rm -rf /var/lib/apt/lists/*
WORKDIR /proof
COPY proof.mjs ./proof.mjs
COPY run.sh ./run.sh
ENTRYPOINT ["sh", "/proof/run.sh"]
