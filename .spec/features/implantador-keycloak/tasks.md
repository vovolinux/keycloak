<!-- onp-spec:documentation-contract=v1 -->

# Tasks: Implantador keycloak

> feature: implantador-keycloak

<!--
  Como ler este arquivo (o formato é verificado por `onp-spec audit`):
  - T-xxx = tarefa (código de rastreio, único no projeto inteiro).
  - Toda tarefa referencia em `Refs:` pelo menos uma história de usuário
    (US-xxx) ou critério de aceite (AC-xxx).
  - Toda tarefa lista os arquivos que cria/altera em `Arquivos:` — capriche:
    é o que decide o que `onp-spec plano` roda em PARALELO (arquivos
    disjuntos) e o que roda em sequência.
  - Campos opcionais por tarefa, usados pelo plano de execução:
    `- Modelo: claude-sonnet-5` e `- Esforço: alto` (baixo|medio|alto|xalto|max).
  - Uma tarefa só pode virar [concluida] quando os critérios de aceite dela
    tiverem prova PASS registrada por `onp-spec verify`.
  Status: pendente | em-andamento | concluida
    (atalho: `onp-spec tarefa <feature> <T-xxx> <status>`)
-->

## T-001 — Fundação do projeto e gate pytest+TAP [pendente]

- Refs: US-001
- Arquivos: pyproject.toml, requirements.in, requirements.lock, requirements-dev.in, requirements-dev.lock, src/keycloak_implantador/__init__.py, src/keycloak_implantador/provedores/__init__.py, src/keycloak_implantador/ops/__init__.py, tests/conftest.py, tests/test_piloto_tap.py, tests/test_spec_implantador_keycloak.py, scripts/dev/rodar-testes.mjs, onpspec.config.json, .gitignore, LICENSE
- Modelo: opus
- Esforço: alto
- Notas:
  - Pacote `keycloak_implantador`, com Python ≥ 3.11 ([ADR D-01](adr.md#d-01-linguagem-e-bibliotecas)).
  - Travamento com hash (pip-tools `--generate-hashes`); a instalação usa `--require-hashes`.
  - Teste-piloto: provar que a tag `@spec:AC-xxx` chega ao título TAP lido pelo `verify`, por id de
    parametrização ou hook no `conftest`. Registrar o mecanismo escolhido.
  - `scripts/dev/rodar-testes.mjs` é o disparador portátil do gate. No Windows, chama o pytest no
    WSL; no Linux, chama direto. O `onpspec.config.json` passa a usar esse disparador, com
    `testGlobs`/`srcGlobs` da nova estrutura.
  - Dividir o arquivo gerado pelo `scaffold` em esqueletos por tarefa, um arquivo de teste por
    tarefa, conforme o `Arquivos:` de cada uma.
  - No WSL, instalar `python3-venv` e Docker Engine **só com confirmação do cliente** (resposta 47).
  - LICENSE MIT (resposta 46).

## T-002 — Scripts de entrada, menu e install [pendente]

- Refs: US-001, AC-001, AC-002, AC-003
- Arquivos: keycloak-implantador, keycloak-implantador.ps1, keycloak-implantador.cmd, src/keycloak_implantador/__main__.py, src/keycloak_implantador/menu.py, src/keycloak_implantador/prereqs.py, tests/unit/test_entradas.py, tests/unit/test_prereqs.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende da T-001.
  - Planos de instalação: winget (Windows), apt e dnf (Linux), sempre com confirmação.
  - O `.cmd` chama o `.ps1` com `-ExecutionPolicy Bypass` só para o processo.
  - Menu numerado sem flags ([TDD §5.5](design.md#55-contratos-dos-comandos-todos-sem-flags-todos-guiados)).

## T-003 — Modelo da implantação, validações e geração de senhas [pendente]

- Refs: US-002, AC-005, AC-006, AC-007
- Arquivos: src/keycloak_implantador/modelo.py, src/keycloak_implantador/validacao.py, src/keycloak_implantador/segredos.py, tests/unit/test_modelo.py, tests/unit/test_validacao.py, tests/unit/test_segredos.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende da T-001.
  - Esquema do `.env` com separador `__` e slugs ([TDD §5.4](design.md#54-modelo-de-dados-do-env-um-arquivo-por-ambiente)).
  - Ida e volta modelo ↔ `.env` sem perda.
  - Senhas de 32 caracteres compatíveis com GitLab masked.

## T-004 — Questionário por ambiente e guia do Google [pendente]

- Refs: US-002, AC-004, AC-008, AC-009
- Arquivos: src/keycloak_implantador/questionario.py, src/keycloak_implantador/google.py, tests/unit/test_questionario.py, tests/unit/test_google.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende da T-003.
  - Perguntas de Dev e depois de Prod, todas separadas (resposta 17).
  - O questionário pergunta a porta local e o e-mail ACME (ASM-003) e o modo de proxy existente
    (ASM-005), ambos confirmados em 2026-12-16.

## T-005 — Resolução e fixação das versões [pendente]

- Refs: US-003, AC-013
- Arquivos: src/keycloak_implantador/versoes.py, src/keycloak_implantador/dados/versoes_testadas.json, tests/unit/test_versoes.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende da T-001.
  - Keycloak mais recente com imagem exata do config-cli (`a.b.c-x.y.z`), recuando quando preciso
    (resposta 43).
  - PostgreSQL testado pelo Keycloak (constante em `versoes_testadas.json`, hoje 18).
  - Caddy na tag estável (ASM-006).
  - HTTP simulado nos testes.

## T-006 — Gerador do repositório base [pendente]

- Refs: US-003, AC-010, AC-011, AC-012, AC-014
- Arquivos: src/keycloak_implantador/gerador.py, src/keycloak_implantador/templates/repo/README.md.j2, src/keycloak_implantador/templates/repo/gitignore.j2, src/keycloak_implantador/templates/repo/LICENSE.j2, src/keycloak_implantador/templates/repo/env.j2, src/keycloak_implantador/templates/repo/env-example.j2, src/keycloak_implantador/templates/repo/versoes.env.j2, src/keycloak_implantador/templates/repo/entradas/keycloak-implantador.j2, src/keycloak_implantador/templates/repo/entradas/keycloak-implantador.ps1.j2, src/keycloak_implantador/templates/repo/entradas/keycloak-implantador.cmd.j2, tests/unit/test_gerador.py, tests/unit/test_env_example.py, tests/unit/test_gitignore.py, tests/unit/test_sem_ia.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende das T-003 e T-005.
  - Copia o pacote `ops/` (T-012) para o repo gerado.
  - `git init` com branches `main` e `dev`; recusa destino não vazio.
  - Testes de princípio: P-003 em `test_gitignore.py`, P-004 em `test_sem_ia.py`.

## T-007 — Keycloak, proxy, renderizador de realms e admin permanente [pendente]

- Refs: US-004, US-005, AC-015, AC-018, AC-019, AC-020, AC-021
- Arquivos: src/keycloak_implantador/templates/repo/deploy/compose.yml.j2, src/keycloak_implantador/templates/repo/deploy/compose.caddy.yml.j2, src/keycloak_implantador/templates/repo/deploy/Caddyfile.j2, src/keycloak_implantador/templates/repo/deploy/keycloak/Dockerfile.j2, src/keycloak_implantador/templates/repo/deploy/renderizador/renderizar_realms.py, src/keycloak_implantador/templates/repo/deploy/proxy-existente/nginx.conf.exemplo.j2, src/keycloak_implantador/templates/repo/server/admin-permanente.sh, tests/unit/test_renderizador.py, tests/unit/test_compose.py, tests/unit/test_proxy.py
- Modelo: opus
- Esforço: alto
- Notas:
  - Depende da T-006.
  - Fluxos `navegador-google` e `primeiro-login-pre-cadastrado` ([ADR D-05](adr.md#d-05-login-só-google-para-pré-cadastrados)).
  - Renderizador só com biblioteca padrão; JSON sem segredos (`$(env:...)`).
  - Domínio público só com `/realms/` e `/resources/`.
  - Se o AC-016/AC-017 falhar na T-013, **parar e voltar ao cliente**, sem afrouxar o fluxo.

## T-008 — Scripts de servidor, deploy e webhook de Dev [pendente]

- Refs: US-008, US-009, AC-030, AC-031, AC-033, AC-034, AC-035, AC-036
- Arquivos: src/keycloak_implantador/templates/repo/server/deploy.sh, src/keycloak_implantador/templates/repo/server/entrada-deploy.sh, src/keycloak_implantador/templates/repo/server/backup.sh, src/keycloak_implantador/templates/repo/server/restaurar.sh, src/keycloak_implantador/templates/repo/server/webhook/hooks.json.j2, src/keycloak_implantador/templates/repo/server/webhook/keycloak-implantador-webhook.service.j2, tests/shell/test_deploy.py, tests/shell/test_entrada_deploy.py, tests/shell/test_webhook_regras.py
- Modelo: opus
- Esforço: alto
- Notas:
  - Depende da T-006.
  - Deploy conforme o [TDD §5.6](design.md#56-deploy-no-servidor-serverdeploysh-ambiente-sha): lock,
    backup na troca de versão em Prod, Dev derruba e recria, Prod recria o que mudou.
  - Comando forçado com sha validado.
  - Filtro de segredos nos logs.

## T-009 — Preparação dos servidores por SSH [pendente]

- Refs: US-006, AC-022, AC-023, AC-024, AC-025, AC-026
- Arquivos: src/keycloak_implantador/chaves.py, src/keycloak_implantador/remoto.py, src/keycloak_implantador/dns.py, tests/unit/test_chaves.py, tests/unit/test_remoto.py, tests/unit/test_dns.py
- Modelo: opus
- Esforço: alto
- Notas:
  - Depende das T-006 e T-008 (envia `bin/entrada-deploy.sh` e a unit do webhook).
  - Docker pelo repositório oficial (Debian, Ubuntu, família RHEL).
  - Firewall ufw/firewalld com confirmação.
  - Usuário de serviço e diretório (ASM-008).
  - Webhook por pacote ou binário com checksum (ASM-006).

## T-010 — create-repo no GitHub e pipeline do GitHub Actions [pendente]

- Refs: US-007, US-009, AC-027, AC-032
- Arquivos: src/keycloak_implantador/provedores/github.py, src/keycloak_implantador/templates/repo/ci/github/keycloak.yml.j2, tests/contrato/test_github.py, tests/unit/test_ci_github.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende da T-006.
  - github.com e Enterprise Server (URL base).
  - Secrets via PyGithub (sealed box).
  - Proteção de branch: tentar; se o plano recusar, avisar e seguir.
  - Repositório privado com branch padrão `dev` (ASM-001).

## T-011 — create-repo no GitLab e pipeline do GitLab CI [pendente]

- Refs: US-007, US-009, AC-028, AC-032
- Arquivos: src/keycloak_implantador/provedores/gitlab.py, src/keycloak_implantador/templates/repo/ci/gitlab/gitlab-ci.yml.j2, tests/contrato/test_gitlab.py, tests/unit/test_ci_gitlab.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende da T-006.
  - gitlab.com e self-hosted.
  - Variáveis masked e protected (a chave SSH vai em base64 para caber na máscara).
  - Webhook com `push_events_branch_filter=dev`.
  - Aprovação obrigatória: tentar; se o plano recusar, avisar e seguir.

## T-012 — Menu de operação do repositório gerado [pendente]

- Refs: US-010, AC-037, AC-038, AC-039, AC-040, AC-041, AC-042, AC-043
- Arquivos: src/keycloak_implantador/ops/menu.py, src/keycloak_implantador/ops/editar.py, src/keycloak_implantador/ops/recuperar_env.py, src/keycloak_implantador/ops/nova_feature.py, src/keycloak_implantador/ops/atualizar_versao.py, src/keycloak_implantador/ops/backup.py, src/keycloak_implantador/ops/rotacionar.py, src/keycloak_implantador/ops/remover.py, tests/unit/test_ops_editar.py, tests/unit/test_ops_git.py, tests/unit/test_ops_backup.py, tests/unit/test_ops_rotacionar.py, tests/unit/test_ops_remover.py
- Modelo: opus
- Esforço: alto
- Notas:
  - Depende das T-007, T-008, T-010 e T-011.
  - Pessoa retirada vai para `PESSOAS_DESABILITADAS` (resposta 51).
  - Restore e remoção com confirmação digitada.
  - Tokens pedidos a cada uso (ASM-007).

## T-013 — Testes de integração com Docker [pendente]

- Refs: US-004, US-005, US-006, US-008, AC-001, AC-003, AC-015, AC-016, AC-017, AC-018, AC-019, AC-020, AC-021, AC-025, AC-030, AC-031, AC-038, AC-039, AC-040, AC-041
- Arquivos: tests/integracao/conftest.py, tests/integracao/test_realm_google.py, tests/integracao/test_admin_console.py, tests/integracao/test_preparar_servidor.py, tests/integracao/test_webhook_dev.py, tests/integracao/test_operacoes.py, tests/integracao/test_entradas_instalacao.py, tests/integracao/fixtures/provedor-falso-realm.json, tests/integracao/fixtures/sshd/Dockerfile
- Modelo: opus
- Esforço: alto
- Notas:
  - Depende das T-007, T-008, T-009 e T-012, e do Docker no WSL (T-001).
  - Provedor OIDC falso: segundo realm do Keycloak, trocando só o tipo do provedor
    ([ADR D-12](adr.md#d-12-testes)).
  - Caddy com `tls internal`.
  - sshd em container.

## T-014 — READMEs, resumo de integração e princípios finais [pendente]

- Refs: US-011, AC-009, AC-029, AC-044, AC-045
- Arquivos: README.md, src/keycloak_implantador/status.py, tests/unit/test_readme.py, tests/unit/test_status.py, tests/unit/test_sem_flags.py, tests/unit/test_tokens.py, tests/unit/test_segredos_em_log.py
- Modelo: sonnet
- Esforço: medio
- Notas:
  - Depende de todas as anteriores.
  - Testes de princípio: P-005 em `test_segredos_em_log.py`, P-006 em `test_sem_flags.py`.
  - Ao final, entregar ao cliente as instruções da validação manual do login Google real (Q-001).

## Documentos relacionados

[PRD](prd.md) · [ADR](adr.md) · [TDD](design.md) · [Spec](spec.md) · [Pesquisa](research.md)
