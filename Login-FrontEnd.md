# Login FrontEnd (detalhamento da funcionalidade)

## 💡 Introdução
Esse documento visa detalhar as estratégias, tecnologias e algoritmos que serão implementados no contexto de autenticação e autorização do sistema.

## 🛠️ Tecnologias

- JSON Web Token (JWT): token usado como credencial para acesso às rotas do _backend_.
- Cookie: uma informação armazenada no formato de texto pelo navegador de internet. 
  

## Algoritmo 

### Autenticação 
A autenticação tem como base o JWT, em que o _backend_ fornece um token para indicar que a autenticação ocorreu com sucesso. 
Os principais passo do algoritmo é: 
* Usuário entra com login e senha no _frontend_

### Controle de acesso às páginas 

As páginas são de acesso restrito e para ter acesso o usuário precisa estar logado. O controle de acesso é realizado por meio de um _token_ fornecido pelo _backend_ no login. Toda vez que o usuário tenta acessar uma página é checado no lado do servidor do NextJS se o usuário possui um _cookie_ válido com o _token_. Caso o usuário não tenho o _token_, será redirecionado para a página de login. 

Exemplo de código que ilustra essa estratégia: 
```javascript
export async function getServerSideProps(context) {
  const apiClient = getAPIClient(context)
  const { ['nextautht1.token']: token } = parseCookies(context)

  if (!token) {
    return {
      redirect: {
        destination: '/',
        permanent: false
      }
    }
  }

  // Código para recuperar dados, etc. ...

}
```

## Referências 
* [Next.js - Autenticação JWT com back-end próprio - Code/Drops #72](https://www.youtube.com/watch?v=pvrKHpXGO8E) 
* [Full Cycle - Autenticação com Next.js](https://www.youtube.com/watch?v=ntnb1nsIpKw)
* [Web Dev Simplified: React FirebaseAuth](https://github.com/WebDevSimplified/React-Firebase-Auth)  
- [Configuração do CORS no Nest](https://docs.nestjs.com/security/cors)
- [Ajuste do CORS: Autenticação com Next.js em 1:20:00](https://www.youtube.com/watch?v=ntnb1nsIpKw)
- [React Authentication Crash Course With Firebase And Routing](https://www.youtube.com/watch?v=PKwu15ldZ7k)
- [The Net Ninja - Next.js Tutorial](https://www.youtube.com/watch?v=MJT_WXdSPjE&list=PL4cUxeGkcC9g9gP2onazU5-2M-AzA8eBw&index=4)