# Product Catalog API

A simple RESTful API built with ASP.NET Core for managing a product catalog. This API provides endpoints to create, read, update, and delete products.

## Features

- **CRUD Operations**: Full Create, Read, Update, Delete functionality for products
- **RESTful API**: Standard HTTP methods (GET, POST, PUT, DELETE)
- **OpenAPI Support**: Built-in OpenAPI/Swagger documentation
- **ASP.NET Core**: Modern .NET framework for building web APIs

## Prerequisites

- .NET 10.0 SDK or later
- Visual Studio Code, Visual Studio, or your preferred code editor

## Getting Started

### 1. Clone or Navigate to the Project
```bash
cd ProductCatalogApi
```

### 2. Restore NuGet Packages
```bash
dotnet restore
```

### 3. Run the Application
```bash
dotnet run
```

The API will start on `https://localhost:5001` (HTTPS) or `http://localhost:5000` (HTTP).

## API Endpoints

All endpoints are prefixed with `/api/products`

### Get All Products
- **Method**: `GET`
- **Endpoint**: `/api/products`
- **Description**: Retrieve all products
- **Response**: List of products

### Get Product by ID
- **Method**: `GET`
- **Endpoint**: `/api/products/{id}`
- **Description**: Retrieve a single product by its ID
- **Parameters**: `id` (integer)
- **Response**: Product object or 404 Not Found

### Create New Product
- **Method**: `POST`
- **Endpoint**: `/api/products`
- **Description**: Add a new product to the catalog
- **Request Body**:
```json
{
  "name": "Product Name",
  "description": "Product Description",
  "price": 99.99
}
```
- **Response**: Created product with assigned ID

### Update Product
- **Method**: `PUT`
- **Endpoint**: `/api/products/{id}`
- **Description**: Update an existing product
- **Parameters**: `id` (integer)
- **Request Body**:
```json
{
  "name": "Updated Name",
  "description": "Updated Description",
  "price": 129.99
}
```
- **Response**: Updated product object or 404 Not Found

### Delete Product
- **Method**: `DELETE`
- **Endpoint**: `/api/products/{id}`
- **Description**: Remove a product from the catalog
- **Parameters**: `id` (integer)
- **Response**: 204 No Content or 404 Not Found

## Project Structure

```
ProductCatalogApi/
├── Controllers/
│   └── ProductController.cs       # API endpoint handlers
├── Models/
│   └── Product.cs                 # Product data model
├── Properties/
│   └── launchSettings.json         # Launch configuration
├── Program.cs                      # Application startup
├── appsettings.json                # Configuration
├── appsettings.Development.json    # Development configuration
└── ProductCatalogApi.csproj        # Project file
```

## Configuration

### appsettings.json
Update application settings like database connections, logging levels, and other configuration in `appsettings.json`.

### Launch Settings
Configure different launch profiles (IIS, Kestrel) in `Properties/launchSettings.json`.

## Development

### Testing Endpoints
Use the included `ProductCatalogApi.http` file or tools like:
- Postman
- Thunder Client
- curl

### OpenAPI/Swagger
When running in development mode, access the OpenAPI documentation at:
- `https://localhost:5001/openapi/v1.json` (OpenAPI specification)

## Data Storage

Currently, the application stores products in memory using a static `List<Product>`. **Note**: Data will be lost when the application restarts. For persistent storage, consider integrating a database.

## Future Enhancements

- Database integration (SQL Server, PostgreSQL)
- Authentication and authorization
- Input validation and error handling
- Logging
- Pagination
- Search and filtering
- Product categories
# ProductCatalogAPI
