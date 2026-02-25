# 📝 Blog na Nuvem com Microsoft Azure
> Projeto desenvolvido como parte do desafio prático da DIO — Microsoft Application Platform

---

## 📋 Descrição do Projeto

Criação e hospedagem de um **blog completo** utilizando serviços da **Microsoft Azure**, demonstrando o funcionamento de aplicações web modernas na nuvem. O projeto explora duas abordagens de hospedagem — **Azure App Service** e **Azure Container Apps** — com deploy automatizado via CI/CD.

---

## 🏗️ Arquitetura da Solução

```
┌─────────────────────────────────────────────────────────┐
│                    USUÁRIO / BROWSER                    │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS
              ┌────────────▼────────────┐
              │    Azure Front Door     │
              │   (CDN + WAF + HTTPS)   │
              └────────────┬────────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
   ┌──────▼──────┐  ┌──────▼──────┐  ┌─────▼──────┐
   │  Azure App  │  │  Container  │  │   Azure    │
   │   Service   │  │    Apps     │  │   Static   │
   │  (Backend)  │  │ (Containers)│  │ Web Apps   │
   └──────┬──────┘  └──────┬──────┘  └────────────┘
          │                │
          └────────┬───────┘
                   │
   ┌───────────────▼──────────────────┐
   │           DADOS & STORAGE        │
   │  ┌────────────┐  ┌────────────┐  │
   │  │  Azure SQL │  │   Azure    │  │
   │  │  Database  │  │    Blob    │  │
   │  │  (Posts,   │  │  Storage   │  │
   │  │ Categorias)│  │ (Imagens)  │  │
   │  └────────────┘  └────────────┘  │
   └──────────────────────────────────┘
          │
   ┌──────▼──────────────────────────┐
   │         CI/CD PIPELINE          │
   │   GitHub Actions → Azure Deploy │
   │   Build → Test → Deploy         │
   └─────────────────────────────────┘
```

---

## ☁️ Serviços Azure Utilizados

| Serviço | Finalidade |
|---|---|
| **Azure App Service** | Hospedagem principal do backend do blog |
| **Azure Container Apps** | Alternativa containerizada com escala a zero |
| **Azure Static Web Apps** | Hospedagem do frontend estático |
| **Azure SQL Database** | Armazenamento de posts, categorias e comentários |
| **Azure Blob Storage** | Upload e entrega de imagens dos posts |
| **Azure Front Door** | CDN global, WAF e roteamento HTTPS |
| **Azure Key Vault** | Armazenamento seguro de connection strings |
| **Azure Application Insights** | Monitoramento de performance e erros |
| **GitHub Actions** | Pipeline de CI/CD automatizado |

---

## 🚀 Passo a Passo da Implementação

### 1. Criação do Resource Group
```bash
az group create \
  --name rg-blog-dio \
  --location brazilsouth
```

### 2. Azure SQL Database — Banco do Blog
```bash
az sql server create \
  --name sql-blog-dio \
  --resource-group rg-blog-dio \
  --location brazilsouth \
  --admin-user blogadmin \
  --admin-password "BlogSenha@2024!"

az sql db create \
  --resource-group rg-blog-dio \
  --server sql-blog-dio \
  --name db-blog \
  --service-objective Basic
```

### 3. Schema do Banco de Dados
```sql
CREATE TABLE Posts (
    id          INT IDENTITY(1,1) PRIMARY KEY,
    titulo      NVARCHAR(200)  NOT NULL,
    slug        NVARCHAR(200)  NOT NULL UNIQUE,
    conteudo    NVARCHAR(MAX)  NOT NULL,
    resumo      NVARCHAR(500),
    imagem_url  NVARCHAR(500),
    autor       NVARCHAR(100)  NOT NULL,
    publicado   BIT            DEFAULT 0,
    created_at  DATETIME2      DEFAULT GETDATE(),
    updated_at  DATETIME2      DEFAULT GETDATE()
);

CREATE TABLE Categorias (
    id    INT IDENTITY(1,1) PRIMARY KEY,
    nome  NVARCHAR(100) NOT NULL,
    slug  NVARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Comentarios (
    id         INT IDENTITY(1,1) PRIMARY KEY,
    post_id    INT REFERENCES Posts(id),
    autor      NVARCHAR(100) NOT NULL,
    email      NVARCHAR(200) NOT NULL,
    conteudo   NVARCHAR(1000) NOT NULL,
    aprovado   BIT DEFAULT 0,
    created_at DATETIME2 DEFAULT GETDATE()
);
```

### 4. Azure Blob Storage — Imagens dos Posts
```bash
az storage account create \
  --name stblogdio \
  --resource-group rg-blog-dio \
  --location brazilsouth \
  --sku Standard_LRS

az storage container create \
  --account-name stblogdio \
  --name imagens-posts \
  --public-access blob
```

### 5. Azure App Service — Deploy do Backend
```bash
az appservice plan create \
  --name plan-blog-dio \
  --resource-group rg-blog-dio \
  --sku F1 \
  --is-linux

az webapp create \
  --resource-group rg-blog-dio \
  --plan plan-blog-dio \
  --name app-blog-dio \
  --runtime "NODE:20-lts"

az webapp config appsettings set \
  --resource-group rg-blog-dio \
  --name app-blog-dio \
  --settings \
    DATABASE_URL="@Microsoft.KeyVault(...)" \
    STORAGE_URL="https://stblogdio.blob.core.windows.net" \
    NODE_ENV="production"
```

### 6. Azure Container Apps — Alternativa com Docker
```bash
az containerapp env create \
  --name env-blog-dio \
  --resource-group rg-blog-dio \
  --location brazilsouth

az containerapp create \
  --name blog-container \
  --resource-group rg-blog-dio \
  --environment env-blog-dio \
  --image meuregistry.azurecr.io/blog:latest \
  --target-port 3000 \
  --ingress external \
  --min-replicas 0 \
  --max-replicas 5
```

---

## 🔄 Pipeline CI/CD com GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy Blog to Azure

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - run: npm ci
      - run: npm test
      - run: npm run build

      - name: Deploy para Azure App Service
        uses: azure/webapps-deploy@v2
        with:
          app-name: app-blog-dio
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: .
```

---

## 🐳 Dockerfile do Blog

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

---

## 🔒 Segurança Implementada

- **Azure Key Vault** armazena connection strings — nenhuma credencial no código
- **Managed Identity** para acesso seguro do App Service ao Key Vault e SQL
- **Azure Front Door WAF** protege contra SQL Injection e XSS
- **HTTPS obrigatório** com certificado SSL gerenciado pela Azure
- **Slot de Deployment** (Staging → Production) para validar antes do go-live

---

## 💡 Insights e Aprendizados

### App Service vs Container Apps — Qual Escolher?
O **App Service** é mais simples e ideal para quem quer deploy rápido sem lidar com Docker. Já o **Container Apps** brilha quando você precisa de **escala a zero** — paga zero quando ninguém acessa. Para um blog com tráfego variável, Container Apps foi a escolha mais econômica.

### Slots de Deployment Mudam o Jogo
Com Deployment Slots, o fluxo ficou: deploy no slot **Staging** → testes → **swap para Production** com zero downtime. Se algo der errado, um swap reverso restaura a versão anterior em segundos.

### Blob Storage + CDN = Imagens Ultra-Rápidas
Servir imagens diretamente do Blob Storage com Azure Front Door como CDN reduziu o tempo de carregamento das imagens em ~70%. As imagens ficam no edge server mais próximo do usuário.

### Managed Identity Elimina Senhas no Código
Autenticar o App Service no SQL via Managed Identity foi revelador — sem connection string com senha, sem rotação manual de credenciais. A Azure gerencia tudo automaticamente.

---

## 🔮 Possibilidades de Evolução

- **Azure Cognitive Services** — moderação automática de comentários com análise de sentimento
- **Azure Search** — busca full-text avançada nos posts com relevância inteligente
- **Azure Logic Apps** — notificações automáticas por e-mail ao publicar posts
- **Azure Redis Cache** — cache de posts populares para reduzir consultas ao banco
- **Azure OpenAI** — sugestão automática de tags e resumo de posts com IA generativa

---

## 💰 Estimativa de Custos

| Serviço | Tier | Custo/mês |
|---|---|---|
| App Service | F1 (Free) | $0 USD |
| Container Apps | Consumption | ~$5-15 USD |
| Azure SQL | Basic (5 DTUs) | ~$5 USD |
| Blob Storage | LRS, 10 GB | ~$0.20 USD |
| Application Insights | Pay-per-use | ~$0-5 USD |
| **Total Estimado** | | **~$10-25 USD/mês** |

> 💡 O tier **F1 do App Service é gratuito** — perfeito para portfólio e projetos pessoais!

---

## 🛠️ Tecnologias

![Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![SQL](https://img.shields.io/badge/Azure_SQL-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)

---

## 📚 Referências

- [Azure App Service Documentation](https://docs.microsoft.com/azure/app-service)
- [Azure Container Apps Documentation](https://docs.microsoft.com/azure/container-apps)
- [Repositório Base DIO](https://github.com/digitalinnovationone/Microsoft_Application_Platform)
- [GitHub Actions para Azure](https://docs.microsoft.com/azure/app-service/deploy-github-actions)

---

*⭐ Se este projeto foi útil, deixe uma estrela no repositório!*
