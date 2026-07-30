# API de Gerenciamento de Pedidos

API REST para gerenciamento de pedidos de restaurante, desenvolvida com Node.js, TypeScript e MongoDB.

## Tecnologias Utilizadas

- **Node.js** - Ambiente de execução JavaScript
- **TypeScript** - Superset JavaScript com tipagem estática
- **Express** - Framework web minimalista
- **MongoDB** - Banco de dados NoSQL orientado a documentos
- **Mongoose** - ODM (Object Data Modeling) para MongoDB
- **Docker** - Containerização do banco de dados
- **dotenv** - Gerenciamento de variáveis de ambiente
- **ts-node** - Execução de TypeScript em desenvolvimento
- **nodemon** - Auto-reload durante desenvolvimento
- **ESLint** - Linter para manter qualidade do código

## Requisitos

- Node.js 18+ (recomendado 20+)
- Docker e Docker Compose
- npm ou yarn

## Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd api
```

2. Instale as dependências:
```bash
npm install
```

3. Configure as variáveis de ambiente:
```bash
# Crie um arquivo .env na raiz do projeto
cp .env.example .env
```

Exemplo de `.env`:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017
```

## Rodando com Docker

### MongoDB via Docker Compose

O projeto já inclui um arquivo `docker-compose.yml` configurado:
```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mongo
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_DATABASE: mongo
    volumes:
      - mongodb_data:/data/db

volumes:
  mongodb_data:
```

1. Inicie o MongoDB:
```bash
docker-compose up -d
```

2. Verifique se o container está rodando:
```bash
docker ps
```

3. Inicie a aplicação:
```bash
npm run dev
```

A API estará disponível em `http://localhost:3000`

## Scripts Disponíveis

```bash
npm run dev     # Inicia servidor em modo desenvolvimento (com hot-reload)
npm run build   # Compila TypeScript para JavaScript (pasta dist/)
npm start       # Inicia servidor em modo produção (usa código compilado)
```

## Modelagem do Banco de Dados

O sistema utiliza três collections principais no MongoDB:

### 1. **Category** (Categorias de Produtos)
Armazena as categorias dos produtos do cardápio.

```typescript
{
  _id: ObjectId,
  name: String,      // Nome da categoria (ex: "Pizzas", "Bebidas")
  icon: String       // Ícone/emoji da categoria (ex: "🍕", "🥤")
}
```

### 2. **Products** (Produtos do Cardápio)
Armazena os produtos disponíveis no restaurante.

```typescript
{
  _id: ObjectId,
  name: String,           // Nome do produto
  description: String,    // Descrição detalhada
  imagePath: String,      // Caminho da imagem do produto
  price: Number,          // Preço do produto
  ingredients: [          // Lista de ingredientes
    {
      icon: String,       // Ícone do ingrediente (ex: "🧀")
      name: String        // Nome do ingrediente (ex: "Queijo")
    }
  ],
  category: ObjectId      // Referência para Category
}
```

### 3. **Order** (Pedidos)
Armazena os pedidos realizados pelos clientes.

```typescript
{
  _id: ObjectId,
  table: String,          // Número/identificação da mesa
  status: String,         // Status do pedido: 'WAITING' | 'IN_PRODUCTION' | 'DONE'
  createdAt: Date,        // Data/hora de criação do pedido
  products: [             // Lista de produtos no pedido
    {
      product: ObjectId,  // Referência para Products
      quantity: Number    // Quantidade do produto
    }
  ]
}
```

### Relacionamentos

```
Category (1) ──── (N) Products
   │
   └─ Uma categoria pode ter vários produtos

Products (N) ──── (N) Order
   │
   └─ Um pedido pode ter vários produtos
   └─ Um produto pode estar em vários pedidos
```

### Fluxo de Dados

1. **Categorias** são criadas primeiro (ex: Pizzas, Bebidas, Sobremesas)
2. **Produtos** são cadastrados vinculados a uma categoria
3. **Pedidos** são criados referenciando os produtos e suas quantidades
4. O **status do pedido** evolui: `WAITING` → `IN_PRODUCTION` → `DONE`

## Estrutura do Projeto

```
api/
├── src/
│   └── index.ts         # Ponto de entrada da aplicação
├── dist/                # Código compilado (gerado após build)
├── node_modules/        # Dependências
├── .env                 # Variáveis de ambiente (não commitado)
├── .gitignore
├── docker-compose.yml   # Configuração do MongoDB
├── package.json
├── tsconfig.json        # Configuração TypeScript
└── README.md
```

## Próximos Passos

- [ ] Implementar models do Mongoose (Category, Product, Order)
- [ ] Criar rotas CRUD para categorias
- [ ] Criar rotas CRUD para produtos
- [ ] Criar rotas para gerenciamento de pedidos
- [ ] Adicionar validação de dados
- [ ] Implementar tratamento de erros
- [ ] Adicionar testes automatizados

## Licença

MIT
