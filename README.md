# Tarefas API (Spring Boot)

## Rodar no GitHub Codespaces
1. Abra o repo ▸ **Code ▸ Create codespace on main**.
2. No terminal do Codespaces:
   ```bash
   ./mvnw spring-boot:run || mvn spring-boot:run
   ```
3. Abra a porta 8080 em **Open in Browser**.
4. Swagger: `/swagger`

## Endpoints
- POST `/tarefas`
- GET `/tarefas`
- GET `/tarefas/{id}`
- PUT `/tarefas/{id}`
- DELETE `/tarefas/{id}`
