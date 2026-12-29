.DEFAULT_GOAL := help

COMPOSE := docker compose -f docker-compose.yaml

# Segunda palavra do comando (ex.: "all", "management"...) é capturada via
# MAKECMDGOALS e tratada como argumento, não como um target de verdade.
ARGS = $(filter-out $@,$(MAKECMDGOALS))

# Traduz o apelido do serviço (all/management/monitoring/processing) para o
# nome do serviço no docker-compose.yaml. "all" (ou vazio) não filtra nenhum
# serviço, então o docker compose atua sobre todos.
define run
	@svc="$(ARGS)"; \
	case "$$svc" in \
		""|all) target="" ;; \
		management) target="device-management" ;; \
		monitoring) target="temperature-monitoring" ;; \
		processing) target="temperature-processing" ;; \
		*) echo "Serviço desconhecido: '$$svc'. Use: all, management, monitoring ou processing." >&2; exit 1 ;; \
	esac; \
	$(COMPOSE) $(1) $$target
endef

.PHONY: help build start stop restart down logs ps clean

help:
	@echo "Uso: make <comando> <servico>"
	@echo ""
	@echo "Comandos:"
	@echo "  build    - builda a(s) imagem(ns)"
	@echo "  start    - builda (se preciso) e sobe em background"
	@echo "  stop     - para o(s) container(s) sem remover"
	@echo "  restart  - reinicia o(s) container(s)"
	@echo "  down     - para e remove o(s) container(s)"
	@echo "  logs     - segue os logs do(s) container(s)"
	@echo "  ps       - lista os containers e status"
	@echo "  clean    - down + remove volumes e imagens locais"
	@echo ""
	@echo "Servicos:"
	@echo "  all         - todos os microsservicos"
	@echo "  management  - device-management"
	@echo "  monitoring  - temperature-monitoring"
	@echo "  processing  - temperature-processing"
	@echo ""
	@echo "Exemplos:"
	@echo "  make start all"
	@echo "  make start management"
	@echo "  make logs processing"
	@echo "  make stop all"

build:
	$(call run,build)

start:
	$(call run,up -d --build)

stop:
	$(call run,stop)

restart:
	$(call run,restart)

down:
	$(call run,down)

logs:
	$(call run,logs -f)

ps:
	$(COMPOSE) ps

clean:
	$(COMPOSE) down -v --rmi local

# Permite que a segunda palavra (all, management, monitoring, processing...)
# seja aceita na linha de comando sem o make reclamar de "No rule to make
# target".
%:
	@:
