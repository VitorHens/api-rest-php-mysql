# API de alunos

A URL local é `http://localhost:8080`. As rotas diferenciam maiúsculas de minúsculas. Use `Alunos` com A maiúsculo e substitua `{alu_id}` por um inteiro positivo.

| Método | Caminho | Operação |
| --- | --- | --- |
| GET | `/Alunos` | Listar alunos |
| GET | `/Alunos/count` | Contar registros |
| GET | `/Alunos/{alu_id}` | Consultar por ID |
| POST | `/Alunos` | Cadastrar |
| PUT | `/Alunos/{alu_id}` | Alterar nome |
| DELETE | `/Alunos/{alu_id}` | Remover |

## Cadastro e edição

Envie `Content-Type: application/json` e um objeto com o campo obrigatório `Aluno.alu_nome`.

```json
{"Aluno":{"alu_nome":"Marina Costa"}}
```

Exemplo em Bash com uma base local de desenvolvimento:

```bash
curl -i http://localhost:8080/Alunos
curl -i -X POST http://localhost:8080/Alunos -H 'Content-Type: application/json' -d '{"Aluno":{"alu_nome":"Marina Costa"}}'
```

Confira o identificador retornado pelo cadastro antes de consultar ou alterar o registro. Um nome em branco ou um ID inválido resulta em HTTP 400.

[Rotas](src/api/routes/AlunoRouter.php) · [Validação](src/api/middlewares/aluno/ValidateAlunoBody.php) · [Serviço](src/api/services/AlunoService.php)
