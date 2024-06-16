
## Coleções de Documentos 
As seções seguintes apresentam os dados para cada 'coleção de documentos' da base de dados. 
### Turma 

* Descrição da turma 
* Ano 
* Semestre 
* ID_turma 

### Turmas de cada professor 
* ID_professor
  * turmas 

```json
{"professor_id":"59dfe476-1325", "classes":
 ["e1f0e8be-54fe", "e1fdfsfasfe-5fde", "edsgesfasfefde" ]
}
``` 

### Estudantes de uma turma

Uma lista de estudantes 
* ID_turma 
* Estudantes: 
  * Matrícula, ID_estudante 

```json
{"class_id":"59dfe476-1325", "students":
 [
  {"student_id":"e1f0e8be-54fe", "name": "José Silva", "matricula": "2002001234"},
  {"student_id":"e1fdfsfasfe-5fde", "name": "Maria Silva", "matricula": "2002001235"}
 ]
}
``` 

### Listas de exercícios da Turma 

* ID_turma 
* Listas: 
  * Descrição da lista, ID_lista 

Exemplo:
```json
{"class_id":"59dfe476-1325", "lists":
 [
  {"list_id":"e1f0e8be-54fe", "description": "Exerícios de Opeardores Lógicos"},
  {"list_id":"e1fdfsfasfe-5fde", "description": "Exerícios de Estruturas Condicionais"}
 ]
}
``` 

### Submissões diárias da Turma 

* ID_turma 
* Datas:
  * AAAA-MM-DD (ano, mês e dia), quantidade de submissões 

```json
{"class_id":"59dfe476-1325", "dates":
 [
  {"date":"2023-03-15", "submissions": 5},
  {"date":"2023-03-16", "submissions": 20},
  {"date":"2023-03-17", "submissions": 24},
  {"date":"2023-03-18", "submissions": 2}
 ]
}
```

### Desempenho do aluno por lista

Extrai a quantidade de questões que o estudante acertou, errou e não fez em cada lista de exercício. 
 
* ID_Estudante  
* Listas: 
  * Lista A, acertos total, acertos parcial, não feitas
  * Lista B, acertos total, acertos parcial, não feitas
  * Lista C, acertos total, acertos parcial, não feitas
  * Lista D, acertos total, acertos parcial, não feitas

Exemplo:
```json
{"class_id":"59dfe476-1325", "lists":
 [
  {"subject": "Operadores Aritméticos - Prática", "all":"23", "partial":"34", "no_answer":30},
  {"subject": "Estruturas Condicionais - Prática", "all":"3", "partial":"4", "no_answer":45},
 ]
}
``` 
### Desempenho da turma por lista

Mostra o progresso da turma nas listas de exercícios. Para cada lista de exercício contar o desempenho de cada aluno levando em conta a quantidade de questões que os alunos fizeram totalmente, fizeram parcialmente ou não fizeram. 
 
* ID_Turma  
* Listas: 
  * Lista A, fizeram totalmente, fizeram parcialmente, não fizeram  
  * Lista B, fizeram totalmente, fizeram parcialmente, não fizeram
  * Lista C, fizeram totalmente, fizeram parcialmente, não fizeram
  * Lista D, fizeram totalmente, fizeram parcialmente, não fizeram

Exemplo: 
```json
{"class_id":"59dfe476-1325", "lists":
 [
  {"description": "Opeardores Aritméticos - Prática", "completely":"20", "partially":"60", "none":"70"  },
  {"description": "Opeardores Aritméticos - Resolvida", "completely":"23", "partially":"40", "none":"80"  },
  {"description": "Estruturas Condicionais - Exercício", "completely":"15", "partially":"33", "none":"56"}
 ]
}
``` 
 

### Desempenho do aluno por assunto

Considerando um aluno, para cada lista contar quantas questões foram feitas totalmente, parcialmente e não respondidas. 

* ID_Estudante  
* Assuntos: 
  * Operadores, acertos total, acertos parcial, não feitas
  * Condições, acertos total, acertos parcial, não feitas
  * Repetição, acertos total, acertos parcial, não feitas
  * Vetores, acertos total, acertos parcial, não feitas

Exemplo:
```json
{"class_id":"59dfe476-1325", "lists":
 [
  {"subject": "Operadores Aritméticos", "all":"23", "partial":"34", "no_answer":30},
  {"subject": "Estruturas Condicionais", "all":"3", "partial":"4", "no_answer":45},
 ]
}
``` 

### Usuário 

* ID do usuário 
* Nome completo 
* E-mail 
* Matrícula 
 
## Referências 

* [Crud completo com NestJS e MongoDB - NestJS para Iniciantes](https://www.youtube.com/watch?v=6mXi2RY5Wtw) 
* [Mongoose Crash Course - Beginner Through Advanced](https://www.youtube.com/watch?v=DZBGEVgL2eE) 
* [NestJS tutorial for Beginners 4 - Backend Using Nest JS and MongoDB - Mongoose](https://www.youtube.com/watch?v=L3JZhj9Odfg) 
* [Nest.js with MongoDB - Complete Example](https://www.youtube.com/watch?v=ulfU5vY6I78)

