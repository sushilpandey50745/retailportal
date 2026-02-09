# Technical Architecture Document
## Multi-Tenant Retail Website Framework

**Version:** 1.0  
**Date:** February 9, 2026  
**Status:** MVP Architecture

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [System Components](#2-system-components)
3. [Technology Stack](#3-technology-stack)
4. [Database Design](#4-database-design)
5. [API Design](#5-api-design)
6. [Security Architecture](#6-security-architecture)
7. [Deployment Architecture](#7-deployment-architecture)
8. [Performance Optimization](#8-performance-optimization)
9. [Monitoring & Logging](#9-monitoring--logging)
10. [Disaster Recovery](#10-disaster-recovery)

---

## 1. Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CDN Layer                             │
│                  (CloudFlare / AWS CloudFront)               │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                   Load Balancer                              │
│              (AWS ALB / Nginx / Traefik)                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
┌───────▼────────┐           ┌────────▼───────┐
│  Web Servers   │           │  Web Servers   │
│   (Frontend)   │           │   (Frontend)   │
│   React/Next   │           │   React/Next   │
└───────┬────────┘           └────────┬───────┘
        │                             │
        └──────────────┬──────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                   API Gateway                                │
│              (Express / NestJS / FastAPI)                    │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼────┐  ┌──────▼─────┐  ┌────▼──────┐
│  Auth      │  │  Content   │  │  Email    │
│  Service   │  │  Service   │  │  Service  │
└───────┬────┘  └──────┬─────┘  └────┬──────┘
        │              │              │
        └──────────────┼──────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼────────┐ ┌───▼──────┐ ┌────▼────────┐
│   PostgreSQL   │ │  Redis   │ │  S3/Object  │
│   (Primary)    │ │  (Cache) │ │   Storage   │
└────────────────┘ └──────────┘ └─────────────┘
```

### 1.2 Architecture Pattern
- **Pattern:** Multi-tenant with shared database (schema-based isolation)
- **Style:** Microservices-lite (modular monolith for MVP, ready for microservices)
- **Frontend:** SPA (Single Page Application) with SSR capabilities
- **Backend:** RESTful API with JWT authentication

### 1.3 Design Principles
1. **Separation of Concerns:** Clear boundaries between frontend, backend, and data layers
2. **Scalability:** Horizontal scaling capability for both frontend and backend
3. **Multi-tenancy:** Tenant isolation at database and application level
4. **Security First:** Authentication, authorization, and data encryption
5. **Performance:** Caching strategies, CDN usage, lazy loading
6. **Maintainability:** Clean code, modular structure, comprehensive documentation

---

## 2. System Components

### 2.1 Frontend Application

#### 2.1.1 Technology Choice
**Recommended: Next.js 14+ with React**

**Rationale:**
- Server-Side Rendering (SSR) for better SEO
- Static Site Generation (SSG) for fast page loads
- Built-in routing and code splitting
- API routes for serverless functions
- Great developer experience
- Large community and ecosystem

**Alternative:** React with Vite (if SSR not critical)

#### 2.1.2 Frontend Structure
```
frontend/
├── public/                 # Static assets
│   ├── images/
│   ├── fonts/
│   └── favicon.ico
├── src/
│   ├── app/               # Next.js app directory
│   │   ├── layout.tsx     # Root layout
│   │   ├── page.tsx       # Home page
│   │   ├── about/
│   │   │   └── page.tsx
│   │   ├── contact/
│   │   │   └── page.tsx
│   │   └── products/
│   │       ├── page.tsx
│   │       └── [id]/
│   │           └── page.tsx
│   ├── components/        # Reusable components
│   │   ├── common/        # Buttons, inputs, etc.
│   │   ├── layout/        # Header, footer, navigation
│   │   ├── sections/      # Hero, features, etc.
│   │   └── forms/         # Contact form, etc.
│   ├── lib/               # Utilities and helpers
│   │   ├── api.ts         # API client
│   │   ├── theme.ts       # Theme configuration
│   │   └── validators.ts  # Form validation
│   ├── hooks/             # Custom React hooks
│   ├── context/           # React context providers
│   ├── styles/            # Global styles
│   │   └── globals.css
│   └── types/             # TypeScript types
├── .env.local             # Environment variables
├── next.config.js         # Next.js configuration
├── tailwind.config.js     # Tailwind CSS config
└── package.json
```

#### 2.1.3 Key Frontend Features
- **Theming System:** Dynamic theme loading based on tenant configuration
- **Form Management:** React Hook Form for forms with Zod validation
- **State Management:** React Context + Zustand (lightweight)
- **API Integration:** Axios with interceptors for error handling
- **Image Optimization:** Next.js Image component with lazy loading
- **SEO:** Next.js Metadata API for dynamic meta tags

### 2.2 Backend Application

#### 2.2.1 Technology Choice
**Recommended: Node.js with NestJS**

**Rationale:**
- TypeScript for type safety
- Modular architecture (perfect for microservices transition)
- Built-in dependency injection
- Excellent documentation
- Strong ecosystem (Passport, TypeORM, etc.)
- Similar syntax to Angular (if team knows Angular)

**Alternative:** Express.js (lighter, more flexible)

#### 2.2.2 Backend Structure
```
backend/
├── src/
│   ├── main.ts                    # Application entry point
│   ├── app.module.ts              # Root module
│   ├── config/                    # Configuration
│   │   ├── database.config.ts
│   │   ├── email.config.ts
│   │   └── app.config.ts
│   ├── common/                    # Shared utilities
│   │   ├── decorators/
│   │   ├── filters/               # Exception filters
│   │   ├── guards/                # Auth guards
│   │   ├── interceptors/          # Request/response interceptors
│   │   ├── middleware/
│   │   └── pipes/                 # Validation pipes
│   ├── modules/
│   │   ├── auth/                  # Authentication module
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.module.ts
│   │   │   ├── dto/               # Data transfer objects
│   │   │   └── strategies/        # Passport strategies
│   │   ├── tenants/               # Tenant management
│   │   │   ├── tenants.controller.ts
│   │   │   ├── tenants.service.ts
│   │   │   ├── tenants.module.ts
│   │   │   └── entities/
│   │   │       └── tenant.entity.ts
│   │   ├── content/               # Content management
│   │   │   ├── pages/             # Page content
│   │   │   ├── media/             # Media uploads
│   │   │   └── settings/          # Site settings
│   │   ├── enquiries/             # Contact form submissions
│   │   │   ├── enquiries.controller.ts
│   │   │   ├── enquiries.service.ts
│   │   │   ├── enquiries.module.ts
│   │   │   └── entities/
│   │   │       └── enquiry.entity.ts
│   │   ├── products/              # Product management (optional)
│   │   │   ├── products.controller.ts
│   │   │   ├── products.service.ts
│   │   │   ├── products.module.ts
│   │   │   └── entities/
│   │   │       ├── product.entity.ts
│   │   │       └── category.entity.ts
│   │   ├── email/                 # Email service
│   │   │   ├── email.service.ts
│   │   │   ├── email.module.ts
│   │   │   └── templates/
│   │   └── analytics/             # Basic analytics
│   │       ├── analytics.controller.ts
│   │       └── analytics.service.ts
│   └── database/
│       ├── migrations/
│       └── seeds/
├── test/                          # E2E tests
├── .env                           # Environment variables
├── .env.example
├── nest-cli.json
├── tsconfig.json
└── package.json
```

#### 2.2.3 Key Backend Features
- **Multi-tenant Middleware:** Identify tenant from subdomain/domain
- **Role-Based Access Control (RBAC):** Super admin vs tenant admin
- **Email Service:** Transactional emails for enquiries
- **File Upload:** Image upload with validation and optimization
- **Caching:** Redis for frequently accessed data
- **Rate Limiting:** Prevent abuse
- **Logging:** Structured logging with Winston/Pino

### 2.3 Database Layer

#### 2.3.1 Database Selection
**Recommended: PostgreSQL 15+**

**Rationale:**
- ACID compliance
- JSON/JSONB support for flexible schema
- Row-level security for multi-tenancy
- Excellent performance
- Rich ecosystem
- Strong community support

#### 2.3.2 ORM Selection
**Recommended: TypeORM or Prisma**

- **TypeORM:** Better NestJS integration, decorators
- **Prisma:** Better DX, type safety, migrations

### 2.4 Admin Panel

#### 2.4.1 Technology Choice
**Option 1: Same Next.js app with protected routes**
- Simpler deployment
- Shared components
- Route-based access control

**Option 2: Separate React app**
- Better separation of concerns
- Independent deployment
- Different tech stack possible (e.g., React Admin, Refine)

**Recommendation:** Same Next.js app for MVP

#### 2.4.2 Admin Features
- Dashboard with key metrics
- Content editor (WYSIWYG for pages)
- Media library
- Enquiry management
- Product management (if enabled)
- Tenant settings
- User management

---

## 3. Technology Stack

### 3.1 Recommended Stack (Modern JavaScript/TypeScript)

#### Frontend
- **Framework:** Next.js 14+ (React 18+)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **UI Components:** shadcn/ui or Radix UI
- **Forms:** React Hook Form + Zod
- **State:** React Context + Zustand
- **HTTP Client:** Axios
- **Icons:** Lucide React or Heroicons

#### Backend
- **Runtime:** Node.js 20 LTS
- **Framework:** NestJS 10+
- **Language:** TypeScript
- **Validation:** class-validator
- **Authentication:** Passport.js + JWT
- **ORM:** Prisma or TypeORM
- **Email:** Nodemailer + SendGrid/AWS SES
- **File Upload:** Multer + Sharp (image processing)

#### Database & Cache
- **Database:** PostgreSQL 15+
- **Cache:** Redis 7+
- **Search:** PostgreSQL full-text (MVP), Elasticsearch (later)

#### DevOps & Infrastructure
- **Hosting:** 
  - Frontend: Vercel / Netlify / AWS Amplify
  - Backend: AWS EC2 / ECS / DigitalOcean / Railway
- **CDN:** CloudFlare
- **Storage:** AWS S3 / DigitalOcean Spaces
- **CI/CD:** GitHub Actions / GitLab CI
- **Monitoring:** Sentry (errors) + DataDog/New Relic (APM)
- **Logging:** Winston + CloudWatch / Papertrail

#### Development Tools
- **Version Control:** Git + GitHub/GitLab
- **Package Manager:** pnpm (faster than npm/yarn)
- **Linting:** ESLint + Prettier
- **Testing:** 
  - Unit: Jest
  - E2E: Playwright or Cypress
- **Documentation:** Swagger/OpenAPI for API

### 3.2 Alternative Stack (Python)

#### Backend Alternative
- **Framework:** FastAPI or Django
- **ORM:** SQLAlchemy or Django ORM
- **Task Queue:** Celery + Redis

**When to choose:**
- Team expertise in Python
- Need for data science/ML features
- Preference for Django admin

### 3.3 Version Requirements

```json
{
  "engines": {
    "node": ">=20.0.0",
    "pnpm": ">=8.0.0"
  },
  "dependencies": {
    "next": "^14.1.0",
    "react": "^18.2.0",
    "@nestjs/core": "^10.0.0",
    "typescript": "^5.3.0",
    "postgresql": "^15.0.0",
    "redis": "^7.0.0"
  }
}
```

---

## 4. Database Design

### 4.1 Multi-Tenancy Strategy

**Approach: Schema-based isolation**

Each tenant gets their own PostgreSQL schema within the same database.

**Pros:**
- Good isolation
- Easier backups per tenant
- Better than shared tables (more secure)
- Easier than separate databases (simpler management)

**Structure:**
```
Database: retail_framework
├── Schema: public (shared tables)
│   ├── tenants
│   ├── users
│   └── system_settings
├── Schema: tenant_001 (customer 1)
│   ├── pages
│   ├── enquiries
│   ├── products
│   └── settings
├── Schema: tenant_002 (customer 2)
│   ├── pages
│   ├── enquiries
│   ├── products
│   └── settings
```

### 4.2 Core Database Schema

#### 4.2.1 Public Schema (Shared Tables)

**Table: tenants**
```sql
CREATE TABLE public.tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug VARCHAR(50) UNIQUE NOT NULL,          -- URL slug (e.g., 'customer1')
    domain VARCHAR(255) UNIQUE,                -- Custom domain (optional)
    company_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    schema_name VARCHAR(50) UNIQUE NOT NULL,   -- PostgreSQL schema name
    status VARCHAR(20) DEFAULT 'active',       -- active, suspended, inactive
    plan VARCHAR(50) DEFAULT 'basic',          -- basic, premium, enterprise
    features JSONB DEFAULT '{}',               -- Feature flags
    settings JSONB DEFAULT '{}',               -- Branding, theme settings
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_tenants_slug ON public.tenants(slug);
CREATE INDEX idx_tenants_domain ON public.tenants(domain);
CREATE INDEX idx_tenants_status ON public.tenants(status);
```

**Table: users**
```sql
CREATE TABLE public.users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES public.tenants(id) ON DELETE CASCADE,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    role VARCHAR(50) NOT NULL,                 -- super_admin, tenant_admin, editor
    is_active BOOLEAN DEFAULT true,
    last_login TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON public.users(email);
CREATE INDEX idx_users_tenant ON public.users(tenant_id);
CREATE INDEX idx_users_role ON public.users(role);
```

#### 4.2.2 Tenant Schema (Per-Customer Tables)

**Table: pages**
```sql
CREATE TABLE {tenant_schema}.pages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_type VARCHAR(50) NOT NULL,            -- home, about, contact, custom
    slug VARCHAR(100) UNIQUE NOT NULL,
    title VARCHAR(255) NOT NULL,
    meta_title VARCHAR(255),
    meta_description TEXT,
    content JSONB NOT NULL,                    -- Structured page content
    is_published BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_pages_type ON {tenant_schema}.pages(page_type);
CREATE INDEX idx_pages_slug ON {tenant_schema}.pages(slug);
```

**Table: enquiries**
```sql
CREATE TABLE {tenant_schema}.enquiries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    subject VARCHAR(255),
    message TEXT NOT NULL,
    status VARCHAR(50) DEFAULT 'new',          -- new, read, replied, archived
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_enquiries_status ON {tenant_schema}.enquiries(status);
CREATE INDEX idx_enquiries_created ON {tenant_schema}.enquiries(created_at DESC);
CREATE INDEX idx_enquiries_email ON {tenant_schema}.enquiries(email);
```

**Table: products** (optional)
```sql
CREATE TABLE {tenant_schema}.products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sku VARCHAR(100) UNIQUE,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    short_description TEXT,
    full_description TEXT,
    price DECIMAL(10, 2),
    price_currency VARCHAR(3) DEFAULT 'USD',
    category_id UUID REFERENCES {tenant_schema}.categories(id),
    images JSONB DEFAULT '[]',                 -- Array of image URLs
    is_active BOOLEAN DEFAULT true,
    is_featured BOOLEAN DEFAULT false,
    meta_title VARCHAR(255),
    meta_description TEXT,
    custom_fields JSONB DEFAULT '{}',
    stock_status VARCHAR(50),                  -- in_stock, out_of_stock, backorder
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_products_slug ON {tenant_schema}.products(slug);
CREATE INDEX idx_products_category ON {tenant_schema}.products(category_id);
CREATE INDEX idx_products_active ON {tenant_schema}.products(is_active);
CREATE INDEX idx_products_featured ON {tenant_schema}.products(is_featured);
```

**Table: categories**
```sql
CREATE TABLE {tenant_schema}.categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    parent_id UUID REFERENCES {tenant_schema}.categories(id),
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_categories_slug ON {tenant_schema}.categories(slug);
CREATE INDEX idx_categories_parent ON {tenant_schema}.categories(parent_id);
```

**Table: media**
```sql
CREATE TABLE {tenant_schema}.media (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    filename VARCHAR(255) NOT NULL,
    original_filename VARCHAR(255) NOT NULL,
    mime_type VARCHAR(100) NOT NULL,
    file_size INTEGER NOT NULL,
    width INTEGER,
    height INTEGER,
    url TEXT NOT NULL,
    thumbnail_url TEXT,
    alt_text VARCHAR(255),
    uploaded_by UUID REFERENCES public.users(id),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_media_mime ON {tenant_schema}.media(mime_type);
CREATE INDEX idx_media_created ON {tenant_schema}.media(created_at DESC);
```

**Table: settings**
```sql
CREATE TABLE {tenant_schema}.settings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    key VARCHAR(100) UNIQUE NOT NULL,
    value JSONB NOT NULL,
    category VARCHAR(50),                      -- theme, contact, general, etc.
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_settings_key ON {tenant_schema}.settings(key);
CREATE INDEX idx_settings_category ON {tenant_schema}.settings(category);
```

### 4.3 Database Initialization Script

```sql
-- Create tenant schema and initialize tables
CREATE OR REPLACE FUNCTION create_tenant_schema(p_schema_name VARCHAR)
RETURNS VOID AS $$
BEGIN
    EXECUTE format('CREATE SCHEMA IF NOT EXISTS %I', p_schema_name);
    
    -- Create all tenant tables
    EXECUTE format('CREATE TABLE %I.pages (...)', p_schema_name);
    EXECUTE format('CREATE TABLE %I.categories (...)', p_schema_name);
    EXECUTE format('CREATE TABLE %I.products (...)', p_schema_name);
    EXECUTE format('CREATE TABLE %I.enquiries (...)', p_schema_name);
    EXECUTE format('CREATE TABLE %I.media (...)', p_schema_name);
    EXECUTE format('CREATE TABLE %I.settings (...)', p_schema_name);
    
    -- Insert default settings
    EXECUTE format('INSERT INTO %I.settings (key, value, category) VALUES 
        (''theme_primary_color'', ''"#3B82F6"'', ''theme''),
        (''theme_secondary_color'', ''"#10B981"'', ''theme''),
        (''site_title'', ''"My Store"'', ''general'')
    ', p_schema_name);
END;
$$ LANGUAGE plpgsql;
```

### 4.4 Sample Page Content Structure (JSONB)

```json
{
  "home": {
    "hero": {
      "heading": "Welcome to Our Store",
      "subheading": "Quality products at great prices",
      "backgroundImage": "/uploads/hero-bg.jpg",
      "ctaText": "Shop Now",
      "ctaLink": "/products"
    },
    "sections": [
      {
        "type": "features",
        "title": "Why Choose Us",
        "items": [
          {
            "icon": "truck",
            "title": "Fast Shipping",
            "description": "Free shipping on orders over $50"
          }
        ]
      }
    ]
  }
}
```

---

## 5. API Design

### 5.1 API Architecture

**Style:** RESTful API  
**Format:** JSON  
**Versioning:** URI path (`/api/v1/`)  
**Authentication:** JWT Bearer tokens

### 5.2 API Endpoints Structure

#### 5.2.1 Authentication Endpoints

```
POST   /api/v1/auth/register          # Register new user
POST   /api/v1/auth/login             # Login
POST   /api/v1/auth/logout            # Logout
POST   /api/v1/auth/refresh           # Refresh access token
POST   /api/v1/auth/forgot-password   # Request password reset
POST   /api/v1/auth/reset-password    # Reset password with token
GET    /api/v1/auth/me                # Get current user
```

#### 5.2.2 Tenant Management (Super Admin Only)

```
GET    /api/v1/tenants                # List all tenants
POST   /api/v1/tenants                # Create new tenant
GET    /api/v1/tenants/:id            # Get tenant details
PATCH  /api/v1/tenants/:id            # Update tenant
DELETE /api/v1/tenants/:id            # Delete tenant
PATCH  /api/v1/tenants/:id/status     # Activate/suspend tenant
```

#### 5.2.3 Content Management (Tenant Scoped)

```
# Pages
GET    /api/v1/pages                  # List all pages
POST   /api/v1/pages                  # Create page
GET    /api/v1/pages/:slug            # Get page by slug
PATCH  /api/v1/pages/:id              # Update page
DELETE /api/v1/pages/:id              # Delete page
PATCH  /api/v1/pages/:id/publish      # Publish/unpublish page

# Media
GET    /api/v1/media                  # List media files
POST   /api/v1/media/upload           # Upload file
DELETE /api/v1/media/:id              # Delete file

# Settings
GET    /api/v1/settings               # Get all settings
GET    /api/v1/settings/:key          # Get specific setting
PATCH  /api/v1/settings/:key          # Update setting
```

#### 5.2.4 Enquiries (Tenant Scoped)

```
POST   /api/v1/enquiries              # Submit enquiry (public)
GET    /api/v1/enquiries              # List enquiries (admin)
GET    /api/v1/enquiries/:id          # Get enquiry details (admin)
PATCH  /api/v1/enquiries/:id/status   # Update status (admin)
DELETE /api/v1/enquiries/:id          # Delete enquiry (admin)
GET    /api/v1/enquiries/export       # Export to CSV (admin)
```

#### 5.2.5 Products (Tenant Scoped, Optional)

```
# Products
GET    /api/v1/products               # List products (public + admin)
POST   /api/v1/products               # Create product (admin)
GET    /api/v1/products/:slug         # Get product by slug (public)
PATCH  /api/v1/products/:id           # Update product (admin)
DELETE /api/v1/products/:id           # Delete product (admin)
POST   /api/v1/products/bulk-import   # Bulk import CSV (admin)

# Categories
GET    /api/v1/categories             # List categories
POST   /api/v1/categories             # Create category (admin)
PATCH  /api/v1/categories/:id         # Update category (admin)
DELETE /api/v1/categories/:id         # Delete category (admin)
```

#### 5.2.6 Analytics (Tenant Scoped)

```
GET    /api/v1/analytics/dashboard    # Dashboard metrics
GET    /api/v1/analytics/enquiries    # Enquiry statistics
GET    /api/v1/analytics/products     # Product views (if enabled)
```

### 5.3 Sample API Responses

#### Success Response
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Sample Product",
    "price": 29.99
  },
  "meta": {
    "timestamp": "2026-02-09T10:30:00Z",
    "version": "v1"
  }
}
```

#### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "meta": {
    "timestamp": "2026-02-09T10:30:00Z",
    "version": "v1"
  }
}
```

#### Paginated Response
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrev": false
  }
}
```

### 5.4 Authentication Flow

```
1. User Login
   POST /api/v1/auth/login
   {email, password}
   ↓
   Response: {accessToken, refreshToken, user}

2. Authenticated Request
   GET /api/v1/enquiries
   Header: Authorization: Bearer {accessToken}
   ↓
   Middleware: Verify JWT → Extract tenant → Set context
   ↓
   Response: Tenant-scoped data

3. Token Refresh
   POST /api/v1/auth/refresh
   {refreshToken}
   ↓
   Response: {accessToken}
```

### 5.5 Rate Limiting

```
Public endpoints:    100 requests/15 minutes/IP
Authenticated:       1000 requests/15 minutes/user
File uploads:        20 requests/hour/user
```

---

## 6. Security Architecture

### 6.1 Authentication & Authorization

#### 6.1.1 JWT Token Strategy
- **Access Token:** Short-lived (15 minutes), stored in memory
- **Refresh Token:** Long-lived (7 days), stored in httpOnly cookie
- **Token Payload:**
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "role": "tenant_admin",
  "tenantId": "tenant-uuid",
  "iat": 1234567890,
  "exp": 1234568790
}
```

#### 6.1.2 Role-Based Access Control (RBAC)

| Role | Permissions |
|------|-------------|
| **super_admin** | Full system access, manage all tenants |
| **tenant_admin** | Full access within own tenant, cannot access other tenants |
| **editor** | Edit content, view enquiries, cannot change settings |
| **viewer** | Read-only access to tenant data |

#### 6.1.3 Tenant Isolation
```typescript
// Middleware example
async function tenantMiddleware(req, res, next) {
  const tenantSlug = req.hostname.split('.')[0]; // subdomain
  const tenant = await getTenantBySlug(tenantSlug);
  
  if (!tenant) {
    return res.status(404).json({ error: 'Tenant not found' });
  }
  
  // Set tenant context for database queries
  req.tenant = tenant;
  req.dbSchema = tenant.schema_name;
  
  next();
}
```

### 6.2 Data Security

#### 6.2.1 Encryption
- **In Transit:** TLS 1.3 (HTTPS enforced)
- **At Rest:** 
  - Database encryption (PostgreSQL encryption)
  - S3 bucket encryption (AES-256)
- **Passwords:** bcrypt with salt rounds = 12
- **Sensitive Data:** Encryption for PII if needed

#### 6.2.2 Input Validation
- **Backend:** class-validator (NestJS) for all DTOs
- **Frontend:** Zod schemas for forms
- **SQL Injection:** ORM parameterized queries (Prisma/TypeORM)
- **XSS Prevention:** 
  - Content Security Policy headers
  - Sanitize user inputs
  - Escape outputs

#### 6.2.3 File Upload Security
```typescript
// Allowed file types
const ALLOWED_MIME_TYPES = [
  'image/jpeg',
  'image/png',
  'image/webp',
  'image/gif'
];

// Max file size: 5MB
const MAX_FILE_SIZE = 5 * 1024 * 1024;

// File validation
- Check MIME type
- Verify file extension
- Scan file content (magic bytes)
- Generate random filename
- Store in isolated directory per tenant
```

### 6.3 API Security

#### 6.3.1 Security Headers
```typescript
// Helmet.js configuration
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https://cdn.example.com"],
    },
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
  },
}));
```

#### 6.3.2 CORS Configuration
```typescript
const corsOptions = {
  origin: (origin, callback) => {
    const allowedOrigins = getAllowedOrigins(); // From tenant config
    if (allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true,
};
```

#### 6.3.3 Rate Limiting
```typescript
// Express-rate-limit
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP',
});

// Stricter for auth endpoints
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  skipSuccessfulRequests: true,
});
```

### 6.4 Security Checklist

- [ ] HTTPS enforced (redirect HTTP to HTTPS)
- [ ] Strong password policy (min 8 chars, uppercase, lowercase, number)
- [ ] JWT tokens with short expiration
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (CSP headers, input sanitization)
- [ ] CSRF protection (SameSite cookies, CSRF tokens)
- [ ] Rate limiting on all endpoints
- [ ] File upload validation
- [ ] Regular dependency updates (Dependabot)
- [ ] Security headers (Helmet.js)
- [ ] Audit logging for sensitive operations
- [ ] Regular security scans (OWASP ZAP, Snyk)

---

## 7. Deployment Architecture

### 7.1 Deployment Strategy

**Recommended: Containerized Deployment with Docker**

### 7.2 Infrastructure Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    Cloud Provider                        │
│                  (AWS / DigitalOcean)                    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────────┐         ┌────────────────┐         │
│  │  Load Balancer │────────▶│  CDN (CloudFlare) │      │
│  └────────┬───────┘         └────────────────┘         │
│           │                                             │
│  ┌────────▼─────────────────────────────┐              │
│  │   Container Orchestration            │              │
│  │   (Docker Compose / ECS / K8s)       │              │
│  │                                      │              │
│  │  ┌──────────────┐  ┌──────────────┐ │              │
│  │  │  Frontend    │  │  Frontend    │ │              │
│  │  │  Container   │  │  Container   │ │              │
│  │  │  (Next.js)   │  │  (Next.js)   │ │              │
│  │  └──────────────┘  └──────────────┘ │              │
│  │                                      │              │
│  │  ┌──────────────┐  ┌──────────────┐ │              │
│  │  │  Backend     │  │  Backend     │ │              │
│  │  │  Container   │  │  Container   │ │              │
│  │  │  (NestJS)    │  │  (NestJS)    │ │              │
│  │  └──────────────┘  └──────────────┘ │              │
│  └──────────────────────────────────────┘              │
│                                                          │
│  ┌──────────────┐  ┌────────────┐  ┌───────────────┐  │
│  │  PostgreSQL  │  │   Redis    │  │  S3 Storage   │  │
│  │   (RDS)      │  │  (Cache)   │  │   (Images)    │  │
│  └──────────────┘  └────────────┘  └───────────────┘  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 7.3 Docker Configuration

#### 7.3.1 Frontend Dockerfile
```dockerfile
# frontend/Dockerfile
FROM node:20-alpine AS base

# Dependencies
FROM base AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable pnpm && pnpm install --frozen-lockfile

# Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable pnpm && pnpm run build

# Runner
FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT 3000

CMD ["node", "server.js"]
```

#### 7.3.2 Backend Dockerfile
```dockerfile
# backend/Dockerfile
FROM node:20-alpine AS base

# Dependencies
FROM base AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable pnpm && pnpm install --frozen-lockfile

# Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable pnpm && pnpm run build

# Runner
FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nestjs

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./

USER nestjs
EXPOSE 4000
ENV PORT 4000

CMD ["node", "dist/main.js"]
```

#### 7.3.3 Docker Compose (Development)
```yaml
# docker-compose.yml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:4000/api
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "4000:4000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:password@postgres:5432/retail_framework
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      - postgres
      - redis
    networks:
      - app-network
    volumes:
      - ./backend/uploads:/app/uploads

  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=retail_framework
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - app-network

volumes:
  postgres-data:
  redis-data:

networks:
  app-network:
    driver: bridge
```

### 7.4 Environment Configuration

#### 7.4.1 Backend .env
```bash
# Application
NODE_ENV=production
PORT=4000
API_VERSION=v1

# Database
DATABASE_URL=postgresql://user:pass@host:5432/db
DATABASE_POOL_SIZE=20

# Redis
REDIS_URL=redis://host:6379
REDIS_TTL=3600

# JWT
JWT_SECRET=your-super-secret-key-change-this
JWT_ACCESS_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d

# Email
EMAIL_SERVICE=sendgrid
EMAIL_API_KEY=your-sendgrid-api-key
EMAIL_FROM=noreply@example.com

# Storage
S3_BUCKET=retail-framework-uploads
S3_REGION=us-east-1
S3_ACCESS_KEY=your-access-key
S3_SECRET_KEY=your-secret-key

# Security
ALLOWED_ORIGINS=https://example.com,https://www.example.com
RATE_LIMIT_WINDOW=15
RATE_LIMIT_MAX=100

# Monitoring
SENTRY_DSN=https://your-sentry-dsn
```

#### 7.4.2 Frontend .env
```bash
NEXT_PUBLIC_API_URL=https://api.example.com/api
NEXT_PUBLIC_SITE_URL=https://example.com
NEXT_PUBLIC_GA_TRACKING_ID=UA-XXXXXXXXX-X
```

### 7.5 Deployment Options

#### Option 1: Traditional VPS (DigitalOcean, Linode)
**Pros:** Full control, predictable costs  
**Cons:** Manual scaling, more maintenance

**Steps:**
1. Provision VPS (Ubuntu 22.04 LTS)
2. Install Docker & Docker Compose
3. Clone repository
4. Configure environment variables
5. Run `docker-compose up -d`
6. Configure Nginx reverse proxy
7. Set up SSL with Let's Encrypt

#### Option 2: AWS ECS
**Pros:** Auto-scaling, managed infrastructure  
**Cons:** Complex setup, variable costs

**Services:**
- ECS Fargate for containers
- RDS for PostgreSQL
- ElastiCache for Redis
- S3 for storage
- CloudFront for CDN
- Route 53 for DNS

#### Option 3: Platform as a Service
**Frontend:** Vercel / Netlify  
**Backend:** Railway / Render / Fly.io  
**Database:** Supabase / PlanetScale

**Pros:** Easiest deployment, auto-scaling  
**Cons:** Less control, potentially higher costs

### 7.6 CI/CD Pipeline

#### GitHub Actions Workflow
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 20
      - run: npm install
      - run: npm run test
      - run: npm run lint

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build and push Docker images
        run: |
          docker build -t registry/frontend:${{ github.sha }} ./frontend
          docker build -t registry/backend:${{ github.sha }} ./backend
          docker push registry/frontend:${{ github.sha }}
          docker push registry/backend:${{ github.sha }}
      
      - name: Deploy to production
        run: |
          ssh user@server "cd /app && docker-compose pull && docker-compose up -d"
```

---

## 8. Performance Optimization

### 8.1 Frontend Optimization

#### 8.1.1 Code Splitting
```typescript
// Dynamic imports for large components
const AdminPanel = dynamic(() => import('@/components/AdminPanel'), {
  loading: () => <LoadingSpinner />,
  ssr: false // Disable SSR for admin-only components
});

// Route-based code splitting (automatic in Next.js)
// Each page in app/ directory is automatically split
```

#### 8.1.2 Image Optimization
```typescript
import Image from 'next/image';

// Automatic optimization with Next.js Image
<Image
  src="/hero.jpg"
  alt="Hero"
  width={1200}
  height={600}
  priority // LCP image
  sizes="(max-width: 768px) 100vw, 1200px"
/>

// Lazy loading for below-fold images
<Image
  src="/product.jpg"
  alt="Product"
  width={400}
  height={400}
  loading="lazy"
/>
```

#### 8.1.3 Caching Strategy
```typescript
// Next.js config
export default {
  images: {
    deviceSizes: [640, 750, 828, 1080, 1200],
    formats: ['image/webp', 'image/avif'],
  },
  headers: async () => [
    {
      source: '/static/:path*',
      headers: [
        {
          key: 'Cache-Control',
          value: 'public, max-age=31536000, immutable',
        },
      ],
    },
  ],
};
```

### 8.2 Backend Optimization

#### 8.2.1 Database Query Optimization
```typescript
// Use indexes (already defined in schema)
// Eager loading to avoid N+1 queries
const products = await prisma.product.findMany({
  include: {
    category: true,
    images: true,
  },
  where: { is_active: true },
  take: 20,
  skip: (page - 1) * 20,
});

// Use select to fetch only needed fields
const products = await prisma.product.findMany({
  select: {
    id: true,
    name: true,
    price: true,
    images: {
      select: { url: true },
      take: 1,
    },
  },
});
```

#### 8.2.2 Redis Caching
```typescript
// Cache frequently accessed data
async function getSettings(tenantId: string) {
  const cacheKey = `settings:${tenantId}`;
  
  // Try cache first
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);
  
  // Fetch from database
  const settings = await db.getSettings(tenantId);
  
  // Cache for 1 hour
  await redis.setex(cacheKey, 3600, JSON.stringify(settings));
  
  return settings;
}

// Cache invalidation
async function updateSettings(tenantId: string, data: any) {
  await db.updateSettings(tenantId, data);
  await redis.del(`settings:${tenantId}`);
}
```

#### 8.2.3 API Response Caching
```typescript
// Cache public endpoints
app.get('/api/v1/products', 
  cache({ ttl: 300 }), // 5 minutes
  async (req, res) => {
    // Handler
  }
);
```

### 8.3 Performance Metrics

#### 8.3.1 Targets
- **Time to First Byte (TTFB):** < 200ms
- **First Contentful Paint (FCP):** < 1.8s
- **Largest Contentful Paint (LCP):** < 2.5s
- **Cumulative Layout Shift (CLS):** < 0.1
- **First Input Delay (FID):** < 100ms
- **API Response Time:** < 100ms (p95)

#### 8.3.2 Monitoring Tools
- **Frontend:** Lighthouse CI, Web Vitals
- **Backend:** New Relic / DataDog APM
- **Database:** PgHero, pg_stat_statements

---

## 9. Monitoring & Logging

### 9.1 Application Monitoring

#### 9.1.1 Error Tracking (Sentry)
```typescript
// Backend integration
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});

// Frontend integration
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
});
```

#### 9.1.2 Logging Strategy
```typescript
// Winston logger configuration
import winston from 'winston';

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

// Log structure
{
  timestamp: '2026-02-09T10:30:00.000Z',
  level: 'info',
  message: 'User logged in',
  userId: 'uuid',
  tenantId: 'uuid',
  ip: '192.168.1.1',
  userAgent: '...'
}
```

### 9.2 Infrastructure Monitoring

#### 9.2.1 Health Checks
```typescript
// Backend health endpoint
@Get('/health')
async healthCheck() {
  return {
    status: 'ok',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    database: await this.checkDatabase(),
    redis: await this.checkRedis(),
  };
}
```

#### 9.2.2 Metrics to Track
- **Server Metrics:**
  - CPU usage
  - Memory usage
  - Disk I/O
  - Network traffic

- **Application Metrics:**
  - Request rate
  - Response times
  - Error rate
  - Active users

- **Database Metrics:**
  - Query performance
  - Connection pool usage
  - Slow queries
  - Deadlocks

### 9.3 Alerting

#### 9.3.1 Alert Rules
```yaml
# Example alert configuration
alerts:
  - name: HighErrorRate
    condition: error_rate > 5%
    duration: 5m
    severity: critical
    notification: pagerduty
    
  - name: SlowAPIResponse
    condition: p95_response_time > 1s
    duration: 10m
    severity: warning
    notification: slack
    
  - name: DatabaseConnectionPool
    condition: active_connections > 80%
    duration: 5m
    severity: warning
    notification: email
```

---

## 10. Disaster Recovery

### 10.1 Backup Strategy

#### 10.1.1 Database Backups
```bash
# Automated daily backups
0 2 * * * pg_dump -h localhost -U postgres retail_framework | \
  gzip > /backups/db_$(date +\%Y\%m\%d).sql.gz

# Retention: 30 days
# Off-site storage: S3 Glacier
```

#### 10.1.2 Backup Types
- **Full backup:** Daily at 2 AM
- **Incremental:** Every 6 hours
- **Point-in-time recovery:** WAL archiving enabled
- **Retention:** 30 days rolling, 12 monthly archives

### 10.2 Disaster Recovery Plan

#### 10.2.1 RTO & RPO
- **Recovery Time Objective (RTO):** 4 hours
- **Recovery Point Objective (RPO):** 1 hour

#### 10.2.2 Recovery Procedures
1. **Database Failure:**
   - Restore from latest backup
   - Replay WAL logs
   - Verify data integrity
   - Switch DNS to backup

2. **Server Failure:**
   - Spin up new instance from image
   - Restore application code
   - Update load balancer
   - Test functionality

3. **Full System Failure:**
   - Activate disaster recovery site
   - Restore database from S3
   - Deploy containers
   - Update DNS
   - Notify customers

### 10.3 Testing
- **Backup restoration test:** Monthly
- **Failover test:** Quarterly
- **Full DR drill:** Annually

---

## Appendix A: Technology Alternatives Comparison

| Component | Option 1 | Option 2 | Option 3 |
|-----------|----------|----------|----------|
| **Frontend** | Next.js (Recommended) | Nuxt.js (Vue) | SvelteKit |
| **Backend** | NestJS (Recommended) | Express.js | FastAPI (Python) |
| **Database** | PostgreSQL (Recommended) | MySQL | MongoDB |
| **ORM** | Prisma (Recommended) | TypeORM | Sequelize |
| **Cache** | Redis (Recommended) | Memcached | - |
| **Hosting** | AWS | DigitalOcean | Vercel + Railway |

---

## Appendix B: Third-Party Services

### Required Services
- **Email:** SendGrid / AWS SES / Mailgun
- **Storage:** AWS S3 / DigitalOcean Spaces / Cloudinary
- **CDN:** CloudFlare / AWS CloudFront
- **SSL:** Let's Encrypt (free) / AWS ACM

### Optional Services
- **Analytics:** Google Analytics / Plausible
- **Monitoring:** Sentry / DataDog / New Relic
- **Search:** Algolia / Typesense (if product catalog grows)
- **Payments:** Stripe / PayPal (future e-commerce)

---

**END OF TECHNICAL ARCHITECTURE DOCUMENT**

*This document should be reviewed and updated as the system evolves.*
