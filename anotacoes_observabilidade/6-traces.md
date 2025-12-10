# 🔍 **Pilar 3 da Observabilidade – TRACES (Rastreio)**

### *Anotações diretas, claras e ideais para revisão posterior*

---

# ✅ **1. O que são Traces?**

* São o pilar da observabilidade focado em **rastreamento de fluxo**.
* Mostram **por onde a requisição passou**, do início ao fim.
* São essenciais em **arquiteturas distribuídas** (microserviços).

---

# 🔗 **2. Por que Traces são tão importantes em sistemas distribuídos?**

Imagine:
A → B → C → D
Cada serviço faz consultas, inserções, chamadas externas…

Sem trace:

* Você faria debug **manualmente**, olhando logs de A, depois de B, depois de C.
* Teria que tentar adivinhar quais logs pertencem à mesma requisição.

Com trace:

* Você vê **todo o caminho da requisição**, reunido em um único fluxo organizado.

Os traces simplificam e aceleram o debug em sistemas com múltiplas dependências.

---

# 🧭 **3. O que o Trace entrega?**

* Caminho completo da requisição.
* Fluxo detalhado de execução dentro de cada serviço.
* Relação hierárquica das chamadas.
* Tempo gasto em cada etapa.
* Identificação de gargalos.
* Descoberta de chamadas desnecessárias.

Serve tanto para:

* Requisições HTTP
* Eventos assíncronos (ex.: consumo de mensagens)

---

# 🧩 **4. Conceito chave: SPAN**

* **Span = uma linha de execução**, um bloco individual dentro do trace.
* Cada operação relevante gera um span.

### Exemplos de spans:

* A aplicação faz uma query no banco → 1 span
* A aplicação chama o serviço B → outro span
* O serviço B faz outra operação → novo span

Um trace é formado por **vários spans encadeados**.

---

# ⚙️ **5. Instrumentação**

Existem duas formas de gerar spans:

### 1) **Instrumentação manual**

* Você marca manualmente onde iniciar e finalizar spans.
* Mais trabalhosa.

### 2) **Auto-instrumentação**

* Ferramentas automatizam a criação de spans.
* Mais comum e utilizada na prática.

Será vista mais adiante com OpenTelemetry.

---

# 🆔 **6. Propagação de contexto – Tracer ID**

Tudo acontece graças ao **Tracer ID**.

### Como funciona:

1. A requisição nasce → recebe um **Tracer ID único**.
2. Quando ela passa de A → B → C → D

   * Todos carregam **o mesmo Trace ID**.
3. Isso permite que ferramentas agreguem tudo e montem o fluxo completo.

Sem Trace ID, montar o fluxo seria praticamente impossível.

---

# 🚦 **7. O que os traces ajudam a identificar?**

## 🔍 **Problemas de latência**

* Em qual parte da requisição está lento?
* Qual span está demorando mais?

## 🚫 **Chamadas desnecessárias**

* Funções/consultas que não são mais usadas.
* Dependências que não precisam existir.

## 🎯 **Visão arquitetural**

* Mostram mapa real de dependências entre serviços.
* Permitem refatorar para:

  * reduzir acoplamento
  * remover dependências ruins
  * melhorar performance

## 💥 **Blast Radius (Raio de impacto)**

Traces permitem entender:

* Se o serviço B cair,
  → qual outro serviço será afetado? (ex.: A, C, D)

Você visualiza o impacto **local** e **global** rapidamente.

---

# 📡 **8. Visão visual (estrutura do trace)**

A visão de trace costuma exibir:

* **Trace ID**
* **Duração total da requisição**
* **Serviços envolvidos**
* **Quantidade de spans**
* **Timestamp**
* **Hierarquia das chamadas**
* **Tempo por span**
* **Tempo total x tempo individual**

Exemplo citado:

* Requisição durou 97 ms
* Um span específico demorou 36 ms
* Mostra todos os serviços envolvidos

Essa visão ajuda a:

* detectar gargalos
* identificar operações lentas
* otimizar pontos específicos

---

# 🔄 **9. Sincronia x Assincronia**

### Requisições síncronas:

* Afetam diretamente o tempo de resposta ao usuário.

### Eventos assíncronos:

* Podem demorar mais sem causar problema.
* Ex.: processamento eventual (eventual consistency).

Traces funcionam para ambos.

---

# 🗺️ **10. Visão de dependências**

Com traces você enxerga:

* Quem chama quem
* Qual serviço depende de qual
* Como a requisição flui no ecossistema

Ferramentas como **Backstage** ajudam a documentar isso, mas não fazem parte do pilar de observabilidade em si.

---

# ✔️ **Resumo rápido (para revisão)**

| Conceito            | Explicação                                     |
| ------------------- | ---------------------------------------------- |
| Trace               | Fluxo completo da requisição no ecossistema    |
| Span                | Uma etapa/operação dentro do trace             |
| Trace ID            | Identificador único que agrupa tudo            |
| Auto-instrumentação | Forma automática de gerar spans                |
| Benefícios          | Debug, performance, dependências, blast radius |
| Uso                 | HTTP, eventos, sistemas distribuídos           |