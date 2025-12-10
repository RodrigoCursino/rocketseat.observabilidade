# 🧠 **Mapa Mental — Observabilidade**

---

## 🌐 **1. Observabilidade (O11y)**

* Capacidade de **entender o comportamento interno** de um sistema a partir de **dados externos**.
* Baseada em **três pilares**:

  * **Logs**
  * **Métricas**
  * **Traces**
* Usada para:

  * Debug
  * Performance
  * Entender fluxo das aplicações
  * Operação em sistemas distribuídos (microserviços)

---

## 🪵 **2. Logs**

### 🔍 O que são?

* Registros **descritivos** e **eventuais** sobre o que aconteceu.
* Texto desestruturado ou semiestruturado.

### 🎯 Objetivo:

* Registrar eventos importantes.
* Debug detalhado.

### 🧩 Características:

* Mostram **o que** aconteceu, mas não mostram:

  * Relação entre serviços
  * Latência de fluxos
  * Tempo distribuído

### ⚠️ Problemas comuns:

* Volume enorme
* Dificuldade de correlacionar múltiplos serviços
* Busca e filtragem complexa

---

## 📏 **3. Métricas**

### 🔍 O que são?

* Valores numéricos agregados ao longo do tempo.

### 🎯 Objetivo:

* Identificar saúde e performance do sistema.

### 🧩 Características:

* Valores geralmente:

  * Contadores (requests_total)
  * Gauge (CPU, memória)
  * Histogramas (request_duration_seconds)
* Ótimas para:

  * Alertas
  * Painéis de visualização

### 📌 Não servem para:

* Entender fluxo detalhado
* Identificar qual serviço causou lentidão quando existem N dependências

---

## 🧭 **4. Traces**

### 🔍 O que são?

* Rastreamento **fim-a-fim** de uma requisição.
* Mostram **o caminho completo** dentro de uma arquitetura distribuída.

### 🎯 Objetivo:

* Saber exatamente **por onde** a requisição passou.
* Identificar gargalos.
* Correlacionar múltiplos serviços.
* Entender dependências.
* Visualizar latência distribuída.

---

### 🧩 4.1 – Componentes do Trace

#### **➡️ Trace ID**

* Identificador único de toda a requisição.
* Usado para correlacionar spans entre serviços.

#### **➡️ Span**

* Unidade mínima do trace.
* Representa uma operação:

  * Query SQL
  * Chamado HTTP
  * Operação de lógica interna

#### **➡️ Context Propagation**

* Mantém o Trace ID quando:

  * A → B
  * B → C
  * C → D
* Permite reconstruir todo o fluxo.

---

### 🧩 4.2 – Benefícios dos Traces

* Descobrir onde está o gargalo.
* Ver serviços encadeados.
* Identificar **chamadas desnecessárias**.
* Mapear dependências reais.
* Calcular “**blast radius**”:

  * Se o serviço B cair → quem mais é afetado?

---

## ⚙️ **5. Instrumentação**

### 🔧 Manual

* Programador cria spans explicitamente.

### 🤖 Automática (mais usada)

* A ferramenta cria spans automaticamente.
* Ex.: OpenTelemetry

---

## 🔄 **6. Sincronia x Assincronia**

### ⚡ Requisições síncronas:

* Afetam **tempo de resposta** do usuário.

### 🕒 Eventos assíncronos:

* Podem processar depois.
* Traces ainda funcionam:

  * Mensageria
  * Filas
  * Eventual consistency

---

## 🗺️ **7. Mapa de dependências**

* Traces permitem ver:

  * Quem chama quem
  * Ordem e relações
  * Latência em cada ponto
* Essencial para refatoração e arquiteturas complexas.

---

## 📊 **8. Observabilidade ≠ Monitoramento**

### Monitoramento:

* Painéis
* Alertas
* Métricas simples

### Observabilidade:

* Responder **por quê** algo aconteceu.
* Relação profunda entre logs, métricas e traces.
