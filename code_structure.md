# Code Structure and File Organization
## Multi-Tenant Retail Website Framework

**Version:** 1.0  
**Date:** February 9, 2026

---

## Table of Contents
1. [Project Structure Overview](#1-project-structure-overview)
2. [Backend Structure (NestJS)](#2-backend-structure-nestjs)
3. [Frontend Structure (Next.js)](#3-frontend-structure-nextjs)
4. [Shared Resources](#4-shared-resources)
5. [Naming Conventions](#5-naming-conventions)
6. [File Organization Best Practices](#6-file-organization-best-practices)
7. [Code Examples](#7-code-examples)

---

## 1. Project Structure Overview

### 1.1 Monorepo vs Polyrepo

**Recommended: Monorepo** (using pnpm workspaces or Nx)

**Advantages:**
- Shared dependencies
- Easier code sharing (types, utils)
- Simplified CI/CD
- Atomic commits across frontend/backend

**Root Structure:**
```
retail-framework/
├── apps/
│   ├── backend/              # NestJS API
│   ├── frontend/             # Next.js app
│   └── admin/                # Admin panel (optional separate app)
├── packages/
│   ├── shared-types/         # Shared TypeScript types
│   ├── ui-components/        # Reusable React components
│   └── utils/                # Shared utilities
├── docs/                     # Documentation
├── scripts/                  # Build/deployment scripts
├── .github/                  # CI/CD workflows
├── docker-compose.yml        # Local development
├── pnpm-workspace.yaml       # Workspace configuration
├── .gitignore
├── .prettierrc
├── .eslintrc.js
└── README.md
```

**Alternative: Separate Repositories**
```
retail-framework-backend/     # Backend repo
retail-framework-frontend/    # Frontend repo
retail-framework-shared/      # Shared package (npm)
```

---

## 2. Backend Structure (NestJS)

### 2.1 Complete Directory Tree

```
apps/backend/
├── src/
│   ├── main.ts                          # Application entry point
│   ├── app.module.ts                    # Root module
│   ├── app.controller.ts                # Health check
│   ├── app.service.ts                   # App-level services
│   │
│   ├── config/                          # Configuration
│   │   ├── app.config.ts                # App configuration
│   │   ├── database.config.ts           # Database configuration
│   │   ├── jwt.config.ts                # JWT configuration
│   │   ├── email.config.ts              # Email configuration
│   │   ├── storage.config.ts            # S3/storage configuration
│   │   └── index.ts                     # Export all configs
│   │
│   ├── common/                          # Shared utilities
│   │   ├── decorators/                  # Custom decorators
│   │   │   ├── current-user.decorator.ts
│   │   │   ├── current-tenant.decorator.ts
│   │   │   ├── roles.decorator.ts
│   │   │   └── public.decorator.ts
│   │   ├── dto/                         # Base DTOs
│   │   │   ├── pagination.dto.ts
│   │   │   └── response.dto.ts
│   │   ├── filters/                     # Exception filters
│   │   │   ├── http-exception.filter.ts
│   │   │   ├── validation-exception.filter.ts
│   │   │   └── all-exceptions.filter.ts
│   │   ├── guards/                      # Auth guards
│   │   │   ├── jwt-auth.guard.ts
│   │   │   ├── roles.guard.ts
│   │   │   └── tenant.guard.ts
│   │   ├── interceptors/                # Request/response interceptors
│   │   │   ├── logging.interceptor.ts
│   │   │   ├── transform.interceptor.ts
│   │   │   ├── timeout.interceptor.ts
│   │   │   └── cache.interceptor.ts
│   │   ├── middleware/                  # Middleware
│   │   │   ├── tenant.middleware.ts
│   │   │   ├── logger.middleware.ts
│   │   │   └── rate-limit.middleware.ts
│   │   ├── pipes/                       # Validation pipes
│   │   │   ├── validation.pipe.ts
│   │   │   └── parse-uuid.pipe.ts
│   │   ├── utils/                       # Utility functions
│   │   │   ├── hash.util.ts
│   │   │   ├── date.util.ts
│   │   │   ├── slug.util.ts
│   │   │   └── file.util.ts
│   │   ├── constants/                   # Constants
│   │   │   ├── roles.constant.ts
│   │   │   ├── errors.constant.ts
│   │   │   └── messages.constant.ts
│   │   └── interfaces/                  # Shared interfaces
│   │       ├── request.interface.ts
│   │       └── response.interface.ts
│   │
│   ├── database/                        # Database
│   │   ├── database.module.ts           # Database module
│   │   ├── database.service.ts          # Database service
│   │   ├── migrations/                  # Prisma/TypeORM migrations
│   │   │   ├── 001_initial_schema.ts
│   │   │   ├── 002_add_tenants.ts
│   │   │   └── ...
│   │   ├── seeds/                       # Database seeds
│   │   │   ├── seed.ts
│   │   │   ├── users.seed.ts
│   │   │   └── tenants.seed.ts
│   │   └── schema.prisma                # Prisma schema (if using Prisma)
│   │
│   ├── modules/                         # Feature modules
│   │   │
│   │   ├── auth/                        # Authentication module
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.service.spec.ts     # Unit tests
│   │   │   ├── dto/
│   │   │   │   ├── register.dto.ts
│   │   │   │   ├── login.dto.ts
│   │   │   │   ├── refresh-token.dto.ts
│   │   │   │   └── reset-password.dto.ts
│   │   │   ├── strategies/
│   │   │   │   ├── jwt.strategy.ts
│   │   │   │   ├── jwt-refresh.strategy.ts
│   │   │   │   └── local.strategy.ts
│   │   │   ├── guards/
│   │   │   │   └── local-auth.guard.ts
│   │   │   └── interfaces/
│   │   │       ├── jwt-payload.interface.ts
│   │   │       └── auth-response.interface.ts
│   │   │
│   │   ├── users/                       # Users module
│   │   │   ├── users.module.ts
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.service.spec.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-user.dto.ts
│   │   │   │   ├── update-user.dto.ts
│   │   │   │   └── change-password.dto.ts
│   │   │   └── entities/
│   │   │       └── user.entity.ts       # Prisma model or TypeORM entity
│   │   │
│   │   ├── tenants/                     # Tenants module
│   │   │   ├── tenants.module.ts
│   │   │   ├── tenants.controller.ts
│   │   │   ├── tenants.service.ts
│   │   │   ├── tenants.service.spec.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-tenant.dto.ts
│   │   │   │   ├── update-tenant.dto.ts
│   │   │   │   └── tenant-settings.dto.ts
│   │   │   ├── entities/
│   │   │   │   └── tenant.entity.ts
│   │   │   └── utils/
│   │   │       ├── schema-creator.util.ts
│   │   │       └── tenant-context.util.ts
│   │   │
│   │   ├── content/                     # Content management
│   │   │   ├── content.module.ts
│   │   │   │
│   │   │   ├── pages/                   # Pages submodule
│   │   │   │   ├── pages.controller.ts
│   │   │   │   ├── pages.service.ts
│   │   │   │   ├── pages.service.spec.ts
│   │   │   │   ├── dto/
│   │   │   │   │   ├── create-page.dto.ts
│   │   │   │   │   ├── update-page.dto.ts
│   │   │   │   │   └── page-content.dto.ts
│   │   │   │   └── entities/
│   │   │   │       └── page.entity.ts
│   │   │   │
│   │   │   ├── settings/                # Settings submodule
│   │   │   │   ├── settings.controller.ts
│   │   │   │   ├── settings.service.ts
│   │   │   │   ├── settings.service.spec.ts
│   │   │   │   ├── dto/
│   │   │   │   │   ├── update-setting.dto.ts
│   │   │   │   │   └── bulk-settings.dto.ts
│   │   │   │   └── entities/
│   │   │   │       └── setting.entity.ts
│   │   │   │
│   │   │   └── media/                   # Media submodule
│   │   │       ├── media.controller.ts
│   │   │       ├── media.service.ts
│   │   │       ├── media.service.spec.ts
│   │   │       ├── dto/
│   │   │       │   ├── upload-media.dto.ts
│   │   │       │   └── media-query.dto.ts
│   │   │       └── entities/
│   │   │           └── media.entity.ts
│   │   │
│   │   ├── enquiries/                   # Enquiries module
│   │   │   ├── enquiries.module.ts
│   │   │   ├── enquiries.controller.ts
│   │   │   ├── enquiries.service.ts
│   │   │   ├── enquiries.service.spec.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-enquiry.dto.ts
│   │   │   │   ├── update-enquiry-status.dto.ts
│   │   │   │   └── enquiry-query.dto.ts
│   │   │   └── entities/
│   │   │       └── enquiry.entity.ts
│   │   │
│   │   ├── products/                    # Products module (optional)
│   │   │   ├── products.module.ts
│   │   │   ├── products.controller.ts
│   │   │   ├── products.service.ts
│   │   │   ├── products.service.spec.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-product.dto.ts
│   │   │   │   ├── update-product.dto.ts
│   │   │   │   ├── product-query.dto.ts
│   │   │   │   └── bulk-import.dto.ts
│   │   │   ├── entities/
│   │   │   │   ├── product.entity.ts
│   │   │   │   └── category.entity.ts
│   │   │   └── services/
│   │   │       ├── products.service.ts
│   │   │       ├── categories.service.ts
│   │   │       └── import.service.ts
│   │   │
│   │   ├── email/                       # Email service
│   │   │   ├── email.module.ts
│   │   │   ├── email.service.ts
│   │   │   ├── email.service.spec.ts
│   │   │   ├── templates/               # Email templates
│   │   │   │   ├── enquiry-notification.hbs
│   │   │   │   ├── enquiry-auto-reply.hbs
│   │   │   │   ├── welcome.hbs
│   │   │   │   └── password-reset.hbs
│   │   │   └── interfaces/
│   │   │       └── email-options.interface.ts
│   │   │
│   │   ├── storage/                     # File storage service
│   │   │   ├── storage.module.ts
│   │   │   ├── storage.service.ts
│   │   │   ├── storage.service.spec.ts
│   │   │   ├── providers/
│   │   │   │   ├── s3.provider.ts
│   │   │   │   └── local.provider.ts
│   │   │   └── interfaces/
│   │   │       └── upload-options.interface.ts
│   │   │
│   │   ├── cache/                       # Cache service
│   │   │   ├── cache.module.ts
│   │   │   ├── cache.service.ts
│   │   │   └── cache.service.spec.ts
│   │   │
│   │   └── analytics/                   # Analytics module
│   │       ├── analytics.module.ts
│   │       ├── analytics.controller.ts
│   │       ├── analytics.service.ts
│   │       └── analytics.service.spec.ts
│   │
│   └── shared/                          # Shared module (rarely used in NestJS)
│       └── shared.module.ts
│
├── test/                                # E2E tests
│   ├── app.e2e-spec.ts
│   ├── auth.e2e-spec.ts
│   ├── tenants.e2e-spec.ts
│   ├── pages.e2e-spec.ts
│   └── jest-e2e.json
│
├── uploads/                             # Local file uploads (dev only)
│
├── .env                                 # Environment variables
├── .env.example                         # Environment template
├── .gitignore
├── .prettierrc
├── .eslintrc.js
├── nest-cli.json                        # NestJS CLI config
├── tsconfig.json                        # TypeScript config
├── tsconfig.build.json                  # Build config
├── package.json
├── pnpm-lock.yaml
└── README.md
```

### 2.2 Module Structure Explanation

Each NestJS module follows this structure:

```
module-name/
├── module-name.module.ts        # Module definition (imports, providers, exports)
├── module-name.controller.ts    # HTTP endpoints
├── module-name.service.ts       # Business logic
├── module-name.service.spec.ts  # Unit tests
├── dto/                         # Data transfer objects
│   ├── create-*.dto.ts
│   ├── update-*.dto.ts
│   └── query-*.dto.ts
├── entities/                    # Database models
│   └── *.entity.ts
├── interfaces/                  # TypeScript interfaces
│   └── *.interface.ts
├── guards/                      # Module-specific guards
├── decorators/                  # Module-specific decorators
└── utils/                       # Module-specific utilities
```

### 2.3 Key File Templates

#### Module Template (`*.module.ts`)
```typescript
import { Module } from '@nestjs/common';
import { ModuleNameController } from './module-name.controller';
import { ModuleNameService } from './module-name.service';

@Module({
  imports: [],              // Other modules this depends on
  controllers: [ModuleNameController],
  providers: [ModuleNameService],
  exports: [ModuleNameService],  // Export if used by other modules
})
export class ModuleNameModule {}
```

#### Controller Template (`*.controller.ts`)
```typescript
import { Controller, Get, Post, Body, Param, UseGuards } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse } from '@nestjs/swagger';
import { JwtAuthGuard } from '@/common/guards/jwt-auth.guard';
import { RolesGuard } from '@/common/guards/roles.guard';
import { Roles } from '@/common/decorators/roles.decorator';
import { ModuleNameService } from './module-name.service';
import { CreateDto } from './dto/create.dto';

@ApiTags('module-name')
@Controller('api/v1/module-name')
@UseGuards(JwtAuthGuard, RolesGuard)
export class ModuleNameController {
  constructor(private readonly moduleNameService: ModuleNameService) {}

  @Get()
  @Roles('admin')
  @ApiOperation({ summary: 'List all items' })
  @ApiResponse({ status: 200, description: 'Success' })
  async findAll() {
    return this.moduleNameService.findAll();
  }

  @Post()
  @Roles('admin')
  @ApiOperation({ summary: 'Create new item' })
  async create(@Body() createDto: CreateDto) {
    return this.moduleNameService.create(createDto);
  }
}
```

#### Service Template (`*.service.ts`)
```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { PrismaService } from '@/database/prisma.service';
import { CreateDto } from './dto/create.dto';

@Injectable()
export class ModuleNameService {
  constructor(private prisma: PrismaService) {}

  async findAll() {
    return this.prisma.modelName.findMany();
  }

  async findOne(id: string) {
    const item = await this.prisma.modelName.findUnique({
      where: { id },
    });
    
    if (!item) {
      throw new NotFoundException(`Item with ID ${id} not found`);
    }
    
    return item;
  }

  async create(createDto: CreateDto) {
    return this.prisma.modelName.create({
      data: createDto,
    });
  }
}
```

#### DTO Template (`dto/*.dto.ts`)
```typescript
import { IsString, IsEmail, IsOptional, MinLength } from 'class-validator';
import { ApiProperty } from '@nestjs/swagger';

export class CreateDto {
  @ApiProperty({ example: 'John Doe' })
  @IsString()
  @MinLength(2)
  name: string;

  @ApiProperty({ example: 'john@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty({ required: false })
  @IsOptional()
  @IsString()
  description?: string;
}
```

---

## 3. Frontend Structure (Next.js)

### 3.1 Complete Directory Tree

```
apps/frontend/
├── public/                              # Static assets
│   ├── images/
│   │   ├── logo.svg
│   │   ├── placeholder.png
│   │   └── icons/
│   ├── fonts/
│   │   └── custom-font.woff2
│   ├── favicon.ico
│   ├── manifest.json
│   └── robots.txt
│
├── src/
│   ├── app/                             # Next.js 14 app directory
│   │   ├── layout.tsx                   # Root layout
│   │   ├── page.tsx                     # Home page
│   │   ├── loading.tsx                  # Loading UI
│   │   ├── error.tsx                    # Error UI
│   │   ├── not-found.tsx                # 404 page
│   │   │
│   │   ├── (public)/                    # Public routes group
│   │   │   ├── layout.tsx               # Public layout
│   │   │   ├── about/
│   │   │   │   └── page.tsx
│   │   │   ├── contact/
│   │   │   │   └── page.tsx
│   │   │   └── products/
│   │   │       ├── page.tsx             # Products list
│   │   │       └── [slug]/
│   │   │           └── page.tsx         # Product detail
│   │   │
│   │   ├── (admin)/                     # Admin routes group
│   │   │   ├── layout.tsx               # Admin layout
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── dashboard/
│   │   │       ├── page.tsx             # Dashboard home
│   │   │       ├── pages/
│   │   │       │   ├── page.tsx         # Pages list
│   │   │       │   ├── new/
│   │   │       │   │   └── page.tsx
│   │   │       │   └── [id]/
│   │   │       │       ├── page.tsx     # Edit page
│   │   │       │       └── preview/
│   │   │       │           └── page.tsx
│   │   │       ├── media/
│   │   │       │   └── page.tsx
│   │   │       ├── enquiries/
│   │   │       │   ├── page.tsx
│   │   │       │   └── [id]/
│   │   │       │       └── page.tsx
│   │   │       ├── products/
│   │   │       │   ├── page.tsx
│   │   │       │   ├── new/
│   │   │       │   │   └── page.tsx
│   │   │       │   └── [id]/
│   │   │       │       └── page.tsx
│   │   │       ├── settings/
│   │   │       │   ├── page.tsx
│   │   │       │   ├── theme/
│   │   │       │   │   └── page.tsx
│   │   │       │   └── users/
│   │   │       │       └── page.tsx
│   │   │       └── analytics/
│   │   │           └── page.tsx
│   │   │
│   │   └── api/                         # API routes (if needed)
│   │       └── hello/
│   │           └── route.ts
│   │
│   ├── components/                      # React components
│   │   ├── common/                      # Common/reusable components
│   │   │   ├── Button/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Button.test.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Input/
│   │   │   │   ├── Input.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Card/
│   │   │   ├── Modal/
│   │   │   ├── Spinner/
│   │   │   ├── Alert/
│   │   │   └── index.ts                 # Barrel export
│   │   │
│   │   ├── layout/                      # Layout components
│   │   │   ├── Header/
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Header.module.css    # CSS module (if not using Tailwind)
│   │   │   │   └── index.ts
│   │   │   ├── Footer/
│   │   │   │   ├── Footer.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Navigation/
│   │   │   │   ├── Navigation.tsx
│   │   │   │   ├── MobileMenu.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Sidebar/
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── SidebarItem.tsx
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── sections/                    # Page sections
│   │   │   ├── Hero/
│   │   │   │   ├── Hero.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Features/
│   │   │   │   ├── Features.tsx
│   │   │   │   ├── FeatureCard.tsx
│   │   │   │   └── index.ts
│   │   │   ├── AboutUs/
│   │   │   ├── Team/
│   │   │   ├── ContactInfo/
│   │   │   └── index.ts
│   │   │
│   │   ├── forms/                       # Form components
│   │   │   ├── ContactForm/
│   │   │   │   ├── ContactForm.tsx
│   │   │   │   ├── schema.ts            # Zod validation
│   │   │   │   └── index.ts
│   │   │   ├── LoginForm/
│   │   │   ├── ProductForm/
│   │   │   └── index.ts
│   │   │
│   │   ├── admin/                       # Admin-specific components
│   │   │   ├── Dashboard/
│   │   │   │   ├── StatsCard.tsx
│   │   │   │   ├── RecentActivity.tsx
│   │   │   │   └── index.ts
│   │   │   ├── PageEditor/
│   │   │   │   ├── PageEditor.tsx
│   │   │   │   ├── EditorToolbar.tsx
│   │   │   │   └── index.ts
│   │   │   ├── MediaLibrary/
│   │   │   │   ├── MediaLibrary.tsx
│   │   │   │   ├── MediaGrid.tsx
│   │   │   │   ├── MediaUpload.tsx
│   │   │   │   └── index.ts
│   │   │   ├── EnquiryList/
│   │   │   ├── SettingsEditor/
│   │   │   └── index.ts
│   │   │
│   │   └── ui/                          # shadcn/ui components (if using)
│   │       ├── button.tsx
│   │       ├── input.tsx
│   │       ├── card.tsx
│   │       └── ...
│   │
│   ├── lib/                             # Library code
│   │   ├── api/                         # API client
│   │   │   ├── client.ts                # Axios instance
│   │   │   ├── endpoints.ts             # API endpoints
│   │   │   ├── auth.api.ts              # Auth API calls
│   │   │   ├── pages.api.ts             # Pages API calls
│   │   │   ├── products.api.ts
│   │   │   ├── enquiries.api.ts
│   │   │   └── index.ts
│   │   ├── utils/                       # Utility functions
│   │   │   ├── format.ts                # Formatting utilities
│   │   │   ├── validation.ts            # Validation helpers
│   │   │   ├── date.ts                  # Date utilities
│   │   │   └── index.ts
│   │   ├── constants/                   # Constants
│   │   │   ├── routes.ts
│   │   │   ├── config.ts
│   │   │   └── index.ts
│   │   └── theme/                       # Theme configuration
│   │       ├── colors.ts
│   │       ├── theme.ts
│   │       └── index.ts
│   │
│   ├── hooks/                           # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useTenant.ts
│   │   ├── useSettings.ts
│   │   ├── useDebounce.ts
│   │   ├── useLocalStorage.ts
│   │   ├── useMediaQuery.ts
│   │   └── index.ts
│   │
│   ├── context/                         # React contexts
│   │   ├── AuthContext.tsx
│   │   ├── TenantContext.tsx
│   │   ├── ThemeContext.tsx
│   │   ├── SettingsContext.tsx
│   │   └── index.ts
│   │
│   ├── store/                           # State management (Zustand)
│   │   ├── authStore.ts
│   │   ├── settingsStore.ts
│   │   ├── uiStore.ts
│   │   └── index.ts
│   │
│   ├── types/                           # TypeScript types
│   │   ├── api.types.ts
│   │   ├── user.types.ts
│   │   ├── tenant.types.ts
│   │   ├── page.types.ts
│   │   ├── product.types.ts
│   │   ├── enquiry.types.ts
│   │   └── index.ts
│   │
│   ├── styles/                          # Global styles
│   │   ├── globals.css                  # Global CSS
│   │   ├── tailwind.css                 # Tailwind imports
│   │   └── variables.css                # CSS variables
│   │
│   └── middleware.ts                    # Next.js middleware
│
├── .env.local                           # Local environment variables
├── .env.example                         # Environment template
├── .gitignore
├── .prettierrc
├── .eslintrc.json
├── next.config.js                       # Next.js configuration
├── tailwind.config.ts                   # Tailwind configuration
├── postcss.config.js                    # PostCSS configuration
├── tsconfig.json                        # TypeScript configuration
├── package.json
├── pnpm-lock.yaml
└── README.md
```

### 3.2 Component Structure

Each component follows this structure:

```
ComponentName/
├── ComponentName.tsx          # Component implementation
├── ComponentName.test.tsx     # Unit tests
├── ComponentName.stories.tsx  # Storybook stories (optional)
├── ComponentName.module.css   # CSS module (if not using Tailwind)
├── types.ts                   # Component-specific types
└── index.ts                   # Barrel export
```

### 3.3 Key File Templates

#### Page Template (`app/*/page.tsx`)
```typescript
import { Metadata } from 'next';
import { Hero } from '@/components/sections/Hero';

export const metadata: Metadata = {
  title: 'Page Title',
  description: 'Page description',
};

export default async function Page() {
  // Fetch data on server if needed
  const data = await fetchData();

  return (
    <div className="container mx-auto">
      <Hero {...data} />
      {/* More sections */}
    </div>
  );
}
```

#### Component Template
```typescript
// components/common/Button/Button.tsx
import { ButtonHTMLAttributes, forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'outline';
  size?: 'sm' | 'md' | 'lg';
  isLoading?: boolean;
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant = 'primary', size = 'md', isLoading, children, ...props }, ref) => {
    return (
      <button
        ref={ref}
        className={cn(
          'rounded-md font-medium transition-colors',
          {
            'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
            'bg-gray-200 text-gray-900 hover:bg-gray-300': variant === 'secondary',
            'border border-gray-300 bg-transparent hover:bg-gray-50': variant === 'outline',
            'px-3 py-1.5 text-sm': size === 'sm',
            'px-4 py-2 text-base': size === 'md',
            'px-6 py-3 text-lg': size === 'lg',
            'opacity-50 cursor-not-allowed': isLoading,
          },
          className
        )}
        disabled={isLoading}
        {...props}
      >
        {isLoading ? 'Loading...' : children}
      </button>
    );
  }
);

Button.displayName = 'Button';
```

#### API Client Template
```typescript
// lib/api/client.ts
import axios from 'axios';

const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor
apiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('accessToken');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor
apiClient.interceptors.response.use(
  (response) => response.data,
  async (error) => {
    const originalRequest = error.config;

    // Handle 401 and refresh token
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      try {
        const refreshToken = localStorage.getItem('refreshToken');
        const { accessToken } = await refreshAccessToken(refreshToken);
        localStorage.setItem('accessToken', accessToken);
        originalRequest.headers.Authorization = `Bearer ${accessToken}`;
        return apiClient(originalRequest);
      } catch (refreshError) {
        // Redirect to login
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);

export default apiClient;
```

#### Custom Hook Template
```typescript
// hooks/useAuth.ts
import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { authApi } from '@/lib/api';
import type { User } from '@/types';

export function useAuth() {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const router = useRouter();

  useEffect(() => {
    checkAuth();
  }, []);

  const checkAuth = async () => {
    try {
      const user = await authApi.me();
      setUser(user);
    } catch (error) {
      setUser(null);
    } finally {
      setIsLoading(false);
    }
  };

  const login = async (email: string, password: string) => {
    const { user, accessToken, refreshToken } = await authApi.login(email, password);
    localStorage.setItem('accessToken', accessToken);
    localStorage.setItem('refreshToken', refreshToken);
    setUser(user);
    router.push('/dashboard');
  };

  const logout = async () => {
    await authApi.logout();
    localStorage.removeItem('accessToken');
    localStorage.removeItem('refreshToken');
    setUser(null);
    router.push('/login');
  };

  return { user, isLoading, login, logout };
}
```

---

## 4. Shared Resources

### 4.1 Shared Types Package

```
packages/shared-types/
├── src/
│   ├── api/
│   │   ├── request.types.ts
│   │   ├── response.types.ts
│   │   └── index.ts
│   ├── entities/
│   │   ├── user.types.ts
│   │   ├── tenant.types.ts
│   │   ├── page.types.ts
│   │   ├── product.types.ts
│   │   └── index.ts
│   ├── dtos/
│   │   └── index.ts
│   └── index.ts
├── package.json
└── tsconfig.json
```

---

## 5. Naming Conventions

### 5.1 General Rules

**Files:**
- **Components:** PascalCase (`Button.tsx`, `UserProfile.tsx`)
- **Utilities:** camelCase (`formatDate.ts`, `apiClient.ts`)
- **Types:** camelCase with .types (`user.types.ts`)
- **Constants:** camelCase with .constant (`routes.constant.ts`)
- **Tests:** Same as file with .test or .spec (`Button.test.tsx`)

**Folders:**
- **Feature modules:** kebab-case (`user-profile/`, `product-catalog/`)
- **Component folders:** PascalCase (`Button/`, `UserCard/`)

**Code:**
- **Variables:** camelCase (`userName`, `isLoading`)
- **Constants:** UPPER_SNAKE_CASE (`API_URL`, `MAX_FILE_SIZE`)
- **Functions:** camelCase (`fetchUser`, `calculateTotal`)
- **Classes:** PascalCase (`UserService`, `ProductController`)
- **Interfaces:** PascalCase with `I` prefix (optional) (`User` or `IUser`)
- **Types:** PascalCase (`UserType`, `ApiResponse`)
- **Enums:** PascalCase (`Role`, `OrderStatus`)

### 5.2 Backend Naming

**NestJS:**
```
auth.module.ts         # Module
auth.controller.ts     # Controller
auth.service.ts        # Service
auth.service.spec.ts   # Test
login.dto.ts           # DTO
user.entity.ts         # Entity
jwt-auth.guard.ts      # Guard
current-user.decorator.ts  # Decorator
```

### 5.3 Frontend Naming

**Next.js/React:**
```
page.tsx               # Page component
layout.tsx             # Layout component
Button.tsx             # Component
Button.test.tsx        # Test
useAuth.ts             # Hook
AuthContext.tsx        # Context
authStore.ts           # Store
user.types.ts          # Types
```

---

## 6. File Organization Best Practices

### 6.1 Import Order

Standard import order:
```typescript
// 1. External libraries
import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';

// 2. Internal modules (absolute imports)
import { Button } from '@/components/common/Button';
import { useAuth } from '@/hooks/useAuth';
import { authApi } from '@/lib/api';

// 3. Types
import type { User } from '@/types';

// 4. Styles
import styles from './Component.module.css';

// 5. Relative imports (if necessary)
import { helper } from './utils';
```

### 6.2 Barrel Exports

Use index.ts files to export multiple items:

```typescript
// components/common/index.ts
export { Button } from './Button';
export { Input } from './Input';
export { Card } from './Card';

// Usage:
import { Button, Input, Card } from '@/components/common';
```

### 6.3 Path Aliases

Configure path aliases in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/hooks/*": ["./src/hooks/*"],
      "@/types/*": ["./src/types/*"]
    }
  }
}
```

---

## 7. Code Examples

### 7.1 Backend Module Example

Complete auth module structure:

```
backend/src/modules/auth/
├── auth.module.ts
├── auth.controller.ts
├── auth.service.ts
├── auth.service.spec.ts
├── dto/
│   ├── login.dto.ts
│   ├── register.dto.ts
│   └── refresh-token.dto.ts
├── strategies/
│   ├── jwt.strategy.ts
│   └── local.strategy.ts
├── guards/
│   └── local-auth.guard.ts
└── interfaces/
    └── jwt-payload.interface.ts
```

### 7.2 Frontend Feature Example

Complete products feature structure:

```
frontend/src/
├── app/
│   └── (public)/
│       └── products/
│           ├── page.tsx           # List page
│           └── [slug]/
│               └── page.tsx       # Detail page
├── components/
│   └── products/
│       ├── ProductCard.tsx
│       ├── ProductGrid.tsx
│       ├── ProductFilter.tsx
│       └── index.ts
├── lib/
│   └── api/
│       └── products.api.ts
└── types/
    └── product.types.ts
```

---

**END OF CODE STRUCTURE DOCUMENT**

*Follow these conventions for consistent, maintainable code across the project.*
