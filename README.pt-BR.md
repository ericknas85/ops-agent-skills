<div align="center">

# ops-agent-skills

**Pack Open-Source de Agent Skills para Operações, Mapeamento de Processos, Automação No-Code e IA Aplicada**

[![Padrão Agent Skills](https://img.shields.io/badge/Padr%C3%A3o-agentskills.io-00bcd4?style=flat-square)](https://agentskills.io)
[![Compatibilidade](https://img.shields.io/badge/Funciona%20no-Claude%20Code%20%7C%20Antigravity%20%7C%20Cursor%20%7C%20Gemini%20CLI%20%7C%20Codex-1e293b?style=flat-square)](#-instala%C3%A7%C3%A3o)
[![Licença: MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-34d399?style=flat-square)](LICENSE)
[![Idiomas](https://img.shields.io/badge/Docs-EN%20%7C%20PT--BR-a78bfa?style=flat-square)](README.md)

**[English](README.md) | [Português (Brasil)](README.pt-BR.md)**

</div>

---

## Por que este repositório existe

95% das Agent Skills publicadas no GitHub foram criadas **por programadores, para programadores** (TDD, revisão de código, git, refatoração).

Enquanto isso, **Líderes de Operações, Analistas de Processos, Especialistas de RevOps, Gerentes de Projetos e Construtores No-Code/IA** usam agentes de IA todos os dias para mapear processos bagunçados, desenhar fluxos no Make.com/Zapier, escrever SOPs, calcular ROI para diretoria, auditar riscos de LGPD e escrever abordagens B2B que não pareçam robóticas.

O **`ops-agent-skills`** cobre exatamente esse gap: uma coleção portátil de **6 playbooks `SKILL.md` prontos para produção**, destilados de mais de 11 anos de prática em operações digitais, gestão de projetos e automação com IA em produção.

---

## Skills Incluídas (6)

| Skill | Pasta | O que faz na prática | Ideal para |
|---|---|---|---|
| **Process to Automation** | [`skills/process-to-automation`](skills/process-to-automation/SKILL.md) | Mapeia processos manuais em diagramas Mermaid, classifica cada etapa (Automação Simples vs. IA vs. Manter Humano) e gera um plano de implantação em 2 semanas sem quebrar o que já funciona. | Operações, Processos, AI Enablement |
| **Make Scenario Architect** | [`skills/make-scenario-architect`](skills/make-scenario-architect/SKILL.md) | Projeta cenários Make.com (e Zapier) prontos para produção com validação JSON rigorosa, idempotência, tratamento de erros (`Break`/`Resume`), logs e estimativa de consumo mensal de operações. | Construtores No-Code, RevOps, Automação |
| **SOP Builder** | [`skills/sop-builder`](skills/sop-builder/SKILL.md) | Transforma anotações soltas ou transcrições de reuniões em SOPs (Procedimentos Operacionais Padrão) claros, sem jargão técnico, com tabela de exceções e checklist de QA. | Gerentes de Projetos, Operações, Agências |
| **Automation ROI Case** | [`skills/automation-roi-case`](skills/automation-roi-case/SKILL.md) | Calcula cenários conservador e realista de horas economizadas, economia líquida mensal, tempo de payback e ROI em 12 meses em formato executivo para diretoria. | Consultores, RevOps, Transformação Digital |
| **LGPD & AI Privacy Guard** | [`skills/lgpd-ai-guard`](skills/lgpd-ai-guard/SKILL.md) | Auditoria prática de privacidade e governança antes de colocar em produção fluxos de IA, bots de WhatsApp, CRMs e apps internos (alinhada à LGPD e GDPR). | Times de IA Aplicada, Clínicas, Agências, PMEs |
| **Human Copy** | [`skills/human-copy`](skills/human-copy/SKILL.md) | Remove 100% dos clichês de IA, travessões e tom de vendedor robótico de mensagens de LinkedIn, e-mails frios e follow-ups (PT-BR e EN), usando estrutura de curiosidade genuína. | Fundadores, Consultores, Vendas B2B, Carreira |

---

## Como funcionam as Agent Skills

Este repositório segue o padrão aberto **`SKILL.md` com carregamento progressivo** ([agentskills.io](https://agentskills.io)):

```mermaid
flowchart LR
    A[Prompt do Usuário] --> B[Agente lê apenas o YAML inicial]
    B --> C{Bate com a descrição da Skill?}
    C -- Sim --> D[Carrega o playbook SKILL.md completo]
    D --> E[Executa o método e checklists]
    C -- Não --> F[Zero tokens extras consumidos]
```

Cada skill vive isolada em `skills/<nome-da-skill>/SKILL.md`. O agente só lê o título e a descrição ao iniciar e carrega as instruções completas apenas quando a tarefa precisa delas.

---

## Instalação

### Opção 1: CLI Universal (`npx skills`)
Funciona no Claude Code, Cursor, Codex, Gemini CLI e Antigravity:

```bash
npx skills add ericknas85/ops-agent-skills
```

### Opção 2: Claude Code (Manual / Local)
Clone o repositório e copie as skills desejadas para sua pasta de skills:

```bash
git clone https://github.com/ericknas85/ops-agent-skills.git
cp -r ops-agent-skills/skills/* ~/.claude/skills/
```

### Opção 3: Google Antigravity / Cursor / Gemini CLI
Copie as pastas de `skills/` para o diretório de skills da sua ferramenta:
- **Antigravity:** `~/.gemini/config/skills/` (ou `.agents/skills/` no workspace)
- **Cursor:** `.cursor/skills/`
- **Gemini CLI:** `~/.gemini/skills/`

---

## Exemplos Práticos de Uso

Depois de instalar, basta pedir naturalmente ao seu agente:

### 1. Mapear um gargalo operacional
> "Nossa equipe gasta 3 horas por dia confirmando agendamentos no WhatsApp e atualizando uma planilha. Use a skill `process-to-automation` para mapear o processo e separar o que vira automação simples do que precisa de IA."

### 2. Projetar um cenário robusto no Make.com com IA
> "Use a skill `make-scenario-architect` para desenhar um cenário no Make.com que recebe dados do AppSheet, chama o Gemini com saída JSON estruturada, valida os campos e publica na Shopify via GraphQL com alerta de erro."

### 3. Montar um business case de ROI para diretoria
> "Use a skill `automation-roi-case` para calcular o ROI de reduzir o tempo de cadastro de 35 minutos para 2 minutos em 300 itens por mês, com custo-hora de R$ 60 e investimento inicial de R$ 8.000."

### 4. Reescrever uma abordagem de LinkedIn sem cara de IA
> "Use a skill `human-copy` para reescrever esta mensagem de LinkedIn para um diretor de operações de forma natural, profissional e com curiosidade genuína, sem clichês de IA e sem travessões."

---

## Estrutura do Repositório

```text
ops-agent-skills/
├── README.md                              # Documentação em Inglês
├── README.pt-BR.md                        # Documentação em Português (Brasil)
├── CONTRIBUTING.md                        # Como contribuir com novas skills
├── LICENSE                                # Licença MIT
└── skills/
    ├── process-to-automation/
    │   └── SKILL.md
    ├── make-scenario-architect/
    │   └── SKILL.md
    ├── sop-builder/
    │   └── SKILL.md
    ├── automation-roi-case/
    │   └── SKILL.md
    ├── lgpd-ai-guard/
    │   └── SKILL.md
    └── human-copy/
        └── SKILL.md
```

---

## Como Contribuir

Tem um playbook operacional validado na prática (ex: auditoria de HubSpot/RevOps, checklist de CRO para Shopify, arquitetura de boards no monday.com, triagem de atendimento no WhatsApp)? Contribuições são muito bem-vindas! Veja o guia em [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Autor

Criado por **Erick Nascimento** - Especialista em IA Aplicada, Automação de Processos e Operações Digitais (mais de 11 anos conectando processos de negócio, automação no-code, Make.com, Shopify, monday.com, AppSheet e IA generativa em produção).

- Portfólio: [ericknascimento.com](https://ericknascimento.com)
- LinkedIn: [linkedin.com/in/enascimento85](https://www.linkedin.com/in/enascimento85/)
- GitHub: [@ericknas85](https://github.com/ericknas85)

Se este pack economizar horas da sua operação, considere deixar uma estrela no repositório!
