# Evento Node - Arquitetura de Microserviços com Pulumi

Uma aplicação moderna de microserviços construída com Node.js, TypeScript e Pulumi para infraestrutura como código. Este projeto demonstra uma arquitetura de sistema distribuído com comunicação orientada a eventos, observabilidade e padrões de API gateway.

## 🏗️ Visão Geral da Arquitetura

Este projeto consiste em:

- **Microserviços**: Serviços de Pedidos e Faturas construídos com Fastify
- **Infraestrutura**: Infraestrutura baseada em AWS gerenciada com Pulumi
- **Message Broker**: RabbitMQ para comunicação orientada a eventos
- **API Gateway**: Kong para roteamento e gerenciamento de requisições
- **Observabilidade**: Jaeger para rastreamento distribuído
- **Banco de Dados**: PostgreSQL com Drizzle ORM

## 📁 Estrutura do Projeto

```
├── app-orders/          # Microserviço de pedidos
├── app-invoices/        # Microserviço de faturas
├── contracts/           # Contratos de mensagens compartilhados
│   └── messages/        # Definições de mensagens de eventos
├── infra/              # Código de infraestrutura Pulumi
│   ├── src/
│   │   ├── services/   # Definições de serviços
│   │   ├── images/     # Builds de imagens Docker
│   │   ├── cluster.ts  # Configuração do cluster ECS
│   │   └── load-balancer.ts
│   ├── index.ts        # Programa principal do Pulumi
│   └── Pulumi.yaml     # Configuração do projeto Pulumi
├── docker/             # Configurações Docker
└── docker-compose.yml  # Configuração de desenvolvimento local
```

## 🚀 Serviços

### Serviço de Pedidos (`app-orders/`)
- **Framework**: Fastify com TypeScript
- **Banco de Dados**: PostgreSQL com Drizzle ORM
- **Funcionalidades**: Gerenciamento de pedidos, publicação de eventos
- **Porta**: 3333 (desenvolvimento local)

### Serviço de Faturas (`app-invoices/`)
- **Framework**: Fastify com TypeScript
- **Banco de Dados**: PostgreSQL com Drizzle ORM
- **Funcionalidades**: Geração de faturas, processamento de eventos
- **Porta**: 3334 (desenvolvimento local)

## 🛠️ Stack Tecnológica

### Backend
- **Runtime**: Node.js 22+ com TypeScript
- **Framework**: Fastify
- **Banco de Dados**: PostgreSQL
- **ORM**: Drizzle ORM
- **Validação**: Zod
- **Mensageria**: RabbitMQ (AMQP)

### Infraestrutura
- **IaC**: Pulumi com TypeScript
- **Cloud**: AWS (ECS, ALB, RDS, S3)
- **Containerização**: Docker
- **API Gateway**: Kong
- **Observabilidade**: Rastreamento Jaeger

### Desenvolvimento
- **Gerenciador de Pacotes**: npm
- **TypeScript**: 5.8+
- **Docker Compose**: Ambiente de desenvolvimento local

## 🏃‍♂️ Começando

### Pré-requisitos

- Node.js 22+
- Docker e Docker Compose
- Pulumi CLI (>= v3)
- AWS CLI configurado
- Git

### Desenvolvimento Local

1. **Clone o repositório**
   ```bash
   git clone https://github.com/jdgabriel/microsservicos-with-pulumi-iac
   cd microsservicos-with-pulumi-iac
   ```

2. **Inicie os serviços locais**
   ```bash
   docker-compose up -d
   ```
   Isso inicia:
   - RabbitMQ (portas 5672, 15672)
   - Jaeger (porta 16686)
   - Kong API Gateway (portas 8000, 8001, 8002)

3. **Instale as dependências e inicie os serviços**
   ```bash
   # Serviço de pedidos
   cd app-orders
   npm install
   npm run dev

   # Serviço de faturas (em outro terminal)
   cd app-invoices
   npm install
   npm run dev
   ```

4. **Acesse os serviços**
   - Orders API: http://localhost:8000/orders
   - Kong Admin: http://localhost:8002
   - RabbitMQ Management: http://localhost:15672
   - Jaeger UI: http://localhost:16686

### Deploy da Infraestrutura

1. **Navegue para o diretório de infraestrutura**
   ```bash
   cd infra
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Configure o Pulumi**<br/>
   ```bash
   Faça a configuração das suas credenciais da AWS.
   ```

4. **Faça o deploy da infraestrutura**
   ```bash
   pulumi up
   ```

5. **Visualize as saídas**
   ```bash
   pulumi stack output
   ```

## 🔧 Configuração

### Variáveis de Ambiente

Cada serviço requer variáveis de ambiente para:
- Conexão com banco de dados
- Conexão com RabbitMQ
- Descoberta de serviços
- Configuração de rastreamento

## 📊 Observabilidade

### Rastreamento Distribuído
- **Jaeger**: Rastreamento distribuído entre serviços
- **OpenTelemetry**: Instrumentação automática
- **Correlação de traces**: Visualização do fluxo de requisições

## 🔄 Arquitetura Orientada a Eventos

### Contratos de Mensagem
Definições de mensagens compartilhadas em `contracts/messages/`:
- `order-created-message.ts`: Eventos de criação de pedidos

### Fluxo de Eventos
1. `app-orders` publica eventos no RabbitMQ
2. `app-invoices` consome eventos

## 🧪 Desenvolvimento

### Migrações de Banco de Dados
```bash
# Gerar migração
npx drizzle-kit generate

# Executar migração
npx drizzle-kit migrate
```

## 🚀 Deploy

### Infraestrutura AWS
A configuração do Pulumi implanta:
- Cluster ECS para orquestração de containers
- Application Load Balancer para roteamento de tráfego
- RDS PostgreSQL para persistência de dados
- Buckets S3 para assets estáticos
- VPC e componentes de rede

### CI/CD
Workflows do GitHub Actions em `.github/workflows/` para:
- Pipeline de deploy

## 🔗 Links Úteis

- [Documentação do Pulumi](https://www.pulumi.com/docs/)
- [Documentação do Fastify](https://www.fastify.io/)
- [Drizzle ORM](https://orm.drizzle.team/)
- [Kong Gateway](https://konghq.com/)
- [Jaeger Tracing](https://www.jaegertracing.io/)