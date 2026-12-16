<!-- onp-spec:documentation-contract=v1 -->

# Pesquisa de produto: implantador keycloak

> feature: implantador-keycloak
> status: revisado

[PRD](prd.md) · [ADR](adr.md) · [TDD](design.md) · [Spec](spec.md) · [Tarefas](tasks.md)

## Pergunta e hipótese

**Pedido investigado:** um executor portátil que colhe dados por questionário, gera um repositório
autossuficiente de Keycloak em Docker e o implanta em servidores Linux, com Dev e Prod separados.

**Hipótese falsificável:** dá para montar o executor só com bibliotecas e ferramentas estáveis já
existentes (imagem oficial do Keycloak, keycloak-config-cli, Caddy, adnanh/webhook, PyGithub,
python-gitlab, paramiko), escrevendo código próprio apenas para a cola entre elas. A hipótese cai se
alguma etapa obrigatória não tiver biblioteca ou API. Isso já aconteceu com a criação de credenciais
OAuth do Google (E-12), que vira passo manual guiado.

**Decisões que a pesquisa informa:**

- linguagem e bibliotecas;
- como configurar realms sem duplicar ao reaplicar;
- como ligar o login só pelo Google;
- limites de plano do GitHub e do GitLab;
- o que precisa ser passo manual guiado.

## Concorrentes e alternativas

Consulta em 2026-12-16. "Observado" = lido na página; "inferência" = conclusão da equipe.

| Produto / alternativa | Comportamento observado | Fonte primária | Data da consulta | Limitações |
|---|---|---|---|---|
| Importação nativa do Keycloak (`--import-realm`) | Importa realms de `/opt/keycloak/data/import` na partida; o guia diz que "may only make sense to do in Dev mode" | https://www.keycloak.org/server/containers | 2026-12-16 | Não atualiza realm existente (o adm-imovel registra a mesma limitação, `IGNORE_EXISTING`) |
| keycloak-config-cli (adorsys) | "declarative, idempotent configuration for Keycloak via the Admin API"; Apache-2.0; tags `a.b.c-x.y.z` (CLI a.b.c para Keycloak x.y.z); testado no Keycloak 26 até 26.8.1 | https://github.com/adorsys/keycloak-config-cli | 2026-12-16 | Fica algumas versões atrás do Keycloak |
| python-keycloak | Biblioteca MIT 7.1.1 (2026-02-15), Python ≥ 3.10, suporta Keycloak 22 a 26 | https://pypi.org/project/python-keycloak/ | 2026-12-16 | A lógica de "criar ou atualizar" fica por nossa conta; o cliente preferiu o config-cli |
| Operador Keycloak (Kubernetes) | Implantação declarativa em Kubernetes | https://www.keycloak.org/operator/basic-deployment | 2026-12-16 | Exige Kubernetes; o pedido é Docker em servidor Linux |
| Padrão do workspace (adm-imovel, focalboard) | Login só Google; primeiro login automático; vault de arquivo para o segredo; troca do admin temporário | `adm-imovel/auth/README.md`, `adm-imovel/auth/realm/adm-imovel-realm.json`, `focalboard/keycloak/realm-easycodify.json` | 2026-12-16 | Realm só é criado em banco vazio; mudanças são repetidas à mão nas instalações existentes |
| Fazer nada (configuração manual por instalação) | Cada projeto repete compose, proxy, realm e CI à mão | — | — | É o problema que o cliente quer eliminar |

## Evidências e dados

Fatos observados, todos consultados em 2026-12-16:

| ID | Fato | Fonte |
|---|---|---|
| E-01 | Versão atual do Keycloak: 26.8.3 (2026-12-15); imagem oficial `quay.io/keycloak/keycloak` | https://www.keycloak.org/downloads, https://github.com/keycloak/keycloak/releases |
| E-02 | `start-dev` "should be strictly avoided in production environments because it has insecure defaults"; `start` sem `--optimized` é mais lento e "not the best practice" para imagens; o guia recomenda `kc.sh build` ao construir a imagem | https://www.keycloak.org/server/containers |
| E-03 | Admin inicial: `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD` | https://www.keycloak.org/server/containers |
| E-04 | O banco `dev-file` "is not suitable for production use-cases"; PostgreSQL testado: 18 (aceita 14 a 18) | https://www.keycloak.org/server/db |
| E-05 | Hostname v2: `KC_HOSTNAME`, `KC_HOSTNAME_ADMIN` (exige `hostname` como URL completa), `KC_HOSTNAME_STRICT` (padrão `true`) | https://www.keycloak.org/server/hostname |
| E-06 | Produção recomenda o console admin em hostname separado e o bloqueio, no proxy, dos caminhos não públicos | https://www.keycloak.org/server/configuration-production |
| E-07 | Health em `/health/ready` e `/health/live` na porta de management 9000, com `KC_HEALTH_ENABLED=true`; essa porta não deve passar pelo proxy | https://www.keycloak.org/observability/health, https://www.keycloak.org/server/reverseproxy |
| E-08 | "For smaller production-ready deployments, the recommended memory limit is 2 GB" | https://www.keycloak.org/server/containers |
| E-09 | config-cli substitui variáveis com `IMPORT_VARSUBSTITUTION_ENABLED=true` e sintaxe `$(env:NOME)`; a substituição vem desligada | https://github.com/adorsys/keycloak-config-cli |
| E-10 | Perfil de usuário no Keycloak 26: na criação pelo admin, "Username is the only required field"; a ação VerifyProfile "is enabled by default" | https://www.keycloak.org/docs/latest/server_admin/index.html#user-profile |
| E-11 | Padrão do workspace: IdP `google` com `trustEmail=true`, `syncMode=FORCE` e escopo `openid profile email`; primeiro login com `idp-create-user-if-unique` + `idp-auto-link`; navegador com `auth-cookie` + `identity-provider-redirector` (focalboard); segredo em `${vault.googleClientSecret}` com `KC_VAULT=file` (adm-imovel) | arquivos do workspace citados acima |
| E-12 | Credenciais OAuth "Aplicativo da Web" do Google só têm passos no console. A API programática do IAP é só para IAP e está descontinuada; `gcloud iam oauth-clients` é para Workforce Identity | https://docs.cloud.google.com/iap/docs/programmatic-oauth-clients, https://docs.cloud.google.com/iam/docs/workforce-manage-oauth-app |
| E-13 | GitHub: proteção de branch e rulesets em repositório **privado** exigem Pro, Team ou Enterprise; no Free, só em repositório público | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches |
| E-14 | GitLab Free: aprovação de MR é opcional; aprovação obrigatória exige Premium ou Ultimate | https://docs.gitlab.com/user/project/merge_requests/approvals/ |
| E-15 | GitLab: variável masked exige linha única e ≥ 8 caracteres; com expansão ativa, só `_ : @ - + . ~ = /` além de alfanuméricos; protected só vale em branch ou tag protegidos | https://docs.gitlab.com/ci/variables/ |
| E-16 | GitHub: secrets pela API REST vão criptografados com libsodium sealed box (PyNaCl em Python) | https://docs.github.com/en/rest/guides/encrypting-secrets-for-the-rest-api |
| E-17 | adnanh/webhook: MIT, 2.8.3; pacote `webhook` no Debian (stretch ou posterior) e no Ubuntu (17.04 ou posterior); regra `payload-hmac-sha256` com cabeçalho configurável; regra `value` com comparação em tempo constante | https://github.com/adnanh/webhook, https://github.com/adnanh/webhook/blob/master/docs/Hook-Rules.md |
| E-18 | Caddy: HTTPS automático; exige domínio apontando ao servidor e portas 80/443 acessíveis; imagem oficial `caddy` (2.11.9) | https://hub.docker.com/_/caddy |
| E-19 | PyGithub 2.11.0 (LGPL, Python ≥ 3.10); python-gitlab 9.0.1 (LGPL-3.0, **Python ≥ 3.11**); paramiko 5.1.0 (LGPL-2.1, Python ≥ 3.9) | https://pypi.org/project/PyGithub/, https://pypi.org/project/python-gitlab/, https://pypi.org/project/paramiko/ |
| E-20 | Máquina de desenvolvimento: Windows sem Python nativo; WSL com Python 3.14.4 e Git 2.53.0, sem Docker e sem pip | inspeção local, 2026-12-16 |

**Ainda não verificado (vira risco no TDD):**

- O fluxo de primeiro login `idp-detect-existing-broker-user` + `idp-auto-link` deve recusar e-mail
  não cadastrado. A documentação não diz isso de forma explícita; o AC-016 prova por teste de
  integração.
- O pacote `webhook` pode não existir na família RHEL. Fallback: binário oficial com checksum.
- A página do Docker Hub não informa a licença do Caddy.
- A desativação de usuários removidos não está documentada no config-cli. A T-012 faz pela Admin
  API, dentro do container do Keycloak (`kcadm.sh`).

## Viabilidade matemática e estatística

Não se aplica a métricas de adoção: não há dados de uso nem população para amostrar. A viabilidade
aqui é técnica, e cada etapa ficou ligada a uma biblioteca, a uma API documentada ou a um passo
manual guiado. Sem medições, os orçamentos de performance do TDD são metas de projeto, não
resultados medidos.

| Etapa | Meio | Evidência |
|---|---|---|
| Perguntas guiadas | questionary | biblioteca de prompts MIT (versão fixada na T-001) |
| SSH, envio de arquivos e instalação remota | paramiko | E-19 |
| Par de chaves Ed25519 | cryptography | biblioteca de criptografia padrão do ecossistema |
| Senhas fortes | `secrets` (biblioteca padrão) | módulo oficial para segredos |
| Modelos de arquivo | Jinja2 | biblioteca de templates |
| Realms idempotentes | keycloak-config-cli | E-09 |
| HTTPS | Caddy ou proxy existente | E-18 |
| Webhook de Dev | adnanh/webhook | E-17 |
| Repositório, secrets e webhook | PyGithub / python-gitlab | E-16, E-19 |
| Credenciais Google | **passo manual guiado** | E-12 |
| DNS | **passo manual guiado e verificado** | decisão do cliente |

## Proposta e alternativas ao pedido

1. **Python com entrada shell/PowerShell** (aceita). O pedido exige "bibliotecas estáveis", e todas
   as integrações têm biblioteca Python madura. Em shell puro, viram `curl`/`jq` escritos à mão.
2. **keycloak-config-cli em vez da importação nativa** (aceita). A importação nativa não atualiza
   realm existente (E-02, E-11), e o cliente quer reaplicar a configuração a cada mudança.
3. **Versão do Keycloak fixada na geração, recuada até existir imagem exata do config-cli** (aceita).
   Atualizar migra o banco sem volta, e o config-cli fica algumas versões atrás (E-01).
4. **Login só Google para e-mails pré-cadastrados** (aceita, revendo a decisão anterior de usuário e
   senha). Segue o padrão do workspace (E-11), com o primeiro login restrito.
5. **Credenciais Google e DNS como passos guiados.** Não há API pública estável para o client OAuth
   Web (E-12). Provedores de DNS variam, e o cliente escolheu "Orientar e verificar".
6. **Limites de plano** (E-13, E-14). O create-repo tenta proteção e aprovação obrigatória. Se o plano
   recusar, avisa e segue ("Confirmo; proteger se possível").

## Decisão e experimento

As respostas literais estão no [PRD](prd.md#validação-com-o-cliente); as decisões técnicas, no
[ADR](adr.md). Experimentos de validação:

- teste-piloto provando a tag `@spec:AC-xxx` no título TAP do pytest (T-001);
- teste de integração com um provedor OIDC falso no lugar do Google, provando a recusa de e-mail não
  cadastrado (AC-016) e o redirecionamento direto (AC-017);
- testes de contrato com respostas HTTP simuladas para GitHub e GitLab (AC-026, AC-027).
