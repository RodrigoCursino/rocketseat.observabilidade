# Anotações sobre Linguagens de Query no Grafana (Logs, Traces e Métricas)

## Introdução

O vídeo apresenta como funcionam as linguagens de consulta (query
languages) usadas no ecossistema de observabilidade --- **LogQL**,
**TraceQL** e **PromQL** --- além de explicar como o Grafana oferece
modos *builder* e *code* para criar consultas.

------------------------------------------------------------------------

## 1. Query Builder vs Code (Logs, Traces e Métricas)

### Builder

-   Interface *low-code* do Grafana.
-   Permite montar consultas visualmente.
-   Evita lidar diretamente com a sintaxe da linguagem.
-   Constrói a expressão final automaticamente.

### Code

-   Campo onde é exibida (ou escrita manualmente) a expressão na
    linguagem nativa:
    -   **LogQL** para logs.
    -   **TraceQL** para traces.
    -   **PromQL** para métricas.

------------------------------------------------------------------------

## 2. LogQL (Loki)

-   Linguagem usada para buscar logs no Loki.

-   Exemplo:

    ``` logql
    {service_name="Rocketseat"}
    ```

-   O builder preenche automaticamente a expressão.

------------------------------------------------------------------------

## 3. TraceQL (Tempo)

-   Usado para busca e filtragem de traces.
-   O Grafana também oferece um builder com:
    -   Filtros por `service_name`
    -   Filtros por spans
-   A expressão final aparece na aba *Code* em TraceQL.

------------------------------------------------------------------------

## 4. PromQL (Prometheus / Mimir)

-   Linguagem de consulta usada para métricas.
-   Pensada para **time series databases**.
-   Permite:
    -   Seleção de séries temporais
    -   Filtragem por labels
    -   Agregações
    -   Operações matemáticas

### Exemplo simples:

``` promql
http_requests_total{service_name="Rocketseat"}
```

------------------------------------------------------------------------

## 5. Estrutura das métricas Prometheus

### Cada métrica contém:

1.  **Nome da métrica**
2.  **Labels**
3.  **Timestamp**

### Labels

-   Usadas para diferenciar métricas iguais entre serviços diferentes.
-   Exemplos comuns:
    -   `service_name`
    -   `environment`
    -   `version`
    -   `container_id`
    -   `container_tag`

### Configuração importante no scrape:

``` yaml
honor_labels: true
```

Evita conflitos de labels entre exportadores.

------------------------------------------------------------------------

## 6. Tipos de Métricas

### 6.1 Counter

-   Sempre incrementa.
-   Nunca decrementa.
-   Exemplos:
    -   Sucesso de requisições
    -   Contagem de erros (separada)

**Mau exemplo:** decrementar o counter\
**Bom exemplo:** dois counters --- sucesso e erro.

------------------------------------------------------------------------

### 6.2 Gauge

-   Métricas que sobem e descem.
-   Voláteis.
-   Exemplos:
    -   Temperatura
    -   Uso de memória
    -   Valores momentâneos

------------------------------------------------------------------------

### 6.3 Histogram

-   Mede distribuições de duração ou tamanho.
-   Usado para medir latência.
-   Exemplo:
    -   Capturar início e fim da requisição e registrar no histograma.
-   Ajuda a detectar picos após deploys, por exemplo.

------------------------------------------------------------------------

## 7. Métricas como Sintoma (Não Diagnóstico)

-   Métricas mostram sintomas:
    -   sistema lento\
    -   aumento de erro\
    -   saturação\
-   **Logs e traces revelam a causa.**

### Relação ideal:

-   Métrica → indica que algo está errado\
-   Log → explica o que aconteceu\
-   Trace → mostra onde aconteceu
