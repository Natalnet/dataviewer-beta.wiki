Documentação da API do _backend_ 
## Autenticação 

### Realizar login [POST /auth/login] 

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
	   "password": "1234"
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


