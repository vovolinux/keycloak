<!-- onp-spec:documentation-contract=v1 -->

# PRD: implantador keycloak

> feature: implantador-keycloak
> status: revisado

[ADR](adr.md) · [TDD](design.md) · [Spec](spec.md) · [Tarefas](tasks.md) · [Pesquisa](research.md)

## Pedido original do cliente

> planejar uma implementação de keycloak para executar em container docker, contendo no readme instruções para configuração, acesso e publicação em servidores linux. Deve existir um questionário inicial para pedir todas as informações necessárias ao funcionamento do keycloak após o deploy. Inicialmente o questionário deve pedir endereço do servidor para publicação, ambiente (Produtivo ou Desenvolvimento), nome do serviço, domínio, nome do container, login e senha do admin, login e senha dos usuários de cada healm, nomes dos healms desejados. Todos esses dados que forem solicitados devem ser mantidos em arquivos .env, com arquivos .env-example comentados o que é cada variável do env. Ao final, teremos um repositório com scripst shell, python e qualquer outra linguagem, sozinha ou em conjunto com outras, e o repositório deve ser uma aplicação que colhe os dados para preparar, configurar, instruir como usar e implantar o keycloak, do início ao fim, para autenticação e autorização em projetos de qualquer finalidade. A idéia central desse repositório é automatizar a configuração e implantação de um serviço de keycloak para qualquer projeto. Para as linguagens utilizadas, preferir sempre importação de bibliotecas estáveis e seguras, usando hardcoded com código nativo puro da linguagem somente quando não existir biblioteca que já implementa o que o projeto precisar. Pergunte-me sempre em caso de dúvidas e decisões para não inferir ou calcular algo que possa ser decidido por mim. O projeto precisa ser totalmente portável, livre de prompts para AIs e ações intermediárias. comandos como install, configure, create-repo, etc devem guiar o usuário que estiver executando. O README deve indicar os scripts que fazem algo e os scripts fazerem o algo que o usuário quer, ou seja, não desejo que o usuário tenha instruções do tipo "Execute o comando `xpto --eita` no terminal", a não ser que não haja uma saída lógica e programática que possa ser executada por um script ou programa com perguntas. Não pretendo criar frontend inicialmente por se tratar de script para devops e desenvolvedores. Não cometa erros. Pergunte.

Fonte: comando `/onp-spec-driven` no Claude Code, em 2026-12-16. As respostas às perguntas de
esclarecimento, dadas na mesma sessão, estão em [Validação com o cliente](#validação-com-o-cliente).

## Problema, público e contexto

**Palavras do cliente:** "automatizar a configuração e implantação de um serviço de keycloak para
qualquer projeto", com um questionário que pede tudo o que o Keycloak precisa para funcionar depois
do deploy, dados mantidos em `.env` com `.env-example` comentado, e comandos que guiam quem executa,
sem instruções manuais.

**Interpretação da equipe**, refinada pelas respostas de 2026-12-16:

- **Dois repositórios.** O executor (este, `keycloak-install`) "não deve gerenciar implantações, deve
  guiar e implantar". Para cada Keycloak implantado ele **gera outro repositório**, autossuficiente,
  onde ficam os `.env`. Os `.env` não ficam no executor.
- **Dois ambientes por repositório gerado,** em servidores Linux distintos:
  - Desenvolvimento: `start-dev`, reimplantado por webhook a cada merge em `dev`;
  - Produção: `start --optimized`, implantado pelo pipeline do GitHub ou GitLab a cada merge em `main`.
- **Login só pelo Google, com pré-cadastro.** O pedido original falava em "login e senha dos usuários
  de cada realm". O cliente reviu isso e pediu login só pelo Google, como no focalboard e no
  adm-imovel. Só entram os e-mails pré-cadastrados, com papéis e grupos.

**Público:** devops e desenvolvedores que operam pela linha de comando, em Linux, WSL ou Windows
nativo. Não há frontend nesta versão.

**Contexto do workspace:** o adm-imovel e o focalboard já autenticam com Keycloak e Google. O
`auth-vovolinux` tem specs para separar esse Keycloak. Esses projetos são **entradas de leitura**:
este executor não os altera (ver [Regras de produto e domínios](#regras-de-produto-e-domínios)).

## Resultados desejados e métricas

| Resultado | Linha de base (2026-12-16) | Meta | Fonte |
|---|---|---|---|
| Keycloak de um projeto novo no ar, Dev e Prod, só respondendo perguntas | configuração manual por projeto (compose, proxy, realm, CI); tempo não medido | do questionário ao login funcionando sem editar arquivos à mão nem digitar comandos além do script de entrada; passos manuais só no Google Cloud Console e no DNS | AC-004, AC-010, AC-030, AC-032, AC-045 |
| Mudança de código chega aos ambientes pelo fluxo de branches | — | merge em `dev` reimplanta Dev; merge em `main` implanta Prod | AC-030, AC-032 |
| Segredos fora do git | — | nenhum `.env`, vault ou token versionado ou gravado fora do lugar previsto | AC-012, AC-025, AC-029 (P-003, P-005) |
| Acesso restrito | — | só e-mails pré-cadastrados entram, e só pelo Google | AC-016, AC-017, AC-018 |

Não há dados de tempo atual de implantação. A métrica de duração fica como coleta futura: o
`keycloak-implantador` registra no log o início e o fim de cada etapa (TDD §12).

## Requisitos e prioridades

| Requisito | Palavras do cliente / origem | Prioridade | Critérios na spec |
|---|---|---|---|
| Preparar a máquina do operador | "comandos como install ... devem guiar"; respostas 12 e 42 | alta | AC-001, AC-002, AC-003 |
| Questionário completo por ambiente | "questionário inicial para pedir todas as informações"; respostas 8, 17 e 35 a 38 | alta | AC-004, AC-005, AC-007, AC-008 |
| Senhas geradas | resposta 25 ("Sempre gerar") | alta | AC-006 |
| Comandos guiados, sem flags nem instruções manuais | "não desejo que o usuário tenha instruções do tipo 'Execute o comando...'" | alta | AC-009, AC-044 |
| Repositório gerado com `.env` e `.env-example` comentado | "mantidos em arquivos .env, com arquivos .env-example comentados"; respostas 10, 13 e 49 | alta | AC-010, AC-011, AC-012 |
| Versões fixadas na geração | respostas 15, 39 e 43 | alta | AC-013 |
| Livre de prompts de IA | "livre de prompts para AIs"; resposta 32 | alta | AC-014 |
| Login só Google, só pré-cadastrados | respostas 33 e 35 a 37 | alta | AC-015 a AC-018 |
| Clients, papéis e grupos | resposta 6 | alta | AC-019 |
| Admin permanente e console separado | respostas 41 e 45 | alta | AC-020, AC-021 |
| Preparar servidores (SSH, Docker, firewall, `.env`, DNS) | "publicação em servidores linux"; respostas 2, 11, 16, 40 e 50 | alta | AC-022 a AC-026 |
| Criar repositório remoto com pipeline | respostas 9, 14, 18 e 23 | alta | AC-027, AC-028, AC-029 |
| Dev reimplanta no merge em `dev` | respostas 20, 21 e 27 | alta | AC-030, AC-031 |
| Prod implanta no merge em `main` | respostas 14, 19, 22 e 54 | alta | AC-032 a AC-036 |
| Operações de manutenção | respostas 29, 49 e 51 | média | AC-037 a AC-043 |
| README e integração dos projetos | "README ... instruções para configuração, acesso e publicação"; "instruir como usar" | alta | AC-044, AC-045 |

## Escopo e exclusões

**Entra:**

- Executor `keycloak-install` com o script de entrada `keycloak-implantador` (e `.ps1`/`.cmd` no
  Windows nativo). Faz: install, configure (questionário), guia do Google, geração do repositório,
  create-repo, preparação dos servidores, envio do código e acompanhamento.
- Repositório gerado e autossuficiente, com:
  - compose (Keycloak, PostgreSQL, Caddy opcional);
  - modelos de realm para o keycloak-config-cli;
  - scripts de servidor (deploy, admin permanente, backup);
  - webhook de Dev;
  - pipeline de Prod (GitHub Actions ou GitLab CI);
  - README;
  - menu `keycloak-implantador` de operação: editar configuração, recuperar `.env`, nova feature,
    atualizar versão, backup e restore, rotacionar senhas, remover ambiente.
- Provedores: GitHub.com, GitHub Enterprise Server, GitLab.com e GitLab self-hosted.
- Servidores: Debian, Ubuntu e família RHEL.

**Fica fora desta versão (decisões do cliente ou limites técnicos):**

- Frontend ("Não pretendo criar frontend inicialmente").
- Criar registros DNS por API (resposta 50: "Orientar e verificar").
- Criar credenciais OAuth do Google por API: não há API pública estável ([pesquisa E-12](research.md#evidências-e-dados)).
- Login por usuário e senha nos realms, cadastro próprio e outros provedores além do Google
  (resposta 33).
- Backup agendado, retenção automática e cluster do Keycloak: não pedidos.
- macOS como máquina do operador (resposta 12).
- Gerenciar várias implantações a partir do executor (resposta 10).

## Regras de produto e domínios

**Invariantes:**

- Os `.env` nunca vão ao git. O servidor guarda a cópia usada pelos deploys, e o CI guarda só as
  credenciais SSH (respostas 13 e 31).
- **Todos os dados solicitados ficam no `.env`** (pedido original e resposta 49): realms, clients,
  papéis, grupos e e-mails também. Arquivos versionados levam código, modelos e versões fixadas, que
  não são respostas do questionário.
- Senhas são sempre geradas e nunca aparecem em log nem na tela durante as operações. A exceção é o
  resumo final de integração, que diz onde cada segredo está, sem mostrá-lo.
- Nenhum comando exige flags: tudo é guiado por perguntas.
- Nenhum prompt, configuração ou instrução de IA nos artefatos entregues. `.claude/` e `.spec/`
  ficam só como ferramenta de desenvolvimento deste repositório (resposta 32).
- Toda pergunta de decisão vai ao cliente; a equipe não infere (pedido original).

**Domínios:** `implantacao`, `ci-cd` e `configuracao-keycloak`, todos novos neste repositório.

**Projetos anteriores lidos:** adm-imovel (`auth/`), focalboard (`keycloak/`) e auth-vovolinux
(`separar-auth`, `painel-adm`). Deles vêm padrões reaproveitados (login Google, vault de arquivo,
admin permanente, redirecionamento direto). Este executor **não altera** esses projetos nem suas
regras. A revisão de impacto está em `governance.json`.

## Dependências, riscos e suposições

**Dependências externas:**

- imagens `quay.io/keycloak/keycloak`, `adorsys/keycloak-config-cli`, `postgres`, `caddy` e
  `python` (renderizador);
- pacote ou binário adnanh/webhook;
- APIs do GitHub e do GitLab;
- Google Cloud Console;
- provedor de DNS do cliente.

**Riscos principais** (detalhes e mitigação no [TDD §6](design.md#6-riscos-e-mitigação)):

- o config-cli ficar atrás do Keycloak;
- o fluxo "só pré-cadastrados" não se comportar como esperado;
- limites de plano do GitHub e do GitLab;
- Windows nativo sem Python;
- proxy existente em rede Docker.

**Suposições:** ASM-001 a ASM-008 da [spec](spec.md#suposições), confirmadas pelo cliente em 2026-12-16.

## Validação com o cliente

Perguntas feitas pelo AskUserQuestion no Claude Code, em 2026-12-16. As respostas estão literais,
na ordem em que foram dadas:

| # | Pergunta (resumo) | Resposta literal |
|---|---|---|
| 1 | Linguagem base | "Python + entrada shell (Recomendado)" |
| 2 | De onde publicar | "Da máquina do operador via SSH" |
| 3 | Banco de dados | "PostgreSQL em container (Recomendado)" |
| 4 | HTTPS/proxy | "Perguntar no questionário" |
| 5 | "healm" = realm; usuários por realm | "Realm; vários usuários/realm" (depois revista pela resposta 33) |
| 6 | Autorização no questionário | "Clients (aplicações OIDC), Roles (papéis), Groups (grupos)" |
| 7 | Ambiente Desenvolvimento | "Servidor remoto, modo dev" |
| 8 | Significado dos campos | "IP/host SSH; URL; serviço compose" |
| 9 | O que faz o create-repo | "Repo remoto (GitHub/GitLab)" |
| 10 | Quantas implantações por cópia | "Esse repositório não deve gerenciar implantações, deve guiar e implantar. ele é um executor de implantação de Keycloak, dessa forma, os .env devem estar no repositório do keycloak que será implantado e não no repositório que faz a implantação." |
| 11 | Docker ausente no servidor | "Instalar se faltar (Debian/Ubuntu/RHEL)" |
| 12 | SO do operador | "Linux, Windows nativo, Windows via WSL" |
| 13 | `.env` no git | "Não versionar (Recomendado)" |
| 14 | Repo gerado autossuficiente | "O repositório deve ser autosuficiente para executar o deploy configurado no próprio repositório, para github e para gitlab. O projeto do keycloak implantado já deve ser configurado para executar deploy automático para Merges nas branchs. branch dev, executa deploy em dev. merge na main executa deploy na main. Features devem ser criadas, alteradas e implementadas em branchs especializadas para as funcionalidades. Merge aprovado nas branchs starta deploy delas no repositório." |
| 15 | Versão do Keycloak | "Sempre a mais recente" (refinada pelas respostas 18b e 43) |
| 16 | Autenticação SSH | "Chave, ou cria a chave" |
| 17 | Coleta por ambiente | "Tudo separado por ambiente" |
| 18 | Fluxo de branches e aprovação | "Confirmo; proteger se possível" |
| 18b | Momento da versão "mais recente" | "Na geração, fixada (Recomendado)" |
| 19 | Como o pipeline chega ao servidor | "Quando a execução for local em dev, não tem pipeline, é só execução local. Para-se a execução atual e reinicia-se o container com o novo código na branch dev. Se for PRD, então é pipeline que será criada pelo mesmo script que cria o repositório." |
| 20 | Onde roda Dev | "o ambiente de desenvolvimento será um container docker rodando em servidor remoto em dev. Quando ocorrer merge em dev, deve startar um processo que derruba o container em execução e recria o container com o novo código em dev" |
| 21 | Gatilho de Dev | "Automático por git hook", revisto após o aviso de que merge na web não dispara hook local: "Webhook para o servidor" |
| 22 | Runner de Prod | "Runner hospedado via SSH" |
| 23 | Provedores | "GitHub.com, GitLab.com, GitLab self-hosted, GitHub Enterprise Server" |
| 24 | Ferramenta de realms | "keycloak-config-cli (Recomendado)" |
| 25 | Senhas | "Sempre gerar" |
| 26 | Idioma | "Português (PT-BR)" |
| 27 | Exposição do webhook | "Caminho no domínio de Dev" |
| 28 | HTTPS em Dev | "Sim, mesma pergunta de proxy" |
| 29 | Operações na v1 | "Atualizar versão do Keycloak, Backup e restore do banco, Rotacionar senhas, Remover ambiente" |
| 30 | Testes | "pytest + saída TAP (Recomendado)" |
| 31 | Fonte do `.env` | "No servidor; CI só tem SSH" |
| 32 | `.claude/` e `.spec/` | "Manter como ferramenta de dev" |
| 33 | Dados dos usuários | "existem projetos em U:\mnt\wsl\PHYSICALDRIVE1p1\workspace que usam keycloak somente com login do google. Quero que os usuários do keycloak sejam usuarios autenticados pelo google se não me engano, o focalboard faz assim, e o adm-imovel usa login com e-mail google. Quero assim. Se for o caso, reveja as decisões anteriores sobre logins e me pergunte o que fazer se tiver dúvida" |
| 34 | Nome da entrada | "keycloak-install"; depois: "keycloak-install, mas muda o nome do script de entrada para 'keycloak-implantador'"; confirmado: "Confirmo" (projeto `keycloak-install`, entrada `keycloak-implantador` no executor e no repo gerado) |
| 35 | Quem entra | "Só e-mails pré-cadastrados" |
| 36 | Tela de login | "Direto para o Google" |
| 37 | Pré-cadastro | "Sim, e-mails + papéis/grupos" |
| 38 | Credenciais OAuth Google | "Uma por ambiente" |
| 39 | PostgreSQL | "Mais recente testada pelo KC" |
| 40 | Firewall | "Liberar com confirmação" |
| 41 | Console admin | "Hostname admin separado" |
| 42 | Pré-requisitos do operador | "Instalar com confirmação" |
| 43 | config-cli sem imagem exata | "Recuar o Keycloak" |
| 44 | Segredo do Google | "Vault de arquivo (padrão adm-imovel)" |
| 45 | Admin do bootstrap | "Trocar por permanente" |
| 46 | Licença | "MIT" |
| 47 | Testes de integração | "Instalar Docker no WSL" |
| 48 | Constituição | "Sim, acrescentar" |
| 49 | Divisão de dados | "Tudo no .env" |
| 50 | DNS | "Orientar e verificar" |
| 51 | Pessoa retirada do `.env` | "Desabilitar" |
| 52 | Dev e Prod no mesmo servidor | "Exigir servidores distintos" |
| 53 | Nomes | "Confirmo" |
| 54 | Deploy de Prod | "Recriar só o que mudou + backup" |

Suposições ASM-001 a ASM-008 da [spec](spec.md#suposições) e pergunta Q-001 confirmadas pelo cliente em 2026-12-16 (todas as opções marcadas; Q-001: "Validação manual minha").
