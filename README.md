# NOC - Stack de Observabilidade (Prometheus + Grafana)

Stack de monitoramento de infraestrutura **100% provisionada como código (IaC)**. Sobe com um único comando, já com datasource conectado, dashboard completo e coleta de métricas reais — sem nenhuma configuração manual pela interface.

> Projeto de portfólio voltado para a área de NOC / Monitoramento / Infraestrutura.

## Demonstração

![Dashboard NOC](docs/dashboard.png)

Dashboard completo com 7 painéis monitorando CPU, memória, disco, load average, tráfego de rede e disponibilidade dos alvos — tudo provisionado automaticamente na subida da stack.

## Arquitetura

```
┌───────────────┐     scrape      ┌───────────────┐
│ node-exporter │ ◄────────────── │  Prometheus   │
│  (métricas    │   :9100         │  (coleta +    │
│   do sistema) │                 │   armazena)   │
└───────────────┘                 └───────┬───────┘
                                          │ query (PromQL)
                                          ▼
                                  ┌───────────────┐
                                  │    Grafana    │
                                  │ (dashboards   │
                                  │ provisionados)│
                                  └───────────────┘
```

| Componente | Função | Porta |
|------------|--------|-------|
| **Prometheus** | Coleta e armazena métricas (time series) | 9090 |
| **node-exporter** | Expõe métricas de CPU, memória, disco, rede, load | 9100 |
| **Grafana** | Visualização, com datasource e dashboard provisionados | 3000 |

## Como executar

Pré-requisitos: Docker e Docker Compose instalados (ex.: Docker Desktop com WSL 2 no Windows).

### Subir a stack
```bash
docker compose up -d
```

### Acessar
- **Grafana:** http://localhost:3000 — login `admin` / senha `admin`
- O dashboard **"NOC - Monitoramento de Infraestrutura"** já estará disponível, sem importação manual.
- **Prometheus:** http://localhost:9090 — em *Status → Targets* é possível confirmar os alvos como UP.

### Destruir tudo (limpeza completa, sem deixar resíduo)
```bash
docker compose down -v --rmi all
```
- `down` — para e remove os containers
- `-v` — remove os volumes (nenhum dado persiste)
- `--rmi all` — remove as imagens baixadas

## Painéis do dashboard

O dashboard provisionado inclui:

1. **Uso de CPU (%)** — percentual instantâneo, com thresholds verde/amarelo/vermelho
2. **Uso de Memória (%)** — percentual de RAM em uso
3. **Uso de Disco (%)** — ocupação do sistema de arquivos
4. **Histórico de CPU (%)** — série temporal de uso de CPU
5. **Load Average** — carga do sistema (1m, 5m, 15m)
6. **Tráfego de Rede (bytes/s)** — RX/TX por interface
7. **Status dos Targets (UP/DOWN)** — disponibilidade dos alvos monitorados

## Provisionamento (o diferencial)

Nada é configurado clicando na interface. Toda a configuração nasce de arquivos versionados:

| O quê | Arquivo |
|-------|---------|
| Conexão Prometheus → Grafana | `grafana/provisioning/datasources/datasource.yml` |
| Carregamento automático de dashboards | `grafana/provisioning/dashboards/dashboard.yml` |
| Definição dos painéis | `grafana/dashboards/noc-dashboard.json` |
| Alvos de coleta (scrape) | `prometheus/prometheus.yml` |

## Estrutura de pastas

```
noc-observability/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── datasource.yml
│   │   └── dashboards/
│   │       └── dashboard.yml
│   └── dashboards/
│       └── noc-dashboard.json
└── docs/
    ├── EXPLICACAO.md
    └── dashboard.png
```

## Stack

Docker · Docker Compose · Prometheus · Grafana · node-exporter · PromQL

## Próximos passos (roadmap)

- [ ] Adicionar **Alertmanager** com notificações (Telegram / e-mail)
- [ ] Incluir **cAdvisor** para métricas dos próprios containers
- [ ] Adicionar stack de logs (**Loki + Promtail**)
- [ ] Deploy em nuvem (ex.: Oracle Cloud Free Tier / ARM)

---

## Documentação

- 📄 **[Relatório Técnico (PDF)](docs/Relatorio-NOC-Observabilidade.pdf)** — relatório completo com arquitetura, consultas PromQL, troubleshooting e resultados.
- 📘 **[Explicação Técnica (Markdown)](docs/EXPLICACAO.md)** — funcionamento detalhado, decisão por decisão.
