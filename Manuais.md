## Backend 
### Desenvolvimento de um Módulo 
 
  Uma aplicação de Nest é estruturada em módulos que pode ser composto de outros módulos e de diversos elementos. Os elementos mais comuns são: os controladores e os provedores de serviços. Os módulos facilitam a organização e manutenção do código da aplicação. Para criar um módulo é preciso usar a notação de decorador, `@Module`.

  Para criar um código base de um módulo basta: 
  ```bash
  $ nest g module nome
  ```
  Em que *nome* é o nome do módulo e *g* é para 'gerar' o código base para o módulo. 

  O elemento **Controlador** é responsável por lidar com as requisições (HTTP) que chegam à aplicação. Os elementos provedores são responsáveis pela lógica de negócio. No elemento controlador, a injeção de dependência serve para gerenciar as instâncias de serviços, sem a necessidade de instanciar estes serviços explicitamente.   

  Exemplo de como criar um módulo 'Student': 
```bash
$ nest g module students 
$ nest g controller students 
$ nest g service students 
``` 

  O módulo Estudantes, neste caso, é composto por três arquivos principais:
1. `students.module.ts` para organização geral do módulo; 
2. `students.controller.ts` para o controlador; 
3. `students.service.ts` para as regras de 'negócios'. 
 
Dentro do controlador, você pode ter vários métodos de roteamento decorados com diferentes decoradores HTTP, como `@Get()`, `@Post()`, `@Put()`, `@Delete()`, entre outros, para lidar com diferentes tipos de solicitações HTTP. Um controlador em NestJS é uma classe anotada com `@Controller` que gerencia as solicitações HTTP recebidas pela aplicação e retorna as respostas apropriadas. Eles são responsáveis por lidar com o roteamento das solicitações. 

O conceito de "provider" refere-se à disponibilização de instâncias de classes ou valores que podem ser injetados em outras partes da aplicação por meio do mecanismo de injeção de dependência. O "provider" é associado ao conceito de "service" (serviço), que é uma classe decorada com `@Injectable()` e fornece funcionalidades específicas para a aplicação.

# Referências 

* Parte do texto desta página foi gerado com auxílio do [ChatGPT](https://chat.openai.com) 
  