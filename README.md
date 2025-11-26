This project is a simple Python Azure Functions CRUD API for managing products stored in Azure Cosmos DB (SQL API).
It supports Create, Read, Update, Delete operations using HTTP endpoints.
Cosmos DB container uses partition key /id.
Includes basic validation for product fields.
Run locally using func start after configuring local.settings.json.
Endpoints: /api/products, /api/products/{id}.
Works both locally and when deployed to Azure.
