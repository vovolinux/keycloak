<!-- onp-spec:documentation-contract=v1 -->

# Spec: Implantador keycloak

> feature: implantador-keycloak
> status: pronta

<!--
  Como ler este arquivo (o formato é verificado por `onp-spec audit`):
  - US-xxx = história de usuário · AC-xxx = critério de aceite
    ASM-xxx = suposição · Q-xxx = pergunta em aberto
    São códigos de rastreio: ligam a especificação às tarefas e aos testes.
  - Toda história de usuário precisa de pelo menos um critério de aceite.
  - Todo critério de aceite precisa de Dado/Quando/Então completos.
  - Os códigos são únicos no projeto inteiro (nunca reutilize um número).
  - Suposições e Perguntas em aberto são OBRIGATÓRIAS: se não há nenhuma,
    escreva "Nenhuma." — mas desconfie: quase toda feature esconde uma.
-->

## Contexto

Devops e desenvolvedores precisam colocar um Keycloak de autenticação e autorização no ar, para
qualquer projeto, em Dev e Prod, só respondendo perguntas. O executor `keycloak-install` (entrada
`keycloak-implantador`) gera um repositório autossuficiente que implanta sozinho a cada merge, e só
pessoas pré-cadastradas entram, pelo Google.

## Histórias

### US-001 — Operador prepara a própria máquina

Como operador em Linux, WSL ou Windows nativo, quero que o script de entrada prepare o que falta,
para começar sem instalar nada à mão.

#### AC-001 — Máquina com pré-requisitos fica pronta para uso

- **Dado** uma máquina com Python 3.11 ou mais novo e Git
- **Quando** o operador executa o script de entrada e escolhe "instalar"
- **Então** o executor cria seu ambiente isolado com as dependências fixadas e mostra "pronto para configurar"
- **E** as dependências são instaladas só se o hash de cada pacote conferir com o arquivo de travamento

#### AC-002 — Pré-requisito ausente só é instalado com confirmação

- **Dado** uma máquina sem Python 3.11+ ou sem Git
- **Quando** o operador executa o script de entrada
- **Então** a tela mostra o que falta e o que será instalado (winget no Windows; apt ou dnf no Linux)
- **E** a instalação só acontece depois que o operador confirma
- **E** se o operador recusar, o script encerra explicando o que falta, sem alterar o sistema

#### AC-003 — Linux, WSL e Windows nativo abrem o mesmo menu guiado

- **Dado** o executor copiado numa máquina Linux, WSL ou Windows nativo
- **Quando** o operador executa a entrada do seu sistema (`keycloak-implantador`, `keycloak-implantador.ps1` ou `keycloak-implantador.cmd`)
- **Então** o mesmo menu numerado aparece, com as opções install, configure, create-repo, preparar, enviar, status e implantação completa

### US-002 — Operador responde o questionário da implantação

Como operador, quero responder perguntas guiadas sobre Dev e Prod, para o executor saber tudo o que o
Keycloak precisa depois do deploy.

#### AC-004 — Questionário coleta todos os dados de cada ambiente

- **Dado** o operador no comando configure
- **Quando** ele responde as perguntas de Desenvolvimento e depois as de Produção
- **Então** cada ambiente tem gravados no seu `.env`: endereço, porta e usuário SSH, chave SSH, nome do serviço, nome do container, porta local, domínio público, domínio admin, modo de proxy, login do admin, Client ID e Secret do Google, realms, papéis, grupos, clients e pessoas pré-cadastradas com papéis e grupos

#### AC-005 — Resposta inválida é recusada com explicação e a pergunta se repete

- **Dado** o operador respondendo o questionário
- **Quando** ele informa um domínio, e-mail, porta, nome de container ou nome de realm inválido ou repetido
- **Então** a tela explica o problema e repete a mesma pergunta, sem gravar o valor inválido

#### AC-006 — Nenhuma senha é perguntada: todas são geradas fortes

- **Dado** o questionário em andamento
- **Quando** o executor precisa da senha do admin, do banco, do admin temporário, dos clients confidenciais ou do webhook
- **Então** ele gera cada uma com 32 caracteres de um conjunto aceito pelas variáveis mascaradas do GitLab, sem perguntar ao operador
- **E** duas gerações nunca produzem a mesma senha

#### AC-007 — Dev e Prod no mesmo servidor são recusados

- **Dado** o operador respondendo os dados de Produção
- **Quando** ele informa o mesmo endereço de servidor já usado em Desenvolvimento
- **Então** a tela avisa que Dev e Prod precisam de servidores distintos e pede outro endereço

#### AC-008 — Guia do Google mostra exatamente o que cadastrar e pede as credenciais

- **Dado** os realms e o domínio público de um ambiente já informados
- **Quando** o questionário chega à etapa do Google
- **Então** a tela mostra o link do Google Cloud Console e a URI de redirecionamento exata de cada realm (`https://<dominio>/realms/<realm>/broker/google/endpoint`)
- **E** espera o operador confirmar que criou a credencial, para então pedir o Client ID e o Client Secret daquele ambiente

#### AC-009 — Nenhum comando exige flags nem parâmetros

- **Dado** qualquer comando do executor ou do repositório gerado
- **Quando** o operador o escolhe no menu ou o executa sem argumentos
- **Então** o comando funciona só com perguntas, e nenhum parâmetro obrigatório existe

### US-003 — Executor gera o repositório da implantação

Como operador, quero receber um repositório pronto e autossuficiente, para guardar e implantar o
Keycloak do projeto.

#### AC-010 — Repositório gerado vem completo e com os branches main e dev

- **Dado** o questionário concluído e uma pasta de destino vazia
- **Quando** o executor gera o repositório
- **Então** a pasta contém os `.env` e `.env-example` de cada ambiente, o compose, o Dockerfile do Keycloak, o renderizador de realms, os scripts de servidor, o webhook, o pipeline do provedor escolhido, o menu `keycloak-implantador`, o README, a LICENSE MIT e o `.gitignore`
- **E** o repositório git local tem os branches `main` e `dev`
- **E** uma pasta de destino que não esteja vazia é recusada

#### AC-011 — Toda variável do `.env` está explicada no `.env-example`, sem segredos

- **Dado** um repositório gerado
- **Quando** se compara o `.env` com o `.env-example` de cada ambiente
- **Então** os dois têm exatamente as mesmas variáveis
- **E** cada variável do `.env-example` tem um comentário dizendo o que é
- **E** nenhum valor secreto aparece no `.env-example`

#### AC-012 — Arquivos `.env` e segredos nunca entram no git

- **Dado** um repositório gerado com os `.env` preenchidos
- **Quando** todos os arquivos são adicionados ao git
- **Então** nenhum `.env`, arquivo de vault ou chave privada fica preparado para commit

#### AC-013 — Versões fixadas: Keycloak mais recente com par exato do config-cli

- **Dado** que a versão mais recente do Keycloak não tem imagem exata do keycloak-config-cli
- **Quando** o executor resolve as versões na geração
- **Então** ele fixa o Keycloak na versão mais recente que tem imagem exata do config-cli, fixa essa tag do config-cli, o PostgreSQL na versão principal testada pelo Keycloak e a tag estável do Caddy em `deploy/versoes.env`
- **E** a tela avisa qual versão do Keycloak foi escolhida e por quê

#### AC-014 — Nenhum prompt ou arquivo de IA nos artefatos entregues

- **Dado** o código do executor e um repositório gerado
- **Quando** se procura por arquivos e instruções de assistentes de IA
- **Então** não há `CLAUDE.md`, `AGENTS.md`, pasta `.claude`, `.cursor` ou similar, nem texto de prompt para IA

### US-004 — Pessoa pré-cadastrada entra só pelo Google

Como pessoa autorizada de um projeto, quero entrar com minha conta Google, para acessar o sistema sem
criar senha. E quem não foi cadastrado não deve entrar.

#### AC-015 — Realm é aplicado só com o Google como meio de entrada

- **Dado** um `.env` com um realm, suas pessoas e as credenciais do Google
- **Quando** o deploy aplica a configuração
- **Então** o realm existe com cadastro próprio desligado, o provedor Google ligado e o segredo do Google lido do vault (fora do banco)

#### AC-016 — Pessoa pré-cadastrada entra e recebe seus papéis e grupos

- **Dado** uma pessoa pré-cadastrada com papéis e grupos no realm
- **Quando** ela entra pelo provedor de identidade com o mesmo e-mail
- **Então** o login conclui na conta dela, já com os papéis e grupos configurados

#### AC-017 — E-mail não cadastrado é recusado

- **Dado** um e-mail que não está pré-cadastrado no realm
- **Quando** a pessoa tenta entrar pelo provedor de identidade
- **Então** o login é recusado
- **E** nenhum usuário novo é criado no realm

#### AC-018 — A página de login leva direto ao Google, sem formulário de senha

- **Dado** um realm aplicado
- **Quando** alguém abre a página de login do realm
- **Então** é redirecionado direto ao provedor Google, sem ver um formulário de usuário e senha

#### AC-019 — Clients, papéis e grupos são aplicados e reaplicar não duplica

- **Dado** um realm com um client público, um client confidencial, papéis e grupos no `.env`
- **Quando** a configuração é aplicada duas vezes seguidas
- **Então** o client público usa PKCE, o confidencial usa o segredo do `.env`, papéis e grupos existem com seus vínculos
- **E** nenhum item aparece duplicado depois da segunda aplicação

### US-005 — Administrador usa o console com segurança

Como administrador, quero um admin permanente num endereço próprio, para administrar sem o aviso de
admin temporário e sem expor o console no domínio público.

#### AC-020 — Admin permanente entra e o temporário deixa de existir

- **Dado** o primeiro deploy de um ambiente
- **Quando** o deploy termina
- **Então** o admin com o login do questionário e a senha gerada entra no console
- **E** o admin temporário do bootstrap não existe mais

#### AC-021 — Console só abre no domínio admin

- **Dado** um ambiente no ar
- **Quando** alguém abre `/admin` no domínio público
- **Então** o acesso é bloqueado
- **E** o mesmo console abre normalmente no domínio admin

### US-006 — Operador prepara os servidores

Como operador, quero que o executor prepare cada servidor Linux por SSH, para não configurar nada à
mão no servidor.

#### AC-022 — Chave SSH existente ou nova, com a senha usada uma única vez

- **Dado** um servidor que aceita senha SSH e um operador sem chave para ele
- **Quando** o operador escolhe gerar uma chave nova
- **Então** o executor gera um par Ed25519, instala a chave pública no servidor usando a senha uma única vez e passa a conectar sem senha

#### AC-023 — Docker ausente só é instalado com confirmação

- **Dado** um servidor Debian, Ubuntu ou da família RHEL sem Docker
- **Quando** o operador escolhe preparar o servidor
- **Então** a tela mostra que vai instalar o Docker Engine e o plugin compose pelo repositório oficial da Docker
- **E** só instala depois da confirmação
- **E** um servidor de outra distribuição recebe uma explicação e nada é alterado

#### AC-024 — Firewall ativo é liberado só com confirmação e nunca desligado

- **Dado** um servidor com ufw ou firewalld ativo
- **Quando** o executor prepara o servidor
- **Então** a tela mostra as regras que vai criar para as portas 80 e 443
- **E** só as aplica depois da confirmação
- **E** o firewall continua ativo

#### AC-025 — `.env` e vault chegam ao servidor protegidos e sem aparecer na tela

- **Dado** um ambiente preparado
- **Quando** o executor envia o `.env` e o segredo do Google ao servidor
- **Então** os arquivos ficam no diretório do ambiente com permissão só para o usuário de serviço
- **E** nenhum segredo aparece na saída do executor

#### AC-026 — DNS: registros mostrados e resolução verificada antes de seguir

- **Dado** domínios que ainda não apontam para o servidor
- **Quando** o executor verifica o DNS
- **Então** a tela mostra cada registro A a criar (nome e IP)
- **E** só segue quando todos os domínios resolvem para o servidor, oferecendo verificar de novo ou parar

### US-007 — Operador cria o repositório remoto com o pipeline

Como operador, quero que o create-repo crie o repositório no GitHub ou no GitLab já configurado,
para não mexer na interface do provedor.

#### AC-027 — GitHub (github.com e Enterprise Server) fica configurado

- **Dado** um token do GitHub e um repositório gerado
- **Quando** o operador escolhe criar o repositório no GitHub (github.com ou Enterprise Server)
- **Então** um repositório privado é criado, com deploy keys só leitura para Dev e Prod, os secrets SSH do pipeline de Prod e o webhook de Dev com segredo
- **E** a proteção de `dev` e `main` é aplicada quando o plano permite; quando não permite, a tela avisa e segue

#### AC-028 — GitLab (gitlab.com e self-hosted) fica configurado

- **Dado** um token do GitLab e um repositório gerado
- **Quando** o operador escolhe criar o projeto no GitLab (gitlab.com ou self-hosted)
- **Então** um projeto privado é criado, com deploy keys só leitura, variáveis mascaradas e protegidas do pipeline, webhook filtrado no branch `dev` com token, e `dev` e `main` protegidos
- **E** a aprovação obrigatória é configurada quando o plano permite; quando não permite, a tela avisa e segue

#### AC-029 — Tokens do provedor nunca são gravados

- **Dado** um create-repo concluído
- **Quando** se procura o token usado no repositório gerado, no estado do executor e na saída
- **Então** o token não aparece em nenhum deles

### US-008 — Desenvolvedor vê o merge em dev no ar em Desenvolvimento

Como desenvolvedor, quero que o merge em `dev` reimplante Desenvolvimento sozinho, para testar sem
pedir deploy.

#### AC-030 — Push assinado em dev recria os containers com o código novo

- **Dado** o servidor Dev preparado e o receptor do webhook ativo
- **Quando** chega um aviso de push no branch `dev` com assinatura válida
- **Então** os containers de Dev são derrubados e recriados com o código do commit avisado

#### AC-031 — Aviso sem assinatura válida ou de outro branch não reimplanta

- **Dado** o receptor do webhook de Dev ativo
- **Quando** chega um aviso com assinatura inválida, sem assinatura ou de outro branch
- **Então** nada é reimplantado e a recusa fica registrada no log

### US-009 — Equipe publica em Produção pelo merge em main

Como equipe, quero que o merge em `main` implante Produção pelo pipeline, de forma segura, para
publicar sem acesso manual ao servidor.

#### AC-032 — Pipeline implanta no merge em main e só valida em PR/MR

- **Dado** o pipeline gerado para o provedor escolhido
- **Quando** há push em `main`
- **Então** o pipeline conecta por SSH ao servidor de Prod, com `known_hosts` fixado, e executa o deploy do commit
- **E** em PR/MR o pipeline só valida, sem implantar

#### AC-033 — A chave do pipeline só consegue executar o deploy

- **Dado** a chave SSH do pipeline instalada no servidor de Prod
- **Quando** alguém a usa para pedir qualquer comando diferente do deploy de um commit válido
- **Então** o servidor recusa, sem abrir shell

#### AC-034 — Deploy de Prod recria só o que mudou e faz backup antes de trocar a versão

- **Dado** Produção no ar
- **Quando** um deploy muda a versão do Keycloak
- **Então** um dump do banco é gravado antes da troca
- **E** só os containers alterados são recriados

#### AC-035 — Dois deploys ao mesmo tempo não se sobrepõem

- **Dado** um deploy em andamento num ambiente
- **Quando** um segundo deploy começa no mesmo ambiente
- **Então** o segundo espera o primeiro terminar antes de mexer nos containers

#### AC-036 — Deploy com falha mostra onde falhou, sem segredos

- **Dado** um deploy em que um serviço não fica saudável
- **Quando** o tempo de espera do health acaba
- **Então** o deploy termina com erro, informando o serviço, a etapa e as últimas linhas do log
- **E** nenhuma senha ou segredo aparece nessa saída
- **E** um deploy só é declarado bem-sucedido com o Keycloak saudável

### US-010 — Operador mantém a implantação pelo repositório gerado

Como operador, quero operações guiadas no próprio repositório gerado, para manter o Keycloak sem o
executor.

#### AC-037 — Atualizar versão abre um branch feature com o novo par de versões

- **Dado** um par Keycloak/config-cli mais novo disponível
- **Quando** o operador escolhe "atualizar versão"
- **Então** é criado um branch `feature/atualiza-keycloak-<versao>` a partir de `dev`, com `deploy/versoes.env` atualizado, e é aberto um PR/MR para `dev`

#### AC-038 — Backup gera dump datado e restore exige confirmação digitada

- **Dado** um ambiente no ar
- **Quando** o operador escolhe "backup"
- **Então** um dump do banco com data e hora é gravado no servidor e listado na tela
- **E** "restaurar" só restaura o dump escolhido depois que o operador digita o nome do ambiente

#### AC-039 — Rotacionar senhas troca tudo e o ambiente continua funcionando

- **Dado** um ambiente no ar
- **Quando** o operador escolhe "rotacionar senhas"
- **Então** as senhas do admin, do banco, dos clients confidenciais, do webhook e a chave do pipeline são trocadas no Keycloak, no banco, no servidor e no provedor
- **E** o admin entra com a senha nova e o Keycloak continua saudável

#### AC-040 — Remover ambiente só apaga dados com confirmação digitada

- **Dado** um ambiente no ar
- **Quando** o operador escolhe "remover ambiente"
- **Então** os containers são derrubados
- **E** os volumes de dados só são apagados se o operador digitar o nome do ambiente

#### AC-041 — Editar configuração atualiza o servidor e desabilita quem saiu

- **Dado** um ambiente no ar com pessoas pré-cadastradas
- **Quando** o operador escolhe "editar configuração", inclui uma pessoa e retira outra
- **Então** o `.env` é baixado do servidor, editado pelas perguntas, devolvido e a configuração é reaplicada
- **E** a pessoa incluída passa a entrar e a pessoa retirada fica desabilitada no Keycloak

#### AC-042 — Nova feature cria o branch a partir de dev

- **Dado** um clone do repositório gerado
- **Quando** o operador escolhe "nova feature" e informa um nome
- **Então** o branch `feature/<nome>` é criado a partir do `dev` atualizado e enviado ao remoto

#### AC-043 — Recuperar `.env` num clone novo

- **Dado** um clone novo do repositório gerado, sem `.env`
- **Quando** o operador escolhe "recuperar .env" para um ambiente
- **Então** o `.env` daquele ambiente é baixado do servidor por SSH e gravado localmente, ignorado pelo git

### US-011 — Projetos consumidores sabem como se integrar

Como desenvolvedor de um projeto que vai usar o Keycloak, quero saber como integrar e acessar, sem
pedir a ninguém.

#### AC-044 — README indica os scripts e o que cada um faz, sem mandar digitar comandos

- **Dado** o README do executor e o do repositório gerado
- **Quando** se lê cada README
- **Então** cada um indica o script de entrada e o que cada opção do menu faz, com configuração, acesso e publicação em servidores Linux
- **E** nenhum README pede para digitar comandos além de executar o script de entrada, salvo os passos sem saída programática (Google Cloud Console, DNS e proxy existente)

#### AC-045 — Resumo de integração por realm e client, sem expor segredos

- **Dado** uma implantação no ar
- **Quando** o operador escolhe "status"
- **Então** a tela mostra, por ambiente, realm e client: issuer, URL de discovery, client ID, URL do console admin e em qual variável do `.env` está cada segredo
- **E** nenhum valor de segredo é exibido
- **E** o mesmo resumo fica registrado no README gerado

## Fora de escopo

- Frontend ("Não pretendo criar frontend inicialmente").
- Criar registros DNS por API (resposta "Orientar e verificar").
- Criar credenciais OAuth do Google por API: não há API pública estável.
- Login por usuário e senha nos realms, cadastro próprio, outros provedores de identidade.
- Backup agendado, retenção automática de backups, cluster do Keycloak.
- macOS como máquina do operador.
- Gerenciar várias implantações a partir do executor.
- Importar realms de instalações existentes (adm-imovel, focalboard, auth-vovolinux).

## Suposições

| ID | Suposição | Status | Resolução |
|---|---|---|---|
| ASM-001 | O repositório remoto é criado **privado** e com **`dev` como branch padrão**, para que PRs/MRs abram contra `dev` | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |
| ASM-002 | As versões fixadas (Keycloak, config-cli, PostgreSQL, Caddy, Python do renderizador) ficam em `deploy/versoes.env`, **versionado**: não são respostas do questionário e a atualização passa por branch feature | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |
| ASM-003 | O questionário pergunta a **porta local** do Keycloak (padrão 8080, publicada só em 127.0.0.1) e, com Caddy, um **e-mail opcional** para avisos do Let's Encrypt | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |
| ASM-004 | Backups ficam no servidor (`backups/`), sob demanda e antes de trocar a versão em Prod, sem retenção automática; o menu oferece baixar um backup para a máquina do operador | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |
| ASM-005 | No modo "proxy existente", o questionário pergunta se o proxy alcança o Keycloak pelo **localhost do servidor** ou por uma **rede Docker** (nome); na rede Docker, o Keycloak entra nessa rede e o webhook de Dev escuta no gateway dela. O trecho gerado é para Nginx | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |
| ASM-006 | Caddy e webhook também têm versão fixada na geração (tag estável mais recente do Caddy; pacote da distro ou release 2.8.3 do webhook com checksum) | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |
| ASM-007 | Tokens do GitHub e do GitLab são pedidos a cada uso (create-repo, rotação, atualizar versão) e nunca gravados; o create-repo pergunta o dono (usuário ou organização) ou o namespace; instâncias GHES e GitLab self-hosted precisam ter runner disponível | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |
| ASM-008 | Nomes derivados: projeto compose = nome do serviço; containers auxiliares `<container>-db`, `<container>-proxy`, `<container>-config`; servidor com o usuário de serviço `keycloak-implantador` e o diretório `/opt/keycloak-implantador/<servico>-<ambiente>/` | confirmada | Confirmada pelo cliente (AskUserQuestion, Claude Code, 2026-12-16) |

## Perguntas em aberto

| ID | Pergunta | Status | Resposta |
|---|---|---|---|
| Q-001 | Como provar o login com o Google real, que nenhum teste automatizado alcança? | respondida | "Validação manual minha" (AskUserQuestion, Claude Code, 2026-12-16): ao final, o cliente recebe instruções e testa o login Google real em Dev; os testes automatizados usam um provedor OIDC falso com os mesmos fluxos |

## Documentos relacionados

[PRD](prd.md) · [ADR](adr.md) · [TDD](design.md) · [Tarefas](tasks.md) · [Pesquisa](research.md)
