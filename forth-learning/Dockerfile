FROM ubuntu:latest

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    gforth \
    build-essential \
    graphviz \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# This will attempt to load all .fs files in the src folder on startup
# Note: This only works if you have files in the folder at build time, 
# so for a learning env, it's usually better to just use 'load'.
# ENTRYPOINT ["gforth"] 
# Use CMD instead so we can override it easily
CMD ["gforth"]
