
Este projeto usa como banco de dados o MongoDB. Ele é um banco de dados _NoSQL_ (_Not Only SQL_) orientado a documentos, amplamente utilizado no desenvolvimento de aplicativos modernos. Ele foi projetado para lidar com volumes massivos de dados de forma escalável e flexível, oferecendo alta performance e facilidade de uso.

Ao contrário dos bancos de dados relacionais tradicionais, o MongoDB não utiliza tabelas para armazenar dados. Em vez disso, ele organiza os dados em coleções de documentos BSON (_Binary JSON_), que são estruturas de dados semelhantes a documentos JSON.

# Coleções de Documentos

## Notas nas Listas de um Estudante 

Nome: `studentlistgrades` 

Exemplo de dados:
```json
{
  "_id":{"$oid":"647bad59a72"},
  "student_id":"d3f2c224-91bb-4a6a",
  "lists": [
    {"description":"Repetição condicional - Lista Resolvida (LOP)","percent":{"$numberDouble":"100.0"}},
    {"description":"Repetição condicional - Lista de Exercícios (LOP)","percent":{"$numberDouble":"100.0"}},    
    {"description":"Repetição contada - Lista Prática (LOP)","percent":{"$numberDouble":"100.0"}},
    {"description":"Repetição contada - Lista de Exercícios (LOP)","percent":{"$numberDouble":"83.33"}},    
    {"description":"Vetores - Lista de Exercícios (LOP)","percent":{"$numberDouble":"85.7142857143"}},        
    {"description":"Repetição condicional - Lista Prática (LOP)","percent":{"$numberDouble":"100.0"}},
    {"description":"Vetores - Lista Prática (LOP)","percent":{"$numberDouble":"100.0"}},
  ]
}
```