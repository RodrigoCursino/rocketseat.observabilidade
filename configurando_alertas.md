
# ✅ **Passo a passo completo para configurar um alerta no Grafana**

---

## **1. Acessar a área de Alertas no Grafana**

1. No menu lateral, clique em **Alerting**.
2. Você verá três áreas principais:

   * **Contact points**
   * **Notification policies**
   * **Alert rules**

---

# **2. Configurar um Contact Point (destino da notificação)**

O Contact Point define **para onde** o alerta será enviado.

1. Vá em **Alerting → Contact points**.
2. Clique em **+ Add contact point**.
3. Escolha o tipo de destino:

   * Email
   * Slack
   * Telegram
   * Discord
   * SNS (AWS)
   * Webhook
   * Alertmanager externo
4. Preencha as informações solicitadas:

   * **Email:** servidor SMTP, porta, usuário, senha.
   * **Telegram:** bot token + chat_id.
   * **Slack:** webhook URL.
5. Clique em **Save contact point**.

> Obs.: No ambiente local sem TLS alguns serviços não funcionarão, mas o processo de configuração é o mesmo.

---

# **3. Criar uma Notification Policy**

Esse passo define **quem recebe cada alerta**, usando filtros e labels.

1. Vá em **Alerting → Notification policies**.

2. Você verá uma política padrão.

3. Clique em **Add policy** para criar regras específicas.

4. Configure:

   * **Matchers (labels)**, por exemplo:

     ```
     squad = team1
     ```
   * **Contact point** que receberá alertas dessa regra.

5. Crie quantas políticas quiser:

   * squad=team1 → envia para Slack do time 1
   * squad=team2 → envia para email do time 2
   * default → envia para email geral

6. Clique em **Save policy**.

---

# **4. Criar uma Regra de Alerta (Alert Rule)**

Agora você define **o que será monitorado** e **quando** deve disparar alerta.

1. Vá em **Alerting → Alert rules**.
2. Clique em **+ New alert rule**.
3. Preencha os campos:

### **4.1. Nome do alerta**

Exemplo:

```
Erros App A
```

### **4.2. Data source (fonte da métrica/log)**

Escolha:

* Prometheus
* Loki
* Mimir
* Outros suportados

> Tempo (traces) não gera alerta.

### **4.3. Query / Condição**

* Monte a query da métrica ou do log.
* Defina o período (ex.: últimas 5 ou 10 min).
* Configure a condição, por exemplo:

  * `is above 0`
  * `is below 90`
  * `is equal`

Se for >0 → alerta dispara (firing)

### **4.4. Labels do alerta**

Use labels que se conectam às Notification Policies:

```
squad = team1
environment = production
```

### **4.5. Grupo de avaliação**

O grupo define:

* frequência de checagem
* agrupamento de regras

Exemplo:

```
group name: team1
interval: 1m
```

### **4.6. Mensagem de notificação**

Você pode adicionar mensagem personalizada:

```
Atenção: Taxa de sucesso baixa no serviço APP A.
```

### **4.7. Runbook URL**

Coloque o link sobre como resolver o problema:

```
https://meudominio.com/runbooks/erro-app-a
```

4. Clique em **Save rule**.

---

# **5. Validando o alerta**

Depois de salvar:

1. Vá em **Alerting → Alert rules**.
2. Encontre sua regra.
3. Veja o status:

   * **Normal**
   * **Pending**
   * **Firing**

O Grafana:

* Avalia a condição no intervalo configurado (ex.: 1 min).
* Se a condição for verdadeira → vira *Firing*.
* Caso resolva → volta para *Normal*.

---

# **6. Observações importantes**

* Avaliação muito curta (ex.: 1 min) é útil apenas para testes ou emergências.
* Em produção recomenda-se de 5 a 10 minutos.
* Logs usando Loki têm pequenas particularidades:

  * nem todas expressões geram séries compatíveis para alertas.
  * seguir a documentação caso a query falhe.

