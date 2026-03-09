# API Escola - Node.Js + Express
API REST simples para gerenciar alunos e professores

## Pré-requisitos
- Node.Js instalado

## Como rodar

## Instalar dependências
```bash
npm i
```

### Iniciar o servidor
```bash
node index.js
```

### Acessar
Abra o navegador em: `http://localhosst:3000`


## Endpoints

### Alunos

| Método | Endpoints | Descrição |
| ------ | --------- | --------- |
| GET | `/alunos` | Lista todos os alunos |
| GET | `/alunos/:id` | Buscar um aluno específico |
| POST | `/alunos` | Cria um novo aluno |
| PUT | `/alunos/:id` | Atualiza um aluno |
| DELETE | `/alunos/:id` | Remove um aluno |

### Professores

| Método | Endpoints | Descrição |
| ------ | --------- | --------- |
| GET | `/professores` | Lista todos os professores |
| POST | `/professores` | Criar um novo professor |
| PUT | `/professores/:id` | Atualiza um professor |
| DELETE | `/professores/:id` | Remove um professor |

## Tecnologias
- Node.js
- Express

## Notas
- Os dados são armazenados em memória (reiniciar o servidor apaga tudo)




