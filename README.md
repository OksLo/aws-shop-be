# AWS Shop BE

Serverless back-end for an online shop selling animal-themed novelty slippers, built with Node.js on AWS. The project is split into two independent microservices deployed via the [Serverless Framework](https://www.serverless.com/).

---

## Architecture overview

```
HTTP Clients
    │
    ├─ GET /products, /products/{id}, /products/available
    │       └─ product-service (API Gateway → Lambda → DynamoDB)
    │
    └─ GET /import?name={file}
            └─ import-service (API Gateway → Lambda → S3 pre-signed URL)

CSV Upload Flow
    Client PUT → S3 (uploaded/) → importFileParser Lambda
        → SQS (aws-shop-catalog-queue, batch 5)
            → catalogBatchProcess Lambda → DynamoDB + SNS emails
```

---

## Services

### product-service

Owns the product catalog and inventory.

| Endpoint | Description |
|---|---|
| `GET /products` | All products with stock counts |
| `GET /products/available` | In-stock products only (`count > 0`) |
| `GET /products/{id}` | Single product by UUID |
| `POST /products` | Create a product (`article`, `title`, `description`, `image`, `price`, `count`) |

Also consumes the SQS queue (`catalogBatchProcess`) to support async bulk imports, and publishes SNS notifications with price-based routing after each insert.

Swagger UI is auto-generated via `serverless-auto-swagger`.

### import-service

Handles bulk CSV product uploads.

| Endpoint / Trigger | Description |
|---|---|
| `GET /import?name={filename}` | Returns a 60-second pre-signed S3 PUT URL |
| S3 `ObjectCreated` on `uploaded/` | Parses CSV, sends each row to SQS, moves file to `parsed/` |

---

## Tech stack

| Concern | Technology |
|---|---|
| Language | TypeScript → Node.js 18 |
| Deployment | Serverless Framework v3 + `serverless-esbuild` |
| Middleware | [Middy](https://middy.js.org/) |
| AWS compute | Lambda |
| AWS storage | DynamoDB (`aws-shop-products`, `aws-shop-products-stock`), S3 (`aws-shop-catalog`) |
| AWS messaging | SQS (`aws-shop-catalog-queue`), SNS (`aws-shop-create-product-topic`) |
| AWS SDK | AWS SDK v3 |
| API docs | `serverless-auto-swagger` |

---

## AWS resources

- **DynamoDB**: two tables — `aws-shop-products` (catalog) and `aws-shop-products-stock` (inventory); seed scripts in `product-service/src/tables/`.
- **S3**: `aws-shop-catalog` bucket with `uploaded/` → `parsed/` prefixes for the import pipeline.
- **SQS**: `aws-shop-catalog-queue` bridges the import pipeline to the product-service.
- **SNS**: `aws-shop-create-product-topic` sends email notifications filtered by price (`< 20` and `>= 20`).

---

## Getting started

```bash
# Install dependencies for each service
cd product-service && npm install
cd ../import-service && npm install

# Deploy to AWS (us-east-1)
npx sls deploy
```

Local development is supported via `serverless-offline`.
