## Frontend 


### Bibliotecas utilizadas no _Frontend_
Para gerenciamento de cookies
* Nookies 

Para conexão com o _backend_ 
* Axios

Para construção de gráficos
* ReCharts 

Para layout de páginas 
* MUI: 
  * @mui/system @emotion/react @emotion/styled
  * @mui/styles 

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
### Erro de renderização de componente 

Falhou porque a UI inicial não corresponde ao que foi renderizado no servidor. 

ver: https://nextjs.org/docs/messages/react-hydration-error#solution-2-disabling-ssr-on-specific-components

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

Para criar uma rota 'get' basta adicionar o _decorator_ @Get('nome rota') e escolher o nome para a nova rota. O código abaixo, mostrar uma rota de nome `listgrades/:id` para acessar as notas de todas as listas de um estudante: 
```javascript
import { Controller, Get, Param } from '@nestjs/common';

@Controller('students')
export class StudentsController { 

  @Get('listgrades/:id')
  findListGradesById(@Param('id') id: string) {
    ...
    return  ... 
  }
}
```
### Esquemas

No contexto do NestJS e Mongoose, um "schema" refere-se à estrutura e definição de um documento no banco de dados MongoDB. Mongoose é uma biblioteca do Node.js que fornece uma camada de modelagem para interagir com o MongoDB de forma mais conveniente.

Em NestJS, o Mongoose é frequentemente usado para trabalhar com bancos de dados MongoDB, e o "schema" é uma parte central dessa integração. O Mongoose permite definir schemas para descrever a estrutura dos documentos armazenados no banco de dados. Um _schema_ no Mongoose é uma representação da estrutura de um documento MongoDB e define os campos, tipos de dados, validações, opções de índice e outras configurações relacionadas aos dados armazenados. É uma forma de garantir que os documentos no banco de dados estejam em conformidade com uma estrutura específica.

Por exemplo, para retornar os dados das listas é necessário um "schema" que represente no código JavaScript os dados contidos no banco de dados. Como estamos trabalhando com MongoDB neste projeto, o esquema deve representar um elemento de uma coleção de documentos do banco de dados. Este esquema tem nome `StudentListGrades` e descrito no arquivo `studentlistgrades.schema.ts` na pasta `schemas` dentro da pasta do módulo de estudantes. 

 ```javascript
import { Prop, Schema, SchemaFactory } from "@nestjs/mongoose";
import { HydratedDocument } from "mongoose";

class StudentList {
  description: string; 
  percent: number;
}

@Schema()
export class StudentListGrades {
  @Prop()
  student_id: string;

  @Prop()
  lists: StudentList[]; 
}

export type StudentListGradesDocument = HydratedDocument<StudentListGrades>

export const StudentListGradesSchema = SchemaFactory.createForClass(StudentListGrades)
``` 

O método `SchemaFactory.createForClass()` é um recurso fornecido pelo Módulo do Mongoose para facilitar a criação de "schemas" a partir de classes TypeScript. No contexto do Mongoose, os documentos são instâncias de modelos que representam dados específicos no banco de dados MongoDB. No NestJS, ao utilizar o Mongoose, esses documentos "hydrated" (`HydratedDocument`)  são recebidos como resultado de consultas ao banco de dados e pode ser manipulados e utilizados na aplicação.

### DTO 

"DTO" é uma sigla para "_Data Transfer Object_" (Objeto de Transferência de Dados). O DTO é um padrão de projeto que representa uma estrutura de dados simples e independente de tecnologia usada para transferir dados entre diferentes camadas ou componentes de uma aplicação. No NestJS, os DTOs são usados principalmente para definir a estrutura dos dados que são transferidos entre os controladores (_controllers_) e os serviços (services) da aplicação, especialmente em operações de criação, atualização e consulta de dados no banco de dados.

O exemplo a seguir mostrar um DTO para a consulta das notas das listas de um estudante: 
```javascript
export class StudentListGradesDto {
  fullName: string; 
  progress: number;  
}
``` 
Neste caso, apenas uma lista e sua respectiva nota (_progress_), pois a resposta da API será um vetor de `StudentListGradesDto `. 

### Registrar Modelos 

  O registro de modelos refere-se ao processo de fornecer ao Mongoose as informações necessárias para mapear e interagir com as coleções de dados no MongoDB. Um "modelo" é uma classe que define a estrutura e o comportamento dos documentos em uma coleção do MongoDB. Ele fornece uma interface para criar, consultar, atualizar e excluir documentos no banco de dados, além de definir validações, métodos personalizados e outras configurações específicas. 

  O código abaixo mostrar como registar ou relacionar, no módulo estudante, a coleção `studentlistgrades` com o modelo `StudentListGrades`, defino pelo seu respectivo esquema: 
```javascript
 MongooseModule.forFeature([{name: StudentListGrades.name, schema: StudentListGradesSchema}])
``` 

  O `MongooseModule` é usado para integrar o `Mongoose` em um módulo da aplicação. O método `forFeature()` é usado para registrar modelos do `Mongoose` em um módulo específico, neste caso `StudentsModule`. Ao fazer isso, o módulo é configurado para usar os modelos registrados ao lidar com as operações relacionadas a esses modelos, como consultas, criações, atualizações e exclusões no banco de dados. Parâmetros do método `forFeature()`: 
* `name`: É o nome do modelo no banco de dados que será usado para referenciar o modelo no contexto do módulo da aplicação NestJS.
* `schema`: É o esquema do Mongoose associado ao modelo.

Exemplo do módulo de estudantes, `StudentsModule`, com o "registro": 
```javascript
import { Module } from '@nestjs/common';
import { MongooseModule } from '@nestjs/mongoose';
import { StudentListGrades, StudentListGradesSchema } from './schemas/studentlistgrades.schema';
import { StudentsController } from './students.controller';
import { StudentsService } from './students.service';

@Module({
  imports: [ MongooseModule.forFeature([{name: StudentListGrades.name, schema: StudentListGradesSchema}])],
  controllers: [StudentsController],
  providers: [StudentsService]
})
export class StudentsModule {}
``` 
 
### Serviço

Um serviço é uma classe responsável por lidar com a lógica de negócios da aplicação. Ele encapsula operações e regras de negócio específicas, fornecendo uma abstração para a manipulação de dados ou execução de tarefas. Os serviços, geralmente, são utilizados para tratar operações complexas, como interações com banco de dados, chamadas a APIs externas, validações de dados, cálculos e qualquer outra lógica que não se enquadre diretamente nas responsabilidades dos controladores.

Para recuperar um documento do banco de dados é necessário instanciar o modelo vinculado a coleção de documentos, no contexto do MongoDB. O exemplo abaixo mostrar como instanciar o documento 'Notas das listas do estudante' através de injeção de dependência no arquivo `student.service.ts`: 
```javascript
...
constructor(
    @InjectModel(StudentListGrades.name) private readonly studentListGradesModel: Model<StudentListGradesDocument>
  ) {}
...
```
A busca de um documento específico pode ser realizada pelo modelo instanciado acima `studentListGradesModel` e o método `findOne` é fornecido pelo biblioteca mongoose. O método abaixo retorna um DTO de 'Notas das listas do estudante' e converte os atributos que vem do banco de dados para o padrão adotado no restante do sistema, _frontend_ e _backend_: 

```javascript
async findStudentListGrades(id: string): Promise<StudentListGradesDto[]> {

    const data = await this.studentListGradesModel.findOne({student_id: id}).exec();
    if (!data) return [];
    console.log(data['lists']) 

    return data['lists'].map((l) => ({
      fullName: l.description, 
      progress: l.percent,
 
    }));
  }
```

### Controlador 

Um controlador, _controller_, é uma classe responsável por lidar com as requisições HTTP recebidas pela aplicação e fornecer uma resposta adequada. Ele age como uma camada intermediária entre as rotas e a lógica de negócios da aplicação. Os controllers no NestJS são responsáveis por receber as requisições HTTP, extrair os dados necessários, chamar os serviços apropriados para processar esses dados e retornar uma resposta ao cliente. Eles ajudam a manter a separação de responsabilidades e a organização do código, facilitando a construção de APIs RESTful.

Para atender uma requisição GET na rota `students/listgrades/:id`, por exemplo, é necessário usar o decorador `@Get()` associado ao método que vai responder a requisição, neste caso o método `findListGradesById`.  A proteção da rota, contra usuários não autorizados, é realizada através do decorador `@UseGuards()`. Para ter acesso ao serviço `StudentService`, um parâmentro é definido com o tipo desta classe, `StudentService`: 
```javascript
import { Controller, Get, Param, UseGuards } from '@nestjs/common';
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';
import { StudentsService } from './students.service';

@Controller('students')
export class StudentsController {
  constructor(private studentService: StudentsService) {}

  @UseGuards(JwtAuthGuard)
  @Get('listgrades/:id')
  findListGradesById(@Param('id') id: string) {
    return this.studentService.findStudentListGrades(id); 
  }
}
```

# Referências 

* Parte do texto desta página foi gerado com auxílio do [ChatGPT](https://chat.openai.com) 
  