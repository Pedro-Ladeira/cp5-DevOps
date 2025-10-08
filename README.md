# spring-boot-azure-sql-crud

## Descrição do Projeto
Projeto de API RESTful em Java Spring Boot, conectado a um banco de dados Azure SQL Database, para demonstrar operações CRUD na entidade **Employee**.

---

## Conteúdo do Repositório

- **Código fonte** da aplicação completa.
- **Script SQL (DDL)** para criação das tabelas do banco.
- **Scripts CLI** para criação dos recursos no Azure.
- **Prints de tela** das ferramentas utilizadas (IntelliJ, Azure Portal, Postman).
- **How To** completo de implantação do projeto em nuvem.
- **Exemplos JSON** das operações da API (GET, POST, PUT, DELETE).

---

## 1. Script DDL do Banco de Dados

```sql
CREATE TABLE Employee (
  id INT PRIMARY KEY IDENTITY(1,1),
  first_name NVARCHAR(50) NOT NULL,
  last_name NVARCHAR(50) NOT NULL,
  email NVARCHAR(100) UNIQUE NOT NULL
);
```

---

## 2. Scripts CLI para Criação de Recursos no Azure

```bash
az group create --name ideatec-checkpoint5-rg --location brazilsouth

az sql server create --name ideatec-sqlserver-checkpoint5 \
  --resource-group ideatec-checkpoint5-rg \
  --location brazilsouth \
  --admin-user ideatecadmin \
  --admin-password 'Ideatec!@2025'

az sql db create --resource-group ideatec-checkpoint5-rg \
  --server ideatec-sqlserver-checkpoint5 \
  --name ideatec-checkpoint5-db \
  --service-objective Basic

az sql server firewall-rule create --resource-group ideatec-checkpoint5-rg \
  --server ideatec-sqlserver-checkpoint5 \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0

az sql server firewall-rule create --resource-group ideatec-checkpoint5-rg \
  --server ideatec-sqlserver-checkpoint5 \
  --name AllowMyCurrentIP \
  --start-ip-address 177.26.234.251 \
  --end-ip-address 177.26.234.251
``` 

---

## 3. How To – Implantação na Nuvem Azure

### Pré-Requisitos
- Conta Azure ativa.
- Azure CLI instalada ou uso do Cloud Shell.
- IntelliJ IDEA com **Azure Toolkit** instalado.
- Postman para testar a API.

### 3.1 Criação dos Recursos
1. Execute os **scripts CLI** acima no Cloud Shell (ajuste seu IP se necessário).  
2. Aguarde a conclusão dos comandos e confirme que o Resource Group, SQL Server e Database foram criados.

### 3.2 Configuração do Projeto
1. No arquivo `src/main/resources/application.yml`, configure:
   ```yaml
   spring:
     datasource:
       username: ideatecadmin
       password: Ideatec!@2025
       url: jdbc:sqlserver://ideatec-sqlserver-checkpoint5.database.windows.net:1433;database=ideatec-checkpoint5-db;encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30;
     jpa:
       show-sql: true
       hibernate:
         ddl-auto: update
       properties:
         hibernate:
           dialect: org.hibernate.dialect.SQLServerDialect
   ```
2. Verifique no `pom.xml` a dependência do driver JDBC:
   ```xml
   <dependency>
     <groupId>com.microsoft.sqlserver</groupId>
     <artifactId>mssql-jdbc</artifactId>
     <version>11.2.0.jre17</version>
   </dependency>
   ```

### 3.3 Deploy via IntelliJ
1. Abra o projeto no IntelliJ.  
2. Clique com o botão direito na raiz do projeto → **Azure → Deploy to Azure Web App**.  
3. Nas opções:
   - **Web App Name**: `ideatec-webapp-checkpoint5`
   - **Resource Group**: `ideatec-checkpoint5-rg`
   - **Region**: brazilsouth
   - **Runtime**: Java 17 (JRE 17)
   - **Pricing Tier**: B1 Basic  
4. Em **App Settings**, adicione:
   - `SPRING_DATASOURCE_URL` = URL JDBC acima  
   - `SPRING_DATASOURCE_USERNAME` = `ideatecadmin`  
   - `SPRING_DATASOURCE_PASSWORD` = `Ideatec!@2025`  
5. Marque **Open browser after deployment** e clique em **Run**.  
6. Aguarde “Deployment successful” e a URL da aplicação abrir automaticamente.

---

## 4. Exemplos JSON das Operações da API

- **GET /api/employees**

```json
[
  {
    "id": 1,
    "firstName": "João",
    "lastName": "Silva",
    "email": "joao@teste.com"
  }
]
```

- **POST /api/employees**

```json
{
  "firstName": "João",
  "lastName": "Silva",
  "email": "joao@teste.com"
}
```

- **PUT /api/employees/{id}**

```json
{
  "firstName": "João Carlos",
  "lastName": "Silva",
  "email": "joaocarlos@teste.com"
}
```

- **DELETE /api/employees/{id}**

Sem corpo de requisição; informe apenas o ID na URL.

---

## 5. Prints das Telas

Insira neste repositório as capturas de:
- IntelliJ durante o deploy.
- Azure Portal mostrando Resource Group, SQL Database e Application Insights.
- Postman executando operações CRUD.
- Query Editor com SELECT * FROM Employee.

---

## 6. Contato do Grupo

- **Nome do Grupo**: Ideatec  
- **Integrantes**: Fulano (RM 1234567), Beltrano (RM 2345678), Sicrano (RM 3456789)
