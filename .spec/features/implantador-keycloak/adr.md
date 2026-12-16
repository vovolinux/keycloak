<!-- onp-spec:documentation-contract=v1 -->

# ADR: implantador keycloak

> feature: implantador-keycloak
> status: revisado

[PRD](prd.md) · [TDD](design.md) · [Spec](spec.md) · [Tarefas](tasks.md) · [Pesquisa](research.md)

## Identificação e contexto

- **Decisão:** a arquitetura do executor `keycloak-install` e do repositório que ele gera para cada
  Keycloak implantado (D-01 a D-12 abaixo).
- **Responsáveis:** cliente (dono do produto, decisões de produto); equipe (Claude Code, proposta
  técnica). Data: 2026-12-16.
- **Domínios:** `implantacao`, `ci-cd`, `configuracao-keycloak`, todos novos neste repositório.
- **Requisitos atendidos:** todos os do [PRD](prd.md#requisitos-e-prioridades), AC-001 a AC-045.

## Restrições e regras anteriores

| Regra | Origem | Situação |
|---|---|---|
| P-001: todo requisito tem prova executável | `.spec/constituicao.md` | continua válida |
| P-002: segredos nunca em código | constituição | continua; o glob passa a olhar o Python (v1.2.0, autorizado na resposta 48) |
| P-003 a P-006 (novos) | constituição v1.2.0 | criados por esta feature, com autorização do cliente |
| Login só Google; vault de arquivo; admin permanente | adm-imovel (`auth/README.md`); focalboard (`realm-easycodify.json`) | padrões **reaproveitados** por decisão do cliente (respostas 33, 44, 45); os projetos originais não mudam |
| Console admin só pela VPN; realms separados | auth-vovolinux (`separar-auth`) | não se aplica: o executor é genérico e não implanta o auth-vovolinux; aqui o console fica em hostname separado (resposta 41) |

Nenhuma decisão anterior deste repositório é substituída: é a primeira feature.

## Alternativas consideradas

### D-01: linguagem e bibliotecas

| Alternativa | Benefício | Custo / limitação | Escolha |
|---|---|---|---|
| **Python ≥ 3.11 + entrada shell/PowerShell** | bibliotecas maduras para SSH, GitHub, GitLab, templates e prompts | exige Python na máquina do operador (o install instala, com confirmação) | **aceita** (resposta 1) |
| Somente Python | um só runtime | o operador precisa preparar o Python antes de tudo | rejeitada |
| Somente shell | sem Python | REST, criptografia de secrets e SSH escritos à mão; contraria "preferir bibliotecas" | rejeitada |

O mínimo é Python 3.11 por causa do python-gitlab ([E-19](research.md#evidências-e-dados)).

**Bibliotecas** (versões fixadas com hash na T-001):

- questionary e rich (perguntas e saída);
- paramiko (SSH/SFTP) e cryptography (chave Ed25519);
- Jinja2 (modelos) e python-dotenv (leitura de `.env`);
- PyGithub (que usa PyNaCl para secrets) e python-gitlab;
- requests (consulta de versões);
- pytest, pytest-tap e responses (testes).

### D-02: dois repositórios, o gerado autossuficiente

| Alternativa | Benefício | Custo | Escolha |
|---|---|---|---|
| **Executor gera um repo por implantação, com scripts próprios** | o repo gerado faz deploy, CI e operação sem o executor | o código de operação vai copiado para cada repo gerado | **aceita** (respostas 10 e 14) |
| Executor com perfis de várias implantações | um só lugar | contraria a resposta 10 | rejeitada |
| Repo gerado depende do executor | menos cópia | contraria a resposta 14 | rejeitada |

### D-03: aplicação dos realms

| Alternativa | Benefício | Custo | Escolha |
|---|---|---|---|
| **keycloak-config-cli + renderizador `.env` → JSON** | idempotente; reaplica a cada deploy; sem código próprio de "criar ou atualizar" | renderizador próprio, porque o config-cli não gera listas a partir de variáveis | **aceita** (resposta 24) |
| python-keycloak | biblioteca MIT | lógica de reconciliação própria | rejeitada |
| `--import-realm` | nativo | não atualiza realm existente | rejeitada |

**Renderizador:** como "tudo fica no `.env`" (resposta 49), um script **só com a biblioteca padrão do
Python** roda num container `python` fixado e converte as variáveis em JSON de realm. O JSON
**não contém segredos**: os segredos ficam como `$(env:VAR)`, resolvidos pelo config-cli ([E-09](research.md#evidências-e-dados)).

### D-04: versões

| Alternativa | Escolha |
|---|---|
| **Fixar na geração a versão mais recente do Keycloak que tem imagem exata do config-cli (`a.b.c-x.y.z`), recuando o Keycloak quando preciso; PostgreSQL na versão principal testada pelo Keycloak (constante do executor, hoje 18); Caddy fixado na tag estável do momento** | **aceita** (respostas 18b, 39 e 43; Caddy: ASM-006) |
| Tag `latest` a cada deploy | rejeitada (migração de banco sem volta) |

As versões ficam em `deploy/versoes.env`, **versionado**. Não são respostas do questionário, e a
atualização passa por branch feature (resposta 29, "Atualizar versão"). Ver ASM-002.

### D-05: login só Google para pré-cadastrados

O desenho segue o padrão do workspace ([E-11](research.md#evidências-e-dados)), com o primeiro login
restrito (resposta 35).

| Item | Escolha |
|---|---|
| Fluxo de navegador | `navegador-google`: `auth-cookie` (ALTERNATIVE) + `identity-provider-redirector` (ALTERNATIVE, provedor `google`), copiado do focalboard (resposta 36) |
| Fluxo de primeiro login | `primeiro-login-pre-cadastrado`: `idp-detect-existing-broker-user` (REQUIRED) + `idp-auto-link` (REQUIRED), **sem** `idp-create-user-if-unique` |
| Provedor | `google`, `trustEmail=true`, `syncMode=FORCE`, escopo `openid profile email`, segredo `${vault.googleClientSecret}` |
| Realm | `registrationAllowed=false`, `loginWithEmailAllowed=true` |
| Pessoas | usuário = e-mail, `emailVerified=true`, sem credenciais, com papéis e grupos do `.env` |
| Pessoa retirada | vai para a lista `PESSOAS_DESABILITADAS` do realm e é aplicada com `enabled=false` (resposta 51), de forma declarativa e idempotente |

O fluxo de primeiro login é o ponto **não verificado** da pesquisa. O AC-016 o prova com um provedor
OIDC falso.

### D-06: segredos

| Item | Escolha |
|---|---|
| Fonte dos dados | `.env` por ambiente. Uma cópia local fica no repo gerado (ignorada pelo git); a cópia **de referência** fica no servidor, com permissão 600 (resposta 31) |
| CI | só host, porta, usuário, chave SSH e `known_hosts` de Prod |
| Segredo do Google | o deploy grava um arquivo de vault por realm, `<realm>_googleClientSecret` (600, `KC_VAULT=file`), a partir do `.env` (resposta 44) |
| Tokens do GitHub e do GitLab | pedidos quando necessários e **nunca gravados** (ASM-007) |
| Senhas | `secrets` da biblioteca padrão; 32 caracteres de `[A-Za-z0-9_@:+.~=-]`, compatíveis com variável masked do GitLab ([E-15](research.md#evidências-e-dados)) |

### D-07: reimplantação de Dev

| Alternativa | Escolha |
|---|---|
| **adnanh/webhook no host (systemd), em `https://<dominio-dev>/hooks/deploy` atrás do proxy de Dev, validando HMAC (GitHub) ou token (GitLab) e o branch `dev`** | **aceita** (respostas 21 e 27) |
| Git hook local | rejeitada: merge na web não dispara hook local |
| Timer de verificação periódica | rejeitada pelo cliente |

O webhook escuta só em `127.0.0.1:9001`. Pacote `webhook` no Debian/Ubuntu; na família RHEL, binário
oficial com checksum SHA-256 conferido.

### D-08: implantação de Prod

| Item | Escolha |
|---|---|
| Runner | hospedado pelo provedor, via SSH (resposta 22) |
| Chave do pipeline | exclusiva, instalada com `command=` forçado em `authorized_keys` do usuário de serviço (só executa o deploy) e `no-pty`, `no-port-forwarding`, `no-agent-forwarding`, `no-X11-forwarding` |
| Host | `known_hosts` fixado no secret, capturado na preparação do servidor |
| Gatilho | push em `main` (merge); PR/MR só valida |
| Recriação | só o que mudou (`docker compose up -d`), com dump do banco antes de trocar a versão do Keycloak (resposta 54) |

### D-09: proxy por ambiente

| Modo | Como funciona |
|---|---|
| `caddy` | container Caddy fixado, em `network_mode: host`, com HTTPS automático nos domínios público e admin |
| `existente` | o executor gera o trecho de configuração (Nginx) e o mostra com as instruções; é a exceção "sem saída programática" do pedido, pois cada proxy é configurado de um jeito. Se o proxy roda numa rede Docker, o Keycloak entra nessa rede (ASM-005) |

Nos dois modos:

- o domínio público libera só `/realms/` e `/resources/`;
- o domínio admin libera tudo;
- `/hooks/deploy` existe só em Dev;
- a porta 9000 (management) nunca passa pelo proxy ([E-07](research.md#evidências-e-dados)).

O Keycloak publica a porta HTTP só em `127.0.0.1`.

### D-10: admin

Um serviço one-shot `admin-permanente`, com a imagem do Keycloak e `kcadm.sh` (padrão adm-imovel,
resposta 45):

1. cria o admin permanente;
2. prova que ele entra;
3. só então apaga o temporário.

É idempotente. O console fica em `KC_HOSTNAME_ADMIN`, um domínio separado ([E-05](research.md#evidências-e-dados), resposta 41).

### D-11: servidor

- Usuário de serviço `keycloak-implantador`, no grupo `docker`.
- Diretório `/opt/keycloak-implantador/<servico>-<ambiente>/`, com `repo/` (clone por deploy key só
  leitura), `.env`, `vault/`, `backups/`, `logs/` e `bin/`.
- O usuário SSH do operador, com sudo, faz só a preparação.
- Docker Engine e plugin compose instalados pelo repositório oficial da Docker (resposta 11).
- Firewall liberado com confirmação (resposta 40).

### D-12: testes

pytest com saída TAP lida pelo gate (resposta 30):

- **unitários e de contrato:** sem rede; HTTP simulado com `responses`; SSH com executor falso;
- **integração:** Docker no WSL (resposta 47). Keycloak real, PostgreSQL, config-cli, Caddy com
  `tls internal`, sshd em container, e um **segundo realm do Keycloak como provedor OIDC falso no
  lugar do Google**.

O teste troca só o tipo do provedor (`google` → `oidc`), preservando alias, fluxos e mapeamentos. O
login real com o Google não é automatizável: fica como validação manual delegada ao cliente (TDD §9).

## Decisão e justificativa

A decisão são as alternativas marcadas como **aceitas** acima. As de produto vêm das respostas
literais do [PRD](prd.md#validação-com-o-cliente); as técnicas (D-03 renderizador, D-07 escuta
local, D-08 comando forçado, D-09 host network, D-11 usuário de serviço, D-12 provedor falso) seguem
as evidências da [pesquisa](research.md#evidências-e-dados) e são revisáveis. As suposições ligadas a
elas (ASM-001 a ASM-008) foram confirmadas pelo cliente em 2026-12-16.

## Consequências e riscos

**Ganhos:**

- um projeto novo ganha Keycloak em Dev e Prod respondendo perguntas;
- a configuração é declarativa e reaplicável;
- segredos fora do git;
- só pessoas pré-cadastradas entram.

**Custos:**

- dois runtimes de ferramenta (Python e containers);
- código de operação copiado em cada repo gerado;
- o config-cli limita a versão do Keycloak;
- o webhook de Dev expõe um caminho HTTPS protegido por assinatura.

**Riscos e mitigação:** [TDD §6](design.md#6-riscos-e-mitigação). **Reversão:** [TDD §11](design.md#11-reversão-e-recuperação).

## Validade, revisão e substituição

Revisar quando:

- o config-cli deixar de ser mantido ou não acompanhar uma versão principal do Keycloak;
- o Keycloak mudar os fluxos de broker ou o hostname v2;
- o Google oferecer API estável para clients OAuth Web;
- o cliente pedir frontend, macOS, DNS por API ou outro provedor de identidade.

Qualquer substituição gera um ADR novo, preservando este.

## Respostas e aprovação

As 54 respostas literais estão no [PRD](prd.md#validação-com-o-cliente) (AskUserQuestion, Claude
Code, 2026-12-16). Afetam este ADR: 1, 10, 11, 13, 14, 18, 18b, 21, 22, 24, 25, 27, 30, 31, 33,
35 a 45, 47 a 49, 51, 52 e 54. As suposições técnicas ASM-001 a ASM-008, confirmadas em 2026-12-16, estão na
[spec](spec.md#suposições).
