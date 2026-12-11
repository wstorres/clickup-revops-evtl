# ClickUp RevOps — EVTL e Regularização Imobiliária

[![ClickUp](https://img.shields.io/badge/ClickUp-Form%20%2B%20Kanban%20Board-7B68EE?style=for-the-badge&logo=clickup&logoColor=white)](https://clickup.com/)
[![Zero Middleware](https://img.shields.io/badge/Arquitetura-Zero--Middleware-10B981?style=for-the-badge)](#por-que-esse-modelo-foi-escolhido)
[![Frontend](https://img.shields.io/badge/Landing%20Page-HTML5%20%2B%20CSS3-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#estrutura-do-repositorio)
[![Dominio](https://img.shields.io/badge/Dominio-Regulariza%C3%A7%C3%A3o%20%26%20EVTL-0F172A?style=for-the-badge)](#visao-geral-e-proposta-de-valor)
[![Status](https://img.shields.io/badge/Status-Em%20Constru%C3%A7%C3%A3o-F59E0B?style=for-the-badge)](#status-e-roadmap)

**Motor de aquisição, triagem e gestão de funil para serviços de EVTL (Estudo de Viabilidade Técnica e Legal) e regularização de imóveis**, construindo uma operação enxuta onde o lead preenche o formulário na Landing Page e cai **diretamente como cartão no quadro Kanban do ClickUp** — sem *webhooks*, sem *middleware* e sem criar card na mão.

> **Ir direto para:** [Por que esse modelo](#por-que-esse-modelo-foi-escolhido) • [Pontos Fortes e Limites](#pontos-fortes-e-limites-do-clickup) • [Funil e Campos](#arquitetura-do-funil-no-clickup) • [Exemplos em Ação](#exemplos-praticos-da-ferramenta-em-acao) • [Prints e Fluxo](#fluxo-ponta-a-ponta-e-evidencias) • [Como Rodar](#como-configurar-e-testar)

---

## Visão Geral e Proposta de Valor

Na regularização imobiliária e na análise de viabilidade (**EVTL**), o cliente chega com dúvidas variadas (obra sem habite-se, divergência de área, risco antes da compra, desdobro, inventário) e diferentes níveis de urgência. Se o processo de entrada exige planilhas soltas, cópia manual de dados ou integrações frágeis, a operação perde velocidade logo no primeiro contato.

Este projeto resolve a **camada comercial e de triagem inicial** com foco em simplicidade operacional:

1. **Entrada com baixo atrito:** Landing Page limpa (`lp-evtl/`) com formulário nativo do ClickUp embutido para capturar os dados essenciais do imóvel e do lead.
2. **Criação automática de cartão no Kanban:** cada envio na página cria um item na Lista do ClickUp e aparece na coluna inicial do quadro *Board* sem etapa manual.
3. **Triagem objetiva:** separa leads que desejam avançar para reunião/alinhamento (`Sim`) daqueles que pedem retorno manual ou orientação inicial (`Não`).
4. **Fronteira clara com a entrega técnica:** o ClickUp gerencia a captação, o funil comercial e o andamento da triagem; após a contratação/avanço técnico, o caso segue para a análise aprofundada e emissão do dossiê EVTL.

---

## Por que Esse Modelo Foi Escolhido

| Critério Operacional | Abordagem com Automação Externa / Remendos | Abordagem Atual (ClickUp Form + Board) |
| :--- | :--- | :--- |
| **Card automático no Kanban** | Exige *webhook*, API ou ferramenta intermediária no meio | **Nativo:** envio do formulário cria a tarefa/cartão na Lista/Board |
| **Manutenção do fluxo** | Mais pontos de falha e ferramentas para monitorar | **Baixa complexidade:** formulário e quadro vivem no mesmo ambiente |
| **Foco da operação** | Tempo gasto colando peças de integração | Tempo focado na triagem do lead e na qualidade do diagnóstico EVTL |

---

## Pontos Fortes e Limites do ClickUp

### Onde o ClickUp se destaca nesse projeto
* **Formulário conectado direto ao quadro:** ao vincular a visualização *Form* a uma Lista em modo *Board* (Kanban), cada submissão gera um cartão na coluna inicial sem depender de scripts ou automações externas apenas para popular o funil.
* **Visão visual imediata do gargalo:** você bate o olho no quadro Kanban e enxerga o que entrou agora, o que está aguardando reunião, o que precisa de retorno manual e o que está em análise.
* **Padronização de triagem com campos estruturados:** campos como *Dúvida Principal*, *Nível de Urgência* e *Quer Agendar Reunião?* evitam mensagens soltas e ajudam a priorizar quem tem urgência real.
* **Múltiplas visões sobre os mesmos dados:** a mesma Lista pode ser alternada entre *Board* (Kanban para movimentar etapas) e *List* (visão tabular para conferir contatos e urgências rapidamente).

### Limites reais que você deve considerar
* **Não é um CRM tradicional de múltiplos objetos:** o ClickUp trabalha com hierarquia de *Spaces*, *Folders*, *Lists* e *Tasks* (com *Custom Fields*), não com entidades nativas separadas de *Deals/Contacts/Companies* como CRMs clássicos.
* **Dependência de plano para recursos avançados:** automações internas mais elaboradas, limites de uso ou funcionalidades específicas variam conforme o plano ativo do ClickUp.
* **Comportamento de `iframe` embutido:** por rodar incorporado na página, ajustes de layout interno do formulário seguem as opções nativas do próprio ClickUp.

---

## Arquitetura do Funil no ClickUp

### Colunas sugeridas para a visualização Board (Kanban)
1. **`TRIAGEM / NOVO LEAD`** — coluna de entrada automática de todo lead que envia o formulário.
2. **`REUNIÃO AGENDADA`** — leads que marcaram `Sim` em *Quer Agendar Reunião?* e avançaram para alinhamento.
3. **`RETORNO MANUAL`** — leads que marcaram `Não` e aguardam resposta/direcionamento via WhatsApp ou e-mail.
4. **`EM ANÁLISE EVTL`** — leads qualificados com escopo definido para levantamento documental e viabilidade.
5. **`PROPOSTA ENVIADA`** — proposta técnica/comercial apresentada para execução do EVTL ou regularização.
6. **`FECHADO / GANHO`** *(ou arquivado/perdido conforme evolução do caso)* — caso convertido para entrega.

### Campos da Lista e do Formulário
* **Nome do Lead** (campo principal da tarefa/cartão)
* **E-mail** (*Email*)
* **WhatsApp / Telefone** (*Phone*)
* **Dúvida Principal** (*Dropdown*: `Regularização de obra / construção`, `Viabilidade antes da compra / EVTL`, `Desdobro / Retificação de área`, `Inventário / Usucapião`, `Outro`)
* **Nível de Urgência** (*Dropdown*: `Urgente (1 Semana)`, `Moderada (30 Dias)`, `Apenas pesquisa`)
* **Quer Agendar Reunião?** (*Dropdown*: `Sim`, `Não`)

---

## Exemplos Práticos da Ferramenta em Ação

### Cenário 1 — Lead urgente querendo reunião (`Sim`)

O visitante preenche a Landing Page com necessidade imediata de regularizar construção e solicita reunião:

| Campo / Etapa | Dado ou Resultado Registrado |
| :--- | :--- |
| **Nome** | Juliana Oliveira |
| **E-mail** | `juliana.oliveira@exemplo.com` |
| **WhatsApp** | `(11) 99999-0000` |
| **Dúvida Principal** | Regularização de obra / construção |
| **Nível de Urgência** | Urgente (1 Semana) |
| **Quer Agendar Reunião?** | `Sim` |
| **Cartão no Kanban (ClickUp)** | **Juliana Oliveira — Regularização de obra** na coluna `TRIAGEM / NOVO LEAD` |

> **Ação prática no quadro:** lead entra automaticamente na coluna inicial do *Board* e recebe prioridade para alinhamento e agendamento de reunião.

---

### Cenário 2 — Lead em fase de pesquisa sem reunião imediata (`Não`)

O visitante avalia a viabilidade antes da compra e prefere receber orientação inicial antes de marcar horário:

| Campo / Etapa | Dado ou Resultado Registrado |
| :--- | :--- |
| **Nome** | Carlos Mendes |
| **E-mail** | `carlos.mendes@exemplo.com` |
| **WhatsApp** | `(11) 98888-0000` |
| **Dúvida Principal** | Viabilidade antes da compra / EVTL |
| **Nível de Urgência** | Moderada (30 Dias) |
| **Quer Agendar Reunião?** | `Não` |
| **Cartão no Kanban (ClickUp)** | **Carlos Mendes — Viabilidade antes da compra** direcionado para `RETORNO MANUAL` |

> **Ação prática no quadro:** o cartão fica registrado com os campos preenchidos e segue para retorno manual (WhatsApp/e-mail) sem tomar espaço da fila de reuniões imediatas.

## Fluxo Ponta a Ponta e Evidências

```mermaid
flowchart LR
    A[Visitante acessa lp-evtl] --> B[Preenche Form Embed do ClickUp]
    B --> C[Cria Tarefa/Card na Lista do ClickUp]
    C --> D[Aparece na Coluna Inicial do Kanban Board]
    D --> E{Quer Agendar Reunião?}
    E -->|Sim| F[Prioriza Alinhamento / Reunião]
    E -->|Não| G[Move para Retorno Manual]
    F --> H[Qualificação & Escopo EVTL]
    G --> H
    H --> I[Análise Técnica & Dossiê]

# ClickUp RevOps — EVTL e Regularização Imobiliária

[![ClickUp](https://img.shields.io/badge/ClickUp-Form%20%2B%20Kanban%20Board-7B68EE?style=for-the-badge&logo=clickup&logoColor=white)](https://clickup.com/)
[![Zero Middleware](https://img.shields.io/badge/Arquitetura-Zero--Middleware-10B981?style=for-the-badge)](#por-que-esse-modelo-foi-escolhido)
[![Frontend](https://img.shields.io/badge/Landing%20Page-HTML5%20%2B%20CSS3-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#estrutura-do-repositorio)
[![Dominio](https://img.shields.io/badge/Dominio-Regulariza%C3%A7%C3%A3o%20%26%20EVTL-0F172A?style=for-the-badge)](#visao-geral-e-proposta-de-valor)
[![Status](https://img.shields.io/badge/Status-Em%20Constru%C3%A7%C3%A3o-F59E0B?style=for-the-badge)](#status-e-roadmap)

**Motor de aquisição, triagem e gestão de funil para serviços de EVTL (Estudo de Viabilidade Técnica e Legal) e regularização de imóveis**, construindo uma operação enxuta onde o lead preenche o formulário na Landing Page e cai **diretamente como cartão no quadro Kanban do ClickUp** — sem *webhooks*, sem *middleware* e sem criar card na mão.

> **Ir direto para:** [Por que esse modelo](#por-que-esse-modelo-foi-escolhido) • [Pontos Fortes e Limites](#pontos-fortes-e-limites-do-clickup) • [Funil e Campos](#arquitetura-do-funil-no-clickup) • [Exemplos em Ação](#exemplos-praticos-da-ferramenta-em-acao) • [Prints e Fluxo](#fluxo-ponta-a-ponta-e-evidencias) • [Como Rodar](#como-configurar-e-testar)

---

## Visão Geral e Proposta de Valor

Na regularização imobiliária e na análise de viabilidade (**EVTL**), o cliente chega com dúvidas variadas (obra sem habite-se, divergência de área, risco antes da compra, desdobro, inventário) e diferentes níveis de urgência. Se o processo de entrada exige planilhas soltas, cópia manual de dados ou integrações frágeis, a operação perde velocidade logo no primeiro contato.

Este projeto resolve a **camada comercial e de triagem inicial** com foco em simplicidade operacional:

1. **Entrada com baixo atrito:** Landing Page limpa (`lp-evtl/`) com formulário nativo do ClickUp embutido para capturar os dados essenciais do imóvel e do lead.
2. **Criação automática de cartão no Kanban:** cada envio na página cria um item na Lista do ClickUp e aparece na coluna inicial do quadro *Board* sem etapa manual.
3. **Triagem objetiva:** separa leads que desejam avançar para reunião/alinhamento (`Sim`) daqueles que pedem retorno manual ou orientação inicial (`Não`).
4. **Fronteira clara com a entrega técnica:** o ClickUp gerencia a captação, o funil comercial e o andamento da triagem; após a contratação/avanço técnico, o caso segue para a análise aprofundada e emissão do dossiê EVTL.

---

## Por que Esse Modelo Foi Escolhido

| Critério Operacional | Abordagem com Automação Externa / Remendos | Abordagem Atual (ClickUp Form + Board) |
| :--- | :--- | :--- |
| **Card automático no Kanban** | Exige *webhook*, API ou ferramenta intermediária no meio | **Nativo:** envio do formulário cria a tarefa/cartão na Lista/Board |
| **Manutenção do fluxo** | Mais pontos de falha e ferramentas para monitorar | **Baixa complexidade:** formulário e quadro vivem no mesmo ambiente |
| **Foco da operação** | Tempo gasto colando peças de integração | Tempo focado na triagem do lead e na qualidade do diagnóstico EVTL |

---

## Pontos Fortes e Limites do ClickUp

### Onde o ClickUp se destaca nesse projeto
* **Formulário conectado direto ao quadro:** ao vincular a visualização *Form* a uma Lista em modo *Board* (Kanban), cada submissão gera um cartão na coluna inicial sem depender de scripts ou automações externas apenas para popular o funil.
* **Visão visual imediata do gargalo:** você bate o olho no quadro Kanban e enxerga o que entrou agora, o que está aguardando reunião, o que precisa de retorno manual e o que está em análise.
* **Padronização de triagem com campos estruturados:** campos como *Dúvida Principal*, *Nível de Urgência* e *Quer Agendar Reunião?* evitam mensagens soltas e ajudam a priorizar quem tem urgência real.
* **Múltiplas visões sobre os mesmos dados:** a mesma Lista pode ser alternada entre *Board* (Kanban para movimentar etapas) e *List* (visão tabular para conferir contatos e urgências rapidamente).

### Limites reais que você deve considerar
* **Não é um CRM tradicional de múltiplos objetos:** o ClickUp trabalha com hierarquia de *Spaces*, *Folders*, *Lists* e *Tasks* (com *Custom Fields*), não com entidades nativas separadas de *Deals/Contacts/Companies* como CRMs clássicos.
* **Dependência de plano para recursos avançados:** automações internas mais elaboradas, limites de uso ou funcionalidades específicas variam conforme o plano ativo do ClickUp.
* **Comportamento de `iframe` embutido:** por rodar incorporado na página, ajustes de layout interno do formulário seguem as opções nativas do próprio ClickUp.

---

## Arquitetura do Funil no ClickUp

### Colunas sugeridas para a visualização Board (Kanban)
1. **`TRIAGEM / NOVO LEAD`** — coluna de entrada automática de todo lead que envia o formulário.
2. **`REUNIÃO AGENDADA`** — leads que marcaram `Sim` em *Quer Agendar Reunião?* e avançaram para alinhamento.
3. **`RETORNO MANUAL`** — leads que marcaram `Não` e aguardam resposta/direcionamento via WhatsApp ou e-mail.
4. **`EM ANÁLISE EVTL`** — leads qualificados com escopo definido para levantamento documental e viabilidade.
5. **`PROPOSTA ENVIADA`** — proposta técnica/comercial apresentada para execução do EVTL ou regularização.
6. **`FECHADO / GANHO`** — caso convertido para entrega.

### Campos da Lista e do Formulário
* **Nome do Lead** (campo principal da tarefa/cartão)
* **E-mail** (*Email*)
* **WhatsApp / Telefone** (*Phone*)
* **Dúvida Principal** (*Dropdown*: `Regularização de obra / construção`, `Viabilidade antes da compra / EVTL`, `Desdobro / Retificação de área`, `Inventário / Usucapião`, `Outro`)
* **Nível de Urgência** (*Dropdown*: `Urgente (1 Semana)`, `Moderada (30 Dias)`, `Apenas pesquisa`)
* **Quer Agendar Reunião?** (*Dropdown*: `Sim`, `Não`)

---

## Exemplos Práticos da Ferramenta em Ação

### Cenário 1 — Lead urgente querendo reunião (`Sim`)

O visitante preenche a Landing Page com necessidade imediata de regularizar construção e solicita reunião:

| Campo / Etapa | Dado ou Resultado Registrado |
| :--- | :--- |
| **Nome** | Juliana Oliveira |
| **E-mail** | `juliana.oliveira@exemplo.com` |
| **WhatsApp** | `(11) 99999-0000` |
| **Dúvida Principal** | Regularização de obra / construção |
| **Nível de Urgência** | Urgente (1 Semana) |
| **Quer Agendar Reunião?** | `Sim` |
| **Cartão no Kanban (ClickUp)** | **Juliana Oliveira — Regularização de obra** na coluna `TRIAGEM / NOVO LEAD` |

> **Ação prática no quadro:** lead entra automaticamente na coluna inicial do *Board* e recebe prioridade para alinhamento e agendamento de reunião.

---

### Cenário 2 — Lead em fase de pesquisa sem reunião imediata (`Não`)

O visitante avalia a viabilidade antes da compra e prefere receber orientação inicial antes de marcar horário:

| Campo / Etapa | Dado ou Resultado Registrado |
| :--- | :--- |
| **Nome** | Carlos Mendes |
| **E-mail** | `carlos.mendes@exemplo.com` |
| **WhatsApp** | `(11) 98888-0000` |
| **Dúvida Principal** | Viabilidade antes da compra / EVTL |
| **Nível de Urgência** | Moderada (30 Dias) |
| **Quer Agendar Reunião?** | `Não` |
| **Cartão no Kanban (ClickUp)** | **Carlos Mendes — Viabilidade antes da compra** direcionado para `RETORNO MANUAL` |

> **Ação prática no quadro:** o cartão fica registrado com os campos preenchidos e segue para retorno manual (WhatsApp/e-mail) sem tomar espaço da fila de reuniões imediatas.

---

## Fluxo Ponta a Ponta e Evidências

~~~mermaid
flowchart LR
    A[Visitante acessa lp-evtl] --> B[Preenche Form Embed do ClickUp]
    B --> C[Cria Tarefa/Card na Lista do ClickUp]
    C --> D[Aparece na Coluna Inicial do Kanban Board]
    D --> E{Quer Agendar Reunião?}
    E -->|Sim| F[Prioriza Alinhamento / Reunião]
    E -->|Não| G[Move para Retorno Manual]
    F --> H[Qualificação & Escopo EVTL]
    G --> H
    H --> I[Análise Técnica & Dossiê]
~~~

### Prints e Ilustrações do Projeto (`assets/screenshots/`)

#### 1. Landing Page com o formulário embutido
![Landing Page EVTL](assets/screenshots/01-landing-page-form.svg)

#### 2. Formulário e campos configurados dentro do ClickUp
![Formulário ClickUp](assets/screenshots/02-clickup-form-config.svg)

#### 3. Quadro Kanban no ClickUp com o cartão criado após o envio
![Quadro Kanban ClickUp](assets/screenshots/03-clickup-kanban-board.svg)

---

## Estrutura do Repositório

* `README.md` — documentação completa do projeto, fluxo e exemplos
* `assets/screenshots/01-landing-page-form.svg` — ilustração/print da Landing Page com o formulário
* `assets/screenshots/02-clickup-form-config.svg` — ilustração/print do formulário e campos no ClickUp
* `assets/screenshots/03-clickup-kanban-board.svg` — ilustração/print do quadro Kanban com o cartão criado
* `lp-evtl/index.html` — página com o *embed* do formulário do ClickUp
* `lp-evtl/styles.css` — estilos visuais da Landing Page

---

## Como Configurar e Testar

1. **No ClickUp:** crie a Lista `Funil EVTL`, ative a visualização **Board (Kanban)** com as colunas do seu processo e crie os *Custom Fields* (*E-mail*, *WhatsApp / Telefone*, *Dúvida Principal*, *Nível de Urgência*, *Quer Agendar Reunião?*).
2. **No Formulário:** adicione a visualização **Form** na mesma Lista, associe os campos e copie o código **Embed** (`<iframe>...</iframe>`).
3. **Na Landing Page:** cole o `<iframe>` dentro de `<div id="clickup-form-container">` em `lp-evtl/index.html`.
4. **Validação:** abra a página localmente, envie um teste com `Sim` e outro com `Não`, confira se os cartões apareceram no quadro Kanban e substitua os SVGs em `assets/screenshots/` pelos seus prints `.png` reais quando quiser.

---

## Status e Roadmap

* [x] Estrutura inicial do repositório `clickup-revops-evtl` e da Landing Page (`lp-evtl/`)
* [x] Documentação detalhada com *badges*, exemplos práticos, pontos fortes e fluxo Mermaid
* [ ] Inserir o código *embed* real do formulário do ClickUp em `lp-evtl/index.html`
* [ ] Validar envio de leads (`Sim` e `Não`) e capturar os prints finais em `assets/screenshots/`
* [ ] Publicar atualizações no GitHub
EOF