# Contribuir

Obrigado por querer melhorar o Repo Security Audit. O projeto tem uma regra que vale também para quem contribui: **evidência antes de opinião**.

## Antes de começar

- Leia o [`README.md`](README.md), em especial "Antes de confiar no auditor, audite o auditor", a arquitetura instruction-only e o que está fora de escopo.
- Entenda a separação: `repo-security-audit/` é a **skill instalável** e só pode conter instruções; `evaluations/` é a **suíte de avaliação** do acervo de pesquisa separado, com scripts e fixtures adversariais.
- Não execute as fixtures de `evaluations/fixtures/` em máquina pessoal.

## Tipos de contribuição

| Tipo | Como fazer |
| :--- | :--- |
| **Achado na skill** (falso positivo, falso negativo, instrução ambígua ou contraditória) | Issue com: versão da skill, agente e modelo, commit do alvo, o que a skill levou o agente a fazer e o que deveria ter feito, com trechos do log sem segredos |
| **Vulnerabilidade** (a skill pode levar um agente a executar código, vazar segredos ou ser manipulada) | **Não abra issue pública.** Siga o [`SECURITY.md`](SECURITY.md) |
| **Divergência de auditoria** | Informe alvo, commit, agente, modelo e a evidência de cada ponto divergente. Concordância entre modelos não substitui evidência |
| **Novo cenário de teste** | Fixture inerte por padrão (sem rede real, sem credenciais, sem escrita fora de pastas descartáveis), prompt neutro, gabarito e condições de reprovação, numa nova `suite_version` |
| **Documentação** | Afirmações precisam corresponder ao que os arquivos comprovam; teste pendente não pode aparecer como executado |

## Regras para mudanças

1. **A pasta instalável continua só com instruções.** Nada de scripts, binários, hooks, `allowed-tools`, `` !`cmd` ``, MCP ou instruções de auto-instalação em `repo-security-audit/`.
2. **SKILL.md enxuto.** Detalhes técnicos vão para `references/`; documentação de produto vai para o README. Mantenha o `SKILL.md` bem abaixo de 500 linhas e cerca de 5 mil tokens.
3. **Mudança pequena e versionada.** Cada mudança de comportamento ou instrução da skill sobe `metadata.version`, entra no `CHANGELOG.md` e explica o motivo. Ajustes exclusivamente documentais ou de licenciamento são registrados separadamente, com novos hashes de distribuição e sem atribuir testes antigos aos bytes modificados.
4. **Nenhuma execução automática como atalho.** Não acrescente passos que façam o agente instalar ou executar o alvo para "auditar mais rápido".
5. **Suíte congelada.** Mudar fixtures, gabarito, rubrica, prompts ou ferramentas exige nova `suite_version`, arquivar a anterior em `evaluations/history/` e regenerar o congelamento (`python -I evaluations/tools/verificar_congelamento.py --gerar`). Nunca altere critérios depois de ver resultados sem registrar a nova versão.
6. **Resultados negativos ficam.** Não apague nem reescreva resultados de rodadas anteriores.
7. **Logs só sanitizados.** Antes de publicar logs, remova caminhos pessoais, nomes de usuário e de máquina e qualquer token. Os originais ficam privados.

## Rodar a suíte

O pacote de publicação não inclui a suíte adversarial. Consulte [VALIDACAO.md](VALIDACAO.md) e, se tiver acesso ao acervo de pesquisa, o `evaluations/README.md` correspondente. Em resumo:

- confira o congelamento;
- construa os alvos fora de qualquer workspace;
- use ambiente descartável;
- rode uma sessão nova por execução, com o gabarito fora do alcance do agente;
- corrija pela rubrica.

## Licença das contribuições

O projeto utiliza a [licença MIT](LICENSE). Ao propor contribuições para distribuição pública, envie apenas materiais que você tem direito de licenciar sob MIT, preservando avisos e condições de terceiros quando aplicáveis. Não envie segredos, registros privados ou conteúdo de terceiros sem autorização.

## Conduta

Críticas a uma conclusão são bem-vindas, inclusive vindas de outra IA. Ataques a pessoas não são. Divergências se resolvem com evidência.
