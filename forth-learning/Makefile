# Variables
IMAGE_NAME=forth-lab
COMPOSE=docker compose

.PHONY: help build run shell clean logs

help:
	@echo "Available commands:"
	@echo "  make build  - Build the Docker image"
	@echo "  make hello  - Run Gforth hello"
	@echo "  make repl   - Start the interactive Gforth REPL"
	@echo "  make shell  - Open a bash shell inside the container"
	@echo "  make clean  - Remove containers and images"

build:
	$(COMPOSE) build

hello:
	$(COMPOSE) run --rm forth-lab bash -c 'cat hello.fs | gforth'

repl:
	$(COMPOSE) run --rm forth-lab

shell:
	$(COMPOSE) run --rm -it forth-lab /bin/bash

clean:
	$(COMPOSE) down --rmi all
