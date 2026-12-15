# Variables
IMAGE_NAME=forth-lab
COMPOSE=docker compose

.PHONY: help build run shell clean logs

help:
	@echo "Available commands:"
	@echo "  make build  - Build the Docker image"
	@echo "  make hello  - Run hello.fs"
	@echo "  make tree   - Run tree.fs"
	@echo "  make repl   - Start the interactive Gforth REPL"
	@echo "  make shell  - Open a bash shell inside the container"
	@echo "  make clean  - Remove containers and images"
	$(COMPOSE) run --rm forth-lab bash -c 'gforth --help'

build:
	$(COMPOSE) build

hello:
	$(COMPOSE) run --rm forth-lab bash -c 'gforth -e true hello.fs -e "drop bye"'

tree:	src/tree.fs
	$(COMPOSE) run --rm forth-lab bash -c 'gforth -e true tree.fs -e "drop bye" >tree.dot && dot -Tpng tree.dot -o tree.png'

src/tree.fs:
	curl -sL https://www.complang.tuwien.ac.at/forth/family-tree/tree.fs > src/tree.fs

repl:
	$(COMPOSE) run --rm forth-lab

shell:
	$(COMPOSE) run --rm -it forth-lab /bin/bash

clean:
	$(COMPOSE) down --rmi all
