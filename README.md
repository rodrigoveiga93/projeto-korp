# Projeto Korp: Infraestrutura Automatizada com DevOps

Este projeto consiste em uma automação completa de infraestrutura para uma aplicação em Go, provisionada inteiramente via **Ansible** e **Docker**. O objetivo é garantir um ambiente de execução escalável, monitorado e reprodutível.

## Arquitetura do Projeto
- **API (Go):** Aplicação backend que expõe métricas em formato compatível com o Prometheus.
- **Proxy Reverso (NGINX):** Gerencia o tráfego de entrada e fornece a camada de abstração para a API.
- **Monitoramento (Prometheus + Grafana):** Stack completa de observabilidade configurada via código (provisioning).
- **Orquestração:** Infraestrutura provisionada via Ansible (IaC) e orquestrada pelo Docker Compose.

## Pré-requisitos
- Docker e Docker Compose instalados.
- Ansible instalado.

## Como Executar
Para provisionar todo o ambiente, execute o comando na raiz do repositório:

```bash
sudo ansible-playbook playbook.yml