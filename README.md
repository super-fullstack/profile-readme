# Profile Service - SuperFS

A Spring Boot microservice that handles user profile management and acts as a gateway service for user-related operations. This service integrates with the Auth Service using OpenFeign and implements circuit breaker patterns for resilience.

## 🚀 Features

- JWT token validation and claims extraction
- User profile management
- Inter-service communication with OpenFeign
- Circuit breaker pattern with Resilience4j
- Fallback mechanisms for service resilience
- RESTful API endpoints
- Microservice architecture ready
- Kubernetes/Minikube deployment support

## 📋 Prerequisites

### Development Environment Requirements

- **Java**: 17 or higher
- **Maven**: 3.6+ or Gradle
- **Spring Boot**: 3.x
- **Spring Cloud**: 2023.x (for OpenFeign)
- **Docker**: For containerization
- **Kubernetes/Minikube**: For deployment
- **Auth Service**: Must be running and accessible

### Dependencies

- Spring Boot Starter Web
- Spring Cloud OpenFeign
- Spring Boot Starter Actuator
- Resilience4j Circuit Breaker
- JWT Library (io.jsonwebtoken)
- Thymeleaf (if using server-side rendering)

## 🛠️ Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd profile-service-superfs
```

### 2. Configure Application Properties

Create `application.yml`:

```
spring.application.name=profile-service-superfs
server.port=8020

eureka.instance.hostname=profile-service-superfs
eureka.instance.prefer-ip-address=false
eureka.instance.instance-id=${spring.application.name}:${server.port}



eureka.client.service-url.defaultZone=http://eureka-service-superfs:8761/eureka/

resilience4j.circuitbreaker.instances.authServiceBreaker.registerHealthIndicator=true
resilience4j.circuitbreaker.instances.authServiceBreaker.slidingWindowSize=5
resilience4j.circuitbreaker.instances.authServiceBreaker.minimumNumberOfCalls=3
resilience4j.circuitbreaker.instances.authServiceBreaker.permittedNumberOfCallsInHalfOpenState=2
resilience4j.circuitbreaker.instances.authServiceBreaker.waitDurationInOpenState=10s
resilience4j.circuitbreaker.instances.authServiceBreaker.failureRateThreshold=50


```

### 4. Build and Run

#### Using Maven:
```bash
# Build
mvn install -DskipTests
 
```

The service will start on port `8020`.

## 📚 API Documentation

### Base URL
```
http://localhost:8020/profile
```

### Authentication
Most endpoints require JWT token in the Authorization header:
```
Authorization: Bearer <jwt-token>
```

### Endpoints

#### 1. Test Endpoint with JWT Validation
- **GET** `/test`
- **Authentication**: Required (JWT Bearer token)
- **Headers**: 
  ```
  Authorization: Bearer <jwt-token>
  ```
- **Description**: Validates JWT token and extracts user claims
- **Success Response** (200):
```json
{
  "id": "12345",
  "username": "john_doe",
  "email": "john@example.com",
  "role": "USER"
}
```

#### 2. Get All Users
- **GET** `/get-users`
- **Description**: Retrieves all users from Auth Service (with circuit breaker)
- **Circuit Breaker**: `authServiceBreaker`
- **Success Response** (200):
```json
[
  {
    "id": "1",
    "email": "user1@example.com",
    "username": "user1",
    "role": "USER"
  },
  {
    "id": "2",
    "email": "user2@example.com",
    "username": "user2",
    "role": "ADMIN"
  }
]
```
- **Fallback Response** (when Auth Service is down):
```json
[
  {
    "email": "N/A",
    "username": "Fallback User"
  }
]
```

#### 3. Update User
- **POST** `/update-user`
- **Content-Type**: `application/json`
- **Description**: Updates user information via Auth Service (with circuit breaker)
- **Circuit Breaker**: `authServiceBreaker`
- **Request Body**:
```json
{
  "id": "12345",
  "email": "updated@example.com",
  "username": "updated_user",
  "role": "USER"
}
```
- **Success Response** (200):
```json
{
  "status": "success",
  "message": "User updated successfully"
}
```

### Circuit Breaker Health Check

#### Check Circuit Breaker Status
- **GET** `/actuator/health`
- **Description**: Shows circuit breaker health and status
- **Response**:
```json
{
  "status": "UP",
  "components": {
    "circuitBreakers": {
      "status": "UP",
      "details": {
        "authServiceBreaker": {
          "status": "CLOSED",
          "details": {
            "failureRate": "0.0%",
            "slowCallRate": "0.0%"
          }
        }
      }
    }
  }
}
```

## 🐳 Docker Deployment

### 1. Create Dockerfile

```dockerfile
FROM openjdk:17-jdk-slim

WORKDIR /app

COPY target/profile-service-superfs-*.jar app.jar

EXPOSE 8020

ENV JAVA_OPTS="-Xmx512m -Xms256m"

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

### 2. Build Docker Image

```bash
# Build the application
mvn clean package

# Build Docker image
docker build -t profile-service-superfs:latest .

# Run container
docker run -p 8020:8020 \
  -e JWT_SECRET_KEY=your-secret-key \
  -e AUTH_SERVICE_URL=http://auth-service:8010 \
  profile-service-superfs:latest
```

## ☸️ Kubernetes/Minikube Deployment

### 1. Start Minikube

```bash
minikube start
eval $(minikube docker-env)
```

### 2. Build Image in Minikube

```bash
docker build -t profile-service-superfs:latest .
```

### 3. Create Kubernetes Manifests

#### ConfigMap (profile-configmap.yaml)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: profile-service-config
data:
  JWT_SECRET_KEY: "your-super-secret-jwt-key"
  AUTH_SERVICE_URL: "http://auth-service:8010"
  SPRING_PROFILES_ACTIVE: "kubernetes"
```

#### Deployment (profile-deployment.yaml)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: profile-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: profile-service
  template:
    metadata:
      labels:
        app: profile-service
    spec:
      containers:
      - name: profile-service
        image: profile-service-superfs:latest
        imagePullPolicy: Never
        ports:
        - containerPort: 8020
        envFrom:
        - configMapRef:
            name: profile-service-config
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8020
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /actuator/health
            port: 8020
          initialDelaySeconds: 30
          periodSeconds: 10
```

#### Service (profile-service.yaml)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: profile-service
spec:
  selector:
    app: profile-service
  ports:
  - port: 8020
    targetPort: 8020
    nodePort: 30020
  type: NodePort
```

#### Service Discovery Configuration (for Kubernetes)
Update your `application.yml` for Kubernetes deployment:

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          auth-service:
            url: http://auth-service.default.svc.cluster.local:8010
```

### 4. Deploy to Minikube

```bash
# Ensure Auth Service is deployed first
kubectl get service auth-service

# Apply Profile Service configurations
kubectl apply -f profile-configmap.yaml
kubectl apply -f profile-deployment.yaml
kubectl apply -f profile-service.yaml

# Check deployment status
kubectl get pods -l app=profile-service
kubectl get services profile-service

# Get service URL
minikube service profile-service --url
```

### 5. Deployment Commands Summary

```bash
# Complete deployment pipeline
mvn clean package
docker build -t profile-service-superfs:latest .
kubectl apply -f k8s/

# Scale deployment
kubectl scale deployment profile-service --replicas=3

# View logs
kubectl logs -f deployment/profile-service

# Monitor circuit breaker
kubectl port-forward service/profile-service 8020:8020
curl http://localhost:8020/actuator/health

# Delete deployment
kubectl delete -f k8s/
```

## 🧪 Testing

### Manual Testing

```bash
# Get JWT token from auth service first
AUTH_TOKEN=$(curl -X POST http://localhost:8010/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}' \
  -s | jq -r '.token')

# Test JWT validation
curl -X GET http://localhost:8020/profile/test \
  -H "Authorization: Bearer $AUTH_TOKEN"

# Test get users (circuit breaker enabled)
curl -X GET http://localhost:8020/profile/get-users

# Test update user
curl -X POST http://localhost:8020/profile/update-user \
  -H "Content-Type: application/json" \
  -d '{"id":"123","email":"updated@example.com","username":"updated_user"}'

# Check circuit breaker health
curl -X GET http://localhost:8020/actuator/health
```

### Circuit Breaker Testing

```bash
# Stop auth service to trigger circuit breaker
kubectl scale deployment auth-service --replicas=0

# Test fallback mechanism
curl -X GET http://localhost:8020/profile/get-users

# Check circuit breaker status
curl -X GET http://localhost:8020/actuator/circuitbreakers

# Restart auth service
kubectl scale deployment auth-service --replicas=2
```

## 🔧 Configuration Details

### Circuit Breaker Configuration

The service uses Resilience4j circuit breaker with the following configuration:

- **Ring Buffer Size (Closed)**: 5 requests
- **Ring Buffer Size (Half-Open)**: 3 requests
- **Wait Duration**: 10 seconds
- **Failure Rate Threshold**: 50%
- **Minimum Calls**: 5 requests before evaluation

### OpenFeign Configuration

- **Connection Timeout**: 5 seconds
- **Read Timeout**: 10 seconds
- **Service Discovery**: Uses direct URL or Kubernetes DNS

## 📁 Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/elu/profileservicesuperfs/
│   │       ├── controller/
│   │       │   └── ProfileController.java
│   │       ├── feign/
│   │       │   └── AuthFeignClient.java
│   │       ├── dto/
│   │       │   ├── UserDtoOpenFeign.java
│   │       │   └── UserResponseDto.java
│   │       ├── util/
│   │       │   └── JwtUtil.java
│   │       └── ProfileServiceSuperfSApplication.java
│   └── resources/
│       └── application.yml
├── test/
└── Dockerfile
k8s/
├── profile-configmap.yaml
├── profile-deployment.yaml
└── profile-service.yaml
```

## 🛡️ Resilience Patterns

This service implements several resilience patterns:

1. **Circuit Breaker**: Prevents cascading failures when Auth Service is down
2. **Fallback Methods**: Provides degraded functionality during outages
3. **Health Checks**: Kubernetes health and readiness probes
4. **Timeouts**: Connection and read timeouts for external calls

## 🔐 Security Notes

- JWT tokens are validated on each request
- Secret keys should be stored in Kubernetes secrets (production)
- Enable HTTPS in production environments
- Configure proper service-to-service authentication
- Monitor circuit breaker metrics for security anomalies

## 📊 Monitoring

Access monitoring endpoints:

- **Health Check**: `/actuator/health`
- **Circuit Breaker Status**: `/actuator/circuitbreakers`
- **Circuit Breaker Events**: `/actuator/circuitbreakerevents`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For questions or support, please contact the development team or create an issue in the repository.

---

**Service Port**: 8020  
**Dependencies**: Auth Service (port 8010)  
**Environment**: Minikube  
**Architecture**: Microservice with Circuit Breaker Pattern
