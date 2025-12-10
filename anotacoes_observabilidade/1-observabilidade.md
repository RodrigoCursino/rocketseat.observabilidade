# 📝 **Anotações – Introdução ao Módulo de Observabilidade**

## 📌 **Contexto do Curso**

* Continuação do fluxo estudado: **Containers → IaC → CI/CD → Kubernetes → Observabilidade**.
* Até aqui já temos aplicações rodando em:

  * Containers
  * Infraestrutura como código
  * Pipeline automatizada (CI/CD)
  * Kubernetes em produção
* **Mas falta um ecossistema observável**, ou seja, falta visibilidade sobre o comportamento da aplicação.

---

# 🎯 **Objetivo da Observabilidade**

A **observabilidade** tem como propósito **fornecer visibilidade do ecossistema de aplicações**.

Ela permite:

* Entender proativamente se algo está errado.
* Detectar problemas **antes do cliente**.
* Auxiliar equipes a diagnosticar e resolver falhas de forma rápida.
* Aumentar **confiabilidade** e **segurança** das operações.

---

# 🔍 **O Que é Observabilidade?**

* “Promoção da visibilidade do seu ecossistema”.
* Baseia-se nas **saídas do sistema**:

  * Logs
  * Métricas
  * Traces
* A aplicação expõe métricas e informações internas para que ferramentas possam observar seu estado.

---

# 📊 **O que a Observabilidade Permite Visualizar**

* Acessos recebidos pela aplicação.
* Consumo de **CPU e memória**.
* Quantidade de réplicas.
* Estado das dependências:

  * Ex.: A → B → C → Banco
* Latência (tempo de resposta).
* Throughput (tráfego, requisições por segundo).
* Taxas de erros.
* Fluxo das requisições entre serviços.

---

# 🧩 **Por que observabilidade é importante?**

### ⭐ Para o time:

* Confiança maior para mexer no sistema.
* Capacidade de fazer deploys contínuos com segurança.
* Identificação rápida de:

  * Degradação de performance
  * Aumento de erros
  * Lentidão
  * Comportamentos anormais

### ⭐ Para o negócio e clientes:

* Menos impacto negativo em caso de falhas.
* Problemas podem ser detectados antes do usuário final perceber.
* Menos retrabalho e incidentes críticos.

---

# 🪪 **Erros Sempre Vão Acontecer**

* O objetivo não é evitar 100% dos erros.
* O foco é:

  * Detectar cedo.
  * Entender a causa raiz.
  * Responder rapidamente.
  * Acompanhar o histórico (quando começou, onde ocorreu, etc).

---

# 🏛️ **Pilares da Observabilidade**

O conteúdo adiante abordará em profundidade:

### **1. Logs**

* Registro de tudo o que acontece.
* Úteis para analisar eventos específicos.

### **2. Métricas**

* Dados numéricos coletados ao longo do tempo.
* Fundamental para:

  * Grafos de CPU, memória, tráfego, taxa de erros, etc.

### **3. Traces**

* Rastreamento de requisições entre serviços.
* Mostra a jornada completa da requisição → ideal para microserviços.

---

# 🧭 Observabilidade x Monitoramento

* Os conceitos parecem semelhantes, mas **não são iguais**.
* A próxima aula vai explicar:

  * O que é monitoramento.
  * Como ele se relaciona com observabilidade.
  * As diferenças conceituais.

---

# 🎬 **Resumo Final**

Ao final deste módulo, você será capaz de:

* Compreender profundamente o ecossistema da sua aplicação.
* Implementar monitoramento, métricas e tracking.
* Construir um ambiente **proativo**, onde erros são detectados antes de afetar o cliente.
* Acompanhar sua aplicação em produção e entender problemas em profundidade.

