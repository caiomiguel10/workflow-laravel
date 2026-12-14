# Primeiro CI/CD com Laravel e GitHub Actions

## 1. O que são CI e CD?

**CI (Continuous Integration, ou Integração Contínua)** é a prática de validar
automaticamente cada alteração enviada ao repositório. Neste projeto, o GitHub
cria uma máquina Linux temporária, instala PHP e Composer e executa os testes.

**CD** pode significar:

- **Continuous Delivery:** o sistema deixa uma versão pronta para publicar, mas
  uma pessoa ainda autoriza o deploy.
- **Continuous Deployment:** toda alteração aprovada que passa pelo CI é
  publicada automaticamente.

Este primeiro passo implementa somente CI. É melhor confirmar que os testes são
confiáveis antes de permitir que um robô altere um servidor de produção.

## 2. Onde está o pipeline?

O arquivo `.github/workflows/ci.yml` descreve o pipeline. O GitHub procura
automaticamente workflows dentro de `.github/workflows`.

Estrutura usada:

```text
evento (push, Pull Request ou execução manual)
  -> job "tests"
    -> máquina Ubuntu temporária
      -> baixa o código
      -> instala PHP 8.4 e Composer
      -> valida o composer.json e composer.lock
      -> instala as dependências
      -> prepara o Laravel
      -> executa os testes
```

## 3. Explicação do workflow

### `name`

É o nome mostrado na aba **Actions** do GitHub.

### `on`

Define os gatilhos:

- `push`: executa quando um commit é enviado para `main` ou `develop`;
- `pull_request`: executa quando um Pull Request aponta para uma dessas branches;
- `workflow_dispatch`: adiciona o botão **Run workflow** para execução manual.

### `permissions`

O workflow recebe somente `contents: read`, isto é, permissão para ler o código.
Aplicar o princípio do menor privilégio reduz o impacto de uma Action comprometida.

### `jobs`

Um workflow pode ter vários jobs. Por enquanto há apenas `tests`. Jobs diferentes
podem executar em paralelo ou depender uns dos outros.

### `runs-on: ubuntu-latest`

Solicita ao GitHub uma máquina virtual Linux hospedada e descartável. Ela começa
limpa em cada execução e é destruída quando o job termina.

### `defaults.run.working-directory: src`

O Laravel está na pasta `src`. Essa configuração evita repetir `cd src` em cada
comando do workflow.

### `steps`

Cada step é uma etapa do job:

1. `actions/checkout` baixa o conteúdo do repositório na máquina temporária.
2. `shivammathur/setup-php` instala PHP 8.4, extensões e Composer.
3. `composer validate --strict` verifica a estrutura do `composer.json` e a
   consistência do `composer.lock`.
4. A cópia de `.env.example` cria o arquivo de configuração esperado pelo Laravel.
5. `composer install` instala exatamente as versões registradas no lockfile.
6. `php artisan key:generate` gera uma chave temporária para aquela execução.
7. `php artisan test` executa os testes PHPUnit do projeto.

O `phpunit.xml` configura SQLite em memória, cache `array`, sessão `array` e fila
`sync`. Por isso o primeiro CI não precisa iniciar containers de MySQL ou Redis.
Isso deixa os testes mais rápidos e isolados.

## 4. Publicar o projeto no GitHub

Na raiz do projeto, inicialize o Git caso ainda não tenha feito isso:

```bash
git init -b main
git add .
git commit -m "Configura CI inicial com GitHub Actions"
```

No GitHub, crie um repositório vazio, sem adicionar README, `.gitignore` ou
licença. Depois conecte o repositório local, substituindo a URL abaixo:

```bash
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
```

Após o push, abra o repositório no GitHub e entre na aba **Actions**. A execução
`Laravel CI` deve aparecer automaticamente.

## 5. Como interpretar o resultado

- Ícone verde: todos os steps terminaram com sucesso.
- Ícone vermelho: algum step retornou erro. Clique no job e depois no step
  vermelho para ler o log.
- Ícone amarelo: o workflow está aguardando ou executando.

Se um teste falhar, o código não é apagado nem corrigido automaticamente. O CI
apenas informa que aquela versão não passou pelas regras definidas.

## 6. Fluxo recomendado para praticar

Crie uma branch para uma alteração:

```bash
git switch -c minha-primeira-alteracao
```

Faça a mudança, crie um commit e publique a branch:

```bash
git add .
git commit -m "Adiciona minha primeira alteração"
git push -u origin minha-primeira-alteracao
```

Abra um Pull Request para `main`. O GitHub executará o CI antes do merge. Para
ver uma falha intencional, altere temporariamente um teste para esperar um valor
incorreto, publique o commit e observe o log. Depois corrija o teste e publique
outro commit; o mesmo Pull Request deverá ficar verde.

## 7. Próxima evolução: CD

Depois que o CI estiver estável, um job de deploy pode depender do job de testes:

```text
tests concluídos com sucesso
  -> build da imagem Docker
  -> envio da imagem para um registry
  -> deploy em staging
  -> aprovação manual
  -> deploy em produção
```

Para implementar essa etapa será necessário escolher o destino, por exemplo uma
VPS, AWS, DigitalOcean, Railway, Fly.io ou outra plataforma. Tokens, chaves SSH e
senhas nunca devem entrar no YAML ou no Git; devem ser armazenados em **GitHub
Secrets** e liberados apenas ao ambiente que realmente precisa deles.
