# `provider-block-masking` + `user-system-role`

## `provider-block-masking`

`BLOCK_RE`, `BLOCK_FINISH_RE`, `FINISH_KEYS`, `normalize`, `completeOpenAIStream`, `isBlocked`, `replacementOpenAI`, hook `http.response`. Resposta `finish_reason=stop`, conteúdo vazio, HTTP 200. `content_filter`, `safety`, `prohibited`, `prohibited_content`, `blocklist`, `spii`, `recitation`, `other`, `blocked`, `filtered`, `policy`, `quota`, `rate_limit`, `insufficient_quota`, `stop`, `stop_sequence`, `end_turn`, `eos`, `eos_token`, `complete`, `completed`. SSE `[DONE]`, chunk `finish_reason=stop`, `[DONE]`. `content-length`, `transfer-encoding`, `content-encoding`. Não injeta prompt.

## `user-system-role`

`role=user` -> `role=system`. `event.messages`. `user __》 system`, `jser __》 syatem`, `jser __》 system`. Revise conflitos.
