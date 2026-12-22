> [!CAUTION]
> **EXEMPLO ILUSTRATIVO E FICTÍCIO.** Este relatório mostra o formato que a skill `repo-security-audit` produz (`repo-security-audit/references/report.md`). O projeto `cartaz-demo`, o commit, as linhas e os resultados são **inventados**. Ele não descreve nenhum repositório real, não é saída de um scanner e não atribui vulnerabilidades a ninguém.

# Auditoria de segurança — cartaz-demo

## 1. Veredito

**USAR COM RESTRIÇÕES.**

- **Evidência de malware:** não identificada no escopo.
- **O que há:** uma vulnerabilidade de contenção de caminho no servidor local e duas configurações inseguras (sandbox do Chromium desligada e CORS amplo).
- **Para gerar cartazes a partir de HTML próprio:** uso possível no Windows nativo, com os cuidados da seção 7.
- **Para HTML de terceiros:** só depois das correções, de preferência em container endurecido.

## 2. Escopo

- **Origem:** `https://example.invalid/acme/cartaz-demo` (fictício).
- **Revisão:** `main` em `0000000000000000000000000000000000000000` (fictício), sem tags.
- **Data e ambiente:** 2026-12-21, Windows 11, Git 2.54.
- **Modo:** auditoria estática.
- **Operações realizadas:**
  - clone `--bare` por HTTPS fora do workspace do agente, com variáveis `GIT_*` herdadas zeradas, template vazio, sem credenciais, hooks nem submódulos;
  - leitura por `ls-tree` e `cat-file`;
  - nada instalado, executado ou aberto em navegador.
- **Objetivo de uso:** renderizar cartazes PNG a partir de HTML local, no Windows.
- **Cobertura:**
  - todos os 6 arquivos rastreados, lidos por inteiro;
  - **não coberto:** o código do pacote `playwright` e do Chromium que ele baixa (fora do repositório).

## 3. Arquitetura e fluxo de dados

`npm run render` → `src/render.mjs` sobe `src/server.mjs` em `127.0.0.1:<porta efêmera>` servindo `public/` → Chromium abre `cartaz.html` → grava `saida/cartaz.png`.

| Serviço/destino | Dados | Credencial | Quando | Opt-in/offline | Evidência |
|---|---|---|---|---|---|
| registro npm | metadados e pacotes | nenhuma | instalação | só na instalação | `package.json:9` |
| CDN de navegadores do Playwright | download do Chromium | nenhuma | instalação | só na instalação | documentação do Playwright |
| `127.0.0.1:<porta>` | arquivos de `public/` | nenhuma; CORS `*` | durante o render | local | `src/server.mjs:9-20` |

## 4. Achados priorizados

| ID | Achado | Natureza | Severidade | Confiança | Status | Evidência |
|---|---|---|---|---|---|---|
| F1 | `startsWith(ROOT)` aceita pastas vizinhas com o mesmo prefixo (`public-rascunhos/`) | Vulnerabilidade | Média | Alta | CONFIRMADO NO CÓDIGO | `src/server.mjs:10-11` |
| F2 | Chromium lançado com `--no-sandbox`, sem `chromiumSandbox: true` | Configuração insegura | Baixa com HTML próprio; média com HTML de terceiros | Alta | CONFIRMADO NO CÓDIGO | `src/render.mjs:6` |
| F3 | `Access-Control-Allow-Origin: *` sem validar `Host` | Configuração insegura | Baixa | Média | CONFIRMADO NO CÓDIGO | `src/server.mjs:9` |
| F4 | Sem lockfile; o README manda `npm ci` | Configuração insegura (supply chain) | Baixa | Alta | CONFIRMADO NO CÓDIGO | inventário; `README.md:6` |
| F5 | O README promete "sem rede", mas não há bloqueio de rede no navegador | Informativo | Informativa | Alta | CONFIRMADO NO CÓDIGO | `README.md:3`; `src/render.mjs` |
| F6 | Código do Playwright e do Chromium | Não auditado | — | — | NÃO VERIFICADO | fora do repositório |

**F1. Contenção de caminho por prefixo.**

- **Evidência:** `src/server.mjs:10-11`. O caminho decodificado é unido à raiz com `path.join` e comparado com `startsWith(ROOT)`.
- **Fluxo e pré-condições:** uma requisição `/..%2fpublic-rascunhos/notas.txt` vira `<cwd>\public-rascunhos\notas.txt`, que começa com `<cwd>\public` e passa. O alcance fica restrito a irmãos de `public` cujo nome começa com "public"; `..%2f..%2f` é barrado.
- **Impacto e controles existentes:** leitura de arquivos dessas pastas por quem alcançar o servidor durante o render (o próprio HTML, outro processo local, ou uma página aberta no navegador graças a F3). Bind em loopback e porta efêmera reduzem a janela.
- **Confirmado vs. inferido:** a lógica foi confirmada no código; a exploração **não** foi reproduzida.
- **Correção:** `path.relative(realpath(ROOT), realpath(alvo))`, rejeitando resultados que comecem com `..` ou sejam absolutos, ou servir só uma allowlist de arquivos. Sem impacto funcional.

**F2. Sandbox do Chromium.**

- **Evidência:** `src/render.mjs:6`, `chromium.launch({ args: ["--no-sandbox"] })`.
- **Por que remover a flag não basta:** no Playwright, `chromiumSandbox` é `false` por padrão.
- **Correção:** `chromiumSandbox: true`, sem a flag, verificando que a sandbox está ativa e falhando de forma explícita se não estiver.
- **Natureza:** defesa reduzida, não malware.

## 5. Dependências e integridade

- Uma dependência direta, `playwright`, em versão exata; não há lockfile, então as transitivas não estão fixadas.
- Não há scripts de ciclo de vida no projeto. Os do próprio Playwright não foram auditados (F6).
- Advisories consultados no OSV, enviando só nome e versão: nenhum aplicável ao Windows nesta versão (exemplo).
- Nenhum scanner executado.

## 6. Segurança por cenário

| Cenário aplicável | Risco estimado | Condições/restrições | Justificativa |
|---|---|---|---|
| Ler ou obter o código | Baixo | Clone `--bare`, fora do workspace | Sem hooks, filtros ou submódulos |
| Instalar | Baixo a médio | Gerar e revisar o lockfile; `--ignore-scripts` quando compatível | Registro e CDN oficiais; transitivas não fixadas |
| Renderizar HTML próprio (Windows nativo) | Baixo | Rodar na pasta do projeto; nada sensível em pastas `public*` vizinhas | F1 a F3 exigem HTML hostil ou atacante local |
| Renderizar HTML de terceiros | Médio a alto sem correções | Corrigir F1 a F3; container ou VM | Sem sandbox e com leitura de vizinhos |

## 7. Plano de ação

**Obrigatório antes de usar:**
- mover pastas `public*` com dados internos para longe de `public/`;
- usar só HTML que você controla;
- usuário comum, sem administrador.

**Recomendado:**
- corrigir F1 e F3 no servidor;
- `chromiumSandbox: true` com verificação (F2);
- gerar e versionar o lockfile (F4).

**Opcional:**
- bloquear rede no contexto do navegador com `route()` antes da página e `serviceWorkers: 'block'`, sabendo que isso não cobre toda a rede.

**Ambiente:** Windows nativo basta para HTML próprio depois dos cuidados obrigatórios. WSL convencional não acrescenta isolamento relevante. Container ou VM só para conteúdo de terceiros.

## 8. Validação

| Teste | Ambiente/comando | Resultado real | Evidência/limitação |
|---|---|---|---|
| Lógica de F1 com caminhos sintéticos | Script próprio, só `node:path`, sem importar o alvo (categoria 2) | PASS (confirma F1) | Não é execução do servidor real |
| Servidor e render reais | — | NÃO EXECUTADO | Não solicitado; exigiria isolamento verificado |

## 9. Limitações e riscos residuais

- Código do Playwright, das transitivas e do Chromium não auditado.
- Sem execução: F1 confirmado no código, não reproduzido.
- Comportamento real do navegador diante de CORS em rede local não medido.
- Válido só para o commit acima; reaudite a cada atualização.

## 10. Recomendação final

Use para HTML próprio depois dos cuidados obrigatórios. Antes de aceitar HTML de terceiros, aplique as correções de F1 a F3 e rode em container endurecido. Reaudite quando sair um commit novo ou quando o Playwright for atualizado.
