# 🧩 **Pilar 1 da Observabilidade — LOGS**

### *Anotações completas e otimizadas para estudo e referência*

---

## ✅ **1. O que são Logs?**

* Registro **textual** de um evento que **já aconteceu**.
* Muito comum em aplicações — ex: `console.log()` no Node.
* Usado para indicar transações, fluxo, erros, sucessos, etc.
* Funcionam como a **primeira porta de entrada** quando algo dá errado no sistema.

---

## ✅ **2. Para que servem?**

* Auxiliam no **debug**.
* Mostram passo a passo o comportamento da aplicação.
* Permitem encontrar onde um erro ocorreu e por quê.
* Ajudam a validar se uma funcionalidade está funcionando.

---

## ⚠️ **3. “Quanto mais logs, melhor”?**

Nem sempre.
É preciso equilíbrio, pois:

* Logs ocupam **espaço** (custam dinheiro).
* Logs demais podem **poluir** o debug.
* É preciso escrever logs **úteis, objetivos e claros**.

### 🎯 Boas práticas:

* Logar **erros** sempre.
* Logar **sucessos** somente se fizer sentido (geralmente não em produção).
* Evitar logs desnecessários em rotinas muito chamadas.

---

## 🏷️ **4. O que incluir em um log?**

Tudo que ajude a entender o contexto:

* Timestamp (data/hora).
* ID do usuário ou administrador.
* Detalhes da requisição.
* Mensagem clara.
* Metadados importantes.
* Estrutura em **JSON** (muito recomendado).

---

## 📦 **5. Logs devem ficar dentro do container?**

**NÃO!**
Por quê?

* Containers são **efêmeros** — quando morrem, os logs morrem junto.
* Armazenar dentro do container impede busca, indexação e histórico.
* O correto é **emitir** os logs e enviar para uma **ferramenta externa**.

### Exemplos de ferramentas:

* Elastic Stack (ELK)
* Loki + Grafana
* Logz.io
* Datadog Logs
* Splunk

---

## 🔧 **6. Severidade (níveis de log)**

Deve SEMPRE ser definida, pois ajuda na filtragem:

* `debug` — detalhes técnicos (ambiente de dev)
* `info` — confirmações de que algo ocorreu
* `warn` — alerta; algo inesperado, mas não um erro
* `error` — erro que afetou o processo
* `critical` — erro grave que derruba o serviço

---

## 🧱 **7. Padronização de logs**

Fundamental quando há vários serviços.

* Todas as aplicações devem seguir o **mesmo formato**.
* Pode ser criada uma **lib interna** para padronizar envios.
* Facilita buscas e correlações.

---

## 🔒 **8. Logs são IMUTÁVEIS**

* Um log enviado **não é editado**.
* Se precisar corrigir algo → envie **um novo log**.
* Imutabilidade mantém integridade para auditoria e rastreabilidade.

---

## 🗄️ **9. Armazenamento de Logs**

Armazenar logs tem custo, então existem estratégias:

### 🔹 **Retenção curta (ex: 7 dias)**

* Para debug rápido.
* Mantido na ferramenta de logs.

### 🔹 **Armazenamento de longo prazo**

* Logs antigos são:

  * zipados
  * enviados para **S3 Glacier** ou outro Deep Archive
* Usado para **auditorias**, não para debug.

### 🔹 **Deleção periódica**

* Ex.: apagar qualquer log acima de 30 dias.
* Depende da política da empresa.

---

# 🔍 **10. Exemplo de estrutura de log (Logz.io)**

* Timestamp
* Mensagem
* Severidade (info, warn, error…)
* Dados estruturados (JSON)
* Permite busca com query-type (similar a SQL)

---

# 🎯 **Resumo final**

| Conceito      | Essência                                        |
| ------------- | ----------------------------------------------- |
| Logs          | Registros textuais de eventos passados          |
| Uso principal | Debug, auditoria, entender comportamento        |
| Onde ficam?   | Em ferramentas externas, nunca no container     |
| Níveis        | info, warn, error, critical                     |
| Imutáveis     | Não se editam logs enviados                     |
| Padronização  | Essencial para ambientes com múltiplos serviços |
| Custo         | Depende da retenção e volume de logs            |