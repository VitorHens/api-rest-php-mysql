# API de alunos em PHP e MySQL

API REST para cadastrar, consultar, contar, editar e excluir alunos. O projeto usa Slim, PHP e MySQL e separa as regras de negócio das consultas ao banco.

[Documentação das seis rotas](API.md) · [Esquema SQL](docs/banco.sql)

## Executar localmente

1. Com PHP, Composer e MySQL instalados, rode `composer install` na raiz do projeto.
2. Em uma instância de desenvolvimento, importe [docs/banco.sql](docs/banco.sql) para criar o banco `universidade`. Confira os parâmetros de conexão em [public/index.php](public/index.php).
3. Execute `composer start` e abra [a lista de alunos](http://localhost:8080/Alunos).

## Caminho de uma requisição

Ao receber `POST /Alunos`, o [middleware](src/api/middlewares/aluno/ValidateAlunoBody.php) valida o nome. O [controller](src/api/controllers/AlunoController.php) chama o [serviço](src/api/services/AlunoService.php), que verifica se o nome já existe. O [DAO](src/api/dao/AlunoDao.php) executa a operação no banco.
