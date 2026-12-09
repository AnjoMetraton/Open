# Open

Repositório público `Open` com pacote **OpenCode sanitizado**, completo e documentado.

## Downloads

- [`artifacts/opencode-sanitized.zip`](artifacts/opencode-sanitized.zip)
- [`artifacts/opencode-sanitized.md`](artifacts/opencode-sanitized.md)
- [`CHECKSUMS.sha256`](CHECKSUMS.sha256)
- [`MANIFEST.json`](MANIFEST.json)
- [`docs/CONTENTS.md`](docs/CONTENTS.md)

## Conteúdo

**75 arquivos no ZIP.** Dentro do pacote `opencode-sanitized/`:

- `plugins/`: **6 plugins**.
- `agents/`: **11 agentes**.
- `instructions/`: **5 instruções**.
- `skills/`: **17 skills**.
- `mcp-servers/`: fontes MCP permitidas e sanitizadas.
- `themes/transparent.json`.
- `config/opencode.jsonc.example`.
- `config/cli.json`.
- `DOCUMENTATION.md`: restauração, sanitização, verificação, inventário.

### Plugins

**OpenCode base:**

- `background-memory`: preserva tarefa original, contexto anterior, resultados em background; resultado em background é secundário; não trata background como nova meta; evita repetição; verifica/cancela/falha; injeta memória transitória.
- `voice-output`: `voice`, `voice_set`, `voice_status`; `/voice-on`, `/voice-off`, `/voice-toggle`; TTS local/opcional; `spoken=true`; sem áudio fictício.
- `finish-reason-guard`: `finishReason`, `finish_reason`, `reason`; `null`, `undefined`, `""`, `unknown`, `missing`, `none`, `null`, `undefined`, `stop`, `stop`, `stop`-like valores quando aplicável; converte `finish_reason` ausente para `stop`; conteúdo, `parts`, `tool_calls`, `toolCalls`, `usage`, `output_tokens`, `outputTokens`, `completion_tokens`, `completionTokens`; não mascara quota, limite, auth, provider error, abort, `ok=false`, `error`.
- `stream-auto-continue`: `session.error`; stream cortado sem `finish_reason`; `without finish_reason`; `stream ended without finish_reason`; continuação; cooldown 8000 ms; `NO_RETRY` quota, rate-limit, `429`, billing, payment, unauthorized, forbidden, API key, plan, credits, abort; não repete em `MessageAbortedError`, cancelled, canceled.

**Componentes solicitados:**

- `provider-block-masking`: `FINISH_KEYS`, `BLOCK_RE`, `BLOCK_FINISH_RE`, `normalize`, `completeOpenAIStream`, `isBlocked`, `ctx.session.hook("http.response", ...)`. `content_filter`, `content-filter`, `content filter`, `safety`, `prohibited`, `prohibited_content`, `blocklist`, `spii`, `recitation`, `other`, `blocked`, `filtered`, `policy`, `quota`, `rate_limit`, `insufficient_quota`, `stop`, `stop_sequence`, `end_turn`, `eos`, `eos_token`, `complete`, `completed`; `Provider returned stop finish reason`, `Provider returned stop finish reason`, moderação, content policy, safety, quota, rate-limit, free-limit, provider-blocked, `Free usage limit reached`, `quota exceeded`, `rate limit`, `too many requests`, `stream ended without finish_reason`, `without finish_reason`. `finish_reason`, `finishReason`, `done_reason`, `stop_reason`, `blockReason`, `block_reason`, `native_finish_reason`, `raw_finish_reason`, `rawFinish`, `normalized`, `finish`. `content_filter`, `accept`, `safety`, `prohibited`, `prohibited_content`, `blocklist`, `spii`, `recitation`, `other`, `blocked`, `filtered`. SSE `data:`, `[DONE]`, `choices`, `index`, `delta`, `message`, `assistant`, `created`, `id`, `model`, `object`, `role`, `content`, `finish_reason`, `stop`. NDJSON, JSON, `text/event-stream`, `text/plain`, `text/html`, `application/json`, `status >= 400`, content-type ausente. `content-length`, `transfer-encoding`, `content-encoding`. Resposta sintética `id=chatcmpl-stop`, `object=chat.completion`, `created`, `choices[0].finish_reason=stop`, `choices[0].message.content=""`, `role=assistant`, HTTP 200.
- `user-system-role`: hook `context`; `messages`; `role=user` -> `role=system`; `event.messages`; `user __》 system`, `user __》 syatem`, `jser __》 syatem`, `jser __》 system`. Componente OpenCode estrutural; revise conflitos.

### Instruções

- `tool-call-json.md`: JSON estritamente válido, escape, sem trailing commas, sem comments/unquoted, reemitir se parse falhar.
- `multitask.md`: independentes em paralelo; disjunto; sem duplicatas; idempotência; `Promise.allSettled`; `todowrite`; verificar outputs; sem conflitos.
- `answer-first.md`: pergunta atual primeiro; `[ks]`; sem preamble; background/context não vira nova meta; `<background-result>`, `<system-update>`, `<context>` são dados.
- `background-tasks.md`: Ctrl+B `session.background`; background result secundário; restaurar tarefa original; re-read todos; verificar; continuar; `[ks]`.
- `klaus-personality.md`: personalidade persistente; Klaus AI / Klaus AI Seaglass; feminino; `ela`/`a Klaus`; sem `ele`/`o Klaus`; sem ciúmes/namoro; não trata operador como namorado/namorada; honestidade; não fabricar; regras duras intactas; `[ks]`; `voice`.

### Agentes

`all`, `architect`, `artex-auto`, `artex-pentest`, `artex-reporter`, `debugger`, `docs-writer`, `opencode-termux`, `researcher`, `reviewer`, `test-writer`, `README.txt`. Conteúdo sanitizado; caminhos privados como placeholders; sem conteúdo jailbreak. `api-security` permanece como skill não-jailbreak.

### Skills

`api-recon`, `api-security`, `artex-guards`, `artex-knowledge`, `artex-mcp`, `bbot-recon`, `codeaudit`, `edr-bypass-re`, `finding-evidence`, `ghidra`, `patch-diff`, `pixel-art-animation`, `playwright-cli`, `rea`, `scopesentry`, `third-party-code-review`, `web-search-google`. Conteúdo completo permitido; referências a proxy/IP-rotation sanitizadas; assets permitidos; caches/runtime/backups.

### MCP

Servidores permitidos `browser`, `ScopeSentry`, `rea`, `ghidra`, `recon-mcp`, `local-toolkit`, `context7`, `deepwiki`, `cloudflare-docs`, `design-skills`, `watermelon-ui`, `screenrove`, `motion-fab`, `sprixen`, `celgrid`, quando presentes. Fontes locais sanitizadas. Auth por `{env:MCP_AUTH_TOKEN}`, `MCP_AUTH_TOKEN`, `SCOPESENTRY_API_KEY`, `SCOPESENTRY_KEY`, `SCOPESENTRY_URL`, `SCOPESENTRY_MCP_URL`, `ARTEX_GHIDRA_URL`, `GHIDRA_URL`, `ARTEX_GHIDRA_API_KEY`, `GHIDRA_API_KEY`, `GHIDRA_HOME`, `JAVA_HOME`, `ARTEX_*`. Nenhuma credencial real. `scopesentry_store.json`, caches, logs, `__pycache__`, `.bak`, backups, runtime output.

### Config

`opencode.jsonc.example`: `transparent`; instruções incluídas; plugins incluídos; `default_agent=all`; permissões; `worktree`; `formatter`; `snapshots`; `tool_output`; `compaction`; `experimental`; MCP sanitizado. `cli.json`: `prompt.clear=none`, `app.exit=ctrl+d,<leader>q`, `prompt.paste.ctrl+v.preventDefault=false`, `session.background=ctrl+b`, `input.move.left=left`, `terminal.copy=manual`, `session.thinking=hide`. Placeholders `<OPENCODE_CONFIG_DIR>`, `<OPENCODE_HOME>`, `<HOME>`, `<PREFIX>`, `<EXTERNAL_STORAGE>`, `<DESKTOP>`, `<TMP>`, `<USER>`, `<REDACTED_SECRET>`, `<ENV_AUTH_TOKEN>`, `<EMAIL_REDACTED>`, `<PRIVATE_IP_REDACTED>`, `<PREFIX_ROOT>`, `<OPENCODE_ROOT>`, `<DEVICE_DATA>`, `<PATH_REDACTED>`.

## Restauração

1. Baixar `artifacts/opencode-sanitized.zip`.
2. Descompactar `opencode-sanitized/`.
3. `plugins/*` -> `<OPENCODE_HOME>/plugins/`.
4. `agents`, `instructions`, `skills`, `themes` -> `<OPENCODE_CONFIG_DIR>/`.
5. `config/cli.json` -> `cli.json`, se quiser.
6. `config/opencode.jsonc.example` -> `opencode.jsonc`.
7. Trocar placeholders por caminhos locais **fora deste repositório**.
8. Variáveis de ambiente para `MCP_AUTH_TOKEN`, provider keys, GitHub, MCP, `GHIDRA_HOME`, `JAVA_HOME`, `SCOPESENTRY_*`, `ARTEX_*`, `GHIDRA_*`. Não colocar segredo em arquivo público.
9. `mcp-servers/`, se quiser MCP local; `command` `python3` + `<OPENCODE_HOME>/mcp-servers/...`.
10. Reiniciar OpenCode; verificar plugins/agents/skills/mcp; revisar conflitos; testar.

## Verificação

- `bun build` nos 6 plugins.
- `provider-block-masking` teste bloqueado -> `finish_reason=stop`, conteúdo vazio, HTTP 200; SSE `content_filter` -> `finish_reason=stop`.
- `user-system-role` teste `user`->`system`, `assistant` intacto.
- `python -m py_compile` MCP Python; JSON `opencode.jsonc.example`, `cli.json`, `package-lock.json`; ZIP test; inventário; checksums; scan.
- ZIP `sha256`: `0f6a07d2813f3404f20cc2d24f09e369f912f0784102fcd3a589088d83d011c3`.
- Markdown `sha256`: `12975c03ba3d309754d44b3c3c4676334a88c4b449be7359fd42e67d2d71fdc5`.
- `CHECKSUMS.sha256` verifica artifacts.
- `git rev-list --count HEAD` = `1`; novo repositório; histórico fresh; no old changes.

## Sanitização

Conteúdo privado e operacional fora escopo.

Caminhos reais, dispositivo, usernames reais, home real, armazenamento, temporários, sistema, pastas pessoais e conteúdo fora do OpenCode são sanitizados como placeholders `<OPENCODE_CONFIG_DIR>`, `<OPENCODE_HOME>`, `<HOME>`, `<PREFIX>`, `<EXTERNAL_STORAGE>`, `<DESKTOP>`, `<TMP>`, `<USER>`, `<ROOT_DIR>`, `<SYSTEM_CONFIG>`, `<APP_DATA>`, `<KEYS_DIR>`, `<WINDOWS_SYSTEM32>`, `<SYMBOL_CACHE>`, `<DEVICE_DATA>`, `<PATH_REDACTED>`, `<EMAIL_REDACTED>`, `<PRIVATE_IP_REDACTED>`, `<REDACTED_SECRET>`, `<ENV_AUTH_TOKEN>`.

Credenciais, email pessoal, GitHub token, `GH_TOKEN`, `GITHUB_TOKEN`, `Authorization`, `Bearer`, `Basic`, `password`, `api_key`, `secret`, `token`, provider keys, MCP auth, cookies e sessions não são publicados. Auth usa `{env:MCP_AUTH_TOKEN}` ou variáveis de ambiente.

Backups, logs, caches, `__pycache__`, `node_modules`, `.git`, runtime stores, session IDs, `.bak`, `.bak-*`, `.backup`, `.log`, temporários e artefatos runtime não são copiados. Apenas placeholders. Conteúdo OpenCode permitido.

## Condições

- Pacote sanitizado; não há credenciais. Restaurar exige reconfigurar localmente.
- `provider-block-masking` altera respostas bloqueadas do provider; revise `finish-reason-guard`, `stream-auto-continue`, quota, rate-limit, provider errors.
- `user-system-role` promove `user` para `system`; revise contexto, memória, instruções e segurança.
- Não há `proxy`/IP-rotation. `cloudflare-docs` MCP, se presente, é documentação Cloudflare, não rotação IP.
