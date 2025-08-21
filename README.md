# stefanini-challenge

Este proyecto es una API desarrollada para gestionar el reto técnico de Stefanini/Rimac.
Proporciona una serie de endpoints para la administración y consulta de recursos relacionados con el desafío.

El stack técnico incluye:

- Amazon API Gateway v2 (HTTP APIs)
- AWS Lambda
- DynamoDB
- Amazon S3
- Swagger/OpenAPI (generado con serverless-openapi-documenter)
- IAM, entre otros servicios.

## Características principales

- Arquitectura modular y escalable.
- Implementación de buenas prácticas de desarrollo.
- Integración con bases de datos y servicios externos.
- Manejo centralizado de errores.

## Documentación de Endpoints

Todos los endpoints solicitados para esta API están documentados en **Swagger UI**.  
Accede a la documentación interactiva aquí:

[Swagger UI - rimac-reto-service](http://rimac-reto-service-docs-dev.s3-website-us-east-1.amazonaws.com/)

## Requisitos previos

- [Node.js](https://nodejs.org/) v20+
- [Serverless Framework](https://www.serverless.com/) v4+
- Docker (para DynamoDB local)

## Desarrollo local (offline)

Para emular localmente los Lambdas y demás dependencias de infraestructura, ejecuta:

```bash
# Instalar dependencias
npm install

# Iniciar DynamoDB local
npm run dynamodb:start

# Levantar el proyecto en stage dev
npm run dev
```
