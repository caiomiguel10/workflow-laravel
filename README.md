# Books Scraper — VExpenses

API REST desenvolvida em Laravel para o desafio técnico de Desenvolvedor Backend Júnior da VExpenses. A aplicação coleta o catálogo do [Books to Scrape](https://books.toscrape.com/), armazena os livros no MySQL e disponibiliza consultas e acompanhamento das coletas.

## Funcionalidades

- Coleta de título, preço, estoque, avaliação, categoria e URL de todas as páginas do catálogo.
- Coleta assíncrona e paralela, com acompanhamento de status e progresso.
- Atualização de livros sem duplicidade e histórico de alterações de preço.
- Consulta de livros por ID, filtros e paginação.
- Proteção contra coletas simultâneas.
- Monitoramento de filas, logs e testes automatizados.

## Tecnologias

PHP 8.3, Laravel, MySQL 8, Redis 7, Laravel Horizon, Symfony DomCrawler, Log Viewer, PHPUnit, SQLite, Docker Compose e Nginx.

## Como executar

**Pré-requisitos:** Git, Docker, Docker Compose v2 e conexão com a internet.

Clone o repositório e execute, na raiz do projeto:

```bash
docker compose up -d --build
```

O serviço `init` prepara o `.env`, instala as dependências, gera a `APP_KEY` quando necessário e executa as migrations. O PHP e o Horizon iniciam após essa preparação.

Para acompanhar a instalação:

```bash
docker compose logs -f init
docker compose ps -a
```

O serviço `init` deve finalizar com `Exited (0)`. O catálogo começa vazio; dispare uma coleta pelo endpoint `POST /api/scrape`.

| Serviço | Endereço |
| --- | --- |
| API REST | http://localhost:8080/api |
| Horizon | http://localhost:8080/horizon |
| Log Viewer | http://localhost:8080/log-viewer |

As configurações locais estão em `src/.env.example`. Para encerrar o ambiente preservando os dados, execute `docker compose down`.

## API REST

URL base: `http://localhost:8080/api`. Envie o cabeçalho `Accept: application/json` nas requisições.

| Método | Endpoint | Descrição | Status HTTP |
| --- | --- | --- | --- |
| POST | `/scrape` | Inicia uma coleta | 202, 409 |
| GET | `/scrape/{id}` | Consulta status e progresso | 200, 404 |
| GET | `/books` | Lista livros com filtros e paginação | 200, 422 |
| GET | `/books/{id}` | Consulta um livro | 200, 404 |

### Exemplos de uso

```bash
# Iniciar coleta (sem corpo na requisição)
curl -X POST http://localhost:8080/api/scrape -H 'Accept: application/json'

# Consultar a execução pelo ID retornado
curl http://localhost:8080/api/scrape/1 -H 'Accept: application/json'

# Listar livros com filtros
curl 'http://localhost:8080/api/books?category=Poetry&min_price=10&max_price=60&min_rating=3' -H 'Accept: application/json'

# Consultar livro por ID
curl http://localhost:8080/api/books/1 -H 'Accept: application/json'
```

O POST retorna `202 Accepted` com o ID da execução e o status inicial `pending`. O endpoint de consulta informa o status (`pending`, `processing`, `completed` ou `failed`), o progresso do Batch e os contadores de Jobs. Uma nova coleta durante um bloqueio ativo retorna `409 Conflict`.

### Filtros de livros

Todos os parâmetros são opcionais e podem ser combinados.

| Parâmetro | Descrição |
| --- | --- |
| `category` | Nome da categoria |
| `min_price` | Preço mínimo em GBP |
| `max_price` | Preço máximo em GBP |
| `min_rating` | Avaliação mínima (1 a 5) |
| `page` | Página (a partir de 1) |
| `per_page` | Registros por página (1 a 100; padrão 15) |

Os preços devem ser não negativos e o máximo não pode ser inferior ao mínimo. A listagem retorna `data`, `links` e `meta`.

## Arquitetura e decisões técnicas

Optei por **Service Layer + Repository Pattern**, com interfaces e injeção de dependências, para separar as regras da aplicação da persistência sem adicionar a complexidade de uma arquitetura hexagonal completa.

- **Controllers, Form Requests e Resources:** entrada, validação e resposta da API.
- **Services:** coordenação das operações e coleta dos dados.
- **Repositories:** consultas e persistência no banco.
- **Contracts:** desacoplamento das implementações.
- **Parser:** normalização de preços, estoque e avaliações, isolada para facilitar os testes.
- **Jobs:** processamento assíncrono da coleta.

### Persistência

A URL possui restrição de unicidade e identifica cada livro. Registros existentes são atualizados; alterações de preço são registradas em `book_price_histories` na mesma transação da atualização do livro. O preço é armazenado como `DECIMAL`.

### Processamento assíncrono e paralelo

O `BookScrapeJob` percorre a paginação do site e divide as URLs em grupos de 20. O Laravel Job Batching distribui os grupos entre três workers do Horizon, que executam os `ProcessBooksJob` em paralelo. O progresso é calculado pelos Jobs do Batch.

Nos testes manuais, a coleta sequencial levou cerca de 11 minutos e o processamento do Batch levou 5min16s, sem falhas. O segundo tempo não inclui a descoberta inicial das URLs, portanto não representa uma comparação ponta a ponta.

Atomic Locks com Redis impedem novas coletas enquanto o bloqueio estiver ativo. O Horizon monitora os Jobs e o Log Viewer disponibiliza os registros de coleta, falhas e alterações de preço.

## Testes automatizados

```bash
docker compose exec php php artisan test
```

Os testes cobrem o Parser, os endpoints, os filtros, a paginação, a proteção contra coletas simultâneas e o histórico de preços. Utilizam SQLite em memória e cache `array` para isolamento do ambiente principal; o despacho dos Jobs é simulado nos testes da API de coleta.

### Validar o histórico de preços

Como o catálogo externo é praticamente estático, o teste abaixo simula alterações de preço e verifica a persistência do histórico sem depender do site:

```bash
docker compose exec php php artisan test --filter=BookPriceHistoryTest
```

O cenário valida o cadastro inicial, a atualização do preço e a ausência de duplicidade de livros e registros de histórico.

## Limitações

O scraper depende da disponibilidade e da estrutura HTML do site. O progresso considera os Jobs, não a quantidade exata de livros. O lock possui TTL configurável (3 horas por padrão), sem renovação automática; interrupções abruptas podem exigir recuperação manual. A API e os painéis foram preparados para avaliação local, sem autenticação.

## Uso de inteligência artificial

Utilizei o ChatGPT como apoio na discussão de decisões arquiteturais, elaboração e revisão de código, testes e documentação. As sugestões foram avaliadas, adaptadas ao projeto e validadas no ambiente local por meio de testes manuais e automatizados.
# workflow-laravel
