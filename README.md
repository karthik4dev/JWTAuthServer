# JWTAuthServer
Creating JWT Authorization Server 

## Need for JWT Authorization Server

A **JWT (JSON Web Token) authorization server** is crucial when you need to manage secure communication between different services, particularly in a **microservices architecture** or for handling authentication and authorization in web applications. Here are some reasons why an authorization server using JWT is necessary:

### 1. **Stateless Authentication**:
   - **JWT** allows you to implement stateless authentication, meaning the server doesn't need to store session information. The token itself contains the necessary data (like user information and expiration date), and is validated via its signature. This reduces server overhead and makes scaling easier.
   
### 2. **Security**:
   - **JWTs** are signed (using a secret or private key) and optionally encrypted. This ensures that the token can’t be tampered with. The server can verify the signature to check the token's integrity before granting access to resources.

### 3. **Single Sign-On (SSO)**:
   - JWT allows you to implement **Single Sign-On** systems, where one login event gives the user access to multiple services without needing to log in separately to each one. The user’s identity is encoded within the JWT and can be used across different microservices or domains.

### 4. **Ease of Integration**:
   - JWT is widely used across many web frameworks, libraries, and APIs. It’s easy to integrate with REST APIs, mobile apps, and even third-party services that support token-based authentication.

### 5. **Role-Based Access Control (RBAC)**:
   - The JWT can contain user roles and permissions, which helps in enforcing **role-based access control**. The authorization server can issue tokens that specify what a user is allowed to do, and each microservice can check these permissions before allowing access.

### 6. **Cross-domain Authentication**:
   - Since JWT is a self-contained token, it is ideal for **cross-domain** or **cross-platform** authentication. The token can be used across different systems without any direct dependency on the server, enabling easy interaction between different apps or services.

### 7. **Reduced Load on the Server**:
   - With JWT, the need for storing user sessions is eliminated. Since the authentication data is embedded directly in the token, the server doesn’t need to query a database or session store for each request, which improves overall performance.

### 8. **Decentralized and Scalable**:
   - In a distributed system, you can scale independently since each service can verify the JWT token by itself without relying on a centralized authentication server for every request.

### 9. **Expiration and Revocation**:
   - JWT tokens have an **expiration time**, ensuring they don’t remain valid indefinitely. This is helpful for limiting the lifespan of access tokens and improving security. Tokens can also be revoked by changing the signing key or using a revocation list, depending on how you set it up.

### 10. **Third-party Authorization (OAuth2)**:
   - When combined with protocols like **OAuth2**, JWT can be used for delegating authentication and authorization. For example, a user can authenticate using their Google or Facebook account, and the authorization server issues a JWT representing the user’s identity.

In essence, the JWT authorization server provides the ability to handle **secure authentication, manage roles and permissions**, and **scale easily** across multiple services, all while maintaining a **stateless** architecture that simplifies operations. It’s highly useful in modern, distributed, and microservices-based applications.

## How to run this Jar ##
 Simply run the java -jar "Jar name" which you have built.
 If to be run with Docker, use the following command:
  ```docker run -d \ ```
  ```   --name authserver \ ```
  ```   -p 9000:9000 \   ```
  ```   -e SPRING_DATASOURCE_URL="jdbc:oracle:thin:@host.docker.internal:1521/xepdb1" \ ```
  ```   -e SPRING_DATASOURCE_USERNAME="<DB_USER>" \  ```
  ```   -e SPRING_DATASOURCE_PASSWORD="<DB_PASSWORD>" \ ```
  ```   -e SPRING_MAIL_USERNAME="<EMAIL ID>" \```
  ```   -e SPRING_MAIL_PASSWORD="<MAIL PASSWORD>" \``` 
  ```   -e SPRING_MAIL_HOST=MAIL HOST[Please google if you don't know. Eg: gmail-smtp.gmail.com] \```
  ```   -e spring.mail.port=MAIL PORT[Please google if you don't know. Eg: gmail:587] \```
 ```    authserver:latest ```

## User login and token persistence

The server uses the OAuth 2.0 Authorization Code flow for user tokens. Start authorization in a browser using the registered client:

```text
http://localhost:9000/oauth2/authorize?response_type=code&client_id=client1&redirect_uri=http://127.0.0.1:8080/login/oauth2/code/client1&scope=openid%20READ&state=change-this-state
```

Sign in with a user registered through `/saveuser`, approve the requested consent, and capture the `code` query parameter sent to the redirect URI. Exchange it at `POST http://localhost:9000/oauth2/token` with HTTP Basic client credentials (`client1` and the configured client secret), and form fields `grant_type=authorization_code`, `code`, and the same `redirect_uri`. The default development client secret is `secret`; set `authserver.oauth2.client-secret` to a strong secret before the first startup in a deployed environment.

Issued authorizations and tokens are stored in the `oauth2_authorization` table, keyed by the authenticated user's username. The client registration and user consent are persisted in `oauth2_registered_client` and `oauth2_authorization_consent`. A normal form login creates a browser session; it does not issue a bearer token unless the login is part of this OAuth authorization flow.

## changes to be done in upcoming editions ##
1. Run it with OpenJDK :white_check_mark:
2. Run it with Docker :white_check_mark:
3. Enable Basic Logging for the JWT Resource server for better monitoring :white_check_mark:
4. Use this server authentication and authorization of other RESTApis present in repo. This can be handled via EUREKA handler. :white_check_mark:
5. Build and run using Docker actions. :white_check_mark: