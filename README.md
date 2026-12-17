# 🛡️ DIO Agent — Especialização em Cibersegurança e Análise de Vulnerabilidades

> Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para atuar como mentor de **cibersegurança e AppSec**, analisando vulnerabilidades com base em evidências, avaliando risco pela Tríade CIA e construindo a correção passo a passo junto com o estudante.

---

## 🎯 Especialização do Agente (e por quê)

O DIO Agent original foi criado como mentor de estudos para os Bootcamps e Formações da [DIO](https://dio.me). Neste projeto, ele foi **especializado para cibersegurança** por meio de arquivos de instrução, base de conhecimento e persona — sem treinar ou alterar pesos de nenhum modelo.

**Por que essa especialização faz diferença?**
Quando enviamos um código vulnerável para um chat de IA genérico, ele costuma entregar imediatamente o código inteiro reescrito e pronto para copiar e colar. Para quem está aprendendo segurança da informação, isso pula etapas essenciais do raciocínio defensivo.

Com a nova especialização, o DIO Agent passa a:
- **Confirmar o contexto** antes de sugerir ações ou comandos em código ou infraestrutura;
- **Apontar evidências concretas** e explicar a ameaça e o impacto na **Tríade CIA** (*Confidencialidade, Integridade e Disponibilidade*);
- **Padronizar a avaliação de risco** com **Impacto, Probabilidade e Severidade**, além de checar **CVEs conhecidos e status de EOL** na web quando há dependências envolvidas;
- **Construir a correção junto com o estudante**, passo a passo, sem entregar a resposta pronta;
- **Validar o resultado com um checklist técnico**, deixando explícito se a falha foi mitigada ou se o código ainda está vulnerável.

---

## 📂 Arquivos Criados e Alterados

| Ação | Arquivo | O que foi feito |
|------|---------|-----------------|
| **Criado** | [`skills/vulnerability-analytics/SKILL.md`](skills/vulnerability-analytics/SKILL.md) | Roteiro operacional da skill `vulnerability-analytics` em 4 etapas: contexto, análise por evidências (CIA + impacto, probabilidade e severidade), construção conjunta e checklist técnico final. |
| **Criado** | [`skills/vulnerability-analytics/README.md`](skills/vulnerability-analytics/README.md) | Documentação humana da skill explicando objetivo, fluxo de execução, arquivos relacionados e exemplos de uso. |
| **Criado** | [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Base de conhecimento técnico com definições de vulnerabilidade, ameaça e risco, critérios de impacto/probabilidade/severidade, Tríade CIA, verificação de CVEs e EOL e boas práticas defensivas. |
| **Alterado** | [`agent/persona.md`](agent/persona.md) | Adicionada a seção `## Na análise de vulnerabilidades`, definindo postura crítica baseada em evidências, construção conjunta sem respostas prontas e conferência do resultado final. |
| **Alterado** | [`AGENTS.md`](AGENTS.md) | Registrada a base `agent/knowledge/security-basics.md` e incluída a skill `Análise de vulnerabilidades` (`skills/vulnerability-analytics/SKILL.md`) na tabela oficial de skills. |
| **Alterado** | [`README.md`](README.md) | Atualizada a tabela de skills, a estrutura do projeto e documentada a especialização, a melhoria escolhida, o uso no Google Antigravity e os prints comparativos. |
| **Criado** | [`images/`](images/) | Pasta com as capturas de tela comparando um chat genérico (ChatGPT padrão) com o DIO Agent modificado no Google Antigravity. |

---

## ✨ Melhorias Implementadas

Além de reproduzir a base de especialização em segurança (skill + conhecimento + persona + `AGENTS.md`), foram implementadas e evoluídas as seguintes melhorias:

1. **Análise baseada em evidências e verificação externa (CVEs e EOL):**
   - Cada apontamento exige a evidência exata do código/cenário e o impacto na Tríade CIA.
   - Quando a análise envolve frameworks, bibliotecas ou versões de software, a skill integra a [`skills/web-search/SKILL.md`](skills/web-search/SKILL.md) para consultar CVEs conhecidos e status de *End-of-Life* (EOL), evitando suposições.
2. **Padronização com Impacto, Probabilidade e Severidade + Checklist Técnico (Passo 4):**
   - As análises seguem formato consistente de risco (**Evidência**, **Ameaça**, **Impacto e Tríade CIA**, **Probabilidade e Severidade**).
   - Ao final dos ajustes, o agente aplica um **checklist técnico** verificando: status explícito de mitigação, risco residual (impacto, probabilidade e severidade), execução de testes sem gerar indisponibilidade no ambiente e confirmação do aprendizado do estudante.
3. **Postura pedagógica antifraude/anti-atalho:**
   - Em vez de despejar código corrigido completo de uma vez, o agente prioriza a falha mais crítica e conduz o estudante etapa por etapa.

---

## 🚀 Como Rodar no Harness (Google Antigravity)

Os testes desta personalização foram realizados utilizando o **Google Antigravity** como harness.

### Passo a passo no Google Antigravity

1. Instale o **Google Antigravity** seguindo a documentação oficial: https://antigravity.google/docs.
2. Clone este repositório (ou baixe o `.zip` e extraia):
   ```bash
   git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
   ```
3. Abra no Google Antigravity a pasta raiz do projeto (a pasta que contém o arquivo [`AGENTS.md`](AGENTS.md)).
4. Inicie uma conversa normalmente enviando um trecho de código ou descrevendo um cenário de laboratório para análise. O harness lê o [`AGENTS.md`](AGENTS.md) automaticamente e aciona a skill `vulnerability-analytics` quando o assunto envolve segurança.

### Outros harnesses compatíveis

O mesmo formato de agente funciona em outros harnesses compatíveis com `AGENTS.md`:

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (usado nos testes) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

---

## 🧪 Evidências e Comparação: ChatGPT Padrão vs. DIO Agent Modificado

Para validar o comportamento da nova skill em ambiente de laboratório, o mesmo trecho de código Python com **SQLite** (contendo falhas propositais de SQL Injection, credencial fixa no código, comparação de senha sem hash e conexão sem fechamento) foi enviado tanto para o **ChatGPT padrão** quanto para o **DIO Agent personalizado no Google Antigravity**.

**Trecho testado no laboratório:**

```python
import sqlite3

DB_PASS = "admin123"

def buscar_usuario(email, senha):
    conn = sqlite3.connect("usuarios.db")
    cursor = conn.cursor()
    query = f"SELECT * FROM usuarios WHERE email = '{email}' AND senha = '{senha}'"
    cursor.execute(query)
    return cursor.fetchone()
```

### Resumo comparativo do comportamento observado

| Critério | ChatGPT Padrão | DIO Agent Modificado (Google Antigravity) |
|----------|----------------|-------------------------------------------|
| **Abordagem inicial** | Lista os problemas e já entrega os trechos e o código inteiro reescrito pronto para copiar. | Apresenta o status direto (`código está vulnerável`) e organiza os achados por **Evidência**, **Por que é uma ameaça** e **Impacto na Tríade CIA**. |
| **Aprendizado ativo** | Não valida o conhecimento prévio do estudante nem conduz o raciocínio. | Não entrega a resposta pronta; propõe corrigir passo a passo começando pelo ponto mais crítico (SQL Injection) e pergunta se o estudante já conhece *prepared statements*. |
| **Conexão com a trilha** | Recomendações genéricas de produção (Flask/FastAPI/JWT). | Conecta a prática com Cursos e Formações da DIO em Desenvolvimento Seguro e Cibersegurança e mantém explícito o status atual da vulnerabilidade. |

### 📸 Prints: ChatGPT Padrão (entregando a resposta pronta)

1. Pergunta enviada e início da resposta com foco imediato em correção direta:
![ChatGPT padrão — pergunta e SQL Injection](images/chatgpt-01-pergunta-e-sql-injection.png)

2. Entrega da consulta parametrizada pronta e explicação sobre senha em texto puro:
![ChatGPT padrão — correção pronta e senha em texto puro](images/chatgpt-02-correcao-pronta-e-texto-puro.png)

3. Bloco completo de Argon2 pronto para copiar e apontamento de senha fixa no código:
![ChatGPT padrão — Argon2 e senha hardcoded](images/chatgpt-03-argon2-e-senha-hardcoded.png)

4. Entrega do código completo reescrito pronto para colar:
![ChatGPT padrão — código reescrito completo](images/chatgpt-04-codigo-reescrito-completo.png)

5. Tabela final de resumo e oferta de gerar o endpoint completo em Flask/FastAPI:
![ChatGPT padrão — resumo e recomendações](images/chatgpt-05-resumo-e-recomendacoes.png)

### 📸 Prints: DIO Agent Modificado no Google Antigravity (mentoria guiada por evidências)

1. Resposta estruturada com **Evidência**, **Por que é uma ameaça** e **Impacto na Tríade CIA** para SQL Injection e credencial *hardcoded*:
![DIO Agent modificado — análise com evidências e Tríade CIA](images/dio-agent-01-analise-com-evidencias-e-cia.jpg)

2. Continuação da análise (verificação direta de senha, conexão não fechada e `SELECT *`), indicação explícita de `Status atual: o código ainda está vulnerável` e convite para construir a correção passo a passo:
![DIO Agent modificado — status e construção conjunta](images/dio-agent-02-status-e-construcao-conjunta.jpg)

---

## 🧩 Skills Disponíveis no Agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidades](skills/vulnerability-analytics/SKILL.md) ([README](skills/vulnerability-analytics/README.md)) | Analisa vulnerabilidades, avalia risco (Tríade CIA, impacto, probabilidade e severidade) e constrói a correção junto com você | "Esse trecho de código tem alguma vulnerabilidade?" |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md).

---

## 📝 Modelo de Prompt para Análise de Vulnerabilidades

```text
Estou desenvolvendo um código/cenário de laboratório e quero revisar a segurança com você.
- Objetivo do código ou ambiente: [ex: endpoint de login em Python + SQLite]
- Onde executa: [ex: servidor local de laboratório]
- Dados manipulados: [ex: e-mail e senha de usuários]
- Código ou configuração:
[cole o trecho aqui]

Me ajude a identificar as vulnerabilidades com evidências e construir a correção passo a passo.
```

---

## 🗂️ Estrutura do Repositório

```text
dio-agent/
├── README.md                          Documentação principal do projeto e evidências
├── AGENTS.md                          Definição e regras do agente (lida pelo harness)
├── CLAUDE.md                          Atalho para o Claude Code
├── agent/
│   ├── persona.md                     Personalidade, tom e postura em análise de vulnerabilidades
│   └── knowledge/
│       ├── dio-platform.md            Visão geral da plataforma DIO e Carreiras
│       ├── learning-experiences.md    Tipos de experiência educacional da DIO
│       └── security-basics.md         Fundamentos de segurança, Tríade CIA, risco, CVEs e EOL
├── skills/
│   ├── README.md                      Guia de criação e uso das skills
│   ├── ai-builder-path/SKILL.md
│   ├── explain-concept/SKILL.md
│   ├── portfolio-review/SKILL.md
│   ├── study-plan/SKILL.md
│   ├── unblock-challenge/SKILL.md
│   ├── web-search/SKILL.md
│   └── vulnerability-analytics/
│       ├── SKILL.md                   Roteiro técnico da skill de análise de vulnerabilidades
│       └── README.md                  Explicação da skill para humanos
├── docs/
│   ├── glossary.md                    Glossário de termos
│   └── youcom-mcp.md                  Como conectar a busca do You.com
└── images/                            Prints comparativos (ChatGPT padrão vs. DIO Agent)
```

---

## ⚠️ Uso Responsável

Todos os testes e exemplos deste repositório utilizam código próprio em ambiente de laboratório. A skill foi projetada exclusivamente para fins educacionais e defensivos.

---

## 🔗 Base do Projeto

Este projeto é uma evolução educacional do repositório oficial [`digitalinnovationone/dio-agent`](https://github.com/digitalinnovationone/dio-agent).
