# Tech Challenge - FIAP Cloud Games - 10NETT - Grupo 30 - Fase 3

![Build & Tests](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-notifications/actions/workflows/build-and-test.yml/badge.svg)
[![Version](https://img.shields.io/github/v/tag/FIAP-10NETT-Grupo-30/cloud-games-fase-3-notifications?label=version&sort=semver)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-notifications/tags)

## Microsserviço de Notificações (NotificationsWorker)

Este repositório contém o **Microsserviço de Notificações** da aplicação FIAP Cloud Games, responsável por enviar notificações por e-mail aos usuários em resposta a eventos de outros microsserviços na arquitetura de microsserviços orientada a eventos.

---

## Sumário 📝

- Documentos
    - [Instruções TC Fase 3 (Repositório de Orquestração)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws/blob/main/docs/TC-NETT-FASE-3.md)
    - [Processo de Colaboração (Repositório de Orquestração)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws/blob/main/docs/PROCESSO-COLABORACAO.md)
    - [Fluxos (Repositório de Orquestração)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws/blob/main/docs/Fluxos/README.md)
  - [Kubernetes](./k8s/README.md)
- [Sobre este Microsserviço](#sobre-este-microsservico)
  - [Responsabilidades](#responsabilidades)
  - [Fluxos de Integração](#fluxos-de-integracao)
- [Como rodar o projeto](#como-rodar-o-projeto)
  - [Pré-requisitos](#pre-requisitos)
  - [Executando localmente com Docker Compose](#executando-localmente-com-docker-compose)
  - [Executando localmente com .NET](#executando-localmente-com-net)
  - [Deploy no Kubernetes](#deploy-no-kubernetes)
- [Estrutura de Pastas](#estrutura-de-pastas)
- [Arquitetura do Projeto](#arquitetura-do-projeto)
- [Variáveis de Ambiente](#variaveis-de-ambiente)

---

<a id="sobre-este-microsservico"></a>
## Sobre este Microsserviço 🎯

<a id="responsabilidades"></a>
### Responsabilidades

O **Microsserviço de Notificações** é responsável por:

- ✅ **Envio de E-mails**: Simulação de envio de emails (log no console) para diversos eventos do sistema
- ✅ **Consumo de Eventos de Usuários**: Processa eventos de cadastro, confirmação de email, primeiro acesso e recuperação de senha
- ✅ **Consumo de Eventos de Pagamentos**: Processa eventos de pagamento aprovado, estornado e link de pagamento gerado
- ✅ **Registro de Notificações**: Armazena histórico de todas as notificações enviadas
- ✅ **Background Worker**: Executa como serviço de background consumindo mensagens continuamente

<a id="fluxos-de-integracao"></a>
### Fluxos de Integração

#### 1️⃣ Fluxo de Boas-Vindas (Cadastro de Usuário)

```mermaid
sequenceDiagram
    participant UsersAPI
    participant RabbitMQ
    participant NotificationsWorker

    UsersAPI->>RabbitMQ: Publish UserSignedUpEvent
    RabbitMQ->>NotificationsWorker:  Consume UserSignedUpEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker: "Enviar" Email de Boas-Vindas
```

**Evento Consumido:**
- **Queue**: `notifications.events`
- **Event**: `UserSignedUpEvent`
- **Dados**: `Id`, `Name`, `Email`, `ConfirmationToken`
- **Ação**:  Envia email de boas-vindas com link de confirmação

#### 2️⃣ Fluxo de Confirmação de Email

```mermaid
sequenceDiagram
    participant UsersAPI
    participant RabbitMQ
    participant NotificationsWorker

    UsersAPI->>RabbitMQ: Publish UserEmailConfirmedEvent
    RabbitMQ->>NotificationsWorker: Consume UserEmailConfirmedEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker:  "Enviar" Email de Confirmação
```

**Evento Consumido:**
- **Queue**: `notifications.events`
- **Event**: `UserEmailConfirmedEvent`
- **Dados**: `Id`, `Name`, `Email`
- **Ação**:  Envia email confirmando que o cadastro está completo

#### 3️⃣ Fluxo de Convite (Admin Cria Usuário)

```mermaid
sequenceDiagram
    participant UsersAPI
    participant RabbitMQ
    participant NotificationsWorker

    UsersAPI->>RabbitMQ: Publish UserInvitedEvent
    RabbitMQ->>NotificationsWorker: Consume UserInvitedEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker:  "Enviar" Email de Convite
```

**Evento Consumido:**
- **Queue**: `notifications.events`
- **Event**: `UserInvitedEvent`
- **Dados**: `Id`, `Name`, `Email`, `FirstAccessToken`
- **Ação**:  Envia email de convite com link de primeiro acesso

#### 4️⃣ Fluxo de Primeiro Acesso

```mermaid
sequenceDiagram
    participant UsersAPI
    participant RabbitMQ
    participant NotificationsWorker

    UsersAPI->>RabbitMQ: Publish UserFirstAccessedEvent
    RabbitMQ->>NotificationsWorker:  Consume UserFirstAccessedEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker: "Enviar" Email de Primeiro Acesso
```

**Evento Consumido:**
- **Queue**: `notifications.events`
- **Event**: `UserFirstAccessedEvent`
- **Dados**: `Id`, `Name`, `Email`
- **Ação**:  Envia email confirmando que a senha foi definida

#### 5️⃣ Fluxo de Recuperação de Senha

```mermaid
sequenceDiagram
    participant UsersAPI
    participant RabbitMQ
    participant NotificationsWorker

    UsersAPI->>RabbitMQ: Publish UserForgotPasswordEvent
    RabbitMQ->>NotificationsWorker: Consume UserForgotPasswordEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker:  "Enviar" Email de Recuperação
```

**Evento Consumido:**
- **Queue**: `notifications.events`
- **Event**: `UserForgotPasswordEvent`
- **Dados**: `Id`, `Name`, `Email`, `ResetToken`
- **Ação**: Envia email com link para redefinição de senha

#### 6️⃣ Fluxo de Senha Redefinida

```mermaid
sequenceDiagram
    participant UsersAPI
    participant RabbitMQ
    participant NotificationsWorker

    UsersAPI->>RabbitMQ:  Publish UserPasswordResetedEvent
    RabbitMQ->>NotificationsWorker: Consume UserPasswordResetedEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker:  "Enviar" Email de Confirmação
```

**Evento Consumido:**
- **Queue**:  `notifications.events`
- **Event**: `UserPasswordResetedEvent`
- **Dados**: `Id`, `Name`, `Email`
- **Ação**:  Envia email confirmando que a senha foi redefinida

#### 7️⃣ Fluxo de Link de Pagamento Gerado

```mermaid
sequenceDiagram
    participant PaymentsAPI
    participant RabbitMQ
    participant NotificationsWorker

    PaymentsAPI->>RabbitMQ:  Publish PaymentLinkGeneratedEvent
    RabbitMQ->>NotificationsWorker: Consume PaymentLinkGeneratedEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker: "Enviar" Email com Link de Pagamento
```

**Evento Consumido:**
- **Queue**: `notifications.events`
- **Event**: `PaymentLinkGeneratedEvent`
- **Dados**: `OrderId`, `UserEmail`, `PaymentTransactionId`, `PaymentLinkUrl`
- **Ação**: Envia email com link para pagamento

#### 8️⃣ Fluxo de Pagamento Aprovado

```mermaid
sequenceDiagram
    participant PaymentsAPI
    participant RabbitMQ
    participant NotificationsWorker

    PaymentsAPI->>RabbitMQ: Publish PaymentSucceededEvent
    RabbitMQ->>NotificationsWorker: Consume PaymentSucceededEvent
    NotificationsWorker->>NotificationsWorker:  Registrar Notificação
    NotificationsWorker->>NotificationsWorker: "Enviar" Email de Confirmação de Compra
```

**Evento Consumido:**
- **Queue**:  `notifications.events`
- **Event**: `PaymentSucceededEvent`
- **Dados**: `OrderId`, `UserEmail`, `PaymentTransactionId`, `ProcessedAt`
- **Ação**: Envia email confirmando a compra aprovada

#### 9️⃣ Fluxo de Pagamento Estornado

```mermaid
sequenceDiagram
    participant PaymentsAPI
    participant RabbitMQ
    participant NotificationsWorker

    PaymentsAPI->>RabbitMQ: Publish PaymentRefundedEvent
    RabbitMQ->>NotificationsWorker: Consume PaymentRefundedEvent
    NotificationsWorker->>NotificationsWorker: Registrar Notificação
    NotificationsWorker->>NotificationsWorker: "Enviar" Email de Confirmação de Estorno
```

**Evento Consumido:**
- **Queue**:  `notifications.events`
- **Event**: `PaymentRefundedEvent`
- **Dados**: `OrderId`, `UserEmail`, `RefundedAt`
- **Ação**: Envia email confirmando que o estorno foi processado

---

### Resumo dos Eventos Consumidos

#### Eventos de Usuários

| Evento | Ação no Notifications | Consumer |
|--------|----------------------|----------|
| `UserSignedUpEvent` | Envia email de boas-vindas | `UserSignedUpConsumer` |
| `UserEmailConfirmedEvent` | Envia email de confirmação | `UserEmailConfirmedConsumer` |
| `UserInvitedEvent` | Envia email de convite | `UserInvitedConsumer` |
| `UserFirstAccessedEvent` | Envia email de primeiro acesso | `UserFirstAccessedConsumer` |
| `UserForgotPasswordEvent` | Envia email de recuperação de senha | `UserForgotPasswordConsumer` |
| `UserPasswordResetedEvent` | Envia email de senha redefinida | `UserPasswordResetedConsumer` |

#### Eventos de Pagamentos

| Evento | Ação no Notifications | Consumer |
|--------|----------------------|----------|
| `PaymentLinkGeneratedEvent` | Envia email com link de pagamento | `PaymentLinkGeneratedConsumer` |
| `PaymentSucceededEvent` | Envia email de confirmação de compra | `PaymentSucceededConsumer` |
| `PaymentRefundedEvent` | Envia email de confirmação de estorno | `PaymentRefundedConsumer` |

---

<a id="como-rodar-o-projeto"></a>
## Como rodar o projeto ▶️

<a id="pre-requisitos"></a>
### Pré-requisitos ⚙️

- [Git](https://git-scm.com/downloads) instalado na sua máquina
- [Docker Desktop](https://www.docker.com/get-started) instalado e em execução
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) ou superior (para execução local sem Docker)

<a id="executando-localmente-com-docker-compose"></a>
### Executando localmente com Docker Compose ⚡

**A forma recomendada de executar a aplicação completa é através do [Repositório de Orquestração](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws)**, que contém todos os docker-compose files e scripts necessários.  

Consulte o [guia de execução com Docker Compose](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws/blob/main/docs/Compose/README.md) no repositório de orquestração.  

<a id="executando-localmente-com-net"></a>
### Executando localmente com .NET 🔧

Para desenvolvimento local sem Docker:  

1. Clone o repositório:  
   ```bash
    git clone https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-notifications.git
    cd cloud-games-fase-3-notifications
   ```

2. Restaurar as ferramentas do .NET:
   ```bash
   dotnet tool restore
   ```

3. Configurar o User Secrets:  
   ```bash
   cd src/Fiap.CloudGames.Worker
   dotnet user-secrets init
   
   # Configurar as secrets necessárias
   dotnet user-secrets set "RabbitMq: HostName" "localhost"
   dotnet user-secrets set "RabbitMq:UserName" "guest"
   dotnet user-secrets set "RabbitMq: Password" "guest"
   ```

4. Garantir que a infraestrutura esteja rodando: 
   ```bash
    cd ../../cloud-games-fase-3-orchestration-aws
   docker-compose -f docker-compose.infra.yaml up -d
   ```

5. Executar a aplicação:
   ```bash
    cd ../cloud-games-fase-3-notifications
   dotnet run --project src/Fiap.CloudGames.Worker
   ```

6. Verificar os logs:
   - Monitore os logs no console para verificar o consumo de mensagens
   - Acesse o RabbitMQ Management em `http://localhost:15672` para visualizar as filas
   - Os emails simulados aparecerão nos logs do console

<a id="deploy-no-kubernetes"></a>
### Deploy no Kubernetes ☸️

Consulte a [documentação de Kubernetes](./k8s/README.md) para instruções detalhadas.  

Resumo dos comandos:  

```bash
# Build da imagem Docker
docker build -t cloud-games-notifications-svc: latest .

# Aplicar os manifestos
kubectl apply -f k8s/fcg-apps-namespace.yaml
kubectl apply -f k8s/externalnames-service.yaml
kubectl apply -f k8s/notifications-secret.yaml
kubectl apply -f k8s/notifications-configmap.yaml
kubectl apply -f k8s/notifications-service.yaml
kubectl apply -f k8s/notifications-deployment.yaml

# Verificar o status
kubectl get pods -n fcg-apps

# Verificar logs (emails simulados)
kubectl logs deployment/notifications-deployment -n fcg-apps -f
```

#### Acessando no Kubernetes

Após o deploy, o microsserviço fica acessível via **NodePort** na porta **30083**:

- **Health Check - Liveness**: `http://localhost:30083/health/live`
- **Health Check - Readiness**: `http://localhost:30083/health/ready`

---

<a id="estrutura-de-pastas"></a>
## Estrutura de Pastas 📁

```
├── .config/
│   └── dotnet-tools.json              # Configurações de ferramentas do .NET CLI (EF Core)
│
├── k8s/                                # Manifests do Kubernetes
│   ├── templates/                      # Templates de exemplo para secrets
│   ├── fcg-apps-namespace.yaml         # Namespace do Kubernetes
│   ├── externalnames-service.yaml      # ExternalNames para RabbitMQ e Loki
│   ├── notifications-secret.yaml       # Secrets (não comitado - use o template)
│   ├── notifications-configmap.yaml    # ConfigMaps com configurações não sensíveis
│   ├── notifications-service.yaml      # Service do Kubernetes (NodePort)
│   ├── notifications-deployment.yaml   # Deployment do Kubernetes
│   └── README.md                       # Documentação detalhada do Kubernetes
│
├── src/
│   ├── Fiap.CloudGames.Worker/        # Camada de Worker (Background Service)
│   │   ├── Program.cs                  # Ponto de entrada da aplicação
│   │   └── appsettings.json            # Configurações da aplicação
│   │
│   ├── Fiap.CloudGames.Application/   # Serviços de aplicação e casos de uso
│   │   ├── Users/                      # Contexto de Usuários
│   │   │   ├── Consumers/              # Consumidores de eventos de usuários
│   │   │   └── Events/                 # Definições de eventos
│   │   └── Payments/                   # Contexto de Pagamentos
│   │       ├── Consumers/              # Consumidores de eventos de pagamentos
│   │       └── Events/                 # Definições de eventos
│   │
│   ├── Fiap.CloudGames.Domain/        # Entidades, Value Objects, Enums e Interfaces
│   │   └── Notifications/
│   │       ├── Entities/               # Notification
│   │       ├── Enums/                  # NotificationType
│   │       ├── Repositories/           # INotificationRepository
│   │       └── Contracts/              # IEmailService
│   │
│   └── Fiap.CloudGames.Infrastructure/ # Implementações de persistência e integrações
│       ├── Notifications/
│       │   ├── Repositories/           # NotificationRepository (opcional)
│       │   └── Services/               # EmailService (simulação)
│       └── DependencyInjection.cs      # Configuração de dependências
│
├── tests/
│   └── Fiap.CloudGames.Tests/         # Testes Unitários
│
├── .dockerignore
├── .editorconfig
├── .gitattributes
├── .gitignore
├── Dockerfile
├── cloud-games-fase-3-notifications.sln
├── global.json
└── README.md
```

---

<a id="arquitetura-do-projeto"></a>
## Arquitetura do Projeto 🏛️

Este microsserviço segue uma **arquitetura em camadas** (Clean Architecture / Onion Architecture), separando as responsabilidades e facilitando a manutenção e testes.

### Principais Camadas

- **Worker (Fiap.CloudGames.Worker)**: Background service que executa continuamente consumindo mensagens
- **Application (Fiap.CloudGames.Application)**: Consumers de eventos e lógica de processamento
- **Domain (Fiap.CloudGames.Domain)**: Entidades, value objects, enums e interfaces (contratos)
- **Infrastructure (Fiap.CloudGames.Infrastructure)**: Implementações concretas de mensageria (RabbitMQ/MassTransit) e serviço de email

### Tecnologias Utilizadas

- **Framework**:  .NET 10
- **Tipo de Aplicação**: Background Worker Service
- **Mensageria**: RabbitMQ com MassTransit
- **Logging**: Serilog com sink para Grafana Loki
- **Containerização**: Docker (multi-stage build)
- **Orquestração**: Kubernetes

### Diagrama de Dependências

```mermaid
graph TD
    A[Fiap.CloudGames.Worker] --> B[Fiap.CloudGames.Application]
    A --> D[Fiap.CloudGames.Infrastructure]
    
    B --> C[Fiap.CloudGames.Domain]
    
    D --> C
    D --> F[RabbitMQ]
    D --> G[Loki]
    
    F --> H[Users Events Queue]
    F --> I[Payments Events Queue]
    H --> B
    I --> B
```

### Bibliotecas Principais

- `MassTransit.RabbitMQ` - Mensageria com RabbitMQ
- `Serilog.AspNetCore` - Logging estruturado
- `Serilog.Sinks.Grafana.Loki` - Sink do Serilog para Loki
- `Microsoft.Extensions.Hosting` - Suporte para Worker Services

---

<a id="variaveis-de-ambiente"></a>
## Variáveis de Ambiente 🔐

### Configurações Sensíveis (Secrets)

Estas variáveis devem ser configuradas via **User Secrets** (desenvolvimento local) ou **Kubernetes Secrets** (produção/cluster):

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `RabbitMq__HostName` | Hostname do RabbitMQ | `rabbitmq-service` |
| `RabbitMq__UserName` | Usuário do RabbitMQ | `guest` |
| `RabbitMq__Password` | Senha do RabbitMQ | `***` |

### Configurações Não Sensíveis (ConfigMaps)

Estas variáveis podem ser configuradas via **appsettings.json** (desenvolvimento) ou **Kubernetes ConfigMaps** (cluster):

| Variável | Descrição | Valor Padrão |
|----------|-----------|--------------|
| `ASPNETCORE_ENVIRONMENT` | Ambiente de execução | `Development` / `Production` |
| `Queues__Notifications__Commands` | Nome da fila de comandos de notificações | `notifications.commands` |
| `Queues__Notifications__Events` | Nome da fila de eventos de notificações | `notifications.events` |
| `Loki__Url` | URL do servidor Loki para logging | `http://loki-service:3100` |

> ⚠️ **Importante**: Nunca comite arquivos contendo secrets reais no controle de versão.  Use sempre os templates disponíveis em `k8s/templates/`.

---

## Repositórios Relacionados 🔗

- **[Orquestração](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws)**: Docker Compose e Kubernetes para toda a infraestrutura
- **[Usuários](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-users)**: Microsserviço de autenticação e autorização
- **[Catálogo](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-catalog)**: Microsserviço de gerenciamento de jogos e pedidos
- **[Pagamentos](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-payments)**: Microsserviço de processamento de pagamentos
