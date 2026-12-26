# ShopStack

A full-stack e-commerce app with a Spring Boot REST API, a React storefront and an AI shopping assistant that answers from the store's own catalog and policies.

![ShopStack home page](docs/images/home.png)

## Features

**Shoppers**
- Register and log in (JWT, BCrypt-hashed passwords)
- Browse, search and filter products, with product pages and related items
- Cart and checkout with card, UPI or cash on delivery (simulated, no real money)
- Order tracking: Confirmed → Shipped → Delivered
- In-app notifications for orders, payments and status changes

**Admin**
- Add, edit and delete products
- Add and delete categories
- Update order status. Cancelling restores stock and marks paid orders as refunded

**AI assistant**
- Answers questions about products, shipping and payment policies
- Reads price and stock live from the database, so they are not stale
- Links to the products it used
- Requires login, with a limit of 10 questions per user per minute

## Screenshots

| Checkout | Order tracking |
|---|---|
| ![Checkout page](docs/images/checkout.png) | ![Order history](docs/images/orders.png) |

| Notifications | Admin orders |
|---|---|
| ![Notification panel](docs/images/notifications.png) | ![Admin order management](docs/images/admin-orders.png) |

<p align="center"><img src="docs/images/login.png" alt="Login page" width="600"></p>

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, React Router 6, Tailwind CSS 3, lucide-react |
| Backend | Java 17, Spring Boot 3.5, Spring Security, Spring Data JPA, Maven, Lombok |
| Database | MySQL (H2 in-memory for the `dev` profile) |
| AI | Spring AI 1.1, Google Gemini (chat and embeddings), Pinecone (vector store) |
| Deployment | Docker |

## Architecture

```mermaid
flowchart LR
    UI[React app] -->|REST + JWT| API[Spring Boot API]
    API --> DB[(MySQL / H2)]
    API -->|embed and search| PC[(Pinecone)]
    API -->|embeddings and chat| GM[Gemini]
```

### How the assistant works

1. **Index:** at startup, product names, categories and descriptions, plus each section of `store-policies.md`, are embedded and stored in Pinecone. Admin product changes update the index.
2. **Retrieve:** the customer's question is matched against the index.
3. **Augment:** current price and stock for matching products are read from the database.
4. **Generate:** Gemini answers using only that context. If nothing relevant is found, no chat model call is made.

## Getting started

### Prerequisites
- Java 17 or newer and Maven
- Node.js 18 or newer
- MySQL (not needed with the `dev` profile)
- A [Gemini API key](https://aistudio.google.com/apikey)
- A [Pinecone](https://www.pinecone.io/) index named `shopstack` with **1536 dimensions** (cosine metric)

### 1. Set environment variables

```bash
# macOS / Linux
export GEMINI_API_KEY=your-gemini-key
export PINECONE_API_KEY=your-pinecone-key
```

```powershell
# Windows PowerShell
$env:GEMINI_API_KEY="your-gemini-key"
$env:PINECONE_API_KEY="your-pinecone-key"
```

### 2. Start the backend

```bash
cd backend

# Quick start with in-memory H2 (data resets on restart)
mvn spring-boot:run "-Dspring-boot.run.profiles=dev"

# Or with MySQL (defaults to root / root, override with DB_USER and DB_PASSWORD)
mvn spring-boot:run
```

The API runs at `http://localhost:8080`.

### 3. Start the frontend

```bash
cd frontend-react
npm install
npm run dev
```

Open `http://localhost:5173`.

### Demo accounts

Created on first start, along with a few sample products.

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` (or `ADMIN_PASSWORD`) |
| User | `john` | `password123` |

### Test payments

| Input | Result |
|---|---|
| Card `4242 4242 4242 4242` | Approved |
| Card `4000 0000 0000 0002` | Declined |
| Card `4000 0000 0000 9995` | Declined (insufficient funds) |
| UPI `name@bank` | Approved |
| UPI starting with `fail`, e.g. `fail@upi` | Declined |

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | none | Gemini access |
| `PINECONE_API_KEY` | none | Pinecone access |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Chat model |
| `PINECONE_INDEX` | `shopstack` | Index name |
| `PINECONE_NAMESPACE` | `shopstack` | Index namespace |
| `DB_URL` | local `ecommerce_db` | JDBC URL |
| `DB_USER` / `DB_PASSWORD` | `root` / `root` | Database login |
| `JWT_SECRET` | demo key | Token signing key. **Set your own in production** |
| `JWT_EXPIRATION_MS` | `86400000` | Token lifetime (24 hours) |
| `ADMIN_PASSWORD` | `admin123` | Admin password, applied when the account is first created |
| `PORT` | `8080` | Server port |
| `SHOW_SQL` | `false` | Log SQL statements |
| `AI_TOP_K` | `5` | Results retrieved per question |
| `AI_SIMILARITY_THRESHOLD` | `0.30` | Minimum match score |
| `AI_INDEX_ON_STARTUP` | `true` | Rebuild the index at startup |
| `AI_RATE_LIMIT` | `10` | Questions per user per minute |
| `VITE_API_BASE` | `http://localhost:8080/api` | API URL used by the frontend (set in `frontend-react/.env`) |

## API overview

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Public |
| GET | `/api/products`, `/api/products/{id}`, `/api/products/{id}/related` | Public |
| GET | `/api/categories` | Public |
| GET, POST, DELETE | `/api/cart` | User |
| PUT, DELETE | `/api/cart/{itemId}` | User |
| GET, POST | `/api/orders` | User |
| GET | `/api/orders/{id}` | User |
| GET | `/api/notifications`, `/api/notifications/unread-count` | User |
| PUT | `/api/notifications/{id}/read`, `/api/notifications/read-all` | User |
| POST | `/api/ai/chat` | User |
| POST, PUT, DELETE | `/api/products/**`, `/api/categories/**` | Admin |
| GET | `/api/admin/orders` | Admin |
| PUT | `/api/admin/orders/{id}/status` | Admin |

## Docker

The `Dockerfile` builds the React app into the Spring Boot jar, so one container serves both.

```bash
docker build -t shopstack .
docker run -p 8080:8080 \
  -e GEMINI_API_KEY -e PINECONE_API_KEY \
  -e DB_URL="jdbc:mysql://host.docker.internal:3306/ecommerce_db?createDatabaseIfNotExist=true&allowPublicKeyRetrieval=true&useSSL=false" \
  -e DB_USER -e DB_PASSWORD -e JWT_SECRET -e ADMIN_PASSWORD \
  shopstack
```

Set those variables in your shell first. On Linux, also add `--add-host=host.docker.internal:host-gateway`.

## Project structure

```
├── backend/
│   └── src/main/
│       ├── java/com/example/ecommerce/
│       │   ├── controller/  service/  repository/  entity/  dto/
│       │   ├── security/    config/   exception/
│       │   ├── payment/     Mock payment gateway
│       │   └── rag/         Indexing, retrieval, chat, rate limiting
│       └── resources/
│           └── knowledge/store-policies.md
├── frontend-react/
│   └── src/  api/  components/  context/  pages/
└── Dockerfile
```
