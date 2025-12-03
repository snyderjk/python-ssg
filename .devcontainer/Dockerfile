FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# Basic tools
RUN apt-get update && apt-get install -y \
    curl \
    unzip \
    git \
    jq \
    ca-certificates \
    gnupg \
    less \
    nano \
    software-properties-common \
    ripgrep \
    fd-find \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Install Neovim 0.11+ from unstable PPA
RUN add-apt-repository ppa:neovim-ppa/unstable -y && \
    apt-get update && \
    apt-get install -y neovim && \
    rm -rf /var/lib/apt/lists/*

# LazyVim bootstrap
RUN git clone https://github.com/LazyVim/starter /root/.config/nvim && \
    rm -rf /root/.config/nvim/.git

RUN mkdir -p /workspace && chmod 755 /workspace

# Set working directory
WORKDIR /workspace

RUN echo 'if [ "$PWD" == "/root" ]; then cd /workspace; fi' >> /root/.bashrc

CMD ["bash"]
