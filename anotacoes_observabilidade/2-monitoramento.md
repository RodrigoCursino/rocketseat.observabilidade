# 📝 **Anotações – Monitoria x Observabilidade**

## 📌 Introdução

* Observabilidade e monitoria **não são a mesma coisa**, mas são **relacionadas**.
* Monitoria → visão **macro**.
* Observabilidade → visão **micro / aprofundada**.

---

# 📡 **O que é Monitoria?**

### ✔ Fornece uma visão do estado do sistema:

* Estado **atual**.
* Estado **em qualquer ponto no passado** (por exemplo, "como estava de 2h às 4h ontem").

É como tirar uma **foto** do ecossistema.

---

## 📊 Monitoria é baseada em indicadores (números)

Monitoramento geralmente se apoia em métricas **macro**, especialmente nos **Golden Signals**:

### 🟡 **Golden Signals (Sinais de Ouro)**

1. **Erro** – taxa de erros.

   * Ex: "40% de erros 500".
     → Sinal macro, não explica a causa.

2. **Satisfação (Apdex)**

   * Latência elevada reduz satisfação.

3. **Saturação**

   * CPU alta, memória alta, OOM (Out of Memory).

4. **Latência**

   * Tempo de resposta das requisições.

Esses indicadores dizem apenas:
➡ “Algo está errado”.
Mas **não** dizem *o que* está errado.

---

## 📈 Painéis e Alertas

A função principal da monitoria é criar:

* **Dashboards** (painéis macro).
* **Alertas**.

Exemplo:

> Se a taxa de erro > 40%, enviar alerta no Slack.

🔎 Porém, **só com o alerta você não resolve o problema**.

O alerta mostra:

* O *que* está errado (macro).

Mas não mostra:

* O *porquê* está errado (micro).
  É aqui que entra a **observabilidade**.

---

# 🔬 Observabilidade entra depois

* Você sai do **macro** (monitoria)
  ➡ Para o **micro** (observabilidade).
* Observabilidade permite:

  * Identificar causa raiz.
  * Fazer troubleshooting.
  * Seguir o fluxo da requisição.
  * Ver logs, traces, contexto.

Monitoria → te avisa que “tem fumaça”.
Observabilidade → mostra onde está o “fogo”.

---

# 📈 Monitoria também acompanha crescimento

A monitoria permite acompanhar **a evolução do ecossistema**:

* 500 RPS → 1000 RPS
* 5 réplicas → 10 réplicas
* Aumento de carga
* Tendências de uso

Serve para entender como sua aplicação cresce em escala e complexidade.

---

# 🧪 Métricas Personalizadas

Além das métricas automáticas (CPU, memória, etc.), você pode criar suas próprias métricas, por exemplo:

Fluxo: **Cadastro de usuário**

* Sucesso → incrementa métrica `cadastro_sucesso`
* Erro → incrementa métrica `cadastro_erro`

Então você vê no dashboard:

* 200 cadastros com sucesso
* 500 cadastros com erro

Isso indica um problema mais específico.

---

# 🧭 Tipos de Monitoramento

Existem **dois tipos** principais:

---

## 1️⃣ **Transacional** (tempo real)

* Mostra problema **agora**.
* Usado para atuar rápido.
* Necessário para:

  * alertas
  * painéis em tempo real
  * incident response

Exemplo:

* Sistema gerando erro agora → você vê agora.

➡ É o tipo essencial para suporte / operação.

---

## 2️⃣ **Analítico** (histórico / negócio)

* É uma **foto histórica**.
* Voltado para **insights**, produto, análises.
* Pode ser armazenado em:

  * Banco analítico
  * Data Lake
  * Databricks
  * Athena
* Tipicamente **não é real-time**:

  * D-1 (dados até o dia anterior)
  * Atualização por hora (H-1)
  * Ou ETL/ELT programado

💰 Real-time analítico é possível, mas **muito caro**.

🔄 Ambos se complementam:

* O transacional serve para atuação rápida.
* O analítico serve para entender impacto e comportamento histórico.

---

# 🧩 Ligação entre eles

Você pode:

* Mandar dados do transacional → analítico (para o negócio visualizar).
* Mandar métricas de negócio → transacional (para produto ter alertas mais cedo).

---

# 🎯 Conclusões importantes

* **Monitoria ≠ Observabilidade**, mas uma serve de entrada para a outra.

* Monitoria te diz:
  ✔ “Tem algo errado”.

* Observabilidade te diz:
  ✔ “O que está errado, onde, e por quê”.

* Aulas futuras vão mostrar a parte **prática**:

  * Criar painéis
  * Criar alertas
  * Enviar alertas para Slack/SMS
  * Integrar tudo em Kubernetes