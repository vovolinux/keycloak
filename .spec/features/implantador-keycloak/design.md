<!-- onp-spec:documentation-contract=v1 -->

# TDD: implantador keycloak

> feature: implantador-keycloak
> status: revisado

[PRD](prd.md) · [ADR](adr.md) · [Spec](spec.md) · [Tarefas](tasks.md) · [Pesquisa](research.md)

## 1. Identificação e responsáveis

| Campo | Valor |
|---|---|
| Documento | TDD do executor `keycloak-install` e do repositório gerado |
| Autor | equipe (Claude Code), sessão de 2026-12-16 |
| Dono do produto / decisor | cliente (dono do repositório) |
| Versão | 1.0 (2026-12-16) |
| Estado | revisado; suposições ASM-001 a ASM-008 e pergunta Q-001 confirmadas pelo cliente em 2026-12-16 |

## 2. Contexto e sistema atual

Neste repositório só existem o motor onp-spec (`.claude/`, `.spec/`) e o commit de inicialização. Não
há código de produto.

No workspace, o adm-imovel e o focalboard configuram Keycloak à mão:

- realm em JSON importado só em banco vazio;
- mudanças repetidas no console;
- segredo do Google no vault;
- admin permanente via `kcadm.sh`.

Esses projetos são entradas de leitura ([pesquisa E-11](research.md#evidências-e-dados)) e não
mudam.

## 3. Problema e motivação

Cada projeto que precisa de autenticação refaz compose, proxy, TLS, realm, login Google, CI e
segredos. O resultado varia de projeto para projeto, e o realm "importado uma vez" diverge do que
está no ar. O cliente quer "automatizar a configuração e implantação de um serviço de keycloak para
qualquer projeto" ([PRD](prd.md#problema-público-e-contexto)).

Custo de não agir: o mesmo trabalho manual e o mesmo risco (segredos em arquivos soltos, console
admin exposto, realm divergente) a cada projeto novo.

## 4. Escopo e não objetivos

**Escopo:** executor e repositório gerado, conforme o [PRD](prd.md#escopo-e-exclusões),
AC-001 a AC-045.

**Não objetivos:**

- frontend;
- DNS por API;
- criar credenciais Google por API;
- login por senha nos realms;
- outros provedores de identidade;
- backup agendado;
- cluster do Keycloak;
- macOS como máquina do operador;
- gerenciar várias implantações no executor.

## 5. Solução e arquitetura

### 5.1 Visão geral

```text
Máquina do operador (Linux / WSL / Windows)
  keycloak-implantador ──► questionário ──► repositório gerado (local)
        │                                    ├─ env/dev/.env, env/prod/.env (ignorados pelo git)
        │                                    ├─ env/*/.env-example (comentados, versionados)
        │                                    └─ deploy/, server/, ops/, CI, README
        ├─ create-repo ──► GitHub / GitLab (repo, deploy keys, secrets SSH, webhook, proteção)
        └─ preparar ────► SSH ► Servidor Dev  (Docker, firewall, .env, vault, webhook, clone)
                         SSH ► Servidor Prod (Docker, firewall, .env, vault, chave do CI, clone)

merge em dev  ──► webhook (HTTPS /hooks/deploy) ──► Servidor Dev: deploy.sh dev  (derruba e recria)
merge em main ──► pipeline (runner hospedado) ─SSH─► Servidor Prod: deploy.sh prod (recria o que mudou)

Servidor (cada ambiente), compose do projeto <servico>:
  postgres ◄── keycloak (127.0.0.1:<porta>) ◄── caddy (host network) ou proxy existente
  one-shots: admin-permanente ► renderizador (.env → JSON) ► configurador (keycloak-config-cli)
```

### 5.2 Componentes do executor (`keycloak-install`)

| Componente | Responsabilidade | Biblioteca |
|---|---|---|
| `keycloak-implantador` (sh), `.ps1`, `.cmd` | detectar Python ≥ 3.11 e Git; oferecer instalação com confirmação (apt/dnf; winget); criar `.venv`; instalar `requirements.lock` com `--require-hashes`; abrir o menu | bash, PowerShell |
| `menu.py` | menu numerado e subcomandos sem flags (install, configure, create-repo, preparar, enviar, status, implantação completa) | questionary, rich |
| `prereqs.py` | plano de instalação por sistema; executa só após confirmação | subprocess |
| `modelo.py` | modelo tipado da implantação (ambientes, realms, clients, papéis, grupos, pessoas) e conversão ↔ `.env` | dataclasses, python-dotenv |
| `validacao.py` | domínio, host, porta, e-mail, nomes Docker e slugs; ambientes em servidores distintos | biblioteca padrão (`ipaddress`, `re`) |
| `segredos.py` | senhas de 32 caracteres `[A-Za-z0-9_@:+.~=-]` | `secrets` |
| `questionario.py` | perguntas por ambiente; repergunta em resposta inválida | questionary |
| `google.py` | URIs de redirecionamento por realm, link do console, coleta do Client ID/Secret | — |
| `versoes.py` | Keycloak mais recente com imagem exata do config-cli (recua se preciso); PostgreSQL testado; Caddy estável | requests |
| `gerador.py` | renderiza o repo gerado a partir de `templates/`; `git init`; branches `main` e `dev` | Jinja2, subprocess git |
| `chaves.py` | par Ed25519 (operador, CI, deploy keys) | cryptography |
| `remoto.py` | SSH/SFTP; detecção de distro; Docker; firewall; usuário de serviço; envio de `.env` e vault; webhook; clone | paramiko |
| `dns.py` | mostra registros A esperados; verifica a resolução | `socket` |
| `provedores/github.py` | repo, deploy keys, secrets, webhook, proteção; github.com e Enterprise Server (URL base) | PyGithub |
| `provedores/gitlab.py` | projeto, deploy keys, variáveis, webhook, branches protegidos, aprovação; gitlab.com e self-hosted | python-gitlab |
| `status.py` | consulta discovery OIDC e health de cada realm e ambiente; resumo de integração | requests |

### 5.3 Repositório gerado

```text
<destino>/
  keycloak-implantador, keycloak-implantador.ps1, keycloak-implantador.cmd   # menu de operação
  ops/                       # cópia do código de operação + requirements.lock
  env/dev/.env-example       env/prod/.env-example          # versionados, comentados
  env/dev/.env               env/prod/.env                  # ignorados pelo git
  deploy/compose.yml         deploy/compose.caddy.yml       deploy/Caddyfile.j2
  deploy/keycloak/Dockerfile deploy/versoes.env             # versões fixadas (versionado)
  deploy/renderizador/renderizar_realms.py                  # só biblioteca padrão
  deploy/proxy-existente/nginx.conf.exemplo                 # gerado só no modo "existente"
  server/deploy.sh server/admin-permanente.sh server/backup.sh server/restaurar.sh
  server/webhook/hooks.json.j2 server/webhook/keycloak-implantador-webhook.service
  .github/workflows/keycloak.yml   ou   .gitlab-ci.yml        # só o do provedor escolhido
  README.md  LICENSE (MIT)  .gitignore
```

**Menu de operação:**

- editar configuração;
- recuperar `.env` do servidor;
- nova feature;
- atualizar versão;
- backup;
- restaurar;
- rotacionar senhas;
- remover ambiente;
- status.

### 5.4 Modelo de dados do `.env` (um arquivo por ambiente)

Separador `__` entre níveis. Identificadores de realm, client, grupo e papel usam slugs
`[a-z0-9-]`, convertidos para maiúsculas com `-` → `_`, e o validador recusa colisões. Pessoas usam
índice.

| Variável | Exemplo | Origem |
|---|---|---|
| `AMBIENTE` | `dev` / `prod` | questionário |
| `SERVIDOR_ENDERECO`, `SERVIDOR_SSH_PORTA`, `SERVIDOR_SSH_USUARIO` | `203.0.113.10`, `22`, `ubuntu` | questionário |
| `SERVIDOR_SSH_CHAVE` | `~/.ssh/keycloak-implantador_auth_dev` | questionário (existente ou gerada) |
| `SERVICO_NOME`, `CONTAINER_NOME`, `KC_PORTA_LOCAL` | `auth-empresa`, `auth-empresa-kc`, `8080` | questionário (ASM-003) |
| `DOMINIO_PUBLICO`, `DOMINIO_ADMIN` | `auth.empresa.com.br`, `admin.auth.empresa.com.br` | questionário |
| `PROXY_MODO`, `PROXY_ACME_EMAIL`, `PROXY_REDE_DOCKER` | `caddy` / `existente`; opcional; opcional | questionário (ASM-003, ASM-005) |
| `KC_ADMIN_USUARIO` / `KC_ADMIN_SENHA` | `admin-empresa` / gerada | questionário / gerada |
| `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD` | `temporario-<aleatório>` / gerada | gerados |
| `DB_NOME`, `DB_USUARIO`, `DB_SENHA` | `keycloak`, `keycloak`, gerada | fixo / gerada |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | — | guia do Google |
| `WEBHOOK_SEGREDO` (só Dev) | gerado | gerado |
| `REALMS` | `vendas,financeiro` | questionário |
| `REALM__VENDAS__NOME_EXIBICAO` | `Vendas` | questionário |
| `REALM__VENDAS__PAPEIS` | `admin,leitor` | questionário |
| `REALM__VENDAS__GRUPOS`, `REALM__VENDAS__GRUPO__GERENTES__PAPEIS` | `gerentes`, `admin` | questionário |
| `REALM__VENDAS__CLIENTS` | `portal,api` | questionário |
| `REALM__VENDAS__CLIENT__PORTAL__TIPO` | `publico` (PKCE S256) / `confidencial` | questionário |
| `REALM__VENDAS__CLIENT__PORTAL__REDIRECT_URIS`, `...__WEB_ORIGINS`, `...__PAPEIS` | `https://portal.empresa.com.br/*` | questionário |
| `REALM__VENDAS__CLIENT__API__SEGREDO` | gerado (só confidencial) | gerado |
| `REALM__VENDAS__PESSOA__1__EMAIL`, `__PAPEIS`, `__PAPEIS_CLIENT`, `__GRUPOS` | `ana@gmail.com`, `admin`, `portal:editor`, `gerentes` | questionário |
| `REALM__VENDAS__PESSOAS_DESABILITADAS` | `joao@gmail.com` | mantido pelo "editar configuração" (resposta 51) |

**Regras do `.env-example`:**

- cada variável aparece precedida de comentário explicando o que é, de onde vem e se é gerada;
- segredos aparecem vazios com a marca `# gerado automaticamente`.

**Versionado em `deploy/versoes.env`** (ASM-002): `KEYCLOAK_VERSAO`, `CONFIG_CLI_TAG`,
`POSTGRES_VERSAO`, `CADDY_VERSAO`, `PYTHON_RENDERIZADOR_VERSAO`.

### 5.5 Contratos dos comandos (todos sem flags, todos guiados)

| Comando | Entrada | Saída / efeito | Idempotência |
|---|---|---|---|
| install | perguntas de confirmação | `.venv` pronto ou nada alterado | sim |
| configure | questionário por ambiente + guia do Google | repo gerado no destino escolhido; recusa destino não vazio | não sobrescreve |
| create-repo | provedor, URL (GHES/self-hosted), dono/namespace, nome, token (não gravado) | repo privado criado, deploy keys, secrets SSH, webhook de Dev, proteção | reexecução detecta o que já existe |
| preparar | confirmações (Docker, firewall), senha SSH uma vez se gerar chave | servidores prontos | sim |
| enviar | confirmação | push de `dev` e `main` (dispara os deploys) | sim |
| status | — | discovery OIDC e health por realm e ambiente; resumo de integração | sim |
| implantação completa | todas as acima, em ordem, com retomada | — | retoma pela última etapa concluída (estado em `.keycloak-implantador/estado.json`, ignorado pelo git, sem segredos) |

**Ordem obrigatória:** configure → create-repo → preparar → enviar → status. As deploy keys precisam
existir antes do clone no servidor; os servidores precisam estar prontos antes do primeiro push.

### 5.6 Deploy no servidor (`server/deploy.sh <ambiente> <sha>`)

1. Lock com `flock` em `deploy.lock`: um segundo deploy espera, até 15 min (AC-035).
2. `git fetch` e checkout do sha, conferindo que ele pertence ao branch do ambiente.
3. Se `KEYCLOAK_VERSAO` mudou e o ambiente é Prod, roda `backup.sh` antes (AC-034).
4. Grava `vault/<realm>_googleClientSecret` (600) a partir do `.env`.
5. Recriação:
   - Dev: `docker compose down` + `up -d --build` (resposta 20);
   - Prod: `docker compose up -d --build --remove-orphans`, que recria só o que mudou (resposta 54).
6. Espera `/health/ready` pelo healthcheck do compose, até 10 min. O healthcheck usa `/dev/tcp` do
   bash, porque a imagem do Keycloak não tem curl.
7. One-shots em ordem: `admin-permanente` → `renderizador` → `configurador`.
8. Resultado no log `logs/deploy-<data>.log` e código de saída. Em falha: serviço, etapa e as últimas
   linhas de log do serviço, filtradas de segredos (AC-036).

**Pontos de entrada no servidor:**

- O webhook de Dev chama `bin/entrada-deploy.sh dev`, com ref e sha vindos do payload.
- A chave do CI de Prod tem `command="<dir>/bin/entrada-deploy.sh prod"`, e o sha vem de
  `SSH_ORIGINAL_COMMAND`, validado por regex `^[0-9a-f]{40}$`.

### 5.7 Keycloak por ambiente

| Opção | Dev | Prod |
|---|---|---|
| Comando | `start-dev` | `start --optimized` (imagem construída com `kc.sh build`: `KC_DB=postgres`, `KC_HEALTH_ENABLED=true`, `KC_VAULT=file`) |
| Hostname | `KC_HOSTNAME=https://<publico>`, `KC_HOSTNAME_ADMIN=https://<admin>` | igual |
| Proxy | `KC_PROXY_HEADERS=xforwarded`, `KC_HTTP_ENABLED=true`, `KC_PROXY_TRUSTED_ADDRESSES` = loopback e rede do compose | igual |
| Memória | limite de 2 GB ([E-08](research.md#evidências-e-dados)) | limite de 2 GB |

### 5.8 Estados e falhas

Estados da implantação completa: `configurado` → `repositorio-criado` → `servidores-prontos` →
`codigo-enviado` → `no-ar`.

Toda etapa grava o estado só depois de terminar. Uma falha mostra a causa e a ação. Exemplos:

- "DNS de auth.empresa.com.br ainda aponta para X; crie o registro A para Y e escolha verificar de
  novo";
- "o plano do GitHub não permite proteção de branch em repositório privado; seguindo sem proteção".

## 6. Riscos e mitigação

| Risco | Evidência / hipótese | Probabilidade | Impacto | Mitigação | Responsável |
|---|---|---|---|---|---|
| Fluxo `detect-existing` + `auto-link` não recusar e-mail não cadastrado | não verificado na pesquisa | média | alto (acesso indevido) | AC-016 com provedor OIDC falso; se falhar, a T-007 para e volta ao cliente com alternativas | equipe |
| config-cli atrás do Keycloak | E-01 vs. tabela do config-cli | alta | médio | recuo automático da versão (resposta 43); aviso ao operador | executor |
| Login real com Google não testado automaticamente | o provedor falso troca só o tipo | certa | médio | validação manual delegada ao cliente ao final (§9) | cliente |
| GitHub Free privado e GitLab Free sem aprovação obrigatória | E-13, E-14 | alta | médio | tentar e avisar ("proteger se possível") | executor |
| Webhook de Dev exposto | caminho público | média | médio | HMAC ou token comparado em tempo constante; filtro de branch; escuta só em 127.0.0.1 | executor |
| Chave do CI vazada | secret do provedor | baixa | alto | comando forçado; usuário de serviço sem sudo; rotação pelo menu | operador |
| Windows nativo sem Python ou com execução de scripts bloqueada | E-20 | alta | médio | winget com confirmação; `.cmd` chama o `.ps1` com `-ExecutionPolicy Bypass` só para o processo | executor |
| Proxy existente numa rede Docker | proxy-vps do workspace usa `proxy-net` | média | médio | ASM-005: Keycloak entra na rede informada; webhook no gateway dessa rede | executor |
| `webhook` sem pacote na família RHEL | E-17 | média | baixo | binário oficial com SHA-256 conferido | executor |
| Migração de banco irreversível ao atualizar o Keycloak | E-01 | média | alto | dump automático antes da troca (resposta 54); restore pelo menu | executor |
| Docker no WSL indisponível para a integração | E-20 | média | médio | instalação com confirmação do cliente na T-001 | equipe |

## 7. Plano de implementação

As etapas estão ligadas às [tarefas](tasks.md). A ordem segue as dependências declaradas em cada
tarefa; tarefas da mesma onda podem rodar em paralelo:

| Onda | Tarefas | Dependências |
|---|---|---|
| A | T-001 (estrutura, dependências com hash, gate pytest+TAP, Docker no WSL) | — |
| B | T-002 (entradas e install), T-003 (modelo, validação, segredos), T-005 (versões) | T-001 |
| C | T-004 (questionário e Google), T-006 (repo gerado base) | T-004: T-003; T-006: T-003 e T-005 |
| D | T-007 (Keycloak, proxy, renderizador), T-008 (scripts de servidor e webhook), T-010 (GitHub), T-011 (GitLab) | T-006 |
| E | T-009 (preparar servidores), T-012 (menu de operação) | T-009: T-006 e T-008; T-012: T-007, T-008, T-010 e T-011 |
| F | T-013 (integração de ponta a ponta) | T-007, T-008, T-009 e T-012 |
| G | T-014 (READMEs, resumo de integração, princípios P-003 a P-006) | todas |

O plano gerado pelo `onp-spec plano` (2026-12-16) agrupa as faixas em blocos de três **sem olhar as
dependências**. A execução segue a tabela acima, por faixa (`executar --faixa`) ou por agentes
nativos, nunca as ondas automáticas daquele plano.

**Modelos** (escolha do cliente, "Misto por complexidade", 2026-12-16): `opus` com esforço alto nas
T-001, T-007, T-008, T-009, T-012 e T-013; `sonnet` com esforço médio nas demais. Os modelos estão
registrados em cada tarefa e precisam ser revalidados no catálogo do harness antes de executar.

**Limites para paralelismo:** tarefas que tocam `templates/` em comum (T-006, T-007, T-008, T-010,
T-011) usam subpastas distintas. O plano do motor decide pelo campo `Arquivos:`.

## 8. Segurança e privacidade

- **Autenticação:**
  - realms só com Google e só para e-mails pré-cadastrados (D-05);
  - console admin em domínio separado, com o domínio público restrito a `/realms/` e `/resources/`
    (D-09);
  - admin permanente com senha gerada (D-10).
- **Segredos:**
  - geração por `secrets`;
  - `.env` com permissão 600 no servidor;
  - vault de arquivo para o Google;
  - CI só com credenciais SSH;
  - tokens de provedor nunca gravados (AC-029);
  - JSON de realm renderizado sem segredos (`$(env:...)`);
  - logs filtrados (P-005, AC-025, AC-036).
- **Dados pessoais:**
  - os e-mails das pessoas ficam só no `.env`, fora do git (resposta 49);
  - pessoa retirada é desabilitada, sem excluir histórico (resposta 51);
  - não há outros dados pessoais coletados.
- **Servidor:**
  - usuário de serviço sem sudo;
  - comando forçado para a chave do CI;
  - `known_hosts` fixado;
  - firewall só abre 80/443 (e 22 se já não estiver aberta), com confirmação, e nunca é desligado;
  - porta 9000 nunca exposta;
  - Keycloak publicado só em 127.0.0.1.
- **Cadeia de suprimentos:**
  - dependências Python com hash (`--require-hashes`);
  - imagens com tag fixada;
  - binário do webhook com checksum;
  - Docker pelo repositório oficial.
- **Abuso:** o webhook recusa assinatura inválida e branch diferente de `dev` (AC-031); deploys
  concorrentes são serializados (AC-035).
- **IA:** nenhum prompt ou arquivo de IA nos artefatos entregues (P-004, AC-014).

## 9. Estratégia de testes

| Camada | O que prova | Ferramentas | Critérios |
|---|---|---|---|
| Unitários | validação, segredos, modelo ↔ `.env`, versões, renderização, CI gerado, planos de instalação, firewall e Docker | pytest; `responses` para HTTP; executor SSH falso | AC-002, AC-004 a AC-014, AC-022 a AC-024, AC-026, AC-032, AC-037, AC-042 a AC-045 |
| Contrato | chamadas às APIs do GitHub e do GitLab (rotas, corpo, criptografia de secret, tratamento de 403 de plano) | `responses` | AC-027 a AC-029 |
| Shell | `deploy.sh`, lock, filtro de segredos, entrada do comando forçado | pytest + `subprocess` com bash | AC-033 a AC-036 |
| Integração (Docker no WSL) | Keycloak real + PostgreSQL + config-cli + Caddy `tls internal` + sshd + provedor OIDC falso | pytest + Docker | AC-001, AC-003, AC-015 a AC-021, AC-025, AC-030, AC-031, AC-038 a AC-041 |

- **Prova pelo gate:** cada teste traz `@spec:AC-xxx` no título TAP. Os princípios trazem
  `@principle:P-xxx`. A T-001 valida o mecanismo (id de parametrização ou hook no `conftest`) com
  um teste-piloto.
- **Validação manual delegada:** o login com uma conta Google real e a criação no Google Cloud
  Console não são automatizáveis. Ao final, o cliente recebe instruções: onde abrir, o que fazer e
  o resultado esperado.
- **Regressão:** a suíte inteira roda no `onp-spec verify`.

## 10. Operação e observabilidade

| Sinal | Onde | Uso |
|---|---|---|
| Health `ready`/`live` | healthcheck do compose (porta 9000 interna) | `deploy.sh` só declara sucesso com `ready` |
| Discovery OIDC por realm | `https://<publico>/realms/<realm>/.well-known/openid-configuration` | comando `status` |
| Log de deploy | `<dir>/logs/deploy-<data>.log` (sem segredos) | diagnóstico de falha |
| Log do webhook | journald da unit `keycloak-implantador-webhook-<servico>` | requisições aceitas e recusadas |
| Pipeline de Prod | log do job no provedor | falha de SSH ou de deploy |
| Duração das etapas | início e fim de cada etapa no log do executor | coleta futura da métrica de tempo (§12) |

Alertas externos ficam fora do escopo: o resultado aparece no terminal, no pipeline e no comando
`status`.

## 11. Reversão e recuperação

- **Deploy com falha:**
  - Prod: o pipeline falha e o compose anterior continua rodando, se a falha ocorreu antes da
    recriação;
  - Dev e Prod: depois de recriar, a reversão é um revert no git seguido de merge, que reimplanta a
    versão anterior.
- **Troca de versão do Keycloak** (Prod): há dump automático antes (resposta 54). Para reverter,
  restaura-se o dump com o menu "restaurar" (confirmação digitando o nome do ambiente) e reverte-se
  `deploy/versoes.env` por branch.
- **Rotação de senhas com falha:** a rotação aplica componente por componente e só grava o `.env`
  novo no servidor depois de confirmar cada um; a falha deixa o restante como estava.
- **Ambiente removido:** sem confirmação digitada, os volumes ficam (AC-040).

## 12. Métricas de sucesso

| Indicador | Referência | Meta | Janela / limitação |
|---|---|---|---|
| Critérios com prova PASS | 0 / 45 | 45 / 45 com `audit --ci` = 0 | ao fechar a feature |
| Passos manuais fora do script de entrada | — | só Google Cloud Console, DNS e (modo existente) o proxy | revisão do README (AC-044) |
| Tempo do questionário ao login | não medido | registrar no log do executor; sem meta numérica até haver dados | coleta a partir do primeiro uso real |

## 13. Glossário e domínios

| Termo | Significado |
|---|---|
| Executor | este repositório (`keycloak-install`), com a entrada `keycloak-implantador` |
| Repositório gerado | repositório autossuficiente de uma implantação de Keycloak |
| Ambiente | Dev (Desenvolvimento) ou Prod (Produção / "Produtivo") |
| Realm | espaço isolado de usuários e clients no Keycloak ("healm" no pedido original) |
| Pessoa pré-cadastrada | e-mail Google autorizado a entrar num realm |
| Domínio público / admin | endereço dos realms / endereço do console de administração |
| Nome do serviço | nome do projeto compose (resposta 8) |
| Nome do container | `container_name` do Keycloak (resposta 8) |

Domínios: `implantacao` (executor, servidores), `ci-cd` (create-repo, pipeline, webhook) e
`configuracao-keycloak` (realms, login, admin). O dono de todos é o cliente.

## 14. Alternativas e decisões

Resumo do [ADR](adr.md):

| Decisão | Escolha |
|---|---|
| D-01 | Python + entradas shell/PowerShell |
| D-02 | dois repositórios, o gerado autossuficiente |
| D-03 | keycloak-config-cli + renderizador |
| D-04 | versões fixadas, com recuo |
| D-05 | Google só para pré-cadastrados |
| D-06 | segredos no servidor; CI só com SSH |
| D-07 | webhook no host |
| D-08 | runner hospedado com comando forçado |
| D-09 | Caddy ou proxy existente |
| D-10 | admin permanente |
| D-11 | usuário de serviço |
| D-12 | testes com provedor falso |

Decisões pendentes: nenhuma (ASM-001 a ASM-008 confirmadas em 2026-12-16; ver [spec](spec.md#suposições)).

## 15. Dependências e compatibilidade

| Dependência | Versão / capacidade | Na ausência |
|---|---|---|
| Python no operador | ≥ 3.11 | o install oferece instalar (winget, apt, dnf) |
| Git no operador | qualquer atual | o install oferece instalar |
| Servidor | Debian, Ubuntu ou família RHEL; sudo; SSH | outra distro: o preparar para e explica |
| Docker Engine + compose plugin | repositório oficial da Docker | o preparar oferece instalar |
| Keycloak | 26.x, par exato do config-cli | recuo automático |
| PostgreSQL | versão principal testada pelo Keycloak (18 em 2026-12-16) | — |
| GitHub Enterprise Server / GitLab self-hosted | API REST ativa e runner disponível (ASM-007) | o create-repo avisa que o pipeline não vai rodar |
| Google Cloud Console | client OAuth Web criado pelo operador | o configure espera e reexplica |

## 16. Performance e capacidade

Não há medições ainda; os valores abaixo são **orçamentos de projeto**:

- **Keycloak:** limite de memória de 2 GB por ambiente ([E-08](research.md#evidências-e-dados)).
  Não há recomendação oficial de CPU ou disco para este cenário: o README pede para monitorar.
- **Espera de health:** até 10 min por deploy. Lock de deploy: até 15 min.
- **Executor:** as operações locais não podem bloquear o operador sem uma mensagem de progresso.
  Consultas de rede (versões, APIs, DNS) usam timeout de 30 s com nova tentativa oferecida ao
  operador.
- **Carga de autenticação:** fora de escopo. Uma instância, sem cluster.

## 17. Migração e implantação

- **Migração:** não há dados anteriores neste repositório. O executor não importa realms de
  instalações existentes; isso fica fora de escopo.
- **Rollout:** primeiro Dev (push em `dev` dispara o webhook), depois Prod (push em `main` dispara o
  pipeline), ambos pelo comando "enviar".
- **Validação:** o comando `status` confirma o discovery OIDC de todos os realms nos dois ambientes.

## 18. Perguntas e suposições

**Perguntas de produto:** todas respondidas (54 respostas no
[PRD](prd.md#validação-com-o-cliente)).

**Suposições:** ASM-001 a ASM-008 na [spec](spec.md#suposições), confirmadas em 2026-12-16; Q-001 respondida ("Validação manual minha"). Nenhuma tarefa que dependa
de uma suposição aberta começa sem a confirmação do cliente.

Este executor não interfere em domínio anterior: a revisão de impacto está em `governance.json`.

## 19. Marcos e acompanhamento

| Marco | Tarefas | Critério de conclusão |
|---|---|---|
| M1: fundação e gate | T-001 | teste-piloto com tag no TAP lido pelo `verify` |
| M2: questionário e repositório gerado | T-002 a T-006 | AC-001 a AC-014 PASS |
| M3: Keycloak e servidor | T-007, T-008, T-009 | AC-015 a AC-026, AC-030, AC-031, AC-033 a AC-036 PASS |
| M4: provedores | T-010, T-011 | AC-027 a AC-029, AC-032 PASS |
| M5: operações, integração e fechamento | T-012 a T-014 | AC-037 a AC-045 PASS; `audit --ci` = 0 |

O acompanhamento usa a lista nativa de tarefas do harness e o estado do `tasks.md`. Não há
estimativa de horas: a incerteza é alta (integração real com Docker, APIs externas).

## 20. Revisão e rastreabilidade

- **Revisor técnico:** a equipe, em 2026-12-16. As decisões do cliente estão no
  [PRD](prd.md#validação-com-o-cliente).
- **Cadeia:** PRD (requisitos) → ADR (D-01 a D-12) → este TDD → [spec](spec.md) (US-001 a US-011,
  AC-001 a AC-045) → [tarefas](tasks.md) (T-001 a T-014) → testes `@spec:AC-xxx` e
  `@principle:P-003` a `P-006`.

Estrutura baseada no [Technical Design Doc Creator, Tech Leads Club](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28creation%29/create-technical-design-doc/SKILL.md); texto e requisitos de rastreabilidade adaptados para este projeto.
