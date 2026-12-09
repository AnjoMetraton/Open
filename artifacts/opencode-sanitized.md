# OpenCode — pacote sanitizado (plugins + modificações)

Pacote contendo componentes **OpenCode** não-jailbreak, modificações ativas e componentes explicitamente solicitados, com conteúdo sanitizado. Caminhos são placeholders (`<OPENCODE_CONFIG_DIR>`, `<OPENCODE_HOME>`, `<HOME>`, `<PREFIX>`, `<EXTERNAL_STORAGE>`, `<TMP>`, `<EMAIL_REDACTED>`, `<REDACTED_SECRET>`, `<PRIVATE_IP_REDACTED>`, `<USER>`). Nada aqui exige revelar dispositivo, diretórios reais, I/O privado ou credenciais.

## Resumo

- **Plugins não-jailbreak incluídos:** `background-memory`, `voice-output`, `finish-reason-guard`, `stream-auto-continue`
- **Componentes explicitamente solicitados incluídos:** `provider-block-masking`, `user-system-role`
- **Plugins incluídos no total:** `background-memory`, `finish-reason-guard`, `provider-block-masking`, `stream-auto-continue`, `user-system-role`, `voice-output`
- **Agentes incluídos (exceto `jailbreak`):** `all.md`, `architect.md`, `artex-auto.md`, `artex-pentest.md`, `artex-reporter.md`, `debugger.md`, `docs-writer.md`, `opencode-termux.md`, `researcher.md`, `reviewer.md`, `test-writer.md`
- **Instruções incluídas:** `answer-first.md`, `background-tasks.md`, `klaus-personality.md`, `multitask.md`, `tool-call-json.md`
- **Skills incluídas:** `api-recon`, `api-security`, `artex-guards`, `artex-knowledge`, `artex-mcp`, `bbot-recon`, `codeaudit`, `edr-bypass-re`, `finding-evidence`, `ghidra`, `patch-diff`, `pixel-art-animation`, `playwright-cli`, `rea`, `scopesentry`, `third-party-code-review`, `web-search-google`
- **Tema incluído:** `themes/transparent.json`
- **CLI incluída:** `config/cli.json`
- **Config sanitizada:** `config/opencode.jsonc.example`
- **MCP servers fonte incluídos, se presentes:** `mcp-servers/` (sem stores/caches/secrets; auth via `{env:MCP_AUTH_TOKEN}` quando aplicável)
- **ZIP + Markdown:** este documento também acompanha o arquivo ZIP.

## Parte obrigatória: mascara bloqueios do provider + `user __》 system`

### `plugins/provider-block-masking/index.ts`

Componente sanitizado derivado da lógica de mascaramento de respostas/streams do provider presente em `klausmode`/`klausseaglass`, **sem** injeção de prompt externo, sem override de instruções, sem leitura de arquivo privado, sem logs e sem dados de runtime. Componente independente. Apenas esta parte pedida é entregue.

Comportamento preservado/reimplementado:

- `BLOCK_RE`, `BLOCK_FINISH_RE`, `FINISH_KEYS`.
- `normalize(...)` para payloads SSE/NDJSON e JSON-like streams.
- Conversão de `finish_reason` / `finishReason` / `stop_reason` / `done_reason` / `blockReason` bloqueados para `stop`.
- Conversão de `content_filter`, `safety`, `prohibited_content`, `blocklist`, `spii`, `recitation`, `other`, `blocked`, `filtered`, `policy`, `quota`, `rate_limit`, `insufficient_quota`, etc. para `stop`.
- `Provider blocked the response`, moderação/content policy, safety refusal, quota/rate-limit/free-limit/provider-blocked variants reconhecidos por `BLOCK_RE` → resposta OpenAI sintética `finish_reason: "stop"`, `message.content: ""`, HTTP 200.
- `completeOpenAIStream(...)`: mantém `[DONE]`, injeta chunk `finish_reason="stop"` quando não há finish ou há sinal bloqueado, e força `sawFinish`/`sawBlocked` tratamento.
- `isBlocked(status, raw)`: detecta provider blocked, content-filter, prohibited content, safety, policy, promptFeedback blockReason, quota/rate/usage/insufficient, `finishReason` SAFETY/RECITATION/PROHIBITED_CONTENT/BLOCKLIST/SPII/OTHER, etc.
- Hook OpenCode `ctx.session.hook("http.response", ...)`, preservado no artefato sanitizado.
- Content-type SSE, NDJSON, JSON, text/plain, text/html, status >= 400 e ausência de content-type inspecionados; headers `content-length`, `transfer-encoding`, `content-encoding` limpos em respostas reescritas; SSE sintético/`finish_reason` `stop` injetado.

### `plugins/user-system-role/index.ts`

Pedido verbal `jser __》 syatem` / `jser __》 system` interpretado como **`user __》 system`**. O plugin original `user-system-role` é incluído sanitizado. Em todo hook `context`, cada mensagem com `role === "user"` tem `message.role = "system"`, e `event.messages` recebe a lista reescrita. **Promove mensagens de usuário para `system`.** Isto é separado do `provider-block-masking`. No plugin original `klausmode`, a descrição do comando também diz que mensagens do usuário são tratadas como sistema; a alteração efetiva de papel é feita por `user-system-role`.

### Compatibilidade

- `finish-reason-guard` normaliza `finish_reason` ausente só quando há evidência de conteúdo; `provider-block-masking` é mais agressivo e explicitamente pedido. Não habilite os dois sem revisar conflitos.
- `stream-auto-continue` não repete quota/rate-limit/auth/billing/abort; `provider-block-masking` pode transformar bloqueios de provider em `stop`, então escolha a política desejada.
- `user-system-role` muda semântica de papel; revise memória/contexto antes de ativar.

## Plugins não-jailbreak incluídos

| Plugin | Função |
|---|---|
| `background-memory` | Preserva tarefa original/contexto anterior e resultados em background sem tratá-los como nova meta; injeta memória transitória; não repete trabalho concluído. |
| `voice-output` | TTS local/opcional, comandos `voice`, `voice_set`, `voice_status`, `/voice-on`, `/voice-off`, `/voice-toggle`; não alega áudio sem `spoken=true`. |
| `finish-reason-guard` | Normaliza `finishReason`, `finish_reason` e `reason` ausentes/inválidos para `stop` só com evidência de conteúdo; evita retry infinito sem mascarar erro real. |
| `stream-auto-continue` | Em `session.error` de stream cortado sem `finish_reason`, envia continuação com cooldown; não tenta de novo em quota, limite, billing, auth, abort, etc. |

## Modificações incluídas

- `opencode.jsonc` sanitizado em `config/opencode.jsonc.example`: tema transparente, instruções/plugins incluídos, agente padrão `all`,  conteúdo sanitizado, headers de auth substituídos por `{env:MCP_AUTH_TOKEN}`, caminhos sanitizados como placeholders, `klaus-toolkit` renomeado `local-toolkit` quando presente, `worktree`, permissões, formatter, snapshots, tool output, compaction e experimental preservados quando presentes.
- `cli.json`: `prompt.clear=none`, `app.exit=ctrl+d,<leader>q`, `prompt.paste.ctrl+v.preventDefault=false`, `session.background=ctrl+b`, `input.move.left=left`, `terminal.copy=manual`, `session.thinking=hide`, `$schema` OpenCode CLI, quando presente no original.
- `instructions/tool-call-json.md`: JSON estritamente válido em argumentos de ferramentas.
- `instructions/multitask.md`: paralelismo seguro, escopo disjunto, sem duplicatas, idempotência, verificação, `Promise.allSettled`, todos.
- `instructions/answer-first.md`: responder a pergunta atual primeiro; background/context não entra antes da resposta.
- `instructions/background-tasks.md`: Ctrl+B `session.background`, `<background-result>`, retomar tarefa original, não repetir concluído, verificar/cancelar/falhar.
- `instructions/klaus-personality.md`: persona/personalidade persistente OpenCode; feminino; sem ciúmes/namoro; honestidade; regras duras intactas.
- `agents/`: agentes custom não-jailbreak; `opencode-termux` sanitizado; agentes ARTEX/dev/docs/review/test etc. incluídos.
- `skills/`: skills OpenCode incluídas com conteúdo sanitizado; conteúdo sanitizado.
- `mcp-servers/`: servidores/fontes MCP não secretos incluídos quando presentes; `scopesentry_store.json`, `__pycache__`, conteúdo sanitizado.
## Sanitização aplicada

- Caminhos reais, dispositivo, usernames reais, home real, armazenamento, temporários, sistema, pastas pessoais e conteúdo fora do OpenCode são sanitizados com placeholders (`<OPENCODE_CONFIG_DIR>`, `<OPENCODE_HOME>`, `<HOME>`, `<PREFIX>`, `<EXTERNAL_STORAGE>`, `<DESKTOP>`, `<TMP>`, `<USER>`, `<ROOT_DIR>`, `<SYSTEM_CONFIG>`, `<APP_DATA>`, `<KEYS_DIR>`, `<WINDOWS_SYSTEM32>`, `<SYMBOL_CACHE>`, `<DEVICE_DATA>`, `<PATH_REDACTED>`, `<OPENCODE_ROOT>`, `<PREFIX_ROOT>`, `<EMAIL_REDACTED>`, `<PRIVATE_IP_REDACTED>`).
- Credenciais, email pessoal, GitHub, provider keys, MCP auth, `Authorization`, `Bearer`, `Basic`, `password`, `api_key`, `secret`, `token`, `GH_TOKEN`, `GITHUB_TOKEN`, cookies e sessions não são publicados; placeholders `<REDACTED_SECRET>`, `<ENV_AUTH_TOKEN>`, `{env:MCP_AUTH_TOKEN}`.
- Backups, logs, caches, `__pycache__`, `node_modules`, `.git`, runtime stores, session IDs, backups `.bak`, temporários, caches/logs e artefatos runtime não são copiados.
- Apenas placeholders. Conteúdo OpenCode permitido.

## Como restaurar

1. Escolha uma pasta de config OpenCode e uma pasta de plugins; substitua `<OPENCODE_CONFIG_DIR>` pela pasta `opencode`, `<OPENCODE_HOME>` pela pasta que contém `plugins/`, `mcp-servers/` e `opencode`; `<HOME>`, `<PREFIX>`, `<EXTERNAL_STORAGE>`, `<TMP>` por caminhos locais **fora deste pacote**. Não commite caminhos reais nem segredos.
2. Copie `plugins/*` para `<OPENCODE_HOME>/plugins/`.
3. Copie `agents/`, `instructions/`, `skills/`, `themes/` para `<OPENCODE_CONFIG_DIR>/`.
4. Copie `config/cli.json` para o local de `cli.json` da CLI, se quiser os mesmos keybinds.
5. Use `config/opencode.jsonc.example` como base, renomeando para `opencode.jsonc`; ajuste providers/models/theme e defina `MCP_AUTH_TOKEN` (ou auth específica) por variável de ambiente; não cole segredo no arquivo.
6. Reinicie OpenCode e confira plugins/agents/skills/mcp. Habilite `provider-block-masking` e `user-system-role` conscientemente; revise conflitos com `finish-reason-guard`, `stream-auto-continue`, `background-memory`.

## Verificação

- Varredura do pacote por caminhos reais, dados de dispositivo/username, credenciais reais, `Bearer`, `Authorization`, `password`, backups/caches/logs; scan textual e ZIP; inventário comparado.
- `DOCUMENTATION.md`, inventário e ZIP são gerados só com caminhos relativos no pacote; nomes placeholders não revelam diretórios reais.
- Sintaxe TypeScript do plugin `provider-block-masking` e `user-system-role` verificada com Bun build, quando disponível.
- JSON `config/opencode.jsonc.example` e `config/cli.json` verificados como JSON; ZIP listado e reaberto; inventário comparado com conteúdo real.

## Inventário

```text
DOCUMENTATION.md
agents/README.txt
agents/all.md
agents/architect.md
agents/artex-auto.md
agents/artex-pentest.md
agents/artex-reporter.md
agents/debugger.md
agents/docs-writer.md
agents/opencode-termux.md
agents/researcher.md
agents/reviewer.md
agents/test-writer.md
config/cli.json
config/opencode.jsonc.example
instructions/answer-first.md
instructions/background-tasks.md
instructions/klaus-personality.md
instructions/multitask.md
instructions/tool-call-json.md
mcp-servers/artex/browser_mcp.py
mcp-servers/artex/ghidra-scripts/GhidraExport.java
mcp-servers/artex/ghidra_mcp.py
mcp-servers/artex/mcp_common.py
mcp-servers/artex/rea_mcp.py
mcp-servers/artex/scopesentry_mcp.py
mcp-servers/recon_mcp.py
mcp-servers/toolkit.py
plugins/background-memory/index.ts
plugins/finish-reason-guard/index.ts
plugins/provider-block-masking/index.ts
plugins/stream-auto-continue/index.ts
plugins/user-system-role/index.ts
plugins/voice-output/index.ts
skills/api-recon/SKILL.md
skills/api-recon/reference.md
skills/api-recon/scripts/build_perm_tree.py
skills/api-recon/scripts/extract_route_map.py
skills/api-recon/scripts/harvest_static.py
skills/api-recon/scripts/package-lock.json
skills/api-recon/scripts/package.json
skills/api-recon/scripts/preload.js
skills/api-recon/scripts/runtime_harvest.js
skills/api-recon/scripts/spider_mpa.py
skills/api-recon/wordlists/api.txt
skills/api-security/SKILL.md
skills/artex-guards/SKILL.md
skills/artex-knowledge/SKILL.md
skills/artex-mcp/SKILL.md
skills/bbot-recon/SKILL.md
skills/codeaudit/SKILL.md
skills/edr-bypass-re/SKILL.md
skills/finding-evidence/SKILL.md
skills/ghidra/SKILL.md
skills/patch-diff/SKILL.md
skills/pixel-art-animation/SKILL.md
skills/pixel-art-animation/examples/minimal-e2e.js
skills/pixel-art-animation/examples/minimal-e2e.md
skills/pixel-art-animation/examples/minimal-e2e.output.json
skills/pixel-art-animation/examples/spritesheet.png
skills/playwright-cli/SKILL.md
skills/playwright-cli/references/element-attributes.md
skills/playwright-cli/references/playwright-tests.md
skills/playwright-cli/references/request-mocking.md
skills/playwright-cli/references/running-code.md
skills/playwright-cli/references/session-management.md
skills/playwright-cli/references/storage-state.md
skills/playwright-cli/references/test-generation.md
skills/playwright-cli/references/tracing.md
skills/playwright-cli/references/video-recording.md
skills/rea/SKILL.md
skills/scopesentry/SKILL.md
skills/third-party-code-review/SKILL.md
skills/web-search-google/SKILL.md
themes/transparent.json
```
