# 📅 Agente Calendar + HubSpot — agente de IA em n8n que conecta CRM, agenda e WhatsApp para agendamento e follow-up comercial

### n8n · AI Agent (GPT) · HubSpot · Google Calendar · WhatsApp · Supabase · Webhooks / REST API

![plataforma](https://img.shields.io/badge/plataforma-n8n-4a5563) ![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

Projeto desenvolvido como parte de uma linha contínua de **Pesquisa e Desenvolvimento em n8n, IA agentiva, automação comercial, SaaS e marketing**, explorando a integração entre CRM, agenda, comunicação e agentes de IA.

O projeto investiga como um **AI Agent orquestrado pelo n8n** pode conectar HubSpot, Google Calendar, Supabase e WhatsApp para automatizar etapas do processo comercial, incluindo gestão de contatos, agendamento, follow-ups e confirmações.

A arquitetura foi desenvolvida com foco em **automação de processos comerciais e criação de workflows reutilizáveis**, servindo como base para futuros produtos SaaS e soluções de automação inteligente.

---

## Descrição / Contexto

O sistema conecta diferentes serviços em um fluxo único:

```mermaid
flowchart TB
    wa["WhatsApp"] --> agent["AI Agent / n8n"]
    subgraph integ["Integrações"]
        direction LR
        hub["HubSpot<br/>CRM / Lead"] ~~~ cal["Google Calendar<br/>Agenda"] ~~~ sb["Supabase<br/>Dados / Logs"]
    end
    agent --> integ
    integ --> fu["Follow-up / Confirmação"]
    fu --> wa2["WhatsApp"]
```

O objetivo é automatizar parte do ciclo comercial desde o gerenciamento do lead até o acompanhamento de reuniões.

---

## 🎯 Objetivo

Investigar a aplicação de **IA + automação + CRM + comunicação** em processos comerciais utilizando n8n como camada de orquestração.

O projeto busca automatizar:

- Criação e atualização de contatos;
- Agendamento de reuniões;
- Cancelamento e reagendamento;
- Follow-ups personalizados;
- Confirmações automáticas;
- Controle de status de leads;
- Persistência de dados;
- Comunicação via WhatsApp.

---

## ⚙️ Funcionamento — Fluxo Principal

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        n1["Usuário"] --> n2["WhatsApp"] --> n3["AI Agent"] --> n4["Tool de Agendamento"] --> n5["Google Calendar"]
    end
    subgraph R2[" "]
        direction LR
        n6["HubSpot Create / Update Contact"] --> n7["HubSpot Engagement"] --> n8["Confirmação inicial"] --> n9["Wait 24h"] --> n10["Confirmação via WhatsApp"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

---

## Funcionalidades

### Gestão de Contatos

O workflow utiliza o HubSpot para:

- Criar contatos;
- Atualizar contatos;
- Associar informações comerciais;
- Atualizar o status do lead.

#### Operação

```text
HubSpot → Create or Update a Contact
```

---

### Agendamento

O agente utiliza o Google Calendar para:

- Criar reuniões;
- Cancelar reuniões;
- Reagendar compromissos;
- Consultar a agenda.

O fluxo pode solicitar informações necessárias para completar o agendamento antes de executar a ação.

---

### HubSpot

O CRM participa de diferentes etapas do processo:

- Criação/atualização de contatos;
- Criação de Engagements;
- Registro de reuniões;
- Follow-up;
- Atualização de status.

#### Engagement

O workflow utiliza:

```text
HubSpot → Create Engagement
```

com configuração de:

```text
engagement type → MEETING
timestamp → data/hora da reunião
associations → contato/deal correspondente
```

---

### WhatsApp

O WhatsApp é utilizado como canal de comunicação para:

- Confirmar reuniões;
- Enviar lembretes;
- Interagir com leads;
- Executar follow-ups;
- Comunicar alterações no agendamento.

---

### AI Agent

O agente utiliza GPT para personalizar a comunicação e executar as ações definidas no workflow.

A camada de IA pode ser utilizada para:

- Personalização de mensagens;
- Geração de follow-ups;
- Interpretação de comandos;
- Acionamento das ferramentas de agenda;
- Controle do fluxo conversacional.

---

### Supabase

O Supabase é utilizado para armazenar:

- Dados de clientes;
- Interações;
- Informações de acompanhamento;
- Dados auxiliares do workflow.

---

## 🏗️ Arquitetura

```mermaid
flowchart TB
    wa["WhatsApp"] --> orch["n8n / Agent<br/>Orchestration"]
    subgraph integ["Integrações"]
        direction LR
        hub["HubSpot<br/>CRM / Leads"] ~~~ cal["Google Calendar"] ~~~ sb["Supabase<br/>Data / Logs"]
    end
    orch --> integ
    integ --> fu["Follow-up / Confirmation"]
    fu --> wa2["WhatsApp"]
```

---

## Controle de Follow-up

Uma das funções importantes do projeto é controlar confirmações e follow-ups relacionados às reuniões.

Exemplo de fluxo:

```mermaid
flowchart LR
    n1["Reunião criada"]
    n2["Confirmação inicial"]
    n3["Wait / Cron"]
    n4["24 horas antes"]
    n5["WhatsApp Reminder"]
    n1 --> n2 --> n3 --> n4 --> n5
```

A implementação utiliza um mecanismo de espera ou agendamento para disparar a confirmação próxima ao horário da reunião.

---

## Controle do Agente

O workflow possui lógica para:

- Ativar funções por comando;
- Desativar funções por comando;
- Controlar a execução do agente;
- Direcionar ações para ferramentas específicas.

Isso permite maior controle sobre o comportamento do workflow.

---

## Pós-Reunião

O fluxo também foi estruturado para permitir uma etapa posterior à reunião.

Possível processo:

```mermaid
flowchart LR
    n1["Reunião"]
    n2["Verificar status no HubSpot"]
    n3["Atualizar para completed / done"]
    n4["Follow-up pós-reunião"]
    n5["Pesquisa / Próxima ação"]
    n1 --> n2 --> n3 --> n4 --> n5
```

Essa camada permite evoluir o workflow para automação completa do relacionamento após a reunião.

---

## 🛠️ Tecnologias

| Categoria | Tecnologias |
|---|---|
| Orquestração | **n8n** |
| IA | **GPT / AI Agent** |
| CRM | **HubSpot** |
| Agenda | **Google Calendar** |
| Banco de Dados | **Supabase** |
| Comunicação | **WhatsApp** |
| Automação | **Webhooks / APIs** |
| Integração | **REST API** |

---

## 🚀 Aplicações / Casos de Uso

### Sales Automation

Automação de tarefas repetitivas no processo comercial.

### AI SDR

Uso de agente de IA para interagir com leads, organizar reuniões e executar follow-ups.

### CRM Automation

Sincronização entre comunicação e informações comerciais no HubSpot.

### Appointment Automation

Agendamento, cancelamento, reagendamento e confirmação de reuniões.

### Marketing Automation

Personalização de mensagens e acompanhamento do lead.

### SaaS

A arquitetura serve como base experimental para desenvolvimento de produtos SaaS de:

- Automação comercial;
- CRM inteligente;
- Agentes de vendas;
- Follow-up automatizado;
- Appointment scheduling.

---

## 🔬 Linha de Pesquisa — n8n, SaaS e Marketing

Este projeto faz parte da mesma linha de **Pesquisa e Desenvolvimento em automação inteligente** utilizada em outros experimentos com n8n.

A pesquisa explora:

```text
n8n
 +
AI Agents
 +
CRM
 +
WhatsApp
 +
Calendar
 +
Marketing Automation
 +
SaaS
```

O objetivo é investigar como workflows podem evoluir de simples integrações entre sistemas para **infraestruturas reutilizáveis de agentes e automação comercial**.

A arquitetura permite testar diferentes combinações de:

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        n1["Dados"] --> n2["CRM"] --> n3["IA"] --> n4["Decisão"]
    end
    subgraph R2[" "]
        direction LR
        n5["Agenda"] --> n6["Comunicação"] --> n7["Follow-up"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

---

## Como Funciona o Agendamento no HubSpot

### 1. Criar ou atualizar contato

```text
HubSpot
→ Create or Update a Contact
```

### 2. Criar Engagement

```text
HubSpot
→ Create Engagement
```

Configuração:

```text
engagement type → MEETING
timestamp → data/hora da reunião
associations → contato/deal correspondente
```

### 3. Confirmação

Após a criação do compromisso:

```mermaid
flowchart LR
    n1["Reunião criada"] --> n2["Confirmação inicial"] --> n3["Wait / Cron"] --> n4["24h antes"] --> n5["HTTP Request"] --> n6["WhatsApp"]
```

---

## Estrutura Conceitual

```mermaid
flowchart TB
    subgraph R1["Captação"]
        direction LR
        lead["Lead"] --> agent["AI Agent"] --> crm["HubSpot + Supabase<br/>CRM"] --> cal["Calendar"]
    end
    subgraph R2["Acompanhamento"]
        direction LR
        meet["Meeting"] --> conf["Confirmation"] --> fu["Follow-up"] --> next["Next Action"]
    end
    R1 --> R2
```

---

## O que este projeto demonstra

- Automação de processos comerciais;
- Orquestração de workflows com n8n;
- Construção de AI Agents;
- Integração entre CRM e comunicação;
- Integração com HubSpot;
- Integração com Google Calendar;
- Integração com Supabase;
- Automação via WhatsApp;
- Follow-up automatizado;
- Agendamento inteligente;
- Webhooks;
- REST APIs;
- Automação orientada a eventos;
- Marketing Automation;
- SaaS Architecture;
- Pesquisa aplicada em Agentic AI.

---

## ⚠️ Limitações Atuais

- Algumas integrações dependem de APIs externas;
- A disponibilidade do workflow depende do n8n e dos serviços utilizados;
- A qualidade das mensagens geradas depende da configuração do LLM;
- A lógica comercial ainda é específica do fluxo implementado;
- O projeto não representa uma plataforma SaaS comercial completa;
- Algumas etapas de sincronização entre HubSpot e Calendar permanecem como evolução.

---

## 🗺️ Roadmap

**F0 — Fluxo funcional do agente** ✅ Concluída — WhatsApp → AI Agent → Google Calendar → HubSpot (contato + engagement) → confirmação, documentado acima.

**F1 — Integração completa HubSpot ↔ Calendar e aviso 24h** 🟡 Parcial — listado como evolução em Limitações e Melhorias Futuras.

**F2 — Melhorias futuras** ⏳ Planejada — itens abaixo, nenhum implementado nesta versão.

### 🔮 Melhorias Futuras

- Finalizar replicação completa do agendamento entre HubSpot e Google Calendar;
- Concluir o aviso automático 24h antes da reunião;
- Melhorar o follow-up pós-reunião;
- Dashboard de monitoramento;
- Métricas de conversão;
- Taxa de reuniões agendadas;
- Taxa de comparecimento;
- Lead scoring;
- Analytics de follow-up;
- Multi-tenant;
- Painel SaaS;
- Integração com novos CRMs;
- Agentes especializados por etapa do funil;
- Observabilidade dos workflows;
- A/B testing de mensagens;
- Memória de longo prazo.

---

## 🖼️ Evidências

Capturas de tela do workflow versionadas no repositório:

<p align="center">
<a href="Captura%20de%20tela%202025-09-02%20175954.jpg"><img src="Captura%20de%20tela%202025-09-02%20175954.jpg" width="49%"></a>
<a href="Captura%20de%20tela%202025-09-02%20180019.jpg"><img src="Captura%20de%20tela%202025-09-02%20180019.jpg" width="49%"></a>
<a href="Captura%20de%20tela%202025-09-02%20180046.jpg"><img src="Captura%20de%20tela%202025-09-02%20180046.jpg" width="49%"></a>
<a href="Captura%20de%20tela%202025-09-02%20180203.jpg"><img src="Captura%20de%20tela%202025-09-02%20180203.jpg" width="49%"></a>
<br><sub>Capturas do workflow no n8n (02/09/2025).</sub>
</p>

---

## ▶️ Como rodar localmente

Os workflows (.json) são mantidos privados por decisão do autor; este README documenta a arquitetura, o funcionamento e as evidências. Para reproduzir, é preciso uma instância do n8n e credenciais próprias de HubSpot, Google Calendar, Supabase, provedor de WhatsApp e OpenAI, montando os nós conforme o fluxo descrito em [Como Funciona o Agendamento no HubSpot](#como-funciona-o-agendamento-no-hubspot).

---

## 📁 Estrutura do repositório

```text
Agente-Calendar-com-Hubspot/
├── Captura de tela 2025-09-02 *.jpg  # 4 capturas do workflow no n8n
└── LICENSE · README.md
```

Não versionado: o workflow do n8n (`.json`), credenciais de HubSpot, Google Calendar e WhatsApp e quaisquer dados de clientes — o repositório documenta o fluxo, não o distribui.

---

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

O fluxo funcional está concluído em sua versão atual e documentado como parte de uma linha contínua de pesquisa em **n8n, IA agentiva, automação comercial, marketing e SaaS**.

O projeto demonstra a integração entre **AI Agent + CRM + Agenda + WhatsApp + Banco de Dados**, servindo como base para novos experimentos de automação e futuras soluções SaaS.

As melhorias restantes estão concentradas principalmente na evolução das integrações, métricas, observabilidade e automação pós-reunião.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
