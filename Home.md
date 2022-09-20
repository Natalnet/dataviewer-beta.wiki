# Projeto _DataViewer_ 

## Coleções de Documentos 
As seções seguintes apresentam os dados para cada 'coleção de documentos' da base de dados. 
### Turma 

* Descrição da Turma 
* Ano 
* Semestre 
* ID_turma 

### Turma de Estudantes 
Uma lista de estudantes 
* ID_turma 
* Estudantes: 
  * Matrícula, ID_estudante 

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


 

