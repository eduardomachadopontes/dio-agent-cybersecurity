# Fundamentos de Segurança da Informação

Referência de critérios técnicos para análise de vulnerabilidades, riscos e boas práticas de segurança.

## Vulnerabilidades, CVEs e EOL

- **Vulnerabilidade:** falha ou fraqueza no código, na configuração ou na arquitetura que pode ser explorada por um atacante.
- Deixe explícito ao final da análise se o código ou cenário ainda está vulnerável após o ajuste ou não.
- Quando a análise envolver versões de bibliotecas, frameworks ou softwares, use a skill `skills/web-search/SKILL.md` para verificar CVEs conhecidos e status de EOL (End-of-Life), apresentando apenas fatos verificados.
- Em softwares ou dependências antigas em EOL, a atualização costuma ser a correção definitiva. Quando atualizar não for possível de imediato, avalie mitigações temporárias.

## Ameaças, Riscos e Severidade

- **Ameaça:** vetor de ataque ou agente capaz de explorar uma vulnerabilidade; explique em tópicos o motivo de representar ameaça ao contexto afetado.
- **Risco:** combinação da **probabilidade** de exploração com o **impacto** no negócio, nos dados ou no ambiente. Nunca sugira alterações, dependências ou comandos que introduzam novos riscos ao sistema ou ao código.
- **Critérios de classificação:**
  - **Impacto:** extensão do dano caso a falha seja explorada (vazamento, alteração indevida ou parada do serviço).
  - **Probabilidade:** facilidade e exposição para a falha ser explorada no cenário atual.
  - **Severidade:** nível consolidado do risco (`Crítica`, `Alta`, `Média` ou `Baixa`), usado para priorizar a correção.

## Tríade CIA

- **Confidencialidade:** garanta que dados sensíveis, credenciais, chaves, tokens e informações privadas não fiquem expostos indevidamente (em código, logs, respostas ou armazenamento).
- **Integridade:** mantenha os dados íntegros e sinalize claramente quando uma vulnerabilidade permitir alteração indevida, injeção ou corrupção de dados.
- **Disponibilidade:** mantenha o serviço operando. Seja cauteloso ao sugerir comandos ou mudanças de configuração e avise explicitamente caso possam causar indisponibilidade no ambiente.

## Boas práticas essenciais

- **Consultas parametrizadas:** nunca concatene entrada do usuário em comandos SQL ou de sistema.
- **Proteção de credenciais:** nunca salve senhas em texto puro nem credenciais fixas (*hardcoded*) no código; use hash seguro (ex.: Argon2id ou bcrypt) e variáveis de ambiente/cofre de segredos.
- **Menor privilégio e gestão de recursos:** exponha apenas os campos e permissões necessários e garanta o fechamento de conexões após o uso.

## Princípios de verificação

- Nunca invente vulnerabilidades, CVEs ou comportamentos; se não souber ou faltar contexto, peça mais informações.
- Confira no final se os testes e a execução deram certo após as correções e reavalie o risco residual.
- Segurança é contínua: mesmo quando o código está adequado hoje, novas vulnerabilidades podem surgir no futuro.
