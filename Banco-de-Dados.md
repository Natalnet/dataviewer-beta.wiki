
Este projeto usa como banco de dados o MongoDB. Ele é um banco de dados _NoSQL_ (_Not Only SQL_) orientado a documentos, amplamente utilizado no desenvolvimento de aplicativos modernos. Ele foi projetado para lidar com volumes massivos de dados de forma escalável e flexível, oferecendo alta performance e facilidade de uso.

Ao contrário dos bancos de dados relacionais tradicionais, o MongoDB não utiliza tabelas para armazenar dados. Em vez disso, ele organiza os dados em coleções de documentos BSON (_Binary JSON_), que são estruturas de dados semelhantes a documentos JSON.

# Coleções de Documentos

## Notas nas Listas de um Estudante 

Nome: `studentlistgrades` 

Exemplo de dados:
```json
[
  { 
    "student_id":"d3f2c224-91bb-4a6a-b4b6",
    "reg_num":"20213232",
    "lists":[
      {"description":"(Lop) Estruturas de decisão - Múltiplas decisões","percent":"100.0"},
      {"description":"Repetição condicional - Lista Resolvida (LOP)","percent":"100.0"},
      {"description":"Repetição condicional - Lista de Exercícios (LOP)","percent":"100.0"},
      {"description":"Laboratório 01 - Expressões Aritméticas","percent":"100.0"},
      {"description":"Repetição contada - Lista Prática (LOP)","percent":"100.0"},
      {"description":"Repetição contada - Lista de Exercícios (LOP)","percent": "83.3333333333"},
      {"description":"Aula - Funções Aritméticas","percent":"100.0"}
    ]
  },
  { 
    "student_id":"d3f2c224-91bb-4a6a",
    "reg_num":"20213232",
    "lists": [
      {"description":"Repetição condicional - Lista Resolvida (LOP)","percent": "100.0"},
      {"description":"Repetição condicional - Lista de Exercícios (LOP)","percent" "100.0"},    
      {"description":"Repetição contada - Lista Prática (LOP)","percent":"100.0"},
      {"description":"Repetição contada - Lista de Exercícios (LOP)","percent":"83.33"},    
      {"description":"Vetores - Lista de Exercícios (LOP)","percent":"85.7142857143"},        
      {"description":"Repetição condicional - Lista Prática (LOP)","percent":"100.0"},
      {"description":"Vetores - Lista Prática (LOP)","percent":"100.0"},
    ]
  }
]
```

## Resultado das notas de participação de um estudante 
Nome: `studentlistgrades` 

Exemplo de dados:
```json
[
  {
    "reg_num": "20234211",
    "presence1": "90",
    "activities1": "8.6",
    "presence2": "70",
    "activities2": "4.0",
    "presence3": "null",
    "activities3": "null"
  },
  {
    "reg_num": "202342112",
    "presence1": "70",
    "activities1": "7.6",
    "presence2": "70",
    "activities2": "7.0",
    "presence3": "null",
    "activities3": "null"
  }
]
```