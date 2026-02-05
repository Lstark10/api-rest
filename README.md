# API REST - Node.js com TypeScript

Uma API REST desenvolvida com Node.js, Express e TypeScript, demonstrando boas práticas de estruturação de código, validação de dados e tratamento de erros.

## 📋 Descrição

Este projeto é uma API REST para gerenciamento de produtos, criada com fins educacionais. A aplicação demonstra conceitos importantes como:

- Estruturação de projeto em camadas (controllers, routes, middlewares)
- Validação de dados com Zod
- Tratamento centralizado de erros
- Tipagem com TypeScript
- Uso de middlewares customizados

## 🚀 Tecnologias

- **Node.js** - Runtime JavaScript
- **TypeScript** - Superset JavaScript com tipagem estática
- **Express** - Framework web minimalista
- **Zod** - Biblioteca de validação de schemas
- **TSX** - Executor TypeScript com hot-reload

## 📁 Estrutura do Projeto

```
api-rest/
├── src/
│   ├── controllers/
│   │   └── products-controller.ts  # Controlador de produtos
│   ├── middlewares/
│   │   └── my-middlewares.ts       # Middlewares customizados
│   ├── routes/
│   │   ├── index.ts                # Agregador de rotas
│   │   └── products-routes.ts      # Rotas de produtos
│   ├── types/
│   │   └── request.d.ts            # Tipagens customizadas do Express
│   ├── utils/
│   │   └── app-error.ts            # Classe de erro customizada
│   └── server.ts                   # Ponto de entrada da aplicação
├── package.json
├── tsconfig.json
└── README.md
```

## 🔧 Instalação

1. Clone o repositório:

```bash
git clone <url-do-repositorio>
cd api-rest
```

2. Instale as dependências:

```bash
npm install
```

3. Execute o servidor em modo de desenvolvimento:

```bash
npm run dev
```

O servidor será iniciado na porta **3333**.

## 📡 Endpoints

### Produtos

| Método | Endpoint    | Descrição                    |
| ------ | ----------- | ---------------------------- |
| GET    | `/products` | Lista produtos com paginação |
| POST   | `/products` | Cria um novo produto         |

### Parâmetros

#### GET /products

| Parâmetro | Tipo  | Descrição         |
| --------- | ----- | ----------------- |
| page      | query | Número da página  |
| limit     | query | Limite por página |

#### POST /products

| Campo | Tipo   | Obrigatório | Validação                   |
| ----- | ------ | ----------- | --------------------------- |
| name  | string | Sim         | Mínimo 6 caracteres         |
| price | number | Sim         | Deve ser um número positivo |

**Exemplo de requisição:**

```json
{
  "name": "Produto Exemplo",
  "price": 99.9
}
```

**Exemplo de resposta (201 Created):**

```json
{
  "name": "Produto Exemplo",
  "price": 99.9,
  "user_id": "123456"
}
```

## 🛡️ Tratamento de Erros

A API possui tratamento centralizado de erros:

- **AppError** - Erros de negócio com código de status customizável
- **ZodError** - Erros de validação retornam status 400 com detalhes
- **Erros genéricos** - Retornam status 500

**Exemplo de erro de validação:**

```json
{
  "message": "Validation error",
  "issues": {
    "name": {
      "_errors": ["Name must be 6 or more characters long"]
    }
  }
}
```

## 📊 Diagrama de Arquitetura

```mermaid
flowchart TB
    subgraph Client
        C[Cliente HTTP]
    end

    subgraph Server["Servidor Express :3333"]
        direction TB

        subgraph Middleware Layer
            JSON[express.json]
            MW[myMiddleware]
        end

        subgraph Routes
            R[routes/index.ts]
            PR[products-routes.ts]
        end

        subgraph Controllers
            PC[ProductsController]
        end

        subgraph Utils
            AE[AppError]
        end

        subgraph Error Handler
            EH[Error Middleware]
        end
    end

    C -->|Request| JSON
    JSON --> R
    R --> PR
    PR -->|GET /products| PC
    PR -->|POST /products| MW
    MW --> PC
    PC -->|Success| C
    PC -->|Throw Error| EH
    EH -->|AppError/ZodError/Error| C
    AE -.->|Used by| EH
```

## 🔄 Fluxo de Requisição

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Server
    participant M as Middleware
    participant R as Router
    participant CT as Controller
    participant V as Zod Validator
    participant E as Error Handler

    C->>S: POST /products
    S->>M: express.json()
    M->>R: routes
    R->>M: myMiddleware
    M->>M: Adiciona user_id
    M->>CT: ProductsController.create()
    CT->>V: Valida body com Zod

    alt Validação OK
        V-->>CT: Dados validados
        CT-->>C: 201 Created + JSON
    else Erro de Validação
        V-->>E: ZodError
        E-->>C: 400 Bad Request
    else Erro de Negócio
        CT-->>E: AppError
        E-->>C: Status customizado
    else Erro Interno
        CT-->>E: Error
        E-->>C: 500 Internal Server Error
    end
```

## 📝 Scripts Disponíveis

| Script | Comando       | Descrição                              |
| ------ | ------------- | -------------------------------------- |
| `dev`  | `npm run dev` | Inicia o servidor com hot-reload (tsx) |

## 📄 Licença

Este projeto está sob a licença ISC.
