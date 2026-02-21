FROM mcr.microsoft.com/devcontainers/base:ubuntu

# System packages
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Node.js (for Gemini CLI, OpenAI Codex)
ARG NODE_VERSION=22
RUN curl -fsSL https://deb.nodesource.com/setup_${NODE_VERSION}.x | bash - \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# LLM CLIs
RUN npm install -g @google/gemini-cli @openai/codex

# Claude Code (native installer, npm is deprecated)
USER vscode
RUN curl -fsSL https://claude.ai/install.sh | bash
USER root
