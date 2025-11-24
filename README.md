##🛡️ SentinelAI: Agente Inteligente de Prevenção e Escalonamento de Fraudes

## 💡 Resumo do Projeto

O **SentinelAI** é um agente inteligente desenvolvido no **Azure AI Foundry** com o objetivo de automatizar a triagem e reduzir drasticamente o **Tempo Médio de Resposta (MTTR)** a incidentes de fraude.

O sistema utiliza um modelo de **Classificação de Texto** treinado em alertas de segurança (fraude biométrica, documental, transacional) para categorizar a ameaça como **GRAVE, MÉDIO ou BAIXO**. Para alertas críticos, ele executa uma **ação funcional** imediata, acionando um fluxo de escalonamento no **Microsoft Teams** via **Azure Logic Apps**.

## 🎯 Resultados e Funcionalidades Chave

* **Classificação Inteligente:** Usa **Azure AI Language** para classificar alertas de fraude em tempo real com base em critérios de impacto financeiro e regulatório.
* **Escalonamento Automatizado (Ação Funcional):** Em caso de prioridade **GRAVE** ou **MÉDIO**, o agente chama um *webhook* do Logic App para **enviar uma notificação/alerta urgente no Teams**.
* **Integração:** Conexão robusta e assíncrona entre o **AI Foundry** e o **Logic Apps** via **OpenAPI 3.0** e chamada HTTP.
* **Redução de Riscos:** Garante que o especialista de prevenção a fraudes seja notificado em segundos, não minutos, minimizando perdas financeiras potenciais.

---

## 💻 Arquitetura Simplificada

A arquitetura garante que a decisão da IA seja o gatilho para a automação de negócios:

1.  **Entrada:** E-mail de alerta de fraude.
2.  **Processamento (SentinelAI):** Agente classifica a ameaça (e.g., GRAVE).
3.  **Ação Externa:** Agente chama a ferramenta **`acionar_fluxo_emergencia`**.
4.  **Automação (Logic App):** O Logic App recebe a classificação, valida e envia a mensagem urgente ao canal de plantão no Teams.



---
