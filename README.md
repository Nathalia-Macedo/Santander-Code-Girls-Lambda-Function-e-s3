# Santander-Code-Girls-Lambda-Function-e-s3

# Tarefas Automatizadas com S3 e Lambda na DIO

Esse repositório contém o desafio prático sobre **automação com S3 e AWS Lambda**. Tudo foi testado localmente com **LocalStack** e depois replicado na **AWS**. Aqui documentei o que funcionou, ajustes necessários e os comandos utilizados.

---

## 🎯 Objetivo do desafio

Criar um fluxo automático onde:

1. Um arquivo é enviado para um **bucket S3**
2. Um evento S3 dispara uma **função Lambda**
3. A Lambda processa o evento e salva informações no **DynamoDB**

> Testar primeiro com LocalStack e depois replicar na AWS real.

---

## 🧩 Passo a passo

### 1. Estudo

Assisti às aulas completas, incluindo LocalStack e configuração de eventos S3.

---

### 2. Testes locais com LocalStack

Arquivo `docker-compose.yml` usado:

```yaml
version: '3.8'
services:
  localstack:
    image: localstack/localstack
    ports:
      - "4566:4566"
    environment:
      - SERVICES=s3,lambda,dynamodb,iam
      - DEBUG=1
    volumes:
      - "./localstack:/tmp/localstack"
```

Comando para iniciar:

```bash
docker-compose up -d
```

---

### 3. Criação de recursos localmente

#### Bucket S3

```bash
aws --endpoint-url=http://localhost:4566 s3 mb s3://meu-bucket-desafio
```

#### Tabela DynamoDB

```bash
aws --endpoint-url=http://localhost:4566 dynamodb create-table \
    --table-name ArquivosProcessados \
    --attribute-definitions AttributeName=filename,AttributeType=S \
    --key-schema AttributeName=filename,KeyType=HASH \
    --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

#### Função Lambda — `lambda_function.py`

```python
import json
import boto3
import uuid

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('ArquivosProcessados')
    
    for record in event['Records']:
        bucket = record['s3']['bucket']['name']
        key = record['s3']['object']['key']
        
        table.put_item(
            Item={
                'filename': key,
                'bucket': bucket,
                'processed_at': str(uuid.uuid4().hex),
                'size': record['s3']['object'].get('size', 0)
            }
        )
    
    return {
        'statusCode': 200,
        'body': json.dumps('Processado com sucesso!')
    }
```

Testei com:

```bash
sam local invoke
```

---

### 4. Deploy na AWS

#### Criar bucket S3

```bash
aws s3 mb s3://desafio-dio-s3-lambda-$(date +%s)
```

#### Criar tabela DynamoDB

Criei a tabela pelo console da AWS (nome: `ArquivosProcessados`).

#### Criar função Lambda

* **Runtime:** Python 3.9
* Colei o código de `lambda_function.py`

Adicionei permissão para o S3 invocar a função Lambda (exemplo de policy):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:us-east-1:SEU_ID:function:desafio-dio-lambda",
      "Condition": {
        "ArnLike": { "AWS:SourceArn": "arn:aws:s3:::desafio-dio-s3-lambda-*" }
      }
    }
  ]
}
```

Configurei notificação no S3:

* **Evento:** `PUT`
* **Filtro de sufixo:** `.txt`
* **Destino:** função Lambda

---

### 5. Testes na AWS

* Fiz upload de `teste.txt` no bucket.
* A Lambda foi disparada automaticamente.
* Um item foi gravado no DynamoDB com os campos: `filename`, `bucket`, `processed_at`, `size`.

✅ Fluxo funcionando conforme esperado.

---

## 💡 O que aprendi

* Eventos S3 disparam Lambdas de forma confiável.
* LocalStack é excelente para testes locais sem custo.
* A role do Lambda precisa de permissões para S3 (ex.: `s3:GetObject`) e DynamoDB (ex.: `dynamodb:PutItem`).
* CloudWatch Logs é essencial para debug.
* DynamoDB é prático para armazenar metadados de arquivos.

---

## 📂 Arquivos do projeto

* `lambda_function.py` — código da função Lambda
* `docker-compose.yml` — configuração do LocalStack
* `create-resources.sh` — script para criar recursos localmente

---

## 🧠 Dicas úteis

* Sempre teste com LocalStack antes de fazer deploy na AWS.
* Use `sam local generate-event s3 put` para simular eventos S3.
* Verifique a IAM Role da Lambda: garanta `s3:GetObject` e `dynamodb:PutItem`.
* Se a Lambda não for executada, verifique os logs no CloudWatch.

---

## 🏁 Conclusão

Com este desafio, foi possível executar o fluxo completo (S3 → Lambda → DynamoDB) com testes locais e deploy na AWS, validando permissões, logs e comportamento do evento.

---

## 🔗 Links úteis

* `lambda_function.py` (arquivo do projeto)
* Material da DIO
* Documentação S3 Events: [https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html)
* LocalStack: [https://docs.localstack.cloud/](https://docs.localstack.cloud/)

---

> Se quiser, posso adicionar **badges**, **tabela de conteúdo** (TOC) ou exportar esse README como `.md` pronto para download.
