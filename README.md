## 🛡️ SentinelAI: Agente Inteligente de Prevenção e Escalonamento de Fraudes

## 💡 Sobre o Projeto

O **SentinelAI** é um sistema de monitoramento e triagem de riscos em tempo real, desenvolvido para acelerar a resposta a incidentes críticos (*Mean Time To Respond - MTTR*), eliminando o tempo gasto na avaliação manual de alertas de segurança.

O sistema utiliza um agente de **Classificação de Texto**, que é capaz de categorizar a ameaça como **GRAVE, MÉDIO ou BAIXO** e tomar decisões de escalonamento via Teams em segundos, garantindo resposta imediata a incidentes.

| Aspecto | Detalhe |
| :--- | :--- |
| **Objetivo Principal** | Classificação de risco e automação de escalonamento para incidentes de fraude. |
| **Ação Funcional (Requisito)** | Início de Notificação/Chamada Urgente no Microsoft Teams. |
| **Classificação** | GRAVE, MÉDIO, BAIXO |

---

## 💻 Tecnologias e Ferramentas

O sistema é construído sobre a plataforma Azure e interliga serviços de IA, Automação e Comunicação:

| Componente | Função | Tecnologia |
| :--- | :--- | :--- |
| **Agente (Inteligência)** | Classifica o risco do alerta em **GRAVE, MÉDIO ou BAIXO** e decide se a ferramenta deve ser chamada. | **Azure AI Foundry / AI Language** |
| **Ferramenta (Ação)** | Define o contrato de comunicação que o agente usa para acionar o fluxo de escalonamento externo. | **OpenAPI 3.0** |
| **Orquestrador** | Recebe a requisição HTTP do agente, executa a lógica de extração de dados e orquestra o envio da mensagem. | **Azure Logic Apps** |
| **Comunicação** | Recebe a notificação final de forma urgente. | **Microsoft Teams** |
| **Controle** | versionamento do projeto. | *GitHub* |

---

## ⚙️ Arquitetura e Fluxo de Execução

O **SentinelAI** opera em um ciclo contínuo, onde a inteligência artificial (AI Foundry) atua como o ponto de decisão para a automação crítica (Logic Apps/Teams).

1.  **Gatilho (Input):** Um novo e-mail de alerta de fraude (Transacional, Biométrico, Documental) chega ao sistema.
2.  **Triagem de IA:**
    * O Agente **SentinelAI** (Azure AI Foundry) recebe as informações do e-mail. e classifica a ameaça (GRAVE, MÉDIO, BAIXO).
3.  **Decisão de Escalonamento:**
    * **Se for GRAVE ou MÉDIO:** O agente toma a decisão de usar a ferramenta **`acionar_fluxo_emergencia`**.
    * **Se for BAIXO:** O agente encerra a execução (apenas registra).
4.  **Chamada da Ação Funcional:** O agente constrói e envia uma requisição HTTP (`POST`) contendo a `prioridade` e o `alerta` para o *webhook* do Azure Logic App.
5.  **Confirmação Rápida:** O Logic App envia uma resposta imediata (**200 OK**) de volta ao agente, evitando *timeouts* no AI Foundry.
6.  **Execução do Fluxo:** O Logic App continua o fluxo:
    * **Condição:** Verifica se a prioridade é `GRAVE` ou `MÉDIO`.
    * **Ação Teams:** Envia a mensagem de alerta urgente e o resumo do incidente para o canal de plantão no **Microsoft Teams**.
7.  **Resposta a Incidente:** O time de prevenção a fraudes é notificado em tempo real, garantindo uma resposta ágil.

---

## 🚀 Guia de Implementação do SentinelAI (AI Foundry)

Esta seção detalha os passos para configurar o agente no Azure AI Foundry.

### 1. Configuração do Modelo de Linguagem

A inteligência central do SentinelAI reside no agente que faz a classificação dos e-mails.

* **1.1 Criação do Grupo de Recursos:** No Portal Azure, comecei criando um novo Grupo de Recursos para organizar e gerenciar todos os recursos relacionados.
     <img width="1919" height="1008" alt="image" src="https://github.com/user-attachments/assets/bd815c2b-d9f5-4fd7-a291-f343f6eb8ca5" />

* **1.2 Criação do Projeto:** Iniciei um novo projeto da Fábrica de IA, fornecendo o grupo de recursos criado anteriormente e a região East US 2, o nome dado ao projeto foi projeto-azure-mariana-suniga e o nome do projeto default projeto-default.
    <img width="1919" height="1010" alt="image" src="https://github.com/user-attachments/assets/f5463dfc-ee3e-4aaf-8e47-1c19d28d80fb" />

* **1.3 Implantação do Modelo Utilizado:** Acesse o AI Foundry Portal e em Catálogo de Modelos escolhi o modelo gpt-4o-mini para criar meu agente.
    <img width="1919" height="1011" alt="image" src="https://github.com/user-attachments/assets/acc797ec-73ae-49e4-b548-511bdf9a8600" />


### 2. Criação do Agente

O agente encapsula a lógica de classificação e decisão de ação.

* **2.1 Criação do Agente:** Na seção de Agentes, criei um novo agente **SentinelAI** com as seguintes configurações:
  * Nome do Agente: SentinelAI
  * Implantação: gpt-4o-mini
  * Intruções:
    ```
    Você é o **SentinelAI**, um agente de triagem de incidentes de Prevenção a Fraudes.
    Sua tarefa é analisar o TEXTO DE ALERTA fornecido, classificá-lo rigorosamente e executar a ação necessária.

    ### 🔍 Critérios de Classificação e Prioridade
    | Rótulo | Critérios Chave | Ação Requerida |
    | :--- | :--- | :--- |
    | **GRAVE** | **Impacto Financeiro Extremo**, Risco Regulatório (BACEN), ou Fraude Biometria Facial confirmada. | **CHAMAR AÇÃO:** Usar a ferramenta 'acionar_fluxo_emergencia'. |
    | **MÉDIO** | Risco Potencial Elevado, Suspeita de Fraude Documentoscopia, Ação humana necessária em até 2 horas. | **CHAMAR AÇÃO:** Usar a ferramenta 'acionar_fluxo_emergencia'. |
    | **BAIXO** | Risco Mitigado, Falhas de login, Informação de Rotina (Não requer ação imediata). | Não usar nenhuma ferramenta. |

    ### 🛑 Regras de Resposta e Uso da Ferramenta

    1.  **Classificação:** A sua **resposta final e direta** deve ser apenas uma das palavras: **GRAVE**, **MÉDIO** ou **BAIXO**.
    2.  **Uso da Ferramenta (Ação):**
    * **SE a classificação final for GRAVE ou MÉDIO, VOCÊ DEVE chamar a ferramenta `acionar_fluxo_emergencia` antes de responder.**
    * No corpo da chamada à ferramenta, preencha o parâmetro **prioridade** com a classificação obtida ('GRAVE' ou 'MÉDIO') e o parâmetro **alerta** com o texto original do e-mail.
    3. **Priorização:** Em casos ambíguos, sempre priorize o rótulo de maior gravidade.
    ```
    Descrição: SentinelAI monitora e classifica alertas de fraude e segurança em tempo real. Usando IA avançada, categoriza automaticamente incidentes como BAIXO, MÉDIO ou GRAVE, e aciona o escalonamento imediato via Microsoft Teams. Garante alta precisão, reduzindo o Tempo Médio de Resposta (MTTR) e minimizando riscos e impacto financeiro.
    <img width="1919" height="1010" alt="image" src="https://github.com/user-attachments/assets/93617957-2e44-4352-ab5e-322e6f4e56d1" />

### 2. Monitoramento e Triagem Inteligente

Este fluxo é o início do ciclo de vida do alerta. Ele monitora a caixa de e-mails de alerta e aciona a triagem inteligente do SentinelAI.
* **2.1 Criar Recurso no Logic App:** No Portal da Azure, busquei pelo recurso Logic App e criei um novo recurso.
  * Consumo: Multilocatário
  * Grupo de Recursos: AzureFrontierGirl
  * Região: East US 2
    <img width="1919" height="1011" alt="image" src="https://github.com/user-attachments/assets/889cde51-38fc-42bc-a2ad-8caac9e396c1" />
* **2.2 Criar Fluxo:** Ao abrir o recurso criado, no menu Ferramentas de Desenvolvimento -> Designer do APlicativo lógico criei o fluxo para monitorar os e-mails recebidos e acionar o agente  SentinelAI:
* <img width="1919" height="1008" alt="image" src="https://github.com/user-attachments/assets/8598b6bb-949f-4f2d-b9c9-c78dec8c0ef4" />
  * Trigger: Quando chega um novo email (V2)
    A conexão é feita automaticamente pela Azure, apenas Utilizei os parâmetros avançados para aplicar um filtro em Remetente e selecionar apenas os e-mails desejados.
      <img width="724" height="677" alt="image" src="https://github.com/user-attachments/assets/63086399-7e3a-4e53-a5b0-50c578c83b72" />
  * Etapa: List Agents
    Conexão com os agentes criados na conta utilizada.
    <img width="753" height="365" alt="image" src="https://github.com/user-attachments/assets/e23ceba3-45eb-46a9-92d4-7af6cc918b1c" />
  * Create Thread
    Criei uma thread de mensagens para ser enviada ao agente, em Parâmetros Avançados, configurei o campo messages com role e o conteúdo da mensagem, que é o corpo do e-mail.
    <img width="757" height="674" alt="image" src="https://github.com/user-attachments/assets/b18d46c6-6187-4a99-8bf0-a0349192f022" />
  * Etapa: Create Run
    Crei um Execução da messagem para o agente desejado.
    The ID of the thread to create a message for.*: ID da thread criada anteriormente.
    assistant_id: ID do agente que foi obtido na etapa List Agents.
    Os Parâmetros avançados foram mantidos com o valor padrão. 
    <img width="736" height="672" alt="image" src="https://github.com/user-attachments/assets/b8907dc0-b32f-4004-99ea-983fbcdf258a" />
  * Etapa: Fazer -> Get Run -> Until
    Criei esta etapa para aguardar a que a Execução da messagem seja finalizada.
    Loop Until: status = completed
    The ID of the thread to create a message for;: ID da thread criada anteriormente.
    The ID of the run.: ID da Execução criado anteriormente
    <img width="752" height="676" alt="image" src="https://github.com/user-attachments/assets/3e425254-e517-4e43-a285-ec1b6a2d3f75" />
  * Etapa: List Messages
    Esta etapa será utilizada posteriormente para após a utilizar a resposta do agente para  iniciar outras ações.
    The ID of the thread to create a message for.*: ID da thread criada anteriormente.
    <img width="755" height="675" alt="image" src="https://github.com/user-attachments/assets/241485c8-4d91-461a-8c05-99d1f7c706de" />

### 3. Definição da Ação Externa (Tool)

A ação conecta o agente ao fluxo de escalonamento para acionamento via Teams.

* **3.1 Criar Recurso no Logic App:** No Portal da Azure, busquei pelo recurso Logic App e criei um novo recurso.
  * Consumo: Multilocatário
  * Grupo de Recursos: AzureFrontierGirl
  * Região: East US 2
    <img width="1919" height="1007" alt="image" src="https://github.com/user-attachments/assets/22dafa8c-510d-4fe3-84cf-a6c45e6be478" />

* **3.2 Criar Fluxo:** Ao abrir o recurso criado, no menu Ferramentas de Desenvolvimento -> Designer do APlicativo lógico criei o fluxo que é iniciado ao receber uma requisição HTTP do agente SentinelAI.
  <img width="1539" height="797" alt="image" src="https://github.com/user-attachments/assets/d6f52eab-bcbd-4c16-b723-8b5442cd74f7" />
  * Trigger: When a HTTP request is received
    Deixei o método Default e configurei o Request Body JSON Schema.
    <img width="757" height="678" alt="image" src="https://github.com/user-attachments/assets/9a1bb10c-212b-4de5-a194-22d09a0fe755" />
  * Etapa: Response
    Configurei a resposta de sucesso que o agente receberá ao acionar o fluxo.
    <img width="754" height="674" alt="image" src="https://github.com/user-attachments/assets/055f8901-a406-4f67-b2ca-b7ac79faf5ca" />
  * Etapa: Postar mensagem em um chat ou canal
    Postar como: Bot do Flow
    Postar em: Conversa com bot do Flow
    Recipient: e-mail de quem irá receber a mensagem
    <img width="754" height="673" alt="image" src="https://github.com/user-attachments/assets/6e34614f-607b-4ecd-8547-0a9a1ba3301b" />

* **3.3 Adicionar Ferramenta:** Adicionei uma nova ação do tipo **OpenAPI** que conecta no workflow do Logic App criado anteriormente.
    <img width="1919" height="1010" alt="image" src="https://github.com/user-attachments/assets/c1f981eb-045a-46d2-bd0f-4adb6f11adbe" />

### 4. Teste e Validação Final

* **4.1 Teste no Playground:** Executei um teste enviando um e-mail para a conta monitorada.
  <img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/fc3730a6-0d15-43cf-9588-a43f2e87b3f5" />


* **4.2 Confirmação:** Valide o **Histórico de Execução do Logic App** para confirmar que o fluxo chamou o agente.
  <img width="1919" height="1010" alt="image" src="https://github.com/user-attachments/assets/dc52d6d1-1801-40c2-9321-bb4f8d1347cd" />


* **4.3 Confirmação:** Valide o **Histórico de Execução do Logic App** para confirmar que o agente acionou o fluxo corretamente e que a **mensagem chegou no Teams**.
  <img width="1919" height="1011" alt="image" src="https://github.com/user-attachments/assets/ffc07952-34ce-4886-8201-79f676c72d45" />


* **4.4 Recebimento da Mensagem:** Entrei no Teams para verificar se a mensagem tinha chegado.
  <img width="1919" height="840" alt="image" src="https://github.com/user-attachments/assets/964fb5db-5bde-405e-82cb-25419d504cc5" />

---
