FROM node:24-slim

# Install dependencies including pnpm
RUN apt-get update && apt-get install -y \
    git \
    curl \
    chromium \
    && rm -rf /var/lib/apt/lists/* \
    && npm install -g pnpm@latest

# Set Puppeteer to use installed Chromium
ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium

# Clone and build moltbot from source
WORKDIR /opt/moltbot
RUN git clone --depth 1 https://github.com/moltbot/moltbot.git . && \
    pnpm install && \
    pnpm build

# Create app user and set permissions
RUN useradd -m -s /bin/bash moltbot && \
    mkdir -p /home/moltbot/.moltbot /home/moltbot/clawd && \
    chown -R moltbot:moltbot /home/moltbot /opt/moltbot

# Copy config file
COPY moltbot.json /home/moltbot/.moltbot/moltbot.json
RUN chown moltbot:moltbot /home/moltbot/.moltbot/moltbot.json

# Switch to non-root user
USER moltbot
WORKDIR /opt/moltbot

# Default command - run moltbot gateway from source
CMD ["node", "--import", "tsx", "moltbot.mjs", "gateway", "--verbose"]
