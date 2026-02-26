# 🏥 Hospital Management API

Plataforma de gerenciamento hospitalar baseada em microsserviços, responsável por agendamento de consultas, gestão de pacientes, clínicas, exames laboratoriais, diagnósticos e notificações por e-mail.

A arquitetura utiliza Spring Cloud Gateway, Eureka Service Discovery, Observabilidade das aplicaçõe com Prometheus e Grafana,Keycloak para autenticação, RabbitMQ para mensageria e MySQL com bancos isolados por microsserviço.

---

## 📌 Sumário

- [Diagrama](#diagrama)
- [Arquitetura](#arquitetura)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Microsserviços](#microsserviços)
- [Pré-requisitos](#pré-requisitos)
- [Autenticação (Keycloak)](#autenticação-keycloak)
- [Como executar o projeto](#como-executar-o-projeto)
- [Mensageria (RabbitMQ)](#mensageria-rabbitmq)
- [Documentação da API (Swagger)](#documentação-da-api-swagger)
- [Envio de E-mails](#envio-de-e-mails)
- [Licença](#licença)

---

## Diagrama
![Diagrama](<./assets/diagrama.png>)

---

## 🏗️ Arquitetura

O sistema segue o padrão Microservices + API Gateway, com comunicação síncrona (REST) e assíncrona (RabbitMQ).

### Componentes principais:

- **API Gateway** – Roteamento, segurança e Swagger unificado
- **Eureka Naming Server** – Service Discovery
- **Prometheus + Grafana** - Observabilidade de métricas dos serviços 
- **Keycloak** – Autenticação e autorização (OAuth2 / JWT)
- **RabbitMQ** – Mensageria e eventos
- **MySQL** – Banco isolado por microsserviço
- **Microsserviços de Domínio**
  - Clínica
  - Pacientes
  - Agendamentos
  - Laboratório
  - Diagnóstico
  - Envio de e-mails

---

## 🧰 Tecnologias Utilizadas

| Categoria | Tecnologia |
|-----------|-----------|
| Linguagem | Java 21 |
| Framework | Spring Boot 4.0 |
| Cloud | Spring Cloud (Gateway, Eureka) |
| Segurança | Keycloak (OAuth2, JWT) |
| Mensageria | RabbitMQ |
| Banco de Dados | MySQL 8+ |
| Build Tool | Maven |
| Containers | Docker / Docker Compose |
| Documentação | SpringDoc OpenAPI (Swagger) |
| Emails | Spring Mail Sender |

---

## 🧩 Microsserviços

| Serviço | Descrição | Porta |
|---------|-----------|------|
| api-gateway | Gateway e ponto único de entrada | 8765 |
| naming-server | Service Discovery (Eureka) | 8761 |
| clinic-ms | Gestão de clínicas e médicos | 8082 |
| patient-ms | Cadastro de pacientes | 8085 |
| schedule-ms | Agendamento de consultas e exames| 8081 |
| laboratory-ms | Exames laboratoriais | 8083 |
| diagnostic-ms | Diagnósticos médicos | 8084 |
| mail-sender-ms | Envio de e-mails de confirmação | 8100 |

Cada microsserviço possui banco MySQL dedicado, garantindo isolamento de dados.

---

## 🔒 Autenticação (Keycloak)

A API utiliza OAuth2 com JWT, gerenciado pelo Keycloak.

### Header de autenticação:
```
Authorization: Bearer <access_token>
```

### Recursos:
- Realm: `hospital-realm`
- Client `hospital-client`
- Roles por domínio (ADMIN, DOCTOR, PATIENT)

---

## 🚀 Como executar o projeto

### 1️⃣ Clonar o repositório

```bash
git clone https://git.gft.com/seu-repo/hospital-management.git
cd hospital-management
docker-compose build 
docker-compose up .
```

### 2️⃣ Pré-requisitos

- Java 21
- Maven 3.8+
- Docker / Docker Compose
- Rancher Desktop (ou Docker Desktop)

Verificação:
```bash
java -version
mvn -v
docker -v
```

### 3️⃣ Subir infraestrutura (Docker Compose)

```bash
docker compose up -d
```

Esse comando sobe automaticamente:
- Keycloak
- Prometheus
- Grafana
- RabbitMQ
- Eureka
- API Gateway
- Bancos MySQL (um por MS)
- Todos os microsserviços

### 4️⃣ Importar Realm do Keycloak

O Keycloak sobe já configurado com import automático:
```yaml
command: start-dev --import-realm
volumes:
  - ./keycloak:/opt/keycloak/data/import
```

Usuário admin:
- user: admin
- password: admin

Acesso:
```
http://localhost:8089
```

---

## 🐰 Mensageria (RabbitMQ)

RabbitMQ é utilizado para:
- Envio de eventos de agendamento de consultas e exames
- Disparo de e-mails de confirmação
- Comunicação assíncrona entre serviços

Painel de gerenciamento:
```
http://localhost:15672
```

Credenciais:
- user: guest
- pass: guest

---

## 📘 Documentação da API (Swagger)

Swagger unificado via API Gateway:
```
http://localhost:8765/swagger-ui.html
```

Documentações individuais:
- `/clinic-ms/v3/api-docs`
- `/patient-ms/v3/api-docs`
- `/schedule-ms/v3/api-docs`
- `/laboratory-ms/v3/api-docs`
- `/diagnostic-ms/v3/api-docs`
- `/gateway-auth/v3/api-docs`

---

## ✉️ Envio de E-mails

O **mail-sender-ms** consome eventos do RabbitMQ e dispara e-mails de:
- Confirmação de agendamento

O envio é feito pelo **Java Mail Sender (Spring Mail)**, integrado via SMTP configurável (Mailtrap, Gmail, etc.).

---

## 🔗 Consumo de APIs Externas e Comunicação entre Serviços

Para consumo de APIs externas e comunicação HTTP entre microsserviços, o projeto utiliza **OpenFeign**.

- Facilita chamadas REST declarativas
- Integração nativa com Spring Cloud
- Usado tanto para comunicação entre microsserviços quanto para APIs externas

---

## 📊 Acesso aos Gráficos do Grafana

Após executar o **build** e o **up** do projeto com Docker Compose, siga os passos abaixo para acessar e visualizar os gráficos de métricas no **Grafana**.

### 1️⃣ Acessar o Grafana no navegador
Com todos os containers em execução, acesse:
```
http://localhost:3000
```

### 2️⃣ Login no Grafana
Utilize as credenciais padrão:
- **Usuário:** `admin`
- **Senha:** `admin`


### 3️⃣ Verificar o Data Source (Prometheus)
O projeto já inicia com o **Prometheus configurado automaticamente** como fonte de dados do Grafana via Docker Compose.

Para validar:
1. Acesse **⚙️ Settings → Data Sources**
2. Selecione **Prometheus**
3. Verifique se a URL está configurada como:
   ```
   http://prometheus:9090
   ```
4. Clique em **Save & Test**

Se aparecer a mensagem de sucesso, o Grafana está conectado corretamente ao Prometheus.

### 4️⃣ Acessar os Dashboards
Os dashboards já  são importados automaticamente, conforme definido no projeto.

Caminho:
- **☰ Menu → Dashboards → Browse**

Estarão disponíveis dashboards para:
- JVM (Micrometer)
- Spring Boot Statistics & Endpoint Metrics


### 5️⃣ Validar geração de métricas
Certifique-se de que:
- Os microsserviços estejam em execução
- O Prometheus esteja acessível em:
  ```
  http://localhost:9090
  ```

Após realizar chamadas aos serviços (via Gateway ou Swagger), os gráficos começarão a ser populados automaticamente.


---

## 🚨 Observações Importantes

As operações do microsserviço de schedule-ms(agendamento) foi baseada no princípio assíncrono
FF(fire and forget), onde disparamos a mensagem sem aguardar seu retorno na mesma requisicao, 
não tendo que esperar pela resposta do outro lado.
Então, para o usuário ter acesso a resposta, ele deve pegar o id da request e informar na rota
adequada.


#### Ao efetuar o login em nosso Keycloak, guarde o token num arquivo de texto .txt para facilitar a navegação entre as páginas do swagger do nosso gateway. 
