# TOKEN SAVER PRO

Skill gratuita para Claude, criada para reduzir desperdício de tokens e uso desnecessário de contexto.

**Desenvolvedora:** Renata Mesquita  
**Agência:** [FOCO AGÊNCIA DIGITAL](https://focoagenciadigital.com.br/)  
**Licença:** MIT

## O que faz

- Incentiva respostas diretas e objetivas.
- Evita repetições e explicações não solicitadas.
- Prioriza leitura seletiva de arquivos.
- Prefere alterações pontuais em vez de reescritas completas.
- Reduz pesquisas, análises e chamadas de ferramentas redundantes.
- Mantém resumos mínimos em tarefas longas.
- Preserva precisão, qualidade técnica e segurança.

> A Skill orienta o comportamento do Claude, mas não altera a franquia de uso nem garante uma redução específica de tokens. O resultado depende da tarefa, do modelo e do contexto.

## Instalação

### Claude Code (terminal, app desktop ou IDE)

Digite os dois comandos abaixo no Claude Code:

```
/plugin marketplace add renatamesquita/token-saver-pro
/plugin install token-saver-pro@foco-skills
```

Para receber atualizações depois: `/plugin marketplace update foco-skills`.

### Claude.ai (web e app)

1. Baixe o arquivo [token-saver-pro-publico.zip](https://github.com/renatamesquita/token-saver-pro/raw/main/token-saver-pro-publico.zip).
2. No Claude, abra **Customize → Skills**.
3. Escolha **Create skill → Upload a skill**.
4. Envie o ZIP e ative a Skill.

> Não use o botão "Code → Download ZIP" do GitHub: ele baixa o repositório inteiro, não o pacote da Skill.

### Instalação manual (Claude Code)

Copie a pasta [`plugins/token-saver-pro/skills/token-saver-pro`](plugins/token-saver-pro/skills/token-saver-pro) para `~/.claude/skills/` (todos os projetos) ou para `.claude/skills/` dentro de um projeto.

Consulte a documentação oficial do Claude para instruções atualizadas sobre Skills e plugins.

## Estrutura

```
.claude-plugin/marketplace.json          # catálogo do marketplace "foco-skills"
plugins/token-saver-pro/
  .claude-plugin/plugin.json             # manifesto do plugin
  skills/token-saver-pro/SKILL.md        # a Skill
token-saver-pro-publico.zip              # pacote para upload no Claude.ai
```

## Autoria e licença

Copyright (c) 2026 Renata Mesquita.

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE).

Site: https://focoagenciadigital.com.br/
