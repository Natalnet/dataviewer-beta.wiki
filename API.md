Documentação da API do _backend_ 
## Autenticação 

### Realizar login [POST /auth/login] 
* Attributes
  * email: e-mail 
  * password: senha 
* Request (application/json) 
  * Body: 
```json
	{
	   "email": "joao@gmail.com", 
	   "password": "xxxxx"
	} 
```
* Response
  * Body 
```json
	{
	   "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWF"
	}
```

## Usuários 

### Cadastrar um novo usuário [POST /users] 
* Attributes
  * email: e-mail 
  * password: senha 
* Request (application/json) 
  * Body: 
```json
	{
	   "email": "joao@gmail.com", 
	   "password": "xxxxx"
	} 
```
* Response
  * Body 
```json
	{
	   "id": "63fa75162738193acf513c6d",
	   "email": "joao@gmail.com",
	}
```


### Dados do perfil do usuário [GET /users/profile] 

* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```

* Request (application/json) 
  * Body: 
```json
	{
	   "email": "joao@gmail.com", 
	   "name": "João Silva"
	} 
```
* Response
  * Body 
```json
	{
	   "id": "63fa75162738193acf513c6d",
	   "email": "joao@gmail.com",
	}
```

## Turmas

### Consultar turmas [GET /classes] 
Retorna a relação de turmas de um professor.


* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
[
	{
		"class_id": "8394d1cb-86b5-4b90-bc62",
		"name": "LoP - Turma 03",
		"year": 2020,
		"semester": 2,
		"description": "ECT2203 - Lógica de Programação (LoP), Turma 03 de 2020.2"
	},
	{
		"class_id": "8f055c33-00ad-4284-aec8",
		"name": "LoP - Turma 02",
		"year": 2021,
		"semester": 1,
		"description": "ECT2203 - Lógica de Programação (LoP), Turma 02 de 2021.1"
	}
]
```

### Consultar desempenho de uma turma em cada lista de exercício [GET /classes/lists/:id] 
Recebe o id de uma turma e retorna a quantidade de erros, acertos e questões não respondidas entres os alunos de uma turma. 


* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
[
	{
		"fullName": "(Lop) Estruturas de decisão - Múltiplas decisões",
		"acertos": 244,
		"erros": 0,
		"restantes": 554
	},
	{
		"fullName": "Repetição condicional - Lista Resolvida (LOP)",
		"acertos": 133,
		"erros": 5,
		"restantes": 300
	},
	{
		"fullName": "Repetição condicional - Lista de Exercícios (LOP)",
		"acertos": 132,
		"erros": 6,
		"restantes": 445
	},
]
```

### Consultar desempenho de uma turma em cada assunto [GET /classes/listsubject/:id] 
Recebe o id de uma turma e retorna a quantidade de erros, acertos e questões não respondidas entres os alunos de uma turma. Considera os assuntos da ementa do curso. 


* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
[
	{
		"fullName": "Estruturas Condicionais",
		"acertos": 642,
		"erros": 5,
		"restantes": 1824
	},
	{
		"fullName": "Estruturas de Repetição",
		"acertos": 401,
		"erros": 15,
		"restantes": 1408
	}
]
```

### Consultar desempenho de uma turma para os níveis de dificuldade das questões [GET /classes/difficulties/:id] 

Recebe o id de uma turma e retorna a quantidade de erros, acertos e questões não respondidas entres os alunos de uma turma para cada nível de dificuldade de exercícios. 


* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
[
	{
		"fullName": 1,
		"acertos": 602,
		"erros": 12,
		"restantes": 991
	},
	{
		"fullName": 2,
		"acertos": 1253,
		"erros": 22,
		"restantes": 2443
	},
]
```

### Consultar desempenho geral dos estudantes de uma turma [GET /classes/students/:id] 

Recebe o id de uma turma e retorna o nome, id e o progresso (em porcentagem) dos estudantes de uma turma.  


* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
[
    {
      "name": "Davi da Rosa",
      "progress": "57",
      "id": "kMyLWXKlNlYTYc"
    },
    {
      "name": "Leandro Costela",
      "progress": "16",
      "id": "dqYRuGPogQEuYz"
    },
    {
      "name": "Miguel Viana",
      "progress": "24",
      "id": "yNkQxXeTLeuoXR"
    },
]
```


### Consultar nomes dos estudantes de uma turma [GET /classes/studantnames/:class_code] 

* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
[
	{
		"name": "BRUNO CARVALHO",
		"regNum": "20231111",
		"subClass": "01A"
	},
	{
		"name": "JOSÉ RIBEIRO",
		"regNum": "20232222",
		"subClass": "01A"
	},
	{
		"name": "DIOGO SILVA",
		"regNum": "2023333",
		"subClass": "01A"
	}
]
```




## Estudantes 
### Consultar desempenho de um estudante em cada lista de exercício [GET /students/listgrades/:id] 
Recebe o id do estudante e retorna o progresso do estudante em cada lista de exercício. A primeira versão foi implementada sem o 'id da turma'. 

* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
[
      {
		"fullName": "(Lop) Estruturas de decisão - Múltiplas decisões",
		"progress": 100
	},
	{
		"fullName": "Repetição condicional - Lista Resolvida (LOP)",
		"progress": 50
	},
	{
		"fullName": "Repetição condicional - Lista de Exercícios (LOP)",
		"progress": 30
	},
]
```

### Consultar desempenho de participação de um estudante em cada unidade [GET /students/participations/:mat] 
Recebe a matrícula do estudante (mat) e retorna o resultado dos minitestes condensados na média e o percentual de presença de cada unidade. 

* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
{
	"presence1": 90,
	"activities1": 8.6,
	"presence2": 70,
	"activities2": 4.0,
	"presence3": null,
	"activities3": null
}
```

### Consultar as notas de cada prova (avaliação principal) de uma disciplina de um estudante [GET /students/examgrades/:mat] 
Recebe, na formatação de consulta, um parâmetro (a matrícula do estudante) e retorna as notas e seus respectivos comentários de cada prova.  

* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
{
	"grade1": 9.1, 
	"comment1": "As explicações sobre o algoritmo desenvolvido ficaram incompletas", 
	"grade2": null,
	"comment2": "nan",
	"grade3": null,
	"comment3": "nan"
}

```

## Coordenador 
### Consultar métricas de desempenho todas das disciplinas [GET /coordinator/:year/:semester] 
Recebe, através da rota, duas informações (ano e semestre) e retorna o desempenho de todas as turmas daquele semestre. 

* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)

```json
{ 
	"year": 2020,
	"performaceRate": 0.7123,
	"semester": 2
}
```

### Consultar métricas de desempenho de uma disciplina por semestre [GET /coordinator/subject/:code/:semester] 
Recebe, através desta rota, duas informações (código e semestre) e retorna as informações de desempenho da disciplina com o código e semestre desejado.  


* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)

```json
{ 
	 
	"semester": "2017.1",
	"approved": 3,
	"approvedByGrade": 0,
	"canceled": 0,
	"Code": "AAA001",
	"disapproved": 0,
	"disapprovedByAbsence": 0,
	"disapprovedByGrade": 0,
	"disapprovedByGradeAndAbsence": 0,
	"disapprovedByMeanAbsence": 0,
	"excluded": 0,
	"locked": 0,
	"name": "INTRODUCAO A XXXX"
}
```




