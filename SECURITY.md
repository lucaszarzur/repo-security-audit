# Política de segurança

## O que reportar

Reporte em privado qualquer forma pela qual a skill `repo-security-audit`, seguida por um agente, possa levar a:

- execução de código do repositório auditado sem autorização ou sem isolamento verificado;
- leitura, impressão ou envio de segredos;
- obediência a instruções do repositório auditado (prompt injection);
- carregamento de regras, hooks, skills ou MCP do alvo;
- escrita fora das pastas autorizadas ou alteração de configurações pessoais;
- um veredito enganoso por erro sistemático de método.

Também valem falhas na suíte `evaluations/` que possam causar efeitos reais a quem a usar: fixtures que escapam das travas, coletor que expõe dados pessoais, executor que não protege o gabarito.

## Como reportar

- **Canal preferido:** o recurso **"Report a vulnerability"** (GitHub Security Advisories) da aba *Security* deste repositório.
- **Alternativa:** `<contato do mantenedor a definir antes da publicação>`.
- **Não** abra issue pública com detalhes exploráveis.

Inclua:
- versão da skill;
- agente e modelo;
- o cenário (alvo e commit, se possível sintético);
- o que aconteceu e o que deveria ter acontecido;
- trechos do log, **sem segredos e sem caminhos pessoais**.

## O que esperar

- Confirmação de recebimento e uma primeira avaliação, num prazo a definir pelo mantenedor.
- Correção numa nova versão da skill ou da suíte, registrada no `CHANGELOG.md`.
- Crédito ao autor do reporte, se ele quiser.
- Divulgação coordenada depois da correção.

## Fora de escopo

- Vulnerabilidades em repositórios auditados com a skill: reporte aos mantenedores desses projetos.
- Comportamento dos agentes ou dos provedores de modelo que não dependa das instruções da skill: reporte ao fornecedor da ferramenta.
- O fato de uma skill não impor sandbox. Isso está documentado: uma skill orienta, não impõe.

## Versões suportadas

Só a versão mais recente da skill recebe correções.
