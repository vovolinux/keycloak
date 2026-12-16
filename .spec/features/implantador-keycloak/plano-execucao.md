# Plano de execução: implantador-keycloak

Harness: **claude** · modo: **paralelo** · execução: keycloak-implantador-keycloak-mxqgwvxr-fef6d4fe

Use o plano/tarefas, perguntas, agentes, timers e notificações NATIVOS disponíveis nesta sessão.
Confirme a seleção de tarefas e o custo quando ainda não autorizados. Modelos são resolvidos no catálogo atual do harness; nenhum nome é presumido.

| faixa | tarefa | modelo solicitado | esforço | arquivos |
|---|---|---|---|---|
| faixa-1 | T-001 — Fundação do projeto e gate pytest+TAP | padrão disponível do harness | medium | pyproject.toml, requirements.in, requirements.lock, requirements-dev.in, requirements-dev.lock, src/keycloak_implantador/__init__.py, src/keycloak_implantador/provedores/__init__.py, src/keycloak_implantador/ops/__init__.py, tests/conftest.py, tests/test_piloto_tap.py, tests/test_spec_implantador_keycloak.py, scripts/dev/rodar-testes.mjs, onpspec.config.json, .gitignore, LICENSE |
| faixa-2 | T-002 — Scripts de entrada, menu e install | padrão disponível do harness | medium | keycloak-implantador, keycloak-implantador.ps1, keycloak-implantador.cmd, src/keycloak_implantador/__main__.py, src/keycloak_implantador/menu.py, src/keycloak_implantador/prereqs.py, tests/unit/test_entradas.py, tests/unit/test_prereqs.py |
| faixa-3 | T-003 — Modelo da implantação, validações e geração de senhas | padrão disponível do harness | medium | src/keycloak_implantador/modelo.py, src/keycloak_implantador/validacao.py, src/keycloak_implantador/segredos.py, tests/unit/test_modelo.py, tests/unit/test_validacao.py, tests/unit/test_segredos.py |
| faixa-4 | T-004 — Questionário por ambiente e guia do Google | padrão disponível do harness | medium | src/keycloak_implantador/questionario.py, src/keycloak_implantador/google.py, tests/unit/test_questionario.py, tests/unit/test_google.py |
| faixa-5 | T-005 — Resolução e fixação das versões | padrão disponível do harness | medium | src/keycloak_implantador/versoes.py, src/keycloak_implantador/dados/versoes_testadas.json, tests/unit/test_versoes.py |
| faixa-6 | T-006 — Gerador do repositório base | padrão disponível do harness | medium | src/keycloak_implantador/gerador.py, src/keycloak_implantador/templates/repo/README.md.j2, src/keycloak_implantador/templates/repo/gitignore.j2, src/keycloak_implantador/templates/repo/LICENSE.j2, src/keycloak_implantador/templates/repo/env.j2, src/keycloak_implantador/templates/repo/env-example.j2, src/keycloak_implantador/templates/repo/versoes.env.j2, src/keycloak_implantador/templates/repo/entradas/keycloak-implantador.j2, src/keycloak_implantador/templates/repo/entradas/keycloak-implantador.ps1.j2, src/keycloak_implantador/templates/repo/entradas/keycloak-implantador.cmd.j2, tests/unit/test_gerador.py, tests/unit/test_env_example.py, tests/unit/test_gitignore.py, tests/unit/test_sem_ia.py |
| faixa-7 | T-007 — Keycloak, proxy, renderizador de realms e admin permanente | padrão disponível do harness | medium | src/keycloak_implantador/templates/repo/deploy/compose.yml.j2, src/keycloak_implantador/templates/repo/deploy/compose.caddy.yml.j2, src/keycloak_implantador/templates/repo/deploy/Caddyfile.j2, src/keycloak_implantador/templates/repo/deploy/keycloak/Dockerfile.j2, src/keycloak_implantador/templates/repo/deploy/renderizador/renderizar_realms.py, src/keycloak_implantador/templates/repo/deploy/proxy-existente/nginx.conf.exemplo.j2, src/keycloak_implantador/templates/repo/server/admin-permanente.sh, tests/unit/test_renderizador.py, tests/unit/test_compose.py, tests/unit/test_proxy.py |
| faixa-8 | T-008 — Scripts de servidor, deploy e webhook de Dev | padrão disponível do harness | medium | src/keycloak_implantador/templates/repo/server/deploy.sh, src/keycloak_implantador/templates/repo/server/entrada-deploy.sh, src/keycloak_implantador/templates/repo/server/backup.sh, src/keycloak_implantador/templates/repo/server/restaurar.sh, src/keycloak_implantador/templates/repo/server/webhook/hooks.json.j2, src/keycloak_implantador/templates/repo/server/webhook/keycloak-implantador-webhook.service.j2, tests/shell/test_deploy.py, tests/shell/test_entrada_deploy.py, tests/shell/test_webhook_regras.py |
| faixa-9 | T-009 — Preparação dos servidores por SSH | padrão disponível do harness | medium | src/keycloak_implantador/chaves.py, src/keycloak_implantador/remoto.py, src/keycloak_implantador/dns.py, tests/unit/test_chaves.py, tests/unit/test_remoto.py, tests/unit/test_dns.py |
| faixa-10 | T-010 — create-repo no GitHub e pipeline do GitHub Actions | padrão disponível do harness | medium | src/keycloak_implantador/provedores/github.py, src/keycloak_implantador/templates/repo/ci/github/keycloak.yml.j2, tests/contrato/test_github.py, tests/unit/test_ci_github.py |
| faixa-11 | T-011 — create-repo no GitLab e pipeline do GitLab CI | padrão disponível do harness | medium | src/keycloak_implantador/provedores/gitlab.py, src/keycloak_implantador/templates/repo/ci/gitlab/gitlab-ci.yml.j2, tests/contrato/test_gitlab.py, tests/unit/test_ci_gitlab.py |
| faixa-12 | T-012 — Menu de operação do repositório gerado | padrão disponível do harness | medium | src/keycloak_implantador/ops/menu.py, src/keycloak_implantador/ops/editar.py, src/keycloak_implantador/ops/recuperar_env.py, src/keycloak_implantador/ops/nova_feature.py, src/keycloak_implantador/ops/atualizar_versao.py, src/keycloak_implantador/ops/backup.py, src/keycloak_implantador/ops/rotacionar.py, src/keycloak_implantador/ops/remover.py, tests/unit/test_ops_editar.py, tests/unit/test_ops_git.py, tests/unit/test_ops_backup.py, tests/unit/test_ops_rotacionar.py, tests/unit/test_ops_remover.py |
| faixa-13 | T-013 — Testes de integração com Docker | padrão disponível do harness | medium | tests/integracao/conftest.py, tests/integracao/test_realm_google.py, tests/integracao/test_admin_console.py, tests/integracao/test_preparar_servidor.py, tests/integracao/test_webhook_dev.py, tests/integracao/test_operacoes.py, tests/integracao/test_entradas_instalacao.py, tests/integracao/fixtures/provedor-falso-realm.json, tests/integracao/fixtures/sshd/Dockerfile |
| faixa-14 | T-014 — READMEs, resumo de integração e princípios finais | padrão disponível do harness | medium | README.md, src/keycloak_implantador/status.py, tests/unit/test_readme.py, tests/unit/test_status.py, tests/unit/test_sem_flags.py, tests/unit/test_tokens.py, tests/unit/test_segredos_em_log.py |

## Execução

`node .spec/features/implantador-keycloak/executar-tarefas.mjs`

Opções: --listar, --faixa <id>, --seq <T-xxx>, --gate. Retomadas preservam commits, alterações parciais e sessões registradas.
Cada faixa usa worktree e branch próprios; merge é serial e preserva conflitos para revisão. Tarefas só concluem com commit, árvore limpa e gate verificável.
Antes de implementar, revise o impacto em PRDs, ADRs e domínios anteriores. Conflitos pendentes bloqueiam a execução até resposta explícita do cliente.
A 5% ou menos restantes, o executor aguarda o reset e consulta a cota novamente. Sem telemetria inicial, exige uma ponte nativa antes de iniciar; após bloqueio, preserva a espera até leitura fresca. Nunca inventa um saldo.
Progresso sai como eventos no terminal/ledger para o harness nativo. Notificações dependem da preferência do usuário e da capacidade disponível.

## Encerramento

Rode `onp-spec verify implantador-keycloak` e `onp-spec audit --ci`.
Pergunte com a ferramenta nativa se o usuário quer limpar os worktrees usados. Liste com `onp-spec worktrees implantador-keycloak`; remova somente após resposta afirmativa, com `--limpar --confirmar`.
Worktrees sujos, ativos ou não integrados são preservados. Não apague branches automaticamente.
