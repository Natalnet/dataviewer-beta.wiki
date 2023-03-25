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
	   "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImpAZ21haWwuY29tIiwic3ViIjoiNjQwZDNjYmE0Y2NkY2ZkM2E0ODczMjYxIiwiaWF0IjoxNjc4NTg5MTU4LCJleHAiOjE2Nzg2NzU1NTh9.hA31FJ1Ghf_pfxNFsYO0F_WAtc3ft43Le8xtgx1Uxx0"
	}
```

## Usuários 

### Cadastrar um novo usuário [POST /users] 
* Attributes
  * name: nome do usuário 
  * email: e-mail 
  * password: senha 
* Request (application/json) 
  * Body: 
```json
	{
	   "name": "João",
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
	   "name": "João"
	}
```

## Professores 

### Consultar turmas [POST /classes/teachers] 
Retorna a relação de turmas de um professor. A identificação do professor é realizada através do e-mail do professor e as turmas identificadas através de seus códigos.  


* Request (application/json)
  * Headers
```
    Authorization: Bearer [access_token]
```
  * Response 200 (application/json)
```json
	{ 
	  "email" : "maria@gmail.com ", "classes" :  [ "b676-c8df9a2c2072" , "59dfe476-1325-433f" ] 
	}
```
