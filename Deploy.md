Estratégias de implantação da aplicação 

## Ambiente de Teste 

### _Frontend_ 
* Criar um contêiner usando Docker 
  * `$ docker build -t nextjs-docker . `
  * `$ docker run -p 3000:3000 nextjs-docker`
    * Para executar 

* Enviar para nuvem da _Google_ com o serviço _cloud run_
  * `$ gcloud auth login`
  * `$ gcloud config set project PROJECT_ID` 
  * `$ gcloud builds submit --tag gcr.io/PROJECT-ID/dataviewer --project PROJECT-ID`
    * Constrói a imagem do contêiner usando _Cloud Build_.  
  * `$ gcloud run deploy --image gcr.io/PROJECT-ID/dataviewer --project PROJECT-ID --platform managed`
    * Realiza a implantação da imagem gerada 
  * **PROJECT-ID** é o nome do projeto criado através do console do "Google Cloud"  

* Exemplo de comandos resumidos para realizar _deploy_ de uma nova versão:
 
```bash
$Env:PROJECT_ID='id-do-projeto-123'

gcloud config set project $Env:PROJECT_ID

gcloud builds submit --tag gcr.io/$Env:PROJECT_ID/dataviewer-t2 --project $Env:PROJECT_ID 

gcloud run deploy --image gcr.io/$Env:PROJECT_ID/dataviewer-t2 --project $Env:PROJECT_ID --platform managed
```


Sugestões para estudo: 
* [Hcode: Aprenda a como CONTEINERIZAR com Docker sua Aplicação NestJS](https://www.youtube.com/watch?v=fqr0mhQrASU)
* [Docker: Building and deploying Next.js applications with Docker](https://www.youtube.com/watch?v=aNh8iShFXto) 
* [Vercel: Instructions for deploying to Google Cloud Run](https://github.com/vercel/next.js/tree/canary/examples/with-docker)


### _Backend_ 
* Configurações importantes 
  * A porta do contêiner é a 3333
  * É preciso configurar as variáveis de ambiente: NODE_ENV, DATABASE_HOST

* Exemplo de comandos resumidos para realizar _deploy_ de uma nova versão:
 
```bash
$Env:PROJECT_ID='id-do-projeto-api-123'

gcloud config set project $Env:PROJECT_ID

gcloud builds submit --tag gcr.io/$Env:PROJECT_ID/api-dataviewer --project $Env:PROJECT_ID 

gcloud run deploy --image gcr.io/$Env:PROJECT_ID/api-dataviewer --project $Env:PROJECT_ID --platform managed --env-vars-file .env.yaml 
```


Exemplo de formatação do arquivo .env.yaml:
```yaml 
DATABASE_HOST: "<host>"
NODE_ENV: "test"
```

Sugestões para estudo: 
* [Deploy a Serverless NestJS App to Google Cloud Run](https://www.youtube.com/watch?v=ZmfDlUAokYc)
* [Instalação do GCloud no Windows](https://cloud.google.com/sdk/docs/install?hl=pt-br)
* [Como definir variáveis de ambiente de execução - gcloud](https://cloud.google.com/functions/docs/configuring/env-var?hl=pt-br)