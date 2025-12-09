# get the base image from docker hub
#FROM python:3.11.14-slim-bookworm
FROM python:3.12.12-bookworm

# Set environment variables
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    DEBIAN_FRONTEND=noninteractive 

# Install Node.js 24.x (LTS version)
RUN apt-get update && apt-get install -y procps curl \
    && curl -fsSL https://deb.nodesource.com/setup_24.x | bash - \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user and set up environment
RUN useradd -m -s /bin/bash devcon && \
    chown -R devcon:devcon /home/devcon
# Set working directory
WORKDIR /workspace
# change ownership of workspace to devcon
RUN chown -R devcon:devcon /workspace
# switch to devcon user
USER devcon
# install uv package manager as devcon
RUN curl -LsSf https://astral.sh/uv/install.sh | sh

# upgrade pip
RUN pip install --no-cache-dir --upgrade pip
# Copy the rest of the application
# COPY . .

RUN node --version && npm --version && \
    python --version && pip --version
