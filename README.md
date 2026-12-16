# MaisonShop

Projeto de e-commerce com API em FastAPI e interface em Next.js. A API reúne cadastro, login, catálogo paginado, carrinho e pedidos. A interface inclui vitrine, página de produto, carrinho, checkout e painel. A compra completa pela interface ainda precisa ser validada ponta a ponta.

## Estrutura

- `projeto/app/`: rotas, serviços, modelos SQLAlchemy e schemas Pydantic.
- `projeto/tests/`: testes da API com SQLite dedicado.
- `frontend/src/`: interface Next.js, componentes, hooks e cliente HTTP.

## API local

Use Python 3.12, Node.js 22, npm e Make como ponto de partida. Execute da raiz em uma cópia local, com dados fictícios.

```bash
python3 -m venv .venv
make -C projeto build
.venv/bin/python -m pip install pydantic-settings pytest httpx
```

A instalação adicional cobre dependências da configuração e dos testes que ainda não constam no manifesto. Gere uma chave de desenvolvimento e configure `projeto/.env` sem versioná-lo:

```dotenv
SECRET_KEY=SUBSTITUA_POR_UMA_CHAVE_LOCAL
DATABASE_URL=sqlite:///./sql_app.db
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Inicie com `make -C projeto run` e abra http://localhost:8000/docs. O app cria tabelas ao carregar; mantenha o banco de demonstração local e isolado.

## Interface

Em outro terminal, execute da raiz:

```bash
cd frontend
npm ci
npm run dev
```

Abra http://localhost:3000. O cliente usa `NEXT_PUBLIC_API_URL`, com padrão `http://localhost:8000`. Antes de demonstrar o fluxo conjunto, configure a origem local e valide contratos de autenticação, catálogo e checkout.

## Testes

Em uma cópia isolada, sem reaproveitar um `test.db` existente:

```bash
DATABASE_URL=sqlite:///:memory: make -C projeto test
```

A inicialização fica no SQLite em memória; o fixture usa um `test.db` separado e remove suas tabelas ao final. A suíte cobre comportamentos de catálogo, paginação e autenticação. Estes comandos foram conferidos no código, mas não executados nesta revisão.

O checkout da interface ainda não usa o mesmo carrinho persistido que gera pedidos na API. Não use dados pessoais, cartão ou chave Pix reais.
