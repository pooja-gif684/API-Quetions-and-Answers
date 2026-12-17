# API Questions and Answers

## 1. What is an API?

An **API (Application Programming Interface)** is a set of rules that allows applications or services to communicate. It defines which operations can be requested, how to send them, and what response to expect.

For example, a weather app uses a weather API to request the temperature for a city and receive data in JSON format.

## 2. What is an API Gateway?

An **API Gateway** is a single entry point for client requests to one or more backend services. It routes requests and can handle authentication, authorization, rate limiting, caching, logging, monitoring, request transformation, and SSL termination.

## 3. What are the API Gateway service providers?

Common API Gateway providers include:

- Amazon API Gateway
- Microsoft Azure API Management
- Google Cloud API Gateway
- Apigee
- Kong API Gateway
- MuleSoft Anypoint Platform
- IBM API Connect
- Cloudflare API Gateway
- NGINX API Gateway
- Traefik

## 4. Why are APIs used?

APIs are used to:

- Connect applications and services
- Reuse functionality without recreating it
- Integrate internal systems and third-party platforms
- Separate frontend and backend responsibilities
- Enable mobile applications, web applications, IoT devices, and automation
- Share data and services in a standardized and controlled way

## 5. What are the advantages and disadvantages of APIs?

### Advantages

- Improve integration and interoperability
- Promote modular and reusable development
- Allow independent frontend and backend development
- Automate workflows
- Support scalable microservices
- Create new services and revenue opportunities

### Disadvantages

- Introduce security and privacy risks
- Depend on network availability
- Require monitoring and maintenance
- Can have latency and performance overhead
- May create compatibility problems when changed
- Require documentation and version management

## 6. Which programming languages are used to create APIs?

APIs can be created with many languages, including JavaScript/TypeScript (Node.js), Python, Java, C#, Go, PHP, Ruby, Rust, Kotlin, and Swift. The language is usually chosen based on the project requirements, team knowledge, ecosystem, performance, and deployment environment.

## 7. How do we test APIs?

API testing verifies endpoints, HTTP methods, parameters, authentication, request bodies, response data, status codes, errors, performance, and security. A typical test sends a request, validates the response, and checks side effects such as database changes.

Common test types include:

- Unit testing
- Functional testing
- Integration testing
- Contract testing
- End-to-end testing
- Load and stress testing
- Security testing

## 8. What tools, services, or software are used to test APIs?

Popular API testing tools include:

- Postman
- Insomnia
- SoapUI
- Swagger/OpenAPI tools
- curl
- JMeter
- k6
- Gatling
- REST Assured
- ReadyAPI
- Jest, Pytest, JUnit, and xUnit
- Bruno
- Hoppscotch
- Fiddler
- OWASP ZAP

## 9. What is API versioning, and what are its advantages and disadvantages?

**API versioning** identifies different versions of an API so existing consumers continue to work when changes are made. It can be implemented through URLs (`/v1/users`), query parameters (`?version=1`), request headers, or media types.

### Advantages

- Prevents existing applications from breaking
- Supports backward compatibility
- Allows gradual migration to a new contract
- Makes changes easier to plan and document

### Disadvantages

- Increases maintenance work
- Requires duplicate or shared infrastructure
- Can lead to outdated and insecure versions
- Adds complexity to routing and documentation

## 10. How do roles and permissions, or Role-Based Access Control (RBAC), play an important role in API development?

**RBAC** assigns permissions to roles and assigns users or services to those roles. It ensures that users can perform only the operations allowed for their role.

For example:

- An administrator may create, read, update, and delete users
- An editor may update content
- A viewer may only read content

RBAC is important for enforcing the principle of least privilege, protecting sensitive data, supporting auditing, and preventing unauthorized API operations. API tokens or identities should still be authenticated and checked on every protected request.

## 11. What is API security?

**API security** consists of the policies and controls used to protect APIs, data, and services. Important practices include authentication, authorization, encryption with HTTPS/TLS, input validation, rate limiting, secure secret storage, logging, monitoring, CORS controls, and protection against injection and denial-of-service attacks.

## 12. What is API performance?

**API performance** measures how efficiently an API processes requests. It is commonly evaluated using response time/latency, throughput, error rate, availability, CPU usage, memory usage, and scalability under a specific load.

Performance can be improved by caching, pagination, database indexing, asynchronous processing, connection pooling, compression, and efficient network and code design.

## 13. What are request headers, API URLs, status codes, request parameters, request bodies, and responses in APIs?

- **API URL:** The address of an API endpoint. For example, `https://api.example.com/v1/users/42`.
- **Request headers:** Metadata sent with the request, such as `Authorization`, `Content-Type`, `Accept`, and `User-Agent`.
- **Status codes:** Three-digit HTTP codes that indicate the result. Examples include `200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, and `500 Internal Server Error`.
- **Request parameters:** Values supplied to customize a request.
  - **Path parameters:** `/users/42`
  - **Query parameters:** `/users?page=2&limit=20`
  - **Header parameters:** Values placed in headers
- **Request body:** The payload sent with requests such as `POST`, `PUT`, or `PATCH`, often encoded as JSON.
- **Response:** The result returned by the API, usually containing a status code, headers, and an optional body containing data or an error message.

Example:

```http
POST /v1/orders HTTP/1.1
Content-Type: application/json
Authorization: Bearer TOKEN

{
  "productId": "A123",
  "quantity": 2
}
```

## 14. List 10 APIs from different domains or business sectors that support different environments, multiple operating systems, and multimedia devices.

| API / Service | Domain | Example environments and devices |
|---|---|---|
| Google Maps Platform | Mapping and transportation | Web and mobile apps, Android, iOS, vehicles, kiosks, and connected devices |
| Stripe API | Payments and finance | Web, Android, iOS, desktop, e-commerce, and point-of-sale systems |
| Spotify Web API | Entertainment and music | Web browsers, Android, iOS, smart speakers, TVs, and game consoles |
| OpenWeather API | Weather and environmental services | Web apps, mobile apps, smart displays, IoT devices, and desktop dashboards |
| Twilio API | Communications | Web, Android, iOS, desktop, phones, and call or messaging systems |
| YouTube Data API | Media and video | Websites, mobile apps, smart TVs, set-top boxes, and streaming devices |
| Microsoft Graph API | Productivity and enterprise | Windows, macOS, Linux, web apps, mobile devices, and Microsoft 365 services |
| Salesforce Platform APIs | Customer relationship management | Desktop browsers, mobile apps, enterprise systems, and connected devices |
| Google Fit REST API | Health and fitness | Android, iOS, web, watches, fitness trackers, and health devices |
| IoT Hub or AWS IoT Core API | IoT and manufacturing | Linux, Windows, embedded devices, sensors, gateways, phones, and industrial systems |