Estratégias de implantação da aplicação 

## Ambiente de Teste 

* Criar um contêiner usando Docker 
* Enviar para nuvem da _Google_ com o serviço _cloud run_
  * `$ gcloud auth login`
  * `$ gcloud config set project PROJECT_ID` 
  * `$ gcloud builds submit --tag gcr.io/PROJECT-ID/nome-imagem --project PROJECT-ID`
    * Constroi a imagem do contêiner usando _Cloud Build_.  
  * `$ gcloud run deploy --image gcr.io/PROJECT-ID/helloworld --project PROJECT-ID --platform managed`
    * 




Sugestões para estudo: 
* [Hcode: Aprenda a como CONTEINERIZAR com Docker sua Aplicação NestJS](https://www.youtube.com/watch?v=fqr0mhQrASU)
* [Docker: Building and deploying Next.js applications with Docker](https://www.youtube.com/watch?v=aNh8iShFXto) 
* [Vercel: Instructions for deploying to Google Cloud Run](https://github.com/vercel/next.js/tree/canary/examples/with-docker)
