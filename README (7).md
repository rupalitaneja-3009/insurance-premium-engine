# Insurance Premium Engine

**Rule-based health insurance quotation platform with an independent Generative AI advisory layer**

## Contents

| System design | Application engineering | Operations and AI quality |
|---|---|---|
| [1. Project Overview](#1-project-overview) | [8. Technology Stack](#8-technology-stack) | [15. AI Evaluation Framework](#15-ai-evaluation-framework) |
| [2. Key Capabilities](#2-key-capabilities) | [9. End-to-End Workflows](#9-end-to-end-workflows) | [16. Security and Failure Handling](#16-security-and-failure-handling) |
| [3. System Context](#3-system-context) | [10. Sequence Diagrams](#10-sequence-diagrams) | [17. Non-Functional Requirements](#17-non-functional-requirements) |
| [4. High-Level Design (HLD)](#4-high-level-design-hld) | [11. Database Design](#11-database-design) | [18. Deployment Architecture](#18-deployment-architecture) |
| [5. Low-Level Design (LLD)](#5-low-level-design-lld) | [12. API Design and Contracts](#12-api-design-and-contracts) | [19. CI/CD Pipeline](#19-cicd-pipeline) |
| [6. Component Architecture](#6-component-architecture) | [13. Dependency Injection](#13-dependency-injection) | [20. Scalability and Production Readiness](#20-scalability-and-production-readiness) |
| [7. Architectural Design Decisions](#7-architectural-design-decisions) | [14. AI Architecture and Pricing Strategy](#14-ai-architecture-and-pricing-strategy) | [21. Limitations and Future Roadmap](#21-limitations-and-future-roadmap) |

## 1. Project Overview

Health insurance quotation requires the coordination of product configuration, member-level rating factors, discounts, optional coverage and a final premium breakdown. The complexity increases when customers compare multiple plans or ask why a particular premium was calculated.

Insurance Premium Engine separates these responsibilities into a **deterministic pricing engine** and a **Generative AI advisory layer**, supported by independently organized NestJS services. A quote is calculated from explicit rating rules, persisted as a snapshot and subsequently used as the context for AI-generated premium explanations, plan suggestions and underwriting review summaries.

The pricing amount is calculated by application logic, not an LLM. AI analysis is requested independently after a quote exists and does not modify the stored premium or issue a policy.

This is an engineering project with illustrative product rates and policy parameters, not a live insurer quotation or underwriting system. Use synthetic profiles for demonstrations.

---

## 2. Key Capabilities

- **Product catalogue:** five seeded plan configurations and eight optional add-ons; coverage metadata, waiting periods, plan types and eligibility parameters.
- **Configurable quote inputs:** sum insured, tenure, city, member details, no-claim bonus (NCB) and selected add-ons.
- **Deterministic premium computation:** member-level rating factors, family/NCB/tenure adjustments, add-on charges and a demonstration tax constant.
- **Quote lifecycle:** unique quote identifiers, persisted pricing snapshots, validity timestamps, lookup, user history and status statistics.
- **Request optimization:** Redis cache-aside retrieval, idempotency-key replay and concurrent multi-plan comparisons.
- **AI-assisted analysis:** contextual premium explanations, catalogue-aware plan suggestions and structured underwriting review summaries, with alternate responses when supported provider failures occur.
- **Interactive interface:** React-based quotation form, dynamic member information, premium breakdown and on-demand AI panels.

---

## 3. System Context

The platform exposes a single client-facing API gateway. Product information, quote orchestration and pricing are separated by service boundaries; an external LLM is accessed only by the quote service's AI adapter.

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
    U["Quotation user"] -->|"Plan preferences and member inputs"| UI["React quotation interface"]
    A["API consumer"] -->|"REST / JSON"| GW
    subgraph IPE["Insurance Premium Engine"]
        UI -->|"HTTP / JSON"| GW["API Gateway"]
        GW --> CAT["Plan catalogue"]
        GW --> Q["Quote orchestration"]
        GW --> R["Rating rules"]
        Q -->|"Product and add-on lookup"| CAT
        Q -->|"Premium calculation"| R
        Q --> AI["AI advisory adapter"]
        CAT --> PG[("PostgreSQL")]
        Q --> PG
        Q --> RC[("Redis")]
    end
    AI -->|"Quote context / completion"| OA["OpenAI API"]
```

The diagram represents the logical application boundary. PostgreSQL is shared by the catalogue and quote services in the local environment, while each service owns its respective entities. The OpenAI integration is distinct from the calculation path.

---

## 4. High-Level Design (HLD)

The service architecture uses synchronous REST communication rather than introducing a message broker for a request-response workload. The gateway centralizes ingress controls and routing; the quote service coordinates the business transaction without embedding pricing formulas in the API layer.

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart TB
    subgraph UI["Presentation"]
        WEB["React / Vite<br/>Quote form · Breakdown · AI panels"]
    end
    subgraph EDGE["Ingress"]
        GW["NestJS API Gateway<br/>Routing · Correlation ID · Throttling"]
    end
    subgraph DOMAIN["Application services"]
        direction LR
        PLAN["Plan Service<br/>Product catalogue"]
        QUOTE["Quote Service<br/>Orchestration and persistence"]
        RULE["Rule Engine<br/>Deterministic computation"]
        QUOTE -->|"GET catalogue"| PLAN
        QUOTE -->|"POST calculation"| RULE
    end
    subgraph DATA["State and integration"]
        PG[("PostgreSQL 15<br/>plans · addons · quotes")]
        REDIS[("Redis 7<br/>Quote and replay keys")]
        AI["AiService<br/>OpenAI adapter"]
        LLM["OpenAI<br/>Chat Completions"]
        AI --> LLM
    end
    WEB -->|"JSON REST"| GW
    GW --> PLAN
    GW --> QUOTE
    GW -->|"GET rules"| RULE
    PLAN --> PG
    QUOTE --> PG
    QUOTE --> REDIS
    QUOTE -->|"On-demand advisory request"| AI
```

**Responsibility boundaries**

| Service | Port | Ownership |
|---|---:|---|
| API Gateway | 3000 | Request routing, ingress throttling, correlation logging |
| Plan Service | 3001 | Product definitions, add-on catalogue and plan administration |
| Rule Engine | 3002 | Stateless rating computation and rule descriptions |
| Quote Service | 3003 | Quote orchestration, persistence, comparison, cache and AI integration |
| React frontend | 5173 | Input collection, quotation breakdown and advisory presentation |

The pricing engine has no runtime database dependency. Its rules execute in TypeScript modules; PostgreSQL and Redis are infrastructure dependencies of the stateful service workflows.

Source: [gateway](api-gateway/src), [plan service](plan-service/src), [rule engine](rule-engine/src), [quote service](quote-service/src).

---

## 5. Low-Level Design (LLD)

The domain orchestration resides in service classes; calculation functions remain independent of HTTP controllers and repositories. This separation allows a pricing rule to be reasoned about without invoking the gateway, database or LLM.

```mermaid
%%{init: {"theme":"neutral"}}%%
classDiagram
    class ProxyService {
        +forward(url, method, body, headers)
    }
    class QuotesService {
        +calculate(dto, idempotencyKey, correlationId)
        +compare(dto, planCodes)
        +findById(id)
        +findByUserId(userId)
        +getStats()
        +explainPremium(quoteId)
        +suggestBetterPlan(quoteId)
        +underwritingReview(quoteId)
    }
    class PlansService {
        +seedData()
        +findAllPlans(type)
        +findPlanByCode(code)
        +findAllAddons(planType)
        +createPlan(dto)
        +updatePlan(id, dto)
    }
    class EngineService {
        +calculate(input)
        -calculateMemberPremium(member, basePremium, city)
    }
    class RedisService {
        +get(key)
        +set(key, value, ttlSeconds)
        +del(key)
    }
    class AiService {
        +explainPremium(quoteData)
        +suggestBetterPlan(quoteData, allPlans)
        +underwritingReview(quoteData)
        -askOpenAi(prompt, maxTokens)
    }
    class QuoteRepository
    class PlanRepository
    class AddonRepository
    class HttpService
    class ConfigService
    ProxyService --> HttpService
    QuotesService --> QuoteRepository
    QuotesService --> HttpService
    QuotesService --> ConfigService
    QuotesService --> RedisService
    QuotesService --> AiService
    PlansService --> PlanRepository
    PlansService --> AddonRepository
    RedisService --> ConfigService
    AiService --> ConfigService
    QuotesService ..> EngineService : REST
    QuotesService ..> PlansService : REST
```

The dashed relationships represent inter-service REST interactions rather than constructor injection. The core calculation is implemented in [EngineService](rule-engine/src/engine/engine.service.ts); the orchestration boundary is [QuotesService](quote-service/src/quotes/quotes.service.ts).

**Calculation contract:** the engine accepts the selected plan's base rate, coverage amount, tenure, city, members and resolved add-ons. Its output includes member-level loading descriptions, discount amounts, add-on breakdown, pre-tax subtotal, tax and total premium. The quote service persists the result with the input snapshot.

---

## 6. Component Architecture

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart TB
    subgraph FRONT["Frontend · App.jsx"]
        FORM["Plan and member form"]
        VALID["Client validation / BMI helper"]
        RESULT["Premium breakdown"]
        PANEL["AI analysis panels"]
        FORM --> VALID --> RESULT --> PANEL
    end
    subgraph GATEWAY["API Gateway"]
        LOG["LoggerMiddleware"]
        CTRL["Plans / Quotes / Engine controllers"]
        PROXY["ProxyService"]
        LOG --> CTRL --> PROXY
    end
    subgraph QUOTE["Quote Service"]
        QC["QuotesController"] --> QS["QuotesService"]
        QS --> RS["RedisService"]
        QS --> QR["Quote repository"]
        QS --> AIS["AiService"]
    end
    subgraph PLAN["Plan Service"]
        PC["PlansController"] --> PS["PlansService"]
        PS --> PR["Plan / Addon repositories"]
    end
    subgraph RULE["Rule Engine"]
        EC["EngineController"] --> ES["EngineService"]
        ES --> AGE["Age and BMI functions"]
        ES --> CITY["City and disease functions"]
        ES --> AD["Add-on calculation"]
    end
    VALID -->|"POST /quotes/calculate"| LOG
    PANEL -->|"GET quote AI analysis"| LOG
    PROXY --> QC
    PROXY --> PC
    PROXY --> EC
    QS -->|"HTTP"| PC
    QS -->|"HTTP"| EC
```

The React application uses local state for the catalogue, member form, validation errors, quote result, request status and AI output. The backend controllers remain thin; cross-service coordination, persistence and cache policy sit in the quote service. The rule functions are ordinary deterministic functions rather than separate injectable providers.

[Frontend source](frontend/src/App.jsx) · [Proxy module](api-gateway/src/proxy/proxy.module.ts) · [Quotes module](quote-service/src/quotes/quotes.module.ts).

---

## 7. Architectural Design Decisions

### ADR-01 — Isolate pricing from generative inference

A price must be reproducible from the same inputs and rate logic. The rule engine is the calculation authority; OpenAI is used for explanation and advisory output only. This preserves deterministic pricing when AI is unavailable and prevents generated prose from changing a persisted quote.

### ADR-02 — Separate product configuration from quotation orchestration

The plan service owns the product catalogue and add-on definitions. The quote service resolves those records before sending a self-contained calculation payload to the rule engine. This avoids coupling the engine to the catalogue database and makes the arithmetic boundary independently deployable.

### ADR-03 — Use cache-aside and replay lookup

PostgreSQL is the durable quote store; Redis accelerates repeated requests and stores idempotency-key-to-quote mappings. Cache reads and writes are intentionally separate from the database transaction. The trade-off is that stronger request deduplication and catalogue-change invalidation require explicit versioning or atomic coordination.

### ADR-04 — Persist a quote snapshot

A quote retains product identifiers, plan name, member inputs, selected add-ons and the calculated breakdown. Later explanation requests read the persisted quote instead of recalculating against potentially modified catalogue values. JSONB is used for variable nested attributes, while monetary totals are decimal columns.

### ADR-05 — Synchronous service contracts

The calculation is a short orchestration workflow with a result required by the client. REST is a straightforward fit for that contract; asynchronous processing can be introduced for long-running advisory jobs or operational events if measured demand justifies it.

---

## 8. Technology Stack

| Layer | Technology |
|---|---|
| Web interface | React, Vite, JavaScript |
| API and domain services | NestJS, TypeScript, Node.js |
| Service communication | REST, Axios, RxJS |
| Persistence | PostgreSQL 15, TypeORM |
| Caching and request replay | Redis 7, node-redis |
| Generative AI | OpenAI SDK, Chat Completions, configurable model |
| API documentation | Swagger / OpenAPI |
| Local tooling | Docker Compose for infrastructure; concurrently for service processes |

Each NestJS service is independently structured with its own package manifest and TypeScript configuration. The [root package scripts](package.json) install and launch the four backend applications.

---

## 9. End-to-End Workflows

### Quote acquisition

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart TD
    A["Select plan, members and coverage"] --> B["POST /quotes/calculate"]
    B --> C{"Idempotency mapping exists?"}
    C -->|Yes| D["Load persisted quote"]
    C -->|No| E{"Redis quote cache hit?"}
    E -->|Yes| F["Return cached response"]
    E -->|No| G["Resolve plan and selected add-ons"]
    G --> H["Calculate member rates and total"]
    H --> I["Persist quote snapshot"]
    I --> J["Record replay mapping and cache response"]
    D --> K["Render quote result"]
    F --> K
    J --> K
    K --> L["Optional AI analysis"]
```

The user can examine the calculation breakdown before requesting an AI explanation or review. Comparison requests fan out through the same calculation path using Promise.all; each individual failure is captured as its own comparison result.

### Quote state

Quotes created by the calculation workflow are stored as ACTIVE with a validity timestamp 24 hours ahead. The entity defines DRAFT, ACTIVE, CONVERTED and EXPIRED states; the current quote-creation flow does not implement policy issuance or automated status transitions. History retrieves up to ten records for the supplied user identifier, newest first. Status statistics are derived from stored values.

---

## 10. Sequence Diagrams

### Sequence A — Quote calculation and persistence

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
    autonumber
    actor U as Client
    participant G as API Gateway
    participant Q as Quote Service
    participant R as Redis
    participant P as Plan Service
    participant E as Rule Engine
    participant DB as PostgreSQL
    U->>G: POST /quotes/calculate + Idempotency-Key
    G->>Q: Forward request and correlation ID
    opt Idempotency-Key present
        Q->>R: GET idempotency key
        R-->>Q: Existing quote ID or miss
    end
    alt Replay mapping found
        Q->>DB: Read persisted quote
        DB-->>Q: Quote snapshot
    else Normal request
        Q->>R: GET quote cache key
        alt Cache hit
            R-->>Q: Cached quote response
        else Cache miss
            Q->>P: GET /plans/code/:code
            P-->>Q: Plan base rate and metadata
            opt Add-ons selected
                Q->>P: GET /plans/addons
                P-->>Q: Add-on catalogue
            end
            Q->>E: POST /engine/calculate
            E->>E: Apply rating factors, discounts, add-ons and tax
            E-->>Q: Member and premium breakdown
            Q->>DB: INSERT quote snapshot
            DB-->>Q: Saved identifier and validity
            Q->>R: SETEX quote response and optional replay mapping
        end
    end
    Q-->>G: Quote result
    G-->>U: Return premium breakdown
```

### Sequence B — On-demand AI advisory analysis

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
    autonumber
    actor U as Client
    participant G as API Gateway
    participant Q as Quote Service
    participant DB as PostgreSQL
    participant P as Plan Service
    participant A as AiService
    participant L as OpenAI
    U->>G: GET /quotes/:id/explain, suggest or underwriting-review
    G->>Q: Forward analysis request
    Q->>DB: Lookup persisted quote
    alt Quote not found
        DB-->>Q: No record
        Q-->>G: 404
        G-->>U: Quote not found
    else Quote found
        DB-->>Q: Quote snapshot
        opt Plan suggestion
            Q->>P: GET /plans
            P-->>Q: Available product catalogue
        end
        Q->>A: Build analysis from quote context
        alt AI_DEV_MODE enabled
            A->>A: Generate development response
        else Provider mode
            A->>L: Chat completion
            alt Completion returned
                L-->>A: Text or structured review
                A->>A: Parse underwriting JSON where applicable
            else Quota or rate-limit error
                A->>A: Return fallback response
            end
        end
        A-->>Q: Advisory output
        Q-->>G: Quote ID, analysis, generated timestamp
        G-->>U: Render advisory panel
    end
```

The AI endpoint is independent of the price computation. Other provider errors propagate through the normal HTTP error path, while quota-related errors receive the service's explicit fallback.

---

## 11. Database Design

The persistence model separates the product catalogue from quote records. TypeORM entities map to PostgreSQL tables, with JSONB columns for nested or variable product and quote attributes.

```mermaid
%%{init: {"theme":"neutral"}}%%
erDiagram
    PLAN {
        uuid id PK
        string code UK
        string name
        string type
        decimal basePremiumPer1L
        int minSumInsured
        int maxSumInsured
        int minAge
        int maxAge
        int maxMembers
        jsonb coverageDetails
        jsonb waitingPeriods
        boolean isActive
    }
    ADDON {
        uuid id PK
        string code UK
        string name
        decimal annualPremium
        int coverageAmount
        jsonb compatiblePlanTypes
        boolean isActive
    }
    QUOTE {
        uuid id PK
        string quoteId UK
        string userId
        string planId
        string planCode
        string planName
        int sumInsured
        int tenure
        string city
        int ncbYears
        jsonb members
        jsonb selectedAddons
        decimal totalPremium
        jsonb breakdown
        string status
        timestamp validUntil
    }
    PLAN ||--o{ QUOTE : "logical planId"
    ADDON }o..o{ QUOTE : "embedded snapshot"
```

The relationships are logical: the quote stores planId as a string and embeds add-on information rather than defining a relational foreign key or join table. All three entities record creation/update timestamps. Quote also persists base premium, pre-tax premium and tax as decimal fields.

**Redis key strategy**

| Key family | Value | Lifetime |
|---|---|---|
| `quote:<plan>:<cover>:<city>:<tenure>:<members>:<addons>` | Serialized calculation response | QUOTE_CACHE_TTL, default 86,400 seconds |
| `idempotency:<request-key>` | Persisted quote ID | 86,400 seconds |

PostgreSQL remains the system of record. Cache is disposable. For a production version, a normalized hashed request fingerprint must include NCB, pricing/catalogue version and caller scope; the current key does not include those dimensions. A unique, scoped replay record and atomic claim would strengthen concurrent retry guarantees.

[Plan schema](plan-service/src/plans/entities/plan.entity.ts) · [Add-on schema](plan-service/src/plans/entities/addon.entity.ts) · [Quote schema](quote-service/src/quotes/entities/quote.entity.ts).

---

## 12. API Design and Contracts

The client integrates with the gateway at http://localhost:3000. Each NestJS application exposes Swagger at /api/docs on its own port.

| Method | Gateway route | Contract |
|---|---|---|
| GET | /health | Gateway liveness |
| GET | /plans | List active plans; optional type |
| GET | /plans/addons | List active add-ons; optional planType |
| GET | /plans/:id | Retrieve plan by ID |
| POST / PUT | /plans, /plans/:id | Create or update product configuration |
| GET | /engine/rules | Rating rule descriptions |
| POST | /quotes/calculate | Calculate/persist quote; optional Idempotency-Key |
| POST | /quotes/compare | Compare supplied planCodes with quoteDetails |
| GET | /quotes/:id | Retrieve persisted quote by ID or quoteId |
| GET | /quotes/history?userId=... | Latest ten records for supplied user |
| GET | /quotes/stats | Status counts and conversion rate |
| GET | /quotes/:id/explain | AI premium explanation |
| GET | /quotes/:id/suggest | AI catalogue-based plan suggestion |
| GET | /quotes/:id/underwriting-review | Structured AI advisory summary |

**Example quotation request** — synthetic demo input:

```bash
curl -X POST http://localhost:3000/quotes/calculate \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: demo-quote-001" \
  -d '{
    "planCode": "HEALTH_PLUS",
    "sumInsured": 500000,
    "tenure": 1,
    "city": "Delhi",
    "members": [
      {
        "relationship": "SELF",
        "age": 32,
        "gender": "FEMALE",
        "bmi": 24.5,
        "isSmoker": false,
        "preExistingDiseases": []
      }
    ],
    "addonCodes": ["OPD_COVER"],
    "ncbYears": 0
  }'
```

A fresh successful result contains quoteId, validUntil, plan, members, breakdown, addons and cached. The breakdown contains individual member pricing, discount amounts, the add-on subtotal, pre-tax total and final premium. Existing idempotency mappings return the persisted snapshot with an idempotent flag.

Request validation uses class-validator DTOs and global ValidationPipe with transformation and whitelist enabled. Quotation DTOs require a sum insured of at least 100,000, tenure between one and three and at least one member; age inputs accept 1–99. Catalogue eligibility parameters are descriptive in this demo and must be enforced separately before live insurance use.

The gateway forwards downstream HTTP error status/body where available; unavailable downstream services map to 503. The internal calculation endpoint is POST /engine/calculate on port 3002 and catalogue lookup by code is GET /plans/code/:code on port 3001.

[Quote DTO](quote-service/src/quotes/dto/calculate-quote.dto.ts) · [Quote controller](quote-service/src/quotes/quotes.controller.ts) · [Proxy](api-gateway/src/proxy/proxy.service.ts).

---

## 13. Dependency Injection

NestJS resolves the application graph from the module definitions. The quote module imports TypeOrmModule.forFeature([Quote]), HttpModule and AiModule; it registers QuotesService and RedisService. AiModule exports AiService, making the LLM adapter available to the quote orchestration provider.

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart TB
    subgraph MOD["QuotesModule"]
        C["QuotesController"] --> Q["QuotesService"]
        Q --> R["Repository token: Quote"]
        Q --> H["HttpService"]
        Q --> CFG["ConfigService"]
        Q --> RED["RedisService"]
        Q --> AI["AiService"]
        RED --> CFG
        AI --> CFG
    end
    ORM["TypeOrmModule.forFeature"] --> R
    HTTP["HttpModule"] --> H
    CONF["Global ConfigModule"] --> CFG
    AIM["AiModule exports AiService"] --> AI
```

The plan module registers repositories for Plan and Addon; the gateway proxy module imports HttpModule and ConfigModule, while EngineModule registers a stateless EngineService. Providers follow the default NestJS singleton scope. The HTTP boundary is used for service-to-service dependencies, not in-process injection between services.

[Quote module](quote-service/src/quotes/quotes.module.ts) · [AI module](quote-service/src/ai/ai.module.ts) · [Plan module](plan-service/src/plans/plans.module.ts).

---

## 14. AI Architecture and Pricing Strategy

### Deterministic computation

The pricing algorithm is implemented in EngineService and the individual functions under rules/. A base rate per lakh of sum insured is scaled by the selected coverage. Member-level rules then transform that base rate; member premiums are rounded and combined, followed by sequential family, NCB and tenure discounts, add-on charges and the application's demonstration tax constant.

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
    B["Product base rate × coverage"] --> M["Member rating factors"]
    M --> S["Combined member premium"]
    S --> D["Family → NCB → tenure discounts"]
    D --> A["Add-on subtotal"]
    A --> T["Demo tax"]
    T --> P["Persisted price and breakdown"]
    P --> AI["Independent AI advisory context"]
```

The important design property is the separation of **price computation from language generation**. The provider does not generate numerical premiums or update quote fields. The customer-facing result is derived from the calculation breakdown, and AI reads that snapshot when requested.

### Generative AI advisory

| Operation | Context | Output |
|---|---|---|
| Premium explanation | Plan, coverage, city, members, breakdown and add-ons | Text explanation |
| Plan suggestion | Selected quote and active product catalogue | Text recommendation for review |
| Underwriting review | Quote identifiers, members and pricing breakdown | Structured advisory summary |

AiService constructs operation-specific prompts and uses Chat Completions with a configurable model (default gpt-4o-mini), temperature 0.2 and bounded output tokens. Underwriting output is parsed as JSON; the prompt requests risk band, review recommendation, rationale, missing questions and suggested documents. Development mode supplies simulated outputs, and quota/rate-limit errors have explicit fallbacks.

The advisory result is not a verified risk estimate, binding recommendation or automated coverage decision. No policy is issued from this output. Real-world adoption requires expert review, domain validation and privacy controls.

[AI adapter](quote-service/src/ai/ai.service.ts) · [Rating functions](rule-engine/src/engine/rules).

---

## 15. AI Evaluation Framework

**Evaluation design.** The pricing and AI layers require separate quality criteria because a correct numerical result does not establish the quality of a generated explanation. The following review dimensions define a proposed reproducible benchmark for the engineering project.

- **Pricing consistency:** repeat identical inputs against a pinned rule/catalogue revision; verify the same breakdown and total.
- **Explanation fidelity:** compare every referenced factor, discount and amount against the persisted quote snapshot.
- **Catalogue adherence:** check that plan suggestions refer only to available product definitions and do not invent coverage terms.
- **Structured response integrity:** validate the advisory JSON schema, value ranges and required fields independently of prompt instructions.
- **Resilience:** compare normal provider responses, development mode, quota fallback and malformed-response fallback.
- **Operational quality:** record per-operation latency, token usage and error rates; use representative synthetic scenarios.

A reproducible benchmark would retain input fixtures, expected price breakdowns, model configuration, rule version and review outcomes. No measured evaluation score or production accuracy claim is included. Unlike the medical document project, this application does not implement a vector retrieval/RAG pipeline; its prompts are built from structured quotation and catalogue records.

---

## 16. Security and Failure Handling

At the application boundary, Helmet supplies HTTP security headers, global NestJS validation transforms and whitelists incoming DTOs, and ThrottlerGuard configures a default 100-request/60-second limit in the four backend services. LoggerMiddleware assigned to proxy routes establishes a correlation ID, includes it in the response and logs method, route, status and duration; the gateway forwards incoming correlation and idempotency headers where the controller supplies them.

**Failure behavior**

- Redis read errors are treated as misses; write errors are logged. A successful database-backed calculation can therefore survive cache-operation failure after connection initialization.
- A missing quote or catalogue record is surfaced through NestJS NotFoundException. ProxyService propagates downstream HTTP errors and uses 503 when a service response is unavailable.
- Multi-plan comparison captures an individual calculation error rather than rejecting every result.
- AI quota exhaustion triggers operation-specific fallback responses; malformed underwriting JSON is handled by an alternate review shape. Other provider errors propagate.

For a production boundary, authorize quote ownership and catalogue administration, restrict CORS, protect service credentials, avoid exposed infrastructure ports, scope replay/cache keys, and minimize personal data before LLM calls. The local configuration is meant for synthetic data. There is no verified authentication/RBAC or policy-issuance flow in this project.

---

## 17. Non-Functional Requirements

The architecture is organized around the following engineering requirements; targets should be established from measurements rather than invented benchmarks.

| Requirement | Design consideration |
|---|---|
| Predictability | Same rate version and normalized input should produce the same numerical price |
| Latency | Separate cache-hit, fresh-quote and AI advisory response-time distributions |
| Availability | Keep optional provider inference outside the core calculation transaction |
| Durability | PostgreSQL retains quote snapshots; Redis is not the authoritative record |
| Maintainability | Isolate catalogue, pricing, orchestration and AI responsibilities |
| Observability | Correlate service requests and track cache hit rate, downstream errors and provider latency |
| Data privacy | Synthetic data for demos; minimize sensitive payloads and establish retention policies before production |

Local health checks and correlation logs are useful operational foundations; dependency readiness, distributed tracing and measured SLOs are production design requirements.

---

## 18. Deployment Architecture

### Local execution topology

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart TB
    subgraph HOST["Developer machine"]
        UI["React / Vite :5173"]
        GW["API Gateway :3000"]
        P["Plan Service :3001"]
        E["Rule Engine :3002"]
        Q["Quote Service :3003"]
        UI --> GW
        GW --> P
        GW --> E
        GW --> Q
        Q --> P
        Q --> E
        subgraph DC["Docker Compose infrastructure"]
            PG[("PostgreSQL 15<br/>host 5433 → container 5432")]
            RED[("Redis 7<br/>host 6381 → container 6379")]
            PV[("postgres_data")]
            RV[("redis_data")]
            PG --> PV
            RED --> RV
        end
        P --> PG
        Q --> PG
        Q --> RED
    end
    Q -->|"HTTPS"| AI["OpenAI API"]
```

Docker Compose provisions PostgreSQL and Redis and maintains their named volumes. The backend applications are started as Node.js processes using the root scripts; the frontend is a separate Vite process. This topology is not a full containerized application deployment.

### Quick start

Prerequisites: Node.js compatible with the installed package versions, npm, Docker with Compose, and an authorized OpenAI credential for provider-backed AI features.

```bash
docker compose up -d

npm install
npm run install:all

cp api-gateway/.env.example api-gateway/.env
cp plan-service/.env.example plan-service/.env
cp rule-engine/.env.example rule-engine/.env
cp quote-service/.env.example quote-service/.env

# Set OPENAI_API_KEY in quote-service/.env.
# AI_MODEL defaults to gpt-4o-mini; AI_DEV_MODE=true uses development responses.
# The OpenAI client is constructed at startup, so configure a key even in dev mode.

npm run start:all
```

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Visit http://localhost:5173 for the frontend and http://localhost:3000/api/docs for the gateway API. Verify gateway liveness with curl http://localhost:3000/health. PlanService seeds the five plans and eight add-ons on initialization if its plan table is empty.

[Compose configuration](docker-compose.yml) · [Root scripts](package.json) · [Frontend Vite config](frontend/vite.config.js).

---

## 19. CI/CD Pipeline

### Proposed delivery workflow

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
    PR["Pull request"] --> V["Install · lint · build"]
    V --> C["Contract and pricing checks"]
    C --> R["Code review"]
    R --> I["Versioned service images"]
    I --> S["Staging deployment"]
    S --> G{"Smoke and advisory checks"}
    G -->|Approved| P["Promote release"]
    G -->|Failed| H["Hold or rollback"]
```

A delivery pipeline can build each backend service independently using its lockfile, compile the frontend, validate API contracts and execute a deterministic synthetic pricing benchmark. Container images would be tagged by commit digest and deployed to a staging environment with test credentials and database migrations. Production promotion would require controlled approval and a rollback reference.

The diagram is a proposed release design; the repository currently provides local orchestration scripts and Compose infrastructure, not an active CI/CD workflow.

---

## 20. Scalability and Production Readiness

The architecture offers independently optimizable execution boundaries: stateless rating computation, catalogue reads, stateful quote orchestration and provider-dependent advisory work.

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart TB
    C["Clients"] --> LB["TLS ingress / access policy"]
    LB --> G["Gateway replicas"]
    G --> P["Plan service replicas"]
    G --> Q["Quote service replicas"]
    G --> R["Rule engine replicas"]
    Q --> P
    Q --> R
    P --> DB[("Managed PostgreSQL")]
    Q --> DB
    Q --> RC[("Managed Redis")]
    Q --> AI["Advisory worker / provider adapter"]
    AI --> L["LLM provider"]
    G -.-> O["Metrics · Traces · Alerts"]
    Q -.-> O
    R -.-> O
```

**Target topology, not current deployment.**

- Scale stateless rating instances independently of quote persistence and AI latency.
- Use bounded service concurrency and connection pools; bound parallel comparison fan-out.
- Introduce catalogue/rule versions in the normalized cache fingerprint and preserve those versions with the quote.
- Add atomic idempotency coordination and caller-scoped cache isolation.
- Use managed database backups, migrations, dependency readiness probes, timeout budgets and distributed tracing.
- If advisory usage warrants it, isolate provider calls in a worker tier with backpressure; this is an evolution of the current synchronous advisory endpoints.

Capacity and availability targets should be derived from representative load measurements. The design deliberately avoids claiming a deployed multi-zone infrastructure.

---

## 21. Limitations and Future Roadmap

The next engineering milestones focus on the foundations required for a trustworthy quotation and advisory platform.

| Focus | Planned evolution |
|---|---|
| Rating governance | Versioned rules, product eligibility enforcement and reproducible monetary rounding policies |
| Request integrity | Complete cache fingerprint, caller-scoped idempotency and concurrency-safe replay |
| AI quality | Formal JSON schema validation, review workflow, synthetic benchmark and privacy-aware context construction |
| Platform hardening | Authentication, authorization, secrets management, migrations and service-to-service security |
| Operations | Automated delivery, dependency readiness, telemetry, load analysis and recovery procedures |

The source includes a PremiumRule entity representing a possible data-driven rule model, while runtime calculations currently use TypeScript rating functions. This is an opportunity to evolve the design toward rule versioning and controlled configuration.

The project demonstrates the engineering integration of deterministic pricing and optional generative analysis; it is not intended to make real underwriting, policy issuance or insurance pricing decisions.
