# IncluiTEA-Direitos — aplicação

Assistente para famílias de crianças com TEA organizarem documentos e requererem terapias no
SUS, Passe Livre e Benefício de Prestação Continuada (BPC).

Este repositório contém a aplicação (back-end, telas, banco, testes e implantação) e os
documentos da disciplina: o artigo completo e o fichamento com análise crítica e matriz de
aderência. Os diagramas estão dentro do artigo.

## Requisitos

- Python 3.12 ou superior
- Docker e Docker Compose (opcional, para PostgreSQL)
- Git

## Instalação

```bash
git clone <url-deste-repositorio>
cd IncluiTEA-Direitos-App

python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux/macOS
source .venv/bin/activate

pip install -e ".[dev]"
```

### Configuração

```bash
cp .env.example .env        # Windows: Copy-Item .env.example .env
```

No `.env`, ajuste pelo menos:

```env
SECRET_KEY=<uma string longa e aleatória>
```

O restante pode ficar como está para desenvolvimento.

## Banco de dados

O padrão é SQLite, em `instance/app.db`. Não precisa instalar nada.

Para usar PostgreSQL 16 com Docker:

```bash
docker compose up -d db
```

E no `.env`:

```env
DATABASE_URL=postgresql+psycopg://incluitea:incluitea_dev@localhost:5432/incluitea
```

O `docker-compose.yml` também sobe a aplicação inteira:

```bash
docker compose up --build
```

## Migrações e dados iniciais

```bash
python -m alembic -c migrations/alembic.ini upgrade head
python -m seeds.seed
```

O seed é idempotente: pode rodar mais de uma vez sem duplicar. Ele cria os três benefícios, as
regras vigentes, os critérios, um usuário de demonstração e um administrador. Todos os dados são
fictícios.

## Rodar

```bash
python -m uvicorn app.main:app --reload
```

Abra <http://localhost:8000>.

## Credenciais

| Perfil | E-mail | Senha |
|---|---|---|
| Cuidador (demonstração) | `demo@incluitea.local` | `1234` |
| Administrador | `admin@incluitea.local` | `1234` |

A senha `1234` é de demonstração e não atende à política de 12 caracteres exigida no cadastro.
Para uso real, defina `SEED_ADMIN_PASSWORD` e `SEED_DEMO_PASSWORD` antes do seed.

O cuidador vê o painel, a família, os documentos e o histórico. O administrador vê apenas o
catálogo de benefícios e critérios; não acessa dados de famílias.

## Telas

| Rota | O que faz |
|---|---|
| `/` | Redireciona para entrar ou painel |
| `/entrar`, `/cadastro` | Login e criação de conta |
| `/painel` | Crianças e benefícios da família |
| `/familia` | Dados da família e das crianças |
| `/documentos` | Envio e remoção de documentos |
| `/requerimentos/{id}` | Checklist, análise e PDF |
| `/historico` | Linha do tempo dos pedidos |
| `/admin` | Catálogo de benefícios (somente admin) |

## Documentos da disciplina

| Documento | Arquivo |
|---|---|
| Artigo completo (PDF) | [`docs/artigo/IAS_Artigo_Completo.pdf`](docs/artigo/IAS_Artigo_Completo.pdf) |
| Artigo completo (DOCX) | [`docs/artigo/IAS_Artigo_Completo.docx`](docs/artigo/IAS_Artigo_Completo.docx) |
| Fichamento, análise crítica e matriz (PDF) | [`docs/ias1/IAS1_Fichamento.pdf`](docs/ias1/IAS1_Fichamento.pdf) |
| Fichamento, análise crítica e matriz (DOCX) | [`docs/ias1/IAS1_Fichamento.docx`](docs/ias1/IAS1_Fichamento.docx) |

O artigo reúne introdução, objetivos, justificativa, metodologia, regras de negócio, requisitos
funcionais e não funcionais, casos de uso, classes, atividades, BPMN, DER, análise crítica, matriz
de aderência, protótipo, considerações finais e referências. O fichamento traz as seis fontes
completas, com DOI e data de acesso.

## Artefatos do projeto

Cada item pedido na disciplina está em arquivo separado, na pasta
[`docs/artefatos/`](docs/artefatos/).

| Item | Arquivo |
|---|---|
| Regras de negócio (RN01–RN19) | [`01-regras-de-negocio.pdf`](docs/artefatos/01-regras-de-negocio.pdf) |
| Requisitos funcionais (RF01–RF18) | [`02-requisitos-funcionais.pdf`](docs/artefatos/02-requisitos-funcionais.pdf) |
| Requisitos não funcionais (RNF01–RNF12) | [`03-requisitos-nao-funcionais.pdf`](docs/artefatos/03-requisitos-nao-funcionais.pdf) |
| Diagrama de casos de uso | [`04-casos-de-uso.jpg`](docs/artefatos/04-casos-de-uso.jpg) |
| Especificações dos casos de uso | [`04-casos-de-uso.pdf`](docs/artefatos/04-casos-de-uso.pdf) |
| Diagrama de classes | [`05-classes.png`](docs/artefatos/05-classes.png) |
| Atividade: avaliar elegibilidade | [`06-atividade-avaliar.jpg`](docs/artefatos/06-atividade-avaliar.jpg) |
| Atividade: emitir PDF | [`07-atividade-emitir-pdf.jpg`](docs/artefatos/07-atividade-emitir-pdf.jpg) |
| Atividade: tratar indeferimento | [`08-atividade-indeferimento.jpg`](docs/artefatos/08-atividade-indeferimento.jpg) |
| Ciclo de estados do requerimento | [`09-ciclo-requerimento.jpg`](docs/artefatos/09-ciclo-requerimento.jpg) |
| BPMN AS-IS | [`10-bpmn-as-is.jpg`](docs/artefatos/10-bpmn-as-is.jpg) |
| BPMN TO-BE | [`11-bpmn-to-be.jpg`](docs/artefatos/11-bpmn-to-be.jpg) |
| DER | [`12-der.jpg`](docs/artefatos/12-der.jpg) |
| Dicionário de dados | [`13-dicionario-de-dados.pdf`](docs/artefatos/13-dicionario-de-dados.pdf) |

## Validação

Relatório que liga os requisitos centrais às rotas, às entidades e aos testes, com dois fluxos
executados com dados fictícios e o resultado esperado ao lado do observado.

| Documento | Arquivo |
|---|---|
| Relatório de rastreabilidade e validação (PDF) | [`docs/validacao/Relatorio_Rastreabilidade_Validacao.pdf`](docs/validacao/Relatorio_Rastreabilidade_Validacao.pdf) |
| Relatório (DOCX) | [`docs/validacao/Relatorio_Rastreabilidade_Validacao.docx`](docs/validacao/Relatorio_Rastreabilidade_Validacao.docx) |
| Evidências da execução (JSON) | [`docs/validacao/resultados.json`](docs/validacao/resultados.json) |

Resumo: no cenário completo, o pedido chega a 4 de 4 documentos, é considerado elegível e gera um
PDF de 3.198 bytes; no cenário de entrada incompleta, fica em 0 de 4, não elegível, e a emissão é
bloqueada com aviso na tela. A execução revelou e corrigiu um defeito na avaliação de documentos
entre crianças da mesma família.

## Testes

```bash
python -m pytest -q
```

A suíte cobre autenticação, sessão, CSRF, consentimento, autorização por recurso (IDOR), upload,
seed e o fluxo do requerimento até o bloqueio do PDF sem documentos.

## Estrutura

```
app/
  core/        configuração, banco, segurança, criptografia, templates
  models/      tabelas do DER
  services/    regra de negócio (auth, família, documentos, elegibilidade, PDF)
  routers/     rotas HTTP
  templates/   Jinja2
  static/      CSS e imagens
migrations/    Alembic
seeds/         carga inicial
tests/         pytest
```

## Segurança e LGPD

- Senha com Argon2id; sessão em cookie `HttpOnly` e `SameSite=Lax`; CSRF em todo POST.
- Campos sensíveis (CID, identificadores, observações) criptografados na aplicação.
- Toda leitura verifica o vínculo do usuário com a família.
- O perfil administrativo não acessa dados de famílias.
- O sistema não diagnostica TEA, não substitui laudo ou perícia e não garante deferimento.
