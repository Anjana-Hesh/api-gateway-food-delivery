# API Gateway - ByteBites Backend Platform

Central routing service and API entry point for the ByteBites Enterprise Food Delivery Application. It intercepts all incoming requests, resolves service locations dynamically using Eureka, and forwards requests to corresponding business microservices.

## 👨‍🎓 Student Information
* **Student Name:** Anjana Heshan
* **Student ID:** 241722056
* **Module:** ITS 2130 - Enterprise Cloud Architecture (ECA)
* **GCP Project ID:** intense-slice-505613-d3

## 📝 Component Description
The **API Gateway** acts as the single point of entry for the entire microservices architecture. In production, it runs behind a GCP Global HTTP Load Balancer. It handles:
* **Dynamic Request Routing:** Decides which service should process a request based on path mappings.
* **Service Discovery Integration:** Pulls routing destinations from the `eureka-server` registry dynamically.
* **Cross-Origin Resource Sharing (CORS):** Manages CORS headers to securely allow requests from the React/Vite Frontend Application.

## 🛠️ Technology Stack
* **Language/Platform:** Java 17
* **Framework:** Spring Boot 3.2.5
* **Spring Cloud Module:** Spring Cloud Gateway 2023.0.1
* **Default Port:** `8080`

## 🔀 Route Mapping Table
All routes starting with `/api/` are routed as follows:
| Context Path Pattern | Destination Service ID | Description |
| :--- | :--- | :--- |
| `/api/menu/**` | `MENU-SERVICE` | Food items catalog, menu items configuration |
| `/api/orders/**` | `ORDER-SERVICE` | Checkout, status transitions, order creation |
| `/api/deliveries/**` | `DELIVERY-SERVICE` | Fleet dispatching, driver updates, routing |
| `/api/payments/**` | `PAYMENT-SERVICE` | Payment processing, transaction history |

## 🚀 Getting Started & Local Setup

### Prerequisites
* JDK 17 installed
* Maven installed and configured
* **Config Server and Eureka Server must be running** before launching this gateway.

### Running the API Gateway
1. Navigate to the `api-gateway` directory:
   ```bash
   cd api-gateway
   ```
2. Run the application using the Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
3. Test that the API Gateway is reachable by fetching the default routing configuration or calling one of the endpoint paths through `http://localhost:8080/`.
