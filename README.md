# Tarefas Automatizadas com AWS Lambda e Amazon S3

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=aws-lambda&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white)

Este repositório contém as anotações e a documentação do laboratório **Tarefas automatizadas com Lambda Function e S3**, da plataforma [DIO](https://www.dio.me/). O objetivo do projeto foi criar uma arquitetura Serverless orientada a eventos, onde o upload de um arquivo no S3 dispara processamentos automáticos e registros em banco de dados.

## Objetivos de Aprendizagem
- [x] Compreender o funcionamento do armazenamento de objetos (Amazon S3) e computação Serverless (AWS Lambda).
- [x] Configurar o AWS LocalStack para emular serviços em nuvem no ambiente local.
- [x] Desenvolver e testar o envio de arquivos utilizando a AWS CLI e o LocalStack.
- [x] Desenvolver uma função AWS Lambda engatilhada por notificações de eventos do S3.
- [x] Gravar metadados de processamento em uma tabela do Amazon DynamoDB.

---

## Passo a Passo da Prática e Conteúdos Abordados

O laboratório foi dividido nas seguintes etapas fundamentais abordadas nas aulas:

### 1. Entendendo o Amazon S3 e o AWS Lambda
A base do projeto começou com a compreensão teórica dos serviços. O Amazon S3 atua como a camada de armazenamento, onde criamos "buckets", que funcionam como contêineres para os nossos objetos (arquivos)[cite: 1]. O AWS Lambda atua como a camada de computação (Serverless), executando o código de back-end apenas quando necessário, sem a necessidade de provisionar servidores.

### 2. Configurando AWS localmente com LocalStack
Para realizar testes de forma segura e sem gerar custos na AWS, a prática utilizou o **LocalStack**. Com essa ferramenta rodando via Docker, foi possível simular os serviços da AWS (S3, Lambda, DynamoDB) dentro do meu próprio ambiente de desenvolvimento local (localhost). Configurei as credenciais *mock* (fictícias) e apontei a AWS CLI para o *endpoint* do LocalStack.

### 3. Criando os recursos
Através de comandos de terminal na AWS CLI (apontada para o LocalStack), provisionei a infraestrutura necessária:
- Criação do **Bucket S3** para receber os uploads.
- Criação da **Tabela no DynamoDB** com a estrutura de chave primária necessária para catalogar os registros dos arquivos que serão processados.

### 4. Trabalhando arquivos localmente com LocalStack
Nesta etapa da prática, validei a comunicação com o S3 emulado. Realizei testes de listagem de buckets, upload de arquivos simples via terminal usando o comando `aws s3 cp` apontando para o endpoint local, e verifiquei se os objetos estavam sendo persistidos corretamente dentro do contêiner do LocalStack.

### 5. Upload de Arquivos com Processamento e Registro no DynamoDB
O ápice da automação do estudo de caso. O processo seguiu o fluxo:
1. **Criação da Lambda:** O código da função foi desenvolvido para interceptar o evento do S3, ler os dados do arquivo (como nome e tamanho) e realizar o comando de `PutItem` no DynamoDB.
2. **Configuração da Trigger:** O S3 foi configurado para enviar uma Notificação de Evento toda vez que um novo objeto fosse criado (`s3:ObjectCreated:*`), invocando automaticamente a função Lambda[cite: 1].
3. **Teste Final:** Ao simular o upload de um arquivo final no S3 local, a arquitetura funcionou perfeitamente: o evento disparou a função e os metadados do arquivo apareceram registrados no DynamoDB.

---

## Insights e Aprendizados Fundamentados

Durante este laboratório, alinhei a prática com a teoria utilizando o **Guia do Usuário do Amazon S3**. Isso me proporcionou os seguintes aprendizados:

* **Conceitos Estruturais:** Foi essencial consolidar a definição base do serviço. Como a documentação oficial descreve, "Um objeto é um arquivo e quaisquer metadados que descrevam o arquivo. Um bucket é um contêiner de objetos"[cite: 1]. Além disso, entender que cada objeto tem uma chave que atua como um "identificador exclusivo do objeto no bucket"[cite: 1] ajudou muito na hora de programar a função Lambda para extrair exatamente qual arquivo desencadeou o evento.
* **Arquitetura Orientada a Eventos:** O modelo de disparar rotinas apenas quando algo acontece é incrivelmente eficiente. O S3 possui recursos nativos de Notificações de Eventos que acionam "fluxos de trabalho que usam [...] o AWS Lambda quando uma alteração for feita em seus recursos do S3"[cite: 1]. Isso elimina a necessidade de recursos ociosos (como um servidor rodando 24h apenas checando se um arquivo novo chegou), permitindo que a aplicação reaja instantaneamente e de forma escalável.
* **A Força do Ambiente Local:** O uso do LocalStack provou ser uma ferramenta obrigatória para o desenvolvedor moderno. Conseguir testar toda essa arquitetura complexa de gatilhos, filas e bancos de dados diretamente na máquina local acelera o desenvolvimento e elimina o medo de configurações erradas na nuvem.

---

## Referências
* [Guia do Usuário: Amazon Simple Storage Service (Amazon S3) - Documentação da AWS](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/Welcome.html)
* [LocalStack - Documentação Oficial](https://docs.localstack.cloud/getting-started/)
* Aulas, estudos de caso e material de apoio do bootcamp na [DIO](https://www.dio.me/).
