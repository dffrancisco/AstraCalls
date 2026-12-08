# AGENTS.md — AstraCalls

Guia de rotina para quem (pessoa ou agente) for buildar, publicar e implantar o
AstraCalls. Foco na **build da imagem Docker** e no **deploy**.

## Regra de ouro da imagem: multi-arch obrigatório

A imagem `astraonline/astracalls` **precisa servir `linux/amd64` E `linux/arm64`**.
O `Dockerfile` é arch-aware (compila o codec MLow com NEON no ARM e baseline
SSE2 no x86). Uma build single-arch (`docker build` comum) gera um manifesto de
uma arquitetura só — **isso é considerado quebrado**.

## Como buildar: via CI (nunca na VPS de produção)

O build multi-arch é feito **na CI**, com build **nativo por arquitetura** (sem
QEMU):

- **amd64** → runner x86 do GitHub (`ubuntu-latest`)
- **arm64** → runner ARM **efêmero** do Ubicloud (`ubicloud-standard-8-arm`)

Cada job publica por **digest**; um job `merge` monta o **manifest list** nas
tags finais. Workflow: [`.github/workflows/docker-multiarch.yml`](.github/workflows/docker-multiarch.yml).

### Gatilhos

| Evento | Resultado |
|--------|-----------|
| push em `develop` / `main` | publica `:develop` (ou `:main`) multi-arch |
| tag `v*` | publica `:vX.Y.Z` + `:latest` multi-arch |
| manual (`workflow_dispatch`) | roda sob demanda |

Ou seja: **para gerar imagem nova, basta dar push** (ou criar a tag de versão).
Não é necessário — nem recomendado — buildar imagem na VPS.

### Pré-requisitos (configurar uma vez)

- Repositório conectado ao **Ubicloud** (GitHub Actions runners), para o label
  `ubicloud-standard-8-arm` resolver numa VM ARM efêmera.
- Secrets do repositório: `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`.
- O checkout usa `submodules: recursive` (o `opus_mlow` é submódulo).

### Por que não buildar na VPS

O build arm64 na VPS depende de emulação QEMU e, somado às bases das duas
arquiteturas, estoura o disco (cronicamente ~90%+) e pode derrubar o Postgres.
Se **em emergência** precisar buildar na VPS, faça **uma arquitetura por vez**
(`buildx --platform linux/<arch>`), com `docker builder prune` + `image prune`
antes e depois, e monte o manifesto com `docker buildx imagetools create`.

## Deploy (Docker Swarm)

```bash
docker service update --with-registry-auth \
  --image astraonline/astracalls:develop wacalls_wacalls
```

Num nó amd64 o manifesto resolve automaticamente para o sub-manifesto amd64.
Sempre verifique o site após o deploy (`https://call.trecofantastico.com.br/`).

## Fluxo do fork (`vyzotech/astracalls`)

Este repositório é um **fork**. Tudo acima descreve o projeto original
(`upstream`, imagem `astraonline/astracalls`); esta seção descreve como o fork é
atualizado, publicado e implantado.

| Remote | Repositório | Uso |
|--------|-------------|-----|
| `origin` | o fork | onde se dá push |
| `upstream` | `AstraOnlineWeb/AstraCalls` | só leitura (`git fetch`) |

**Nunca dê push no `upstream` nem abra PR para ele sem pedido explícito.**
Confira a branch atual (`git status -sb`) antes de qualquer commit, amend ou push.

### Atualizar o fork com o upstream

A `main` do fork é a `upstream/develop` mais os commits próprios do fork por cima.

```bash
git fetch --all --prune
git rebase upstream/develop            # na branch com os commits do fork
go test ./cmd/server/                  # ver nota abaixo se não houver Go
git push --force-with-lease origin HEAD:main
```

- Em conflito, veja primeiro se o upstream já resolveu o mesmo problema; se sim,
  fique com a versão dele e mantenha só o que ainda é exclusivo do fork. Depois
  ajuste a mensagem do commit para descrever o que sobrou.
- Sem Go na máquina, rode os testes num container:

  ```bash
  docker run --rm -v "$PWD":/src -w /src \
    -v astracalls-gomod:/go/pkg/mod -v astracalls-gocache:/root/.cache/go-build \
    golang:1.26.10-bookworm go test ./cmd/server/
  ```

### Gerar e publicar a imagem do fork

A CI **não** publica a imagem do fork: o workflow envia para
`astraonline/astracalls`, só dispara em `develop`, tag `v*` ou manualmente, e o
fork não tem os runners Ubicloud (os jobs ficam na fila). A build é feita na
**máquina de desenvolvimento** (nunca na VPS), logado no Docker Hub como
`vyzotech`:

```bash
git submodule update --init --recursive
SHA=$(git rev-parse --short HEAD)
docker buildx build --platform linux/amd64 \
  --build-arg BUILD_REV=$(git rev-parse HEAD) --build-arg BUILD_VERSION=develop \
  -t vyzotech/astracalls:$SHA -t vyzotech/astracalls:develop --push .
docker buildx imagetools inspect vyzotech/astracalls:$SHA
```

- Builde a partir do commit que está na `main` do fork, com a árvore limpa.
- Cada publicação leva duas tags: o hash curto do commit (fixa, serve de
  rollback) e `:develop` (sobrescrita a cada publicação).
- A imagem do fork é **só `linux/amd64`**; a regra de multi-arch vale para a
  `astraonline/astracalls`. Para publicar arm64 também é preciso instalar o QEMU
  binfmt na máquina de build e montar o manifesto das duas arquiteturas.

### Deploy do fork

Publicar não implanta. Na VPS, use a tag do commit (o Swarm pode não puxar de
novo uma `:develop` que já tem em cache):

```bash
docker service update --with-registry-auth \
  --image vyzotech/astracalls:<sha> wacalls_wacalls
```

## Versionamento

Não corte versão (tag `v*` / release / `CHANGELOG`) sem pedido explícito.
Correções na `develop` são livres. Atualize o `CHANGELOG.md` ao cortar release.
