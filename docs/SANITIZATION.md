# Sanitização

Conteúdo OpenCode permitido.

Caminhos reais, dispositivo, usernames reais, home real, armazenamento, temporários, sistema, pastas pessoais, `/storage`, `/data`, `/home`, `/Users`, `/root`, `/tmp`, `/etc`, `/mnt`, `/sdcard`, `C:`, `~`, `$HOME`, `$PREFIX`, `com.termux`, `/storage/emulated/0`, `/Desktop`, `/desktop`, `/storage/emulated`, `~/Desktop`, `C:\`, `C:/`, `email pessoal`, `GH_TOKEN`, `GITHUB_TOKEN`, `Authorization`, `Bearer`, `Basic`, `password`, `api_key`, `secret`, `token`, provider keys, MCP auth, cookies, sessions, backups, caches, logs, runtime stores, `__pycache__`, `node_modules`, `.git`, session IDs e arquivos fora OpenCode são convertidos em placeholders ou não são copiados.

Apenas placeholders `<OPENCODE_CONFIG_DIR>`, `<OPENCODE_HOME>`, `<HOME>`, `<PREFIX>`, `<EXTERNAL_STORAGE>`, `<DESKTOP>`, `<TMP>`, `<USER>`, `<REDACTED_SECRET>`, `<ENV_AUTH_TOKEN>`, `{env:MCP_AUTH_TOKEN}`, `<EMAIL_REDACTED>`, `<PRIVATE_IP_REDACTED>`. Conteúdo OpenCode permitido.
