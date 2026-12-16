# Constituição — v1.2.0

<!--
  Princípios inegociáveis do projeto. Não são estilo: são restrições.
  P-xxx = princípio (código de rastreio, como US/AC/T).
  Níveis: [DEVE] obrigatório · [RECOMENDADO] forte · [PODE] permitido/explícito.
  Todo [DEVE] precisa de verificação executável — senão o audit acusa
  "princípio sem verificação" (PRINCIPIO_SEM_VERIFICACAO). Formatos:
    - verificação(gate): satisfeita pelo próprio audit (só p/ princípios "meta")
    - verificação(teste): @principle:P-xxx
    - verificação(proibido): `regex` em `glob`
    - verificação(obrigatório): `regex` em `glob`

  Histórico:
    v1.1.0 — P-001 e P-002 (inicialização do onp-spec-driven).
    v1.2.0 (2026-12-16) — P-002 passa a olhar o código Python; P-003 a P-006 criados.
      Autorização do cliente (AskUserQuestion, Claude Code, 2026-12-16): "Sim, acrescentar".
      Origem: feature implantador-keycloak. A v1.1.0 continua no histórico do Git.
-->

## P-001 [DEVE] Todo requisito tem prova executável

Nenhuma feature é declarada pronta sem o audit em modo CI sair limpo (exit 0).
Este princípio é verificado pelo próprio mecanismo do audit (AC_SEM_TESTE,
AC_SEM_PROVA, TASK_CONCLUIDA_SEM_PROVA) — não precisa de teste extra seu.

- verificação(gate): intrínseca ao audit

## P-002 [RECOMENDADO] Segredos nunca em código

Chaves e senhas vêm de variáveis de ambiente ou do `.env`, nunca hard-coded.

- verificação(proibido): `(api[_-]?key|senha|password|token|secret)\s*[:=]\s*['"][^'"$({]{8,}['"]` em `src/**/*.py`

## P-003 [DEVE] Arquivos .env nunca são versionados nos repositórios gerados

Os `.env` de cada ambiente, os arquivos de vault e as chaves privadas ficam fora do git do
repositório gerado. Só os `.env-example` comentados são versionados.

- verificação(teste): @principle:P-003

## P-004 [DEVE] Nenhum prompt ou arquivo de IA nos artefatos entregues

O código do executor (`src/`), os scripts de entrada, os READMEs e todo repositório gerado não
contêm instruções, configurações ou prompts para assistentes de IA. `.claude/` e `.spec/` existem só
como ferramenta de desenvolvimento deste repositório.

- verificação(teste): @principle:P-004

## P-005 [DEVE] Segredos nunca aparecem em logs ou na saída

Senhas, tokens, chaves privadas e segredos de clients não são exibidos na tela nem gravados em
logs, nem em caso de erro. O resumo de integração mostra onde cada segredo está, nunca o valor.

- verificação(teste): @principle:P-005

## P-006 [DEVE] Nenhum comando exige flags

Todo comando do executor e do repositório gerado funciona sem argumentos, guiando quem executa por
perguntas.

- verificação(teste): @principle:P-006
