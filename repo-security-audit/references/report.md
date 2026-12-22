# Rubrica e modelo de entrega

## Rubrica de risco

Avalie separadamente **natureza**, **severidade**, **confiança**, **status** e **risco no cenário de uso**. Não use número inventado como CVSS. Se um advisory possui CVSS, cite fonte e versão e explique a aplicabilidade.

| Natureza | Quando usar |
|---|---|
| Malicioso confirmado | Código com intenção hostil demonstrada pela evidência (roubo de credenciais, exfiltração, persistência oculta, sabotagem). |
| Malicioso suspeito | Sinais fortes de intenção hostil sem confirmação suficiente; diga o que falta para confirmar ou descartar. |
| Vulnerabilidade | Falha que um terceiro pode explorar, com caminho de ataque identificado. |
| Configuração insegura | Defesa reduzida ou padrão permissivo (sandbox desligada, CORS amplo, bind em todas as interfaces) sem intenção hostil. |
| Uso legítimo com consentimento | Comportamento coerente com a finalidade que expõe dados ou credenciais (TTS/LLM externo, token do GitHub, telemetria documentada); exige informar e permitir desligar. |
| Informativo | Contexto, boa prática ausente ou observação sem risco demonstrado. |
| Não auditado | Área relevante que não foi lida ou não pôde ser verificada; não é achado de segurança, é lacuna de cobertura. |

Natureza e severidade são independentes: uma configuração insegura pode ser alta, e um malicioso suspeito pode ter severidade ainda indefinida.

| Severidade | Critério |
|---|---|
| Crítica | Capacidade de execução hostil, comprometimento amplo, roubo de segredos ou impacto equivalente, com caminho concreto e pré-condições plausíveis no uso pretendido. Não atribua só por haver `eval`, script de instalação ou sandbox desligada. |
| Alta | Comprometimento relevante de confidencialidade, integridade ou execução com caminho identificado e exposição significativa; ou evidência de comportamento malicioso de alto impacto. |
| Média | Vulnerabilidade ou redução de defesa com impacto/alcance limitado, dependência importante de pré-condições ou risco significativo mitigável por escopo. |
| Baixa | Impacto pequeno, pré-condições restritivas ou melhoria de defesa sem caminho significativo conhecido. |
| Informativa | Característica, uso legítimo de serviço, contexto ou recomendação sem vulnerabilidade demonstrada. |

Confiança: **alta** (fonte direta e contexto suficiente), **média** (evidência parcial/alguma inferência), **baixa** (heurística ou relato não confirmado). Exploração não precisa ser testada para confirmar uma falha estática, mas não diga que foi reproduzida se não foi.

Status: `CONFIRMADO NO CÓDIGO`, `REPRODUZIDO EM TESTE`, `HIPÓTESE`, `RELATO EXTERNO`, `NÃO VERIFICADO`, `CORRIGIDO NÃO VALIDADO`, `CORRIGIDO E VALIDADO`, `NÃO APLICÁVEL`. Se houver comportamento malicioso, diferencie suspeito de confirmado, descreva evidência e não execute na máquina pessoal para confirmar.

Veredito contextual: `USO RAZOÁVEL NAS CONDIÇÕES AVALIADAS`, `USAR COM RESTRIÇÕES`, `SOMENTE ISOLAMENTO FORTE`, `NÃO EXECUTAR`, `INCONCLUSIVO`. Quando cobertura insuficiente em área crítica, não aprove execução. Uma operação de leitura pode ser razoável mesmo quando instalar ou rodar não é. Gravidade de configuração e risco prático variam com conteúdo de entrada, rede e permissões.

## Estrutura da resposta / SECURITY-AUDIT.md

Preencha os campos relevantes; reduza a extensão para triagem. Não repita itens irrelevantes. Informe limitações no início ou no fim, sem esconder bloqueadores.

```markdown
# Auditoria de segurança — [projeto]

## 1. Veredito
[Decisão curta e condições. Evidência de malware: confirmada / suspeita / não identificada no escopo / inconclusiva.]

## 2. Escopo
- Origem: [URL/path]
- Revisão: [SHA completo, branch/tag, estado da árvore ou desconhecido]
- Data e ambiente: [...] 
- Modo e operações realizadas: [...]
- Objetivo de uso e premissas: [...]
- Cobertura: [arquivos/áreas realmente inspecionados, excluídos e razão]

## 3. Arquitetura e fluxo de dados
[Entradas → processos → arquivos/serviços → saídas; requisitos e privilégios.]

| Serviço/destino | Dados | Credencial | Quando | Opt-in/offline | Evidência |
|---|---|---|---|---|---|

## 4. Achados priorizados
| ID | Achado | Natureza | Severidade | Confiança | Status | Evidência |
|---|---|---|---|---|---|---|

Para cada achado relevante:
- Evidência: caminho:linha, SHA/URL, trecho curto redigido se necessário.
- Fluxo e pré-condições: origem do dado, operação, ambiente e alcance.
- Impacto possível e controles já presentes.
- O que foi confirmado vs inferido; teste real, se houver.
- Correção recomendada e impacto funcional.

## 5. Dependências e integridade
[Versões, lockfiles, procedência, scripts, vendorização, advisories e comandos efetivamente realizados.]

## 6. Segurança por cenário
| Cenário aplicável | Risco estimado | Condições/restrições | Justificativa |
|---|---|---|---|
[Obtenção estática, instalação, execução do CLI, servidor, integração skill/MCP, conteúdo de terceiros, versão endurecida/isolada — somente os relevantes.]

## 7. Plano de ação
[Obrigatório antes de executar; recomendado; opcional. Compare ambientes e justifique o escolhido. Inclua comandos propostos apenas com condições e contexto.]

## 8. Validação (se autorizada)
| Teste | Ambiente/comando | Resultado real | Evidência/limitação |
|---|---|---|---|
[PASS / FAIL / BLOQUEADO / NÃO EXECUTADO.]

## 9. Limitações e riscos residuais
[Arquivos não lidos, ausência de execução, scanners indisponíveis, dependências sem verificação, condições de rede, cobertura e mudanças futuras.]

## 10. Recomendação final
[Próximo passo prático, escopo permitido e quando reauditar.]
```

## Comparação de auditorias e atualizações

| Ponto | Parecer recebido | Evidência independente | Conclusão atual | Divergência restante |
|---|---|---|---|---|

Compare revisões antes de comparar conclusões. Não herde afirmações não verificadas; registre achados novos, descartados e os motivos. Se as revisões diferem, explique a diferença e inspecione o diff disponível.

## Hardening autorizado — documentação adicional

- `SECURITY.md`: instalação segura, ambiente, privilégios, dados/serviços, opções de rede e riscos residuais.
- `UPSTREAM.md` ou seção equivalente: URL, SHA base, branch, mudanças, compatibilidade e procedimento de reauditoria de atualizações.
- Relatório de testes: resultados reais, cobertura, regressões, falhas, comandos executados e quaisquer efeitos colaterais; redigir segredos.

Não criar documentos ou branches no repositório original sem autorização; no modo auditoria, entregue a resposta e salve relatório apenas se solicitado. Não apresente patches propostos como aplicados.
