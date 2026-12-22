# Instalação — repo-security-audit v1.0.6

Skill portátil, em português, para Claude Code e Codex. Não contém scripts executáveis, hooks, MCP, dependências ou instalação automática. O arquivo principal usa somente os campos comuns do padrão Agent Skills, incluindo `license: MIT` e metadata de versão/idioma. O aviso da licença MIT acompanha a pasta instalável em `LICENSE`.

## 1. Escolha um workspace confiável

Extraia o ZIP em uma pasta sua dedicada a skills ou auditorias. Não extraia dentro de um repositório desconhecido. Leia `repo-security-audit/SKILL.md` e a pasta `references` antes de instalar. Copie a pasta inteira `repo-security-audit`, não só o SKILL.md, e **somente ela**: `evaluations/` (scripts e fixtures adversariais), `examples/` e os documentos não fazem parte da skill. Não instale a skill do alvo para auditá-la.

## 2. Instalação pessoal (disponível em vários projetos)

Se usa Claude Code e Codex nativamente no Windows:

| Ferramenta | Diretório de destino |
|---|---|
| Claude Code | `%USERPROFILE%\.claude\skills\repo-security-audit\` |
| Codex | `%USERPROFILE%\.agents\skills\repo-security-audit\` |

Se os agentes rodam no WSL/Linux, use o HOME da distribuição em que cada agente roda:

| Ferramenta | Diretório de destino |
|---|---|
| Claude Code | `~/.claude/skills/repo-security-audit/` |
| Codex | `~/.agents/skills/repo-security-audit/` |

Em ambos, o arquivo final deve ser `.../repo-security-audit/SKILL.md`, com a pasta `references/` e o arquivo `LICENSE` ao lado. Crie os diretórios pais se necessário. Windows e WSL têm homes distintos; copie para cada ambiente utilizado. Evite duplicatas de mesmo nome; preserve uma cópia fonte versionada em pasta confiável e atualize conscientemente as instalações. Não dê permissões adicionais ao agente para instalar a skill.

Alternativa mais restrita: em um workspace de auditoria confiável, use `.claude/skills/repo-security-audit/` e `.agents/skills/repo-security-audit/` dentro desse workspace. Inicie os agentes nesse local, não dentro do repo desconhecido. Inspecione o repo como dados via blobs/API ou, se precisar de arquivos em disco, num diretório separado **fora** desse workspace e não adicionado à sessão. Agentes carregam `CLAUDE.md`, `AGENTS.md` e skills de projeto das pastas que leem; por isso o alvo nunca deve ficar dentro do workspace do agente.

## 3. Usar

Claude Code:

```text
/repo-security-audit Audite https://github.com/doorlessai/explainer-video. Modo auditoria, sem instalar nem executar.
```

Codex:

```text
$repo-security-audit Audite https://github.com/doorlessai/explainer-video. Modo auditoria, sem instalar nem executar.
```

Se a skill não aparecer, reinicie a sessão e verifique o caminho ou a lista de skills da ferramenta. Pode também pedir explicitamente pelo nome em linguagem natural.

Outros prompts úteis em ambos:

- “Use repo-security-audit para avaliar este repositório antes de eu usar no Windows/WSL. Quero veredito, evidências e riscos por cenário.”
- “Faça uma triagem somente estática deste repositório. Não baixe dependências.”
- “Compare esta auditoria do outro agente com o código do mesmo commit. Aponte divergências verificáveis.”
- “Compare os commits X e Y; quero saber se a atualização é segura o suficiente para meu cenário.”
- “Proponha hardening, sem alterar nada. Separe correções obrigatórias e opcionais.”
- “Autorizo aplicar as correções em uma cópia separada, mas não executar ainda.”

Os modos de validação e hardening exigem autorização apropriada para execução/modificações e isolamento verificável. Não conceda acesso irrestrito ao agente só para facilitar auditorias. Evite enviar repositórios privados ou segredos a serviços de IA/scanners sem autorização e política adequada.

## 4. Verificação e limites

A skill foi criada como instruções e referências portáveis; não é um scanner automatizado, uma política de sandbox, uma certificação ou garantia de que o agente seguirá tudo. Os testes de comportamento ficam no acervo de pesquisa separado (`evaluations/`), fora da pasta instalável. A separação por pasta não impede sozinha o acesso ao gabarito; o experimento usou containers com montagens restritas. Consulte [VALIDACAO.md](VALIDACAO.md). Não é necessário instalar bibliotecas para a skill em si. As ferramentas externas necessárias para auditorias específicas devem ser avaliadas e autorizadas separadamente.

Documentação de instalação e formato (consultada em 16/12/2026):
- https://learn.chatgpt.com/docs/build-skills (destino atual de developers.openai.com/codex/skills; consultado em 21/12/2026)
- https://code.claude.com/docs/en/skills
- https://agentskills.io/specification
