# Explicação Técnica — Stack de Observabilidade NOC

Este documento explica **como o projeto funciona por dentro**, decisão por decisão. Serve tanto como material de estudo quanto como roteiro para apresentar o projeto numa entrevista.

---

## 1. O que é observabilidade e por que isso importa para NOC

Um NOC (Network Operations Center) existe para **enxergar o estado da infraestrutura em tempo real** e reagir antes que um problema vire incidente. Observabilidade é a capacidade de responder "o que está acontecendo e por quê" a partir de dados coletados do ambiente.

Os três pilares clássicos são **métricas**, **logs** e **traces**. Este projeto foca no primeiro: **métricas** — valores numéricos medidos ao longo do tempo (uso de CPU, memória, disco, etc.).

---

## 2. Os três componentes e como conversam

### Prometheus (coletor)
É um banco de dados de séries temporais (*time series database*) que funciona no modelo **pull**: em vez de esperar os sistemas enviarem dados, é o Prometheus quem vai até cada alvo, em intervalos regulares, e "puxa" as métricas. Esse ato de puxar se chama **scrape**.

A configuração de quem ele monitora está em `prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s        # de quanto em quanto tempo coleta

scrape_configs:
  - job_name: 'prometheus'    # ele monitora a si mesmo
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter' # e monitora o exporter
    static_configs:
      - targets: ['node-exporter:9100']
```

Note que o alvo é `node-exporter:9100`, e não um IP. Isso funciona porque, dentro de uma rede Docker, **o nome do serviço vira um hostname** — o Docker resolve `node-exporter` para o IP interno do container automaticamente.

### node-exporter (fonte das métricas)
Sozinho, um sistema operacional não "fala" o idioma do Prometheus. O **node-exporter** é um agente que lê informações do sistema (CPU, memória, disco, rede, load) e as expõe em uma página HTTP no formato que o Prometheus entende, na porta `9100`. O Prometheus faz scrape dessa página.

### Grafana (visualização)
O Prometheus armazena e responde queries, mas sua interface gráfica é limitada. O **Grafana** se conecta ao Prometheus como *datasource*, executa queries em **PromQL** (a linguagem de consulta do Prometheus) e desenha os painéis. É a camada que transforma números em dashboards legíveis.

**Fluxo completo:** node-exporter expõe → Prometheus puxa e armazena → Grafana consulta e exibe.

---

## 3. O conceito central: provisionamento (Infrastructure as Code)

O grande diferencial deste projeto é que **nada é configurado clicando na interface**. Se você sobe o Grafana e configura tudo na mão, ao destruir o container você perde o trabalho — e ninguém consegue reproduzir o ambiente.

Com provisionamento, a configuração mora em **arquivos versionáveis**. Sobe-se a stack e ela já nasce pronta. Isso é Infrastructure as Code (IaC): a infraestrutura descrita como código, reproduzível e auditável.

### Como o Grafana é provisionado

O Grafana, ao iniciar, lê arquivos de uma pasta especial dentro do container: `/etc/grafana/provisioning`. O `docker-compose.yml` "mapeia" (monta como volume) a pasta local para dentro do container:

```yaml
volumes:
  - ./grafana/provisioning:/etc/grafana/provisioning
  - ./grafana/dashboards:/var/lib/grafana/dashboards
```

A primeira linha leva nossos arquivos de configuração para onde o Grafana procura. A segunda leva os JSONs dos dashboards.

**Datasource** (`datasource.yml`) — diz ao Grafana onde está o Prometheus:
```yaml
datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus:9090   # nome do serviço Docker
    isDefault: true
```

**Provider de dashboards** (`dashboard.yml`) — diz ao Grafana para carregar todo JSON encontrado numa pasta:
```yaml
providers:
  - name: 'NOC Dashboards'
    type: file
    options:
      path: /var/lib/grafana/dashboards   # caminho DENTRO do container
```

**O dashboard em si** (`noc-dashboard.json`) — descreve cada painel: título, tipo de visualização, query PromQL e thresholds de cor.

---

## 4. As queries PromQL explicadas

Cada painel é alimentado por uma expressão PromQL. As principais:

**Uso de CPU (%)**
```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```
O node-exporter informa quanto tempo a CPU passou *ociosa* (`idle`). `rate(...[1m])` calcula a taxa por segundo na última janela de 1 minuto; a média transforma em fração ociosa; `100 - ...` inverte para obter o percentual **usado**.

**Uso de Memória (%)**
```promql
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```
Memória disponível dividida pela total dá a fração livre; `1 - ...` dá a fração usada.

**Uso de Disco (%)**
```promql
100 - ((sum(node_filesystem_avail_bytes{fstype!="tmpfs"}) / sum(node_filesystem_size_bytes{fstype!="tmpfs"})) * 100)
```
Soma o espaço disponível e o total de todos os filesystems reais (excluindo `tmpfs`, que são temporários em memória) e calcula o percentual ocupado. O filtro por `fstype` foi necessário porque, no ambiente Docker, filtrar pelo mountpoint `/` nem sempre retorna dados.

**Status dos Targets (UP/DOWN)**
```promql
up
```
A métrica `up` é gerada pelo próprio Prometheus: vale `1` se o último scrape do alvo teve sucesso, `0` se falhou. No painel, um *value mapping* traduz 1 → "UP" (verde) e 0 → "DOWN" (vermelho).

---

## 5. O ciclo de vida: subir, ver, destruir

Por ser todo containerizado, o ambiente é **descartável**:

```bash
docker compose up -d              # cria rede, baixa imagens, sobe containers
# ... usar, tirar screenshots ...
docker compose down -v --rmi all  # apaga containers, volumes e imagens
```

Isso é uma vantagem operacional real: o ambiente não fica "sujando" a máquina, e qualquer pessoa com o repositório reproduz exatamente o mesmo resultado. Como a configuração é código, recriar é trivial.

---

## 6. Principais aprendizados de troubleshooting

Durante a montagem, alguns problemas reais apareceram — e resolvê-los faz parte do valor do projeto:

- **Volume montando pasta no lugar de arquivo:** quando o Docker não encontra o arquivo indicado em um volume, ele cria uma *pasta* vazia com aquele nome, gerando o erro `not a directory`. A causa raiz costuma ser um arquivo criado no caminho errado.
- **Daemon desligado:** o erro `failed to connect to the docker API` significa que o Docker Desktop não está em execução — o comando funciona, mas não há motor para executá-lo.
- **BOM do PowerShell:** salvar JSON com `-Encoding UTF8` no PowerShell insere bytes invisíveis (BOM) no início do arquivo, que quebram o parser do Grafana (`invalid character looking for beginning of value`). A solução é gravar em UTF-8 sem BOM com `[System.IO.File]::WriteAllText(...)`.
- **Query sem retorno ("No data"):** nem toda query funciona igual em todo ambiente; filtros muito específicos (como um mountpoint exato) podem não casar dentro do Docker, exigindo uma expressão mais robusta.

---

## 7. Para onde evoluir

- **Alertmanager:** componente do ecossistema Prometheus que dispara notificações (Telegram, e-mail, Slack) quando uma métrica cruza um limite. Eleva o projeto de "monitoramento passivo" para "monitoramento ativo".
- **cAdvisor:** expõe métricas dos próprios containers (útil quando o ambiente roda em Docker/Kubernetes).
- **Loki + Promtail:** adiciona o pilar de **logs** à observabilidade, integrado ao mesmo Grafana.
- **Deploy em nuvem:** subir a stack num provedor (ex.: Oracle Cloud Free Tier, instância ARM) demonstra capacidade de operar fora do ambiente local.
