# MiniCRM

This project serves as a REST backend for a simple CRM application, demonstrating basic CRUD operations in a .NET 10.0 Web API project. It is also utilized in C#/TS/JS/HtmlX/Python training and assignments for courses instructed by [Michell Cronberg](https://mcronberg.github.io/bogenomcsharp/diverse/ommichell.html).

> WARNING: This repo is used in training and code should not be used in production.

## Available endpoints

### System

- **GET /test?text={text}** - Returns the provided text (mirror)
- **GET /version** - Returns the version (major.minor.build)

### Customers (not authenticated)

- **GET /customers** - Get all customers
- **GET /customers/{id}** - Get a customer by ID
- **GET /customers/findbyname/{name}** - Find customers by name
- **POST /customers** - Create a new customer
- **POST /customers** - Create a new customer
- **PUT /customers/{id}** - Update an existing customer
- **PATCH /customers/{id}** - Partially update an existing customer
- **DELETE /customers/{id}** - Delete a customer

### Authentication Endpoints

- **POST /auth/token** - Generate a new token
- **POST /auth/refresh** - Refresh an expired token
- **POST /auth/revoke** - Revoke a token
- **POST /auth/validate** - Validate a token

### Customers (authenticated)

- **GET auth/customers** - Get all customers
- **GET auth/customers/{id}** - Get a customer by ID
- **GET auth/customers/findbyname/{name}** - Find customers by name
- **POST auth/customers** - Create a new customer
- **POST auth/customers** - Create a new customer
- **PUT auth/customers/{id}** - Update an existing customer
- **PATCH auth/customers/{id}** - Partially update an existing customer
- **DELETE auth/customers/{id}** - Delete a customer

### Examples

See the http-files and HTML/JS files in `/test` for examples. Also check out the `/UI` folder for a complete web interface.

## Test Clients

For testing purposes, the following client credentials are configured in the `appsettings.json` file:

```json
"Clients": [
  {
    "ClientId": "testclient",
    "ClientSecret": "testsecret"
  }
]
```

## Customer class

The API works with a `Customer` class that has the following properties:

```csharp
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int Age { get; set; }
    public string Country { get; set; } = string.Empty;
    public double Revenue { get; set; }
    public DateTime CreatedDate { get; set; } = DateTime.Now;
    public bool IsActive { get; set; }
    public List<string> Tags { get; set; } = new();
}
```

## Getting Started

1. Clone the repository to your local machine. You can also download the repository as a ZIP file and extract it to a local directory.
2. Install the latest patch of either the .NET 10 SDK or the .NET 11 SDK. You only need one. MiniCRM targets .NET 10 and uses it when available. If it is missing, `RollForward=Major` allows the app to run on the next available major runtime. We have tested .NET 10 and 11.
3. Run the project by running `dotnet run`.
4. Open your web browser and navigate to `http://localhost:5000/swagger` (Swagger is integrated into this project to provide interactive API documentation).

The optional UI uses Tailwind CSS 4.3.3 via its development-only browser CDN. It requires internet access and a modern browser (Safari 16.4+, Chrome 111+, or Firefox 128+).

## Share MiniCRM during a workshop with Microsoft Dev Tunnels

Use only fictional data. Anyone with the public URL can read, change or delete customers in your local test database.

1. Start MiniCRM with `dotnet run` in the project folder. Check that [the customer list](http://localhost:5000/customers) opens locally and leave the app running.
2. Download [devtunnel.exe for Windows x64](https://aka.ms/TunnelsCliDownload/win-x64) to a folder you can write to. No installer is needed. For other platforms, see [Microsoft's setup guide](https://learn.microsoft.com/en-us/azure/developer/dev-tunnels/get-started).
3. Open a second PowerShell window in the folder containing `devtunnel.exe`. Run the following commands, signing in with GitHub in your browser when prompted.

   ```powershell
   .\devtunnel.exe user login -g
   .\devtunnel.exe host -p 5000 --allow-anonymous
   ```

4. Copy the public HTTPS URL shown for port 5000 and share it with participants. They can replace `http://localhost:5000` with that URL in their code and call `/customers` or open `/swagger` without signing in.
5. Keep both terminals open during the workshop. Press **Ctrl+C** in the tunnel terminal to stop sharing. On a shared computer, also run `.\devtunnel.exe user logout`.

## CORS (Cross-Origin Resource Sharing)

CORS is a security feature implemented in web browsers to prevent requests for resources from different origins/domains unless explicitly allowed by the server. In this project, CORS is enabled for all origins, meaning any client can access the API. This is typically done to ease development and testing. Remember to restrict CORS as needed for production environments.

The current CORS configuration allows:
- **All origins** (`Access-Control-Allow-Origin: *`)
- **All HTTP methods** (GET, POST, PUT, DELETE, etc.)
- **All headers**

This configuration ensures that web browsers and other clients can access the API from any domain without encountering CORS-related errors.

## Database Initialization

When you run the project for the first time, it will check if a `customers.db` file exists. If it does, you will be prompted to delete it and start fresh. If you choose to delete it, a new database will be created and pre-seeded with data from the `customers.json` file.

If needed you can start the app with

 ```
 dotnet run -- /nodbinit
 ``` 

 to skip the database initialization.

## Error factor and delay

To simulate real-world scenarios, the API includes an error factor and delay mechanism. This can be useful for testing how your application handles network latency and random errors.

### Configuring Error Factor and Delay

You can configure the error factor and delay by setting the following variables in appsettings.json:

- `errorFactor`: A value between 0 and 1 that determines the probability of an error occurring. For example, setting `errorFactor` to `0.1` means there is a 10% chance of an error occurring on each request.
- `delay`: The amount of delay (in milliseconds) to introduce in each request. For example, setting `delay` to `500` will introduce a 500ms delay in each request.

## Testing the API

There are test files included in this project that you can use to test the API endpoints:

- `test.http`: Basic API testing with HTTP requests
- `test-auth.http`: Authentication flow testing
- `test-api.html` and `test-api.js`: Browser-based CORS testing

To use the `test.http` and `test-auth.http` files in Visual Studio Code:
1. Install the REST Client extension from the Visual Studio Code marketplace.
2. Open the files in Visual Studio Code.
3. Click on the "Send Request" links that appear above each request to execute them.

For browser testing, open `test-api.html` in a browser and click the test button.

## Web UI

A complete single-page web application for managing customers is available in the `/UI` folder:

- `index.html`: The main HTML page with Tailwind CSS styling
- `app.js`: JavaScript functionality for CRUD operations
- `prompt.txt`: Detailed instructions for creating the application

To use the web UI:
1. Start the API server (`dotnet run`)
2. Open `UI/index.html` in a web browser
3. The interface will load all customers and allow full CRUD operations

The UI provides both full editing capabilities and quick actions:
- Click "Add New Customer" for a complete form
- Click "Edit" button for full customer modification
- Click the ✏️ icon next to any name for quick name editing
- Click "Delete" for safe customer removal with confirmation

The UI demonstrates:
- Fetching customer data from the API
- Creating, updating, and deleting customers via full modal forms
- Quick editing of customer names via PATCH with inline modal
- Modal forms for user interaction with auto-focus and text selection
- Optimized DOM updates without full page reloads
- Error handling for API calls

### Features:
- **Customer List**: Displays all customers in a responsive table
- **Add Customer**: Modal form for creating new customers (POST)
- **Edit Customer**: Full modal form for updating customers (PUT)
- **Quick Edit Name**: Inline edit icon (✏️) for fast name changes (PATCH)
- **Delete Customer**: Confirmation modal for safe deletion (DELETE)
- **Performance Optimized**: No unnecessary API calls or page reloads

## Swagger Documentation

Swagger is integrated into this project to provide interactive API documentation. You can access the Swagger UI at the root URL of the application.

To view the Swagger UI:
1. Run the project by running `dotnet run`.
2. Open your web browser and navigate to `http://localhost:5000/swagger`.
3. You will see the Swagger UI, which lists all available endpoints and allows you to interact with them.

## Generating a C# Client using NSwag

You can talk directly to the API using pure http requests (like `HttpClient` i C#), but you can also generate a C# client to interact with the API programmatically. This can be useful if you are building a .NET application that needs to communicate with the API.

You can generate a C# client for this API using NSwag. Follow these steps:

1. Install the NSwag CLI tool:
   ```sh
   dotnet tool install -g NSwag.ConsoleCore
   ```

2. Generate an console app, add NewtonSoft.Json and then generate the C# client code:
   ```sh
   dotnet new console -n MiniCrmClientTest
   cd MiniCrmClientTest
   dotnet add package Newtonsoft.Json 
   nswag openapi2csclient /input:swagger.json /output:MiniCrmClient.cs /namespace:MiniCrmClient
   ```
   This will generate a `MiniCrmClient.cs` file containing the C# client code for the API.

3. Change program.cs to use the generated client code:
   ```csharp
    using MiniCrm.Client;
    HttpClient httpClient = new HttpClient();
    Client client = new Client("http://localhost:5000", httpClient);

    Console.WriteLine((await client.VersionAsync()));
    Console.WriteLine(await client.TestAsync("**"));
    var r = (await client.CustomersAllAsync()).ToList();
    r.ForEach(i => System.Console.WriteLine(i.Name));

    // Auth

    var tokenResponse = await client.TokenAsync(new ClientCredentials
    {
        ClientId = "testclient",
        ClientSecret = "testsecret"
    });
    string token = tokenResponse.Access_token;
    httpClient.DefaultRequestHeaders.Authorization =
        new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token);

    var t = await client.FindByNameAuthAsync("lars");
    t.ToList().ForEach(i => System.Console.WriteLine(i.Name));
   ```
## Generating Clients in Other Languages:

You can also generate clients for this API in other languages such as Python, JavaScript, and TypeScript. Here are some tools you can use:

- **Python**: Use tools like `swagger-codegen` or `openapi-generator` to generate a Python client.
- **JavaScript**: Use tools like `swagger-js-codegen` or `openapi-generator` to generate a JavaScript client.
- **TypeScript**: Use tools like `swagger-typescript-api` or `openapi-generator` to generate a TypeScript client.

Refer to the documentation of these tools for detailed instructions on how to generate clients in these languages.

## Changelog

### [Fix] Token Revocation for Protected Endpoints

**Issue**: The `/auth/revoke` endpoint was not properly invalidating tokens for protected API endpoints. While tokens were being added to the revocation list, the ASP.NET Core JWT Bearer authentication middleware continued to accept them for accessing protected resources.

**Root Cause**: The JWT Bearer middleware only performed standard JWT validation (signature, expiration, issuer, audience) and was unaware of the custom revocation logic in `JwtService.IsTokenRevoked()`.

**Solution**: Added a custom `OnTokenValidated` event handler to the JWT Bearer configuration in `Program.cs` that integrates with the existing revocation system. When a request comes in with a JWT token:
1. ASP.NET Core validates the token's signature, expiration, issuer, and audience
2. If valid, the custom handler checks `JwtService.IsTokenRevoked()`
3. If revoked, authentication fails with "Token has been revoked"
4. Results in immediate 401 Unauthorized response

**Impact**: Revoked tokens now properly return `401 Unauthorized` for all protected endpoints (`/auth/customers`, `/auth/customers/{id}`, etc.), ensuring proper security enforcement across the API.

**Files Changed**: `Program.cs`
