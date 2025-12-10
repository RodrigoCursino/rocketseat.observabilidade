# 📊 **Pilar 2 da Observabilidade — MÉTRICAS**

### *Anotações diretas, estruturadas e focadas no entendimento prático*

---

# ✅ 1. O que são métricas?

* Diferentemente dos **logs** (micro), as métricas operam no **macro**.
* São **valores numéricos** que representam o **estado do sistema** ao longo do tempo.
* Servem para identificar **comportamentos**, **anomalias** e **tendências**.
* Permitem analisar **ranges de tempo** (ex.: semana passada, últimos 30 min).

---

# 📌 2. Por que métricas são importantes?

* Ajudam a entender como está a **saúde geral** da aplicação.
* Mostram variações de performance, consumo e tráfego.
* Ajudam a detectar **anomalias** rapidamente (picos, quedas, lentidão).
* Permitem analisar **crescimento do ecossistema**.
* Suportam a definição de **SLI/SLO/SLA**.
* São essenciais para **monitoramento e alertas automáticos**.

---

# 💾 3. Armazenamento é barato

* Métricas ocupam **muito menos espaço** do que logs.
* Por isso, geralmente **sempre ficam guardadas**.
* Raramente é necessário deletá-las por custo.
* Excelente para análises históricas.

---

# 🧪 4. Métrica não serve para debug

* Importante: Métrica = **sintoma**
* Log = **detalhe do problema**

As métricas apontam **onde olhar**, mas o debug acontece nos **logs** e **traces**.

---

# 📈 5. Tipos de métricas

A aula cita quatro principais:

---

## 🔢 **1) Counter (Contador)**

* Sempre **incrementa**, nunca decrementa.
* Usado para contar eventos.

### Exemplo:

* Cadastro de usuário:

  * Sucesso → incrementa métrica de sucesso em 1
  * Erro → incrementa métrica de erro em 1
* Não existe “–1”.

➡ Usado para **volumetria**, **erros**, **requisições**, **processos**, etc.

---

## 🎚 **2) Gauge (Medidor)**

* Pode **incrementar** ou **decrementar**.
* Não é muito comum, mas serve para medir algo que sobe e desce.

### Exemplo:

* Quantidade de usuários logados.
* Tarefas ativas em uma fila de processamento.

---

## 📊 **3) Histogram (Histograma)**

* Mede **distribuição** de valores.
* Ótimo para:

  * Tempo de requisição
  * Tamanho de payloads
  * Latências gerais

### Funcionamento típico:

* Marca o horário de início da operação.
* Marca o fim.
* Calcula o delta.
* Armazena esse valor em "buckets" para análise.

---

## ⏱ **4) Timer (Temporizador)**

* Similar ao histograma, mas foca em **tempo de execução**.
* É usado para acompanhar latências específicas.

---

# 🎯 6. Percentis (P90, P95, P99)

* Percentil = mede a **performance percebida pela maioria do tráfego**.

## Exemplo:

**P99 = 50ms**
→ 99% das requisições terminam em até 50ms.

Se **P99 = 2s**, a aplicação está lenta para quase todo mundo.

Percentis usados:

* **P90**
* **P95**
* **P99** (o mais importante para problemas)

---

# 🧭 7. Uso das métricas em SLI, SLO e SLA

* **SLI (Service Level Indicator):** indicador real (ex: latência média, disponibilidade).
* **SLO (Service Level Objective):** meta (ex: "99.9% uptime").
* **SLA:** contrato formal.

Métricas são a base para medir esses acordos.

---

# 🚨 8. Detecção de anomalia

Métricas tornam fácil detectar comportamento fora do normal.

### Exemplos:

* Sua API sempre recebeu **100 RPS**, agora recebe:

  * **500 RPS** → possível ataque ou pico inesperado
  * **10 RPS** → possível queda no fluxo
* Sua latência P99 subiu de **100ms para 800ms** → problema crítico

---

# 🎛 9. KPIs e Golden Signals

Você pode criar seus próprios KPIs (Key Performance Indicators) com métricas.

Além disso, métricas se conectam diretamente com os **Golden Signals** do Google:

1. **Latência**
2. **Erros**
3. **Saturação**
4. **Tráfego**

Esses quatro sinais são a essência do monitoramento moderno.

---

# 📦 10. Métricas são sintomas que apontam para logs e traces

Fluxo natural de investigação:

1. Ver **métricas** → detectar anomalia
2. Olhar **logs** → detalhes do problema
3. Checar **traces** → caminho da requisição

---

# 🔍 11. Exemplo citado na aula (Logz.io)

* Métricas mostradas:

  * Contagem de alertas
  * Quantidade de spans
  * Quantidade de eventos
* Tudo em gráficos macro
* A partir delas você investiga no micro

---

# 🧩 12. Conclusão geral

Métricas são:

* Baratas
* Numéricas
* Agregadas
* Ideais para alertas e comportamentos
* Perfeitas para acompanhar escalabilidade
* Complementares a logs e traces

Elas mostram *o que está acontecendo no macro*, permitindo você ir atrás da causa real no micro.
