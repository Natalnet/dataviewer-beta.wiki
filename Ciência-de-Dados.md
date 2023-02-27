
## Coleções de Documentos 
As seções seguintes apresentam os dados para cada 'coleção de documentos' da base de dados. 
### Turma 

* Descrição da Turma 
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

### Turma de Estudantes 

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

### Listas de Exercícios da Turma 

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
  * Dia, mês, ano, quantidade de submissões 

```json
{"class_id":"59dfe476-1325", "dates":
 [
  {"date":["day":2,"month":10,"year":2022], "qtdSubmPDay": 5},
  {"date":["day":3,"month":10,"year":2022], "qtdSubmPDay": 20},
  {"date":["day":4,"month":10,"year":2022], "qtdSubmPDay": 24},
  {"date":["day":5,"month":10,"year":2022], "qtdSubmPDay": 2}
 ]
}
```

### Desempenho do aluno por lista

Organiza a quantidade de questões que o estudante acertou, errou e não fez. 
 
* ID_Estudante  
* Listas: 
  * Lista A, qt acerto, qt acerto parcial, qt erro, qt não fez  
  * Lista B, qt acerto, qt acerto parcial, qt erro, qt não fez
  * Lista C, qt acerto, qt acerto parcial, qt erro, qt não fez 
  * Lista D, qt acerto, qt acerto parcial, qt erro, qt não fez

### Desempenho da turma por lista

Organiza a quantidade de questões que a turma acertou, errou e não fez. Pode ser feito a partir do somatório dos desempenhos dos estudantes da turma. 
 
* ID_Turma  
* Listas: 
  * Lista A, qt acerto, qt acerto parcial, qt erro, qt não fez  
  * Lista B, qt acerto, qt acerto parcial, qt erro, qt não fez
  * Lista C, qt acerto, qt acerto parcial, qt erro, qt não fez 
  * Lista D, qt acerto, qt acerto parcial, qt erro, qt não fez

Exemplo: 
```json
{"class_id":"59dfe476-1325", "lists":
 [
  {"description": "Opeardores Lógicos", "qt_acertos":"20", "qt_erros":"60", "qt_nao_fez":"70"  },
  {"description": "Estruturas Condicionais", "qt_acertos":"15", "qt_erros":"33", "qt_nao_fez":"56"}
 ]
}
``` 
 

### Desempenho do aluno por assunto
* ID_Estudante  
* Assuntos: 
  * Operadores, qt acerto, qt acerto parcial, qt erro, qt não fez
  * Condições, qt acerto, qt acerto parcial, qt erro, qt não fez
  * Repetição, qt acerto, qt acerto parcial, qt erro, qt não fez
  * Vetores, qt acerto, qt acerto parcial, qt erro, qt não fez

Exemplo:
```json
{"class_id":"59dfe476-1325", "lists":
 [
  {"subject": "Operadores Aritméticos", "hits":"23", "errors":"5", "partial":"34", "no answer":30},
  {"subject": "Estruturas Condicionais", "hits":"3", "errors":"15", "partial":"4", "no answer":45},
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

