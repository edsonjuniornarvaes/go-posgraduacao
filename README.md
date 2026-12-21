# go-posgraduacao — CRUD de cervejas em Go

Trabalho da disciplina de Go do curso de Pós-Graduação em Desenvolvimento Web
e Dispositivos Móveis. É uma aplicação web pequena, feita para estudo, que
cadastra cervejas em um banco SQLite e expõe o mesmo CRUD de duas formas:

- uma página HTML com a listagem de cervejas (templates Go + Bootstrap);
- uma API JSON (`/v1/beer`), escolhida pelo header `Accept: application/json`.

> **Status:** projeto de estudo de 2020, sem manutenção ativa. Em dezembro de
> 2026 o README foi reescrito a partir do código, mas as dependências **não**
> foram atualizadas: o ambiente usado na revisão não tinha o toolchain do Go
> instalado (`go: command not found`), então não foi possível validar com
> `go build`/`go test`. O que falta está documentado em
> [Atualização de dependências (pendente)](#atualização-de-dependências-pendente).

## Stack

| Peça | Uso no projeto |
|---|---|
| Go (`net/http`, `html/template`, `database/sql`) | servidor, templates e acesso ao banco |
| [gorilla/mux](https://github.com/gorilla/mux) `v1.7.3` | roteamento HTTP |
| [codegangsta/negroni](https://github.com/codegangsta/negroni) `v1.0.0` | middlewares (logger e `Content-Type`) |
| [mattn/go-sqlite3](https://github.com/mattn/go-sqlite3) `v2.0.2+incompatible` | driver SQLite (requer CGO/compilador C) |
| SQLite | banco em arquivo, `data/beer.db` |
| Bootstrap `4.4.1` | CSS/JS vendorizados em `web/static/` (sem build de front-end) |

As versões acima são as registradas no `go.sum`. Repare que **não há
`go.mod` no repositório** — só o `go.sum` — e os imports internos usam o
caminho do material original da disciplina, `github.com/eminetto/pos-web-go`
(ex.: `github.com/eminetto/pos-web-go/core/beer`). Com um Go atual, o projeto
não compila direto do clone; veja [Como executar](#como-executar).

## Estrutura

```text
.
├── core/
│   └── beer/
│       ├── entity.go    # entidade Beer, tipos/estilos e Validate()
│       └── service.go   # interface UseCase + Service com o CRUD em SQL
├── data/
│   └── beer.db          # banco SQLite versionado, com registros de teste
├── web/
│   ├── main.go          # sobe o servidor na porta 4000 e registra as rotas
│   ├── handlers/
│   │   ├── beer.go      # handlers HTTP (HTML e JSON) do CRUD
│   │   └── error.go     # erro no formato JSON {"message": "..."}
│   ├── static/          # Bootstrap 4.4.1 (css/ e js/), servido em /static/
│   └── templates/       # header.html, index.html (listagem) e footer.html
├── go.pdf               # material da disciplina (8 páginas)
└── go.sum               # hashes das dependências (sem go.mod — ver abaixo)
```

O fluxo de uma requisição é: `web/main.go` abre o SQLite, cria o
`beer.Service` e registra os handlers; os handlers (`web/handlers`) dependem
só da interface `beer.UseCase`, e quem fala SQL é o `Service`
(`core/beer/service.go`), com transações em `Store`/`Update`/`Remove`.

## Modelo de dados

Tabela `beer` (o aplicativo **não** cria a tabela nem roda migrações; o banco
já vem pronto em `data/beer.db`):

```sql
CREATE TABLE beer (
   id INTEGER PRIMARY KEY AUTOINCREMENT,
   name text NOT NULL,
   type integer NOT NULL,
   style integer not null
);
```

No JSON, uma cerveja é `{"id": 1, "name": "Teste", "type": 1, "style": 2}`,
onde `type` e `style` são códigos inteiros:

- **Tipos** (`BeerType`): `1` Ale, `2` Lager, `3` Malt, `4` Stout.
- **Estilos** (`BeerStyle`): `1` Amber, `2` Blonde, `3` Brown, `4` Cream,
  `5` Dark, `6` Pale, `7` Strong, `8` Wheat, `9` Red, `10` India Pale Ale,
  `11` Lime, `12` Pilsner, `13` Golden, `14` Fruit, `15` Honey.

Na listagem HTML os códigos aparecem pelo nome, via os métodos `String()` dos
dois tipos. A validação (`Beer.Validate`) exige `id > 0`, `name` não vazio e
`type`/`style` maiores que zero.

## Rotas

Servidor em `http://localhost:4000` (porta fixa no `web/main.go`, com timeouts
de leitura/escrita de 30s). Todas as rotas do CRUD também registram `OPTIONS`.

| Método | Rota | Resposta |
|---|---|---|
| `GET` | `/v1/beer` | HTML com a listagem; com `Accept: application/json`, JSON com todas as cervejas |
| `GET` | `/v1/beer/{id}` | JSON da cerveja; `404` se não existir |
| `POST` | `/v1/beer` | cria a partir do JSON do corpo; `201` sem corpo |
| `PUT` | `/v1/beer/{id}` | atualiza nome/tipo/estilo; `204` sem corpo, `404` se não existir |
| `DELETE` | `/v1/beer/{id}` | remove; `204` sem corpo |
| `GET` | `/ping` | `200` sem corpo (usado em teste de performance com siege) |
| `GET` | `/static/...` | arquivos de `web/static/` |

Erros de validação/parse retornam `400`, e os erros em JSON têm o formato
`{"message": "..."}`.

Exemplos:

```bash
# listagem em JSON (sem o header, a mesma rota devolve a página HTML)
curl -H 'Accept: application/json' http://localhost:4000/v1/beer

curl http://localhost:4000/v1/beer/1

# atenção: o Validate() exige id > 0 também no POST,
# e o Store grava esse id manualmente (apesar do AUTOINCREMENT)
curl -X POST http://localhost:4000/v1/beer \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"id": 20, "name": "Skol", "type": 1, "style": 2}'

# no PUT o id da URL é o que vale para o update,
# mas o corpo também precisa passar no Validate() (id > 0)
curl -X PUT http://localhost:4000/v1/beer/20 \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"id": 20, "name": "Alterada", "type": 3, "style": 1}'

curl -X DELETE http://localhost:4000/v1/beer/20 -H 'Accept: application/json'
```

## Como executar

Pré-requisitos: Go instalado e um compilador C (o `go-sqlite3` usa CGO).

Como falta o `go.mod`, o primeiro passo é recriá-lo com o mesmo nome de módulo
que os imports internos esperam:

```bash
go mod init github.com/eminetto/pos-web-go
go mod tidy
go run ./web
```

Depois abra <http://localhost:4000/v1/beer>. Rode **a partir da raiz do
repositório**: o banco (`data/beer.db`), os templates (`./web/templates/...`)
e os estáticos (`./web/static`) são acessados por caminhos relativos.

> Esse passo a passo foi montado a partir do código e dos comentários do
> `core/beer/service.go`, mas **não foi executado na revisão de 2026** (sem Go
> no ambiente). As dependências são de 2019/2020, então o `go mod tidy` pode
> exigir ajustes — por exemplo, o `codegangsta/negroni` hoje é mantido como
> `urfave/negroni`, o que implicaria trocar o import.

## Testes

Não há testes automatizados no repositório (nenhum arquivo `*_test.go`).
Depois de recriar o `go.mod`, o mínimo para validar uma alteração é:

```bash
go vet ./...
go test ./...
go build ./...
```

## Atualização de dependências (pendente)

Nada foi atualizado às cegas: sem o toolchain do Go não há como rodar
`go build`/`go test` para confirmar que o projeto continua compilando. Quando
houver Go disponível, a ordem sugerida é:

1. Recriar o `go.mod` (comando acima) e confirmar que o projeto compila e
   sobe como está hoje, com as versões do `go.sum`.
2. Atualizar as dependências (`go get -u ./...` + `go mod tidy`), avaliando a
   troca de `codegangsta/negroni` por `urfave/negroni` (mudança de import em
   `web/main.go` e `web/handlers/beer.go`).
3. Validar com `go vet ./...`, `go test ./...`, `go build ./...` e os `curl`
   de exemplo acima (listar, criar, atualizar, remover).
4. Opcional: atualizar o Bootstrap vendorizado em `web/static/` (hoje 4.4.1).

## Limitações conhecidas

- Sem `go.mod` no repositório (só `go.sum`); imports internos apontam para
  `github.com/eminetto/pos-web-go`, o módulo do material da disciplina.
- `POST`/`PUT` exigem `id > 0` no corpo por causa do `Validate()`, e o
  `POST` grava o id manualmente em vez de deixar o `AUTOINCREMENT` gerar.
- Sem autenticação, paginação ou filtros; a listagem traz a tabela inteira.
- A escolha HTML × JSON depende de `Accept` ser exatamente
  `application/json`; qualquer outro valor cai na página HTML.
- `web/templates/beer.html` não é referenciado por nenhum handler.
- Erros de `tx.Commit()`/`tx.Rollback()` são ignorados e o `GetAll` não
  verifica `rows.Err()` após o loop.
- Porta (`4000`) e caminhos de arquivos são fixos no código, sem configuração
  por variável de ambiente.

## Licença

Nenhuma licença definida neste repositório.
