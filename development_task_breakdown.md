# Development Task Breakdown
## Multi-Tenant Retail Website Framework - MVP

**Version:** 1.0  
**Date:** February 9, 2026

---

## Table of Contents
1. [Epic Overview](#1-epic-overview)
2. [User Stories](#2-user-stories)
3. [Development Phases](#3-development-phases)
4. [Task Breakdown by Module](#4-task-breakdown-by-module)
5. [Task Dependencies](#5-task-dependencies)
6. [Estimation Guide](#6-estimation-guide)

---

## 1. Epic Overview

### 1.1 MVP Epics

| Epic ID | Epic Name | Description | Priority | Stories |
|---------|-----------|-------------|----------|---------|
| E1 | Project Setup & Infrastructure | Initialize project, setup dev environment, CI/CD | P0 | 8 |
| E2 | Authentication & Multi-tenancy | User auth, tenant management, RBAC | P0 | 12 |
| E3 | Content Management System | Pages, media, settings management | P0 | 15 |
| E4 | Contact & Enquiries | Contact form, email notifications, enquiry management | P0 | 10 |
| E5 | Frontend Public Pages | Home, About, Contact pages with responsive design | P0 | 12 |
| E6 | Admin Dashboard | Admin panel for content and tenant management | P1 | 14 |
| E7 | Testing & QA | Unit, integration, E2E tests | P1 | 8 |
| E8 | Deployment & DevOps | Production deployment, monitoring setup | P1 | 6 |
| **E9** | **Product Listings (Optional)** | Product catalog and management | **P2** | **18** |

**Total MVP Stories (excluding optional products):** 85  
**With Products:** 103

---

## 2. User Stories

### Epic E1: Project Setup & Infrastructure

#### E1-S1: Initialize Backend Project
**As a** developer  
**I want to** set up the backend project structure  
**So that** I can start development with proper configuration

**Acceptance Criteria:**
- [ ] NestJS project initialized with TypeScript
- [ ] Project structure follows modular architecture
- [ ] ESLint and Prettier configured
- [ ] Git repository initialized with .gitignore
- [ ] Environment variable template created (.env.example)
- [ ] README with setup instructions

**Tasks:**
- Install NestJS CLI
- Generate new project
- Configure tsconfig.json
- Setup linting rules
- Create module structure
- Document setup process

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** None

---

#### E1-S2: Initialize Frontend Project
**As a** developer  
**I want to** set up the frontend project structure  
**So that** I can build the UI with best practices

**Acceptance Criteria:**
- [ ] Next.js 14 project initialized with TypeScript
- [ ] Tailwind CSS configured
- [ ] App router structure created
- [ ] ESLint and Prettier configured
- [ ] Basic layout components created
- [ ] Environment variables setup

**Tasks:**
- Create Next.js app with TypeScript
- Install and configure Tailwind CSS
- Setup app directory structure
- Configure next.config.js
- Create root layout
- Setup fonts and global styles

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** None

---

#### E1-S3: Database Setup
**As a** developer  
**I want to** set up PostgreSQL database  
**So that** I can store application data

**Acceptance Criteria:**
- [ ] PostgreSQL installed locally
- [ ] Database created
- [ ] Prisma/TypeORM configured
- [ ] Initial migration created
- [ ] Seed data script created
- [ ] Connection verified

**Tasks:**
- Install PostgreSQL
- Create database
- Install Prisma/TypeORM
- Configure database connection
- Create initial schema
- Write seed script
- Test connection

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E1-S1

---

#### E1-S4: Redis Cache Setup
**As a** developer  
**I want to** configure Redis caching  
**So that** I can improve application performance

**Acceptance Criteria:**
- [ ] Redis installed locally
- [ ] Redis client configured in backend
- [ ] Cache service module created
- [ ] Cache wrapper utilities created
- [ ] Connection verified

**Tasks:**
- Install Redis
- Install Redis client package
- Create cache module
- Implement cache service
- Add cache helpers
- Write tests for cache service

**Estimation:** 4 hours  
**Priority:** P1  
**Dependencies:** E1-S1

---

#### E1-S5: Docker Configuration
**As a** developer  
**I want to** containerize the application  
**So that** deployment is consistent across environments

**Acceptance Criteria:**
- [ ] Dockerfile for frontend created
- [ ] Dockerfile for backend created
- [ ] docker-compose.yml for local development
- [ ] .dockerignore files created
- [ ] Containers build successfully
- [ ] Application runs in containers

**Tasks:**
- Write frontend Dockerfile
- Write backend Dockerfile
- Create docker-compose.yml
- Configure environment variables
- Test container builds
- Document Docker usage

**Estimation:** 6 hours  
**Priority:** P1  
**Dependencies:** E1-S1, E1-S2

---

#### E1-S6: CI/CD Pipeline Setup
**As a** developer  
**I want to** automate testing and deployment  
**So that** code quality is maintained

**Acceptance Criteria:**
- [ ] GitHub Actions workflow created
- [ ] Automated tests run on PR
- [ ] Linting runs on PR
- [ ] Build verification on merge
- [ ] Environment secrets configured

**Tasks:**
- Create GitHub Actions workflow
- Configure test job
- Configure lint job
- Configure build job
- Setup branch protection
- Add status badges

**Estimation:** 4 hours  
**Priority:** P1  
**Dependencies:** E1-S1, E1-S2

---

#### E1-S7: Development Environment Documentation
**As a** developer  
**I want to** comprehensive setup documentation  
**So that** new team members can onboard quickly

**Acceptance Criteria:**
- [ ] README with prerequisites
- [ ] Step-by-step setup guide
- [ ] Troubleshooting section
- [ ] Architecture overview
- [ ] Contributing guidelines

**Tasks:**
- Write README.md
- Create CONTRIBUTING.md
- Document environment setup
- Add architecture diagram
- Document common issues
- Create code of conduct

**Estimation:** 3 hours  
**Priority:** P1  
**Dependencies:** E1-S1 through E1-S6

---

#### E1-S8: API Documentation Setup
**As a** developer  
**I want to** auto-generated API documentation  
**So that** frontend developers know how to use the API

**Acceptance Criteria:**
- [ ] Swagger/OpenAPI configured
- [ ] API endpoints documented
- [ ] Request/response schemas defined
- [ ] Authentication documented
- [ ] Swagger UI accessible

**Tasks:**
- Install Swagger module
- Configure Swagger
- Add decorators to controllers
- Define DTOs with decorators
- Test Swagger UI
- Document API versioning

**Estimation:** 4 hours  
**Priority:** P1  
**Dependencies:** E1-S1

---

### Epic E2: Authentication & Multi-tenancy

#### E2-S1: User Entity & Database Schema
**As a** developer  
**I want to** create user database schema  
**So that** I can store user credentials securely

**Acceptance Criteria:**
- [ ] Users table created with proper fields
- [ ] Indexes added for performance
- [ ] Password hashing implemented
- [ ] Migration created
- [ ] Model/Entity created

**Tasks:**
- Design user schema
- Create migration
- Create User entity
- Add indexes
- Test migration
- Create seed users

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E1-S3

---

#### E2-S2: Tenant Entity & Database Schema
**As a** developer  
**I want to** create tenant database schema  
**So that** I can support multi-tenancy

**Acceptance Criteria:**
- [ ] Tenants table created
- [ ] Tenant-user relationship defined
- [ ] Schema creation function implemented
- [ ] Migration created
- [ ] Model/Entity created

**Tasks:**
- Design tenant schema
- Create migration
- Create Tenant entity
- Implement schema creation
- Add indexes
- Test tenant creation

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E1-S3

---

#### E2-S3: JWT Authentication Service
**As a** developer  
**I want to** implement JWT authentication  
**So that** users can securely access the system

**Acceptance Criteria:**
- [ ] JWT strategy implemented
- [ ] Access token generation working
- [ ] Refresh token generation working
- [ ] Token verification working
- [ ] Passport.js configured

**Tasks:**
- Install Passport and JWT packages
- Create auth module
- Implement JWT strategy
- Create token service
- Add token validation
- Write unit tests

**Estimation:** 8 hours  
**Priority:** P0  
**Dependencies:** E2-S1

---

#### E2-S4: User Registration
**As a** user  
**I want to** register an account  
**So that** I can access the admin panel

**Acceptance Criteria:**
- [ ] Registration endpoint created
- [ ] Email validation implemented
- [ ] Password strength validation
- [ ] Duplicate email check
- [ ] User created in database
- [ ] Welcome email sent (optional for MVP)

**Tasks:**
- Create registration DTO
- Implement validation
- Create registration controller
- Hash password with bcrypt
- Save user to database
- Return success response
- Write tests

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E2-S1, E2-S3

---

#### E2-S5: User Login
**As a** user  
**I want to** log in to my account  
**So that** I can access protected resources

**Acceptance Criteria:**
- [ ] Login endpoint created
- [ ] Credentials validated
- [ ] Tokens generated
- [ ] Refresh token stored
- [ ] User info returned
- [ ] Login tracked

**Tasks:**
- Create login DTO
- Implement login controller
- Validate credentials
- Generate tokens
- Store refresh token
- Return user data
- Write tests

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E2-S3

---

#### E2-S6: Token Refresh
**As a** user  
**I want to** refresh my access token  
**So that** I can stay logged in without re-entering credentials

**Acceptance Criteria:**
- [ ] Refresh endpoint created
- [ ] Refresh token validated
- [ ] New access token generated
- [ ] Old refresh token invalidated (optional)
- [ ] Proper error handling

**Tasks:**
- Create refresh DTO
- Implement refresh controller
- Validate refresh token
- Generate new access token
- Handle expired tokens
- Write tests

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E2-S5

---

#### E2-S7: Logout
**As a** user  
**I want to** log out of my account  
**So that** my session is properly terminated

**Acceptance Criteria:**
- [ ] Logout endpoint created
- [ ] Refresh token invalidated
- [ ] Proper response returned

**Tasks:**
- Create logout controller
- Invalidate refresh token
- Clear user session
- Return success response
- Write tests

**Estimation:** 2 hours  
**Priority:** P0  
**Dependencies:** E2-S5

---

#### E2-S8: Password Reset (Email-based)
**As a** user  
**I want to** reset my password if I forget it  
**So that** I can regain access to my account

**Acceptance Criteria:**
- [ ] Forgot password endpoint
- [ ] Reset token generation
- [ ] Email with reset link sent
- [ ] Reset password endpoint
- [ ] Token validation
- [ ] Password updated

**Tasks:**
- Create forgot password DTO
- Generate reset token
- Send reset email
- Create reset password DTO
- Validate reset token
- Update password
- Write tests

**Estimation:** 6 hours  
**Priority:** P1  
**Dependencies:** E2-S5, E4-S1 (Email service)

---

#### E2-S9: Multi-tenant Middleware
**As a** developer  
**I want to** identify tenant from request  
**So that** data is properly isolated

**Acceptance Criteria:**
- [ ] Middleware extracts tenant from subdomain/domain
- [ ] Tenant loaded and attached to request
- [ ] 404 returned for invalid tenant
- [ ] Database context set to tenant schema

**Tasks:**
- Create tenant middleware
- Extract tenant identifier
- Load tenant from database
- Set database schema
- Handle missing tenant
- Write tests

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E2-S2

---

#### E2-S10: Role-Based Access Control (RBAC)
**As a** developer  
**I want to** implement role-based permissions  
**So that** users only access authorized resources

**Acceptance Criteria:**
- [ ] Roles defined (super_admin, tenant_admin, editor)
- [ ] RBAC guard created
- [ ] Decorators for role checking
- [ ] Proper error responses
- [ ] Tests for all roles

**Tasks:**
- Define role enum
- Create RBAC guard
- Create role decorator
- Apply to controllers
- Handle unauthorized access
- Write tests

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E2-S3

---

#### E2-S11: Tenant Creation (Super Admin)
**As a** super admin  
**I want to** create new tenant accounts  
**So that** new customers can be onboarded

**Acceptance Criteria:**
- [ ] Tenant creation endpoint
- [ ] Slug validation (unique, URL-safe)
- [ ] Tenant schema created
- [ ] Default admin user created
- [ ] Default settings initialized
- [ ] Welcome email sent

**Tasks:**
- Create tenant DTO
- Implement validation
- Create tenant controller
- Generate tenant schema
- Seed default data
- Send welcome email
- Write tests

**Estimation:** 8 hours  
**Priority:** P0  
**Dependencies:** E2-S2, E2-S9

---

#### E2-S12: User Profile Management
**As a** user  
**I want to** view and update my profile  
**So that** my information is up to date

**Acceptance Criteria:**
- [ ] Get profile endpoint
- [ ] Update profile endpoint
- [ ] Email change validation
- [ ] Password change with old password verification
- [ ] Profile data returned

**Tasks:**
- Create profile controller
- Implement get profile
- Create update DTO
- Validate changes
- Update database
- Write tests

**Estimation:** 4 hours  
**Priority:** P1  
**Dependencies:** E2-S5

---

### Epic E3: Content Management System

#### E3-S1: Pages Database Schema
**As a** developer  
**I want to** create pages table  
**So that** content can be stored

**Acceptance Criteria:**
- [ ] Pages table created in tenant schema
- [ ] JSONB field for flexible content
- [ ] Indexes for performance
- [ ] Migration created
- [ ] Model/Entity created

**Tasks:**
- Design pages schema
- Create migration template
- Create Page entity
- Add indexes
- Test migration

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E2-S2

---

#### E3-S2: Settings Database Schema
**As a** developer  
**I want to** create settings table  
**So that** tenant configurations can be stored

**Acceptance Criteria:**
- [ ] Settings table created
- [ ] Key-value structure
- [ ] Categories for grouping
- [ ] Model/Entity created

**Tasks:**
- Design settings schema
- Create migration
- Create Setting entity
- Seed default settings
- Test queries

**Estimation:** 3 hours  
**Priority:** P0  
**Dependencies:** E2-S2

---

#### E3-S3: Media/Upload Database Schema
**As a** developer  
**I want to** create media table  
**So that** uploaded files can be tracked

**Acceptance Criteria:**
- [ ] Media table created
- [ ] Fields for file metadata
- [ ] User relationship
- [ ] Migration created
- [ ] Model/Entity created

**Tasks:**
- Design media schema
- Create migration
- Create Media entity
- Add indexes
- Test migration

**Estimation:** 3 hours  
**Priority:** P0  
**Dependencies:** E2-S1, E2-S2

---

#### E3-S4: Get Page Content API
**As a** frontend  
**I want to** fetch page content  
**So that** I can display it to users

**Acceptance Criteria:**
- [ ] GET /api/v1/pages/:slug endpoint
- [ ] Returns page with content
- [ ] Tenant-scoped query
- [ ] 404 for missing pages
- [ ] Cache response

**Tasks:**
- Create page controller
- Implement get by slug
- Add caching
- Handle errors
- Write tests

**Estimation:** 3 hours  
**Priority:** P0  
**Dependencies:** E3-S1, E2-S9

---

#### E3-S5: Create/Update Page API (Admin)
**As a** admin  
**I want to** create and update pages  
**So that** I can manage content

**Acceptance Criteria:**
- [ ] POST /api/v1/pages endpoint
- [ ] PATCH /api/v1/pages/:id endpoint
- [ ] Content validation
- [ ] Only admins can access
- [ ] Cache invalidation

**Tasks:**
- Create page DTO
- Implement create endpoint
- Implement update endpoint
- Add validation
- Add RBAC guard
- Invalidate cache
- Write tests

**Estimation:** 5 hours  
**Priority:** P0  
**Dependencies:** E3-S1, E2-S10

---

#### E3-S6: Delete Page API (Admin)
**As a** admin  
**I want to** delete pages  
**So that** I can remove outdated content

**Acceptance Criteria:**
- [ ] DELETE /api/v1/pages/:id endpoint
- [ ] Soft delete or permanent
- [ ] Only admins can access
- [ ] Cache invalidation

**Tasks:**
- Implement delete endpoint
- Add RBAC guard
- Invalidate cache
- Handle foreign keys
- Write tests

**Estimation:** 2 hours  
**Priority:** P1  
**Dependencies:** E3-S5

---

#### E3-S7: List All Pages API (Admin)
**As a** admin  
**I want to** view all pages  
**So that** I can manage them

**Acceptance Criteria:**
- [ ] GET /api/v1/pages endpoint
- [ ] Pagination support
- [ ] Filter by page type
- [ ] Sort by updated date
- [ ] Only admins can access

**Tasks:**
- Implement list endpoint
- Add pagination
- Add filters
- Add sorting
- Add RBAC guard
- Write tests

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E3-S1, E2-S10

---

#### E3-S8: Get Settings API
**As a** frontend  
**I want to** fetch site settings  
**So that** I can apply theme and configuration

**Acceptance Criteria:**
- [ ] GET /api/v1/settings endpoint
- [ ] Returns all settings or by category
- [ ] Tenant-scoped
- [ ] Cached response

**Tasks:**
- Create settings controller
- Implement get endpoint
- Add caching
- Group by category
- Write tests

**Estimation:** 3 hours  
**Priority:** P0  
**Dependencies:** E3-S2

---

#### E3-S9: Update Settings API (Admin)
**As a** admin  
**I want to** update site settings  
**So that** I can configure my site

**Acceptance Criteria:**
- [ ] PATCH /api/v1/settings/:key endpoint
- [ ] Validation for setting values
- [ ] Only admins can access
- [ ] Cache invalidation

**Tasks:**
- Create settings DTO
- Implement update endpoint
- Add validation
- Add RBAC guard
- Invalidate cache
- Write tests

**Estimation:** 3 hours  
**Priority:** P0  
**Dependencies:** E3-S2, E2-S10

---

#### E3-S10: File Upload Service
**As a** developer  
**I want to** implement file upload  
**So that** images can be uploaded

**Acceptance Criteria:**
- [ ] Multer configured
- [ ] File type validation (images only)
- [ ] File size limit (5MB)
- [ ] Files stored in S3 or local
- [ ] URL returned

**Tasks:**
- Install Multer
- Configure storage
- Add file validation
- Implement upload service
- Generate URLs
- Write tests

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E1-S1

---

#### E3-S11: Image Processing Service
**As a** developer  
**I want to** process uploaded images  
**So that** they are optimized

**Acceptance Criteria:**
- [ ] Sharp library integrated
- [ ] Images resized
- [ ] Thumbnails generated
- [ ] Format conversion (WebP)
- [ ] Compression applied

**Tasks:**
- Install Sharp
- Create image service
- Implement resize
- Generate thumbnails
- Convert formats
- Write tests

**Estimation:** 5 hours  
**Priority:** P1  
**Dependencies:** E3-S10

---

#### E3-S12: Upload Media API (Admin)
**As a** admin  
**I want to** upload images  
**So that** I can use them in content

**Acceptance Criteria:**
- [ ] POST /api/v1/media/upload endpoint
- [ ] File uploaded and processed
- [ ] Media record created
- [ ] URL returned
- [ ] Only admins can access

**Tasks:**
- Create upload endpoint
- Use upload service
- Process image
- Save media record
- Return URL
- Add RBAC guard
- Write tests

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E3-S10, E3-S11

---

#### E3-S13: List Media API (Admin)
**As a** admin  
**I want to** view uploaded media  
**So that** I can manage my media library

**Acceptance Criteria:**
- [ ] GET /api/v1/media endpoint
- [ ] Pagination support
- [ ] Filter by type
- [ ] Sort by upload date
- [ ] Only admins can access

**Tasks:**
- Implement list endpoint
- Add pagination
- Add filters
- Add sorting
- Add RBAC guard
- Write tests

**Estimation:** 3 hours  
**Priority:** P1  
**Dependencies:** E3-S3

---

#### E3-S14: Delete Media API (Admin)
**As a** admin  
**I want to** delete uploaded files  
**So that** I can clean up storage

**Acceptance Criteria:**
- [ ] DELETE /api/v1/media/:id endpoint
- [ ] File deleted from storage
- [ ] Database record deleted
- [ ] Only admins can access

**Tasks:**
- Implement delete endpoint
- Delete from S3/storage
- Delete database record
- Add RBAC guard
- Write tests

**Estimation:** 3 hours  
**Priority:** P1  
**Dependencies:** E3-S12

---

#### E3-S15: Bulk Settings Update API (Admin)
**As a** admin  
**I want to** update multiple settings at once  
**So that** I can configure my site efficiently

**Acceptance Criteria:**
- [ ] PATCH /api/v1/settings/bulk endpoint
- [ ] Accept array of settings
- [ ] Transaction support
- [ ] Validation for each setting
- [ ] Cache invalidation

**Tasks:**
- Create bulk update DTO
- Implement bulk endpoint
- Use transaction
- Validate all settings
- Invalidate cache
- Write tests

**Estimation:** 4 hours  
**Priority:** P1  
**Dependencies:** E3-S9

---

### Epic E4: Contact & Enquiries

#### E4-S1: Email Service Setup
**As a** developer  
**I want to** configure email sending  
**So that** notifications can be sent

**Acceptance Criteria:**
- [ ] Nodemailer configured
- [ ] SendGrid/AWS SES integrated
- [ ] Email templates created
- [ ] Send function implemented
- [ ] Error handling

**Tasks:**
- Install Nodemailer
- Configure email provider
- Create email module
- Create email templates
- Implement send function
- Write tests

**Estimation:** 5 hours  
**Priority:** P0  
**Dependencies:** E1-S1

---

#### E4-S2: Enquiries Database Schema
**As a** developer  
**I want to** create enquiries table  
**So that** form submissions can be stored

**Acceptance Criteria:**
- [ ] Enquiries table created in tenant schema
- [ ] Fields for contact info and message
- [ ] Status field
- [ ] Indexes added
- [ ] Model/Entity created

**Tasks:**
- Design enquiries schema
- Create migration
- Create Enquiry entity
- Add indexes
- Test migration

**Estimation:** 3 hours  
**Priority:** P0  
**Dependencies:** E2-S2

---

#### E4-S3: Submit Enquiry API (Public)
**As a** visitor  
**I want to** submit a contact form  
**So that** I can reach the business

**Acceptance Criteria:**
- [ ] POST /api/v1/enquiries endpoint (public)
- [ ] Form validation
- [ ] CAPTCHA verification
- [ ] Rate limiting
- [ ] Enquiry saved
- [ ] Email notification sent

**Tasks:**
- Create enquiry DTO
- Add validation
- Integrate CAPTCHA
- Add rate limiting
- Save to database
- Send email notification
- Write tests

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E4-S2, E4-S1

---

#### E4-S4: CAPTCHA Integration
**As a** developer  
**I want to** add CAPTCHA to forms  
**So that** spam is prevented

**Acceptance Criteria:**
- [ ] Google reCAPTCHA v3 integrated
- [ ] Frontend token generation
- [ ] Backend token verification
- [ ] Configurable threshold

**Tasks:**
- Install reCAPTCHA package
- Configure keys
- Create verification service
- Add to enquiry endpoint
- Test with frontend
- Write tests

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E4-S3

---

#### E4-S5: List Enquiries API (Admin)
**As a** admin  
**I want to** view all enquiries  
**So that** I can respond to them

**Acceptance Criteria:**
- [ ] GET /api/v1/enquiries endpoint
- [ ] Pagination support
- [ ] Filter by status
- [ ] Sort by date
- [ ] Only admins can access

**Tasks:**
- Implement list endpoint
- Add pagination
- Add status filter
- Add sorting
- Add RBAC guard
- Write tests

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E4-S2, E2-S10

---

#### E4-S6: View Enquiry Details API (Admin)
**As a** admin  
**I want to** view enquiry details  
**So that** I can read the full message

**Acceptance Criteria:**
- [ ] GET /api/v1/enquiries/:id endpoint
- [ ] Returns full enquiry
- [ ] Updates status to 'read'
- [ ] Only admins can access

**Tasks:**
- Implement get endpoint
- Update read status
- Add RBAC guard
- Write tests

**Estimation:** 2 hours  
**Priority:** P0  
**Dependencies:** E4-S5

---

#### E4-S7: Update Enquiry Status API (Admin)
**As a** admin  
**I want to** change enquiry status  
**So that** I can track which ones I've handled

**Acceptance Criteria:**
- [ ] PATCH /api/v1/enquiries/:id/status endpoint
- [ ] Valid status values (new, read, replied, archived)
- [ ] Only admins can access

**Tasks:**
- Create status DTO
- Implement update endpoint
- Validate status values
- Add RBAC guard
- Write tests

**Estimation:** 2 hours  
**Priority:** P1  
**Dependencies:** E4-S6

---

#### E4-S8: Delete Enquiry API (Admin)
**As a** admin  
**I want to** delete enquiries  
**So that** I can clean up old messages

**Acceptance Criteria:**
- [ ] DELETE /api/v1/enquiries/:id endpoint
- [ ] Soft delete or permanent
- [ ] Only admins can access

**Tasks:**
- Implement delete endpoint
- Add RBAC guard
- Write tests

**Estimation:** 2 hours  
**Priority:** P1  
**Dependencies:** E4-S6

---

#### E4-S9: Export Enquiries to CSV (Admin)
**As a** admin  
**I want to** export enquiries to CSV  
**So that** I can analyze them externally

**Acceptance Criteria:**
- [ ] GET /api/v1/enquiries/export endpoint
- [ ] CSV file generated
- [ ] Filters applied (date range, status)
- [ ] Only admins can access

**Tasks:**
- Install CSV library
- Create export service
- Implement export endpoint
- Apply filters
- Generate CSV
- Add RBAC guard
- Write tests

**Estimation:** 4 hours  
**Priority:** P1  
**Dependencies:** E4-S5

---

#### E4-S10: Email Notification Templates
**As a** admin  
**I want to** customize email templates  
**So that** notifications match my brand

**Acceptance Criteria:**
- [ ] HTML email templates
- [ ] Variable substitution
- [ ] Template for enquiry notification
- [ ] Template for auto-reply (optional)
- [ ] Preview capability

**Tasks:**
- Create HTML email templates
- Implement template engine
- Add variable substitution
- Create preview endpoint
- Style templates
- Write tests

**Estimation:** 5 hours  
**Priority:** P1  
**Dependencies:** E4-S1

---

### Epic E5: Frontend Public Pages

#### E5-S1: Layout Components (Header, Footer, Navigation)
**As a** visitor  
**I want to** consistent site navigation  
**So that** I can browse the website easily

**Acceptance Criteria:**
- [ ] Header component with logo and nav
- [ ] Footer component with info and links
- [ ] Navigation menu (mobile responsive)
- [ ] Branding applied from settings
- [ ] Sticky header (optional)

**Tasks:**
- Create Header component
- Create Footer component
- Create Navigation component
- Apply theme from settings
- Add mobile menu
- Test responsiveness

**Estimation:** 8 hours  
**Priority:** P0  
**Dependencies:** E1-S2

---

#### E5-S2: Theme System Implementation
**As a** developer  
**I want to** dynamic theming  
**So that** each tenant has custom branding

**Acceptance Criteria:**
- [ ] Theme context created
- [ ] Settings fetched on load
- [ ] CSS variables applied
- [ ] Theme changes without reload

**Tasks:**
- Create theme context
- Fetch settings from API
- Apply CSS variables
- Create theme provider
- Test theme switching

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E3-S8

---

#### E5-S3: Home Page Implementation
**As a** visitor  
**I want to** view an attractive home page  
**So that** I understand what the business offers

**Acceptance Criteria:**
- [ ] Hero section with image/video
- [ ] Feature sections
- [ ] CTA buttons
- [ ] Responsive design
- [ ] Content from CMS

**Tasks:**
- Create Hero component
- Create Features component
- Create CTA component
- Fetch content from API
- Apply responsive design
- Add animations (optional)
- Test on devices

**Estimation:** 10 hours  
**Priority:** P0  
**Dependencies:** E5-S1, E3-S4

---

#### E5-S4: About Page Implementation
**As a** visitor  
**I want to** learn about the business  
**So that** I can decide if I trust them

**Acceptance Criteria:**
- [ ] Company story section
- [ ] Mission/values section
- [ ] Team section (if enabled)
- [ ] Image gallery
- [ ] Responsive design
- [ ] Content from CMS

**Tasks:**
- Create About page
- Create Story component
- Create Values component
- Create Team component
- Fetch content from API
- Apply responsive design
- Test on devices

**Estimation:** 8 hours  
**Priority:** P0  
**Dependencies:** E5-S1, E3-S4

---

#### E5-S5: Contact Page Implementation
**As a** visitor  
**I want to** view contact information  
**So that** I can reach the business

**Acceptance Criteria:**
- [ ] Contact info displayed
- [ ] Map integration (optional)
- [ ] Business hours
- [ ] Responsive design
- [ ] Data from settings

**Tasks:**
- Create Contact page
- Create ContactInfo component
- Integrate Google Maps
- Fetch settings from API
- Apply responsive design
- Test on devices

**Estimation:** 6 hours  
**Priority:** P0  
**Dependencies:** E5-S1, E3-S8

---

#### E5-S6: Contact Form Component
**As a** visitor  
**I want to** fill out a contact form  
**So that** I can send a message

**Acceptance Criteria:**
- [ ] Form with all required fields
- [ ] Client-side validation
- [ ] CAPTCHA integrated
- [ ] Success/error messages
- [ ] Loading state
- [ ] Mobile-friendly

**Tasks:**
- Create ContactForm component
- Add form fields
- Implement validation (Zod)
- Add CAPTCHA
- Handle form submission
- Show feedback messages
- Style form
- Test on devices

**Estimation:** 8 hours  
**Priority:** P0  
**Dependencies:** E4-S3, E4-S4

---

#### E5-S7: API Client Setup
**As a** developer  
**I want to** centralized API client  
**So that** API calls are consistent

**Acceptance Criteria:**
- [ ] Axios configured
- [ ] Base URL from env
- [ ] Request interceptors
- [ ] Response interceptors
- [ ] Error handling

**Tasks:**
- Install Axios
- Create API client
- Add interceptors
- Handle errors globally
- Add retry logic (optional)
- Write tests

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E1-S2

---

#### E5-S8: SEO Optimization
**As a** developer  
**I want to** implement SEO best practices  
**So that** sites rank well in search

**Acceptance Criteria:**
- [ ] Meta tags on all pages
- [ ] Open Graph tags
- [ ] Sitemap generation
- [ ] Robots.txt
- [ ] Structured data (JSON-LD)

**Tasks:**
- Add Next.js Metadata API
- Create SEO component
- Generate sitemap
- Add robots.txt
- Add structured data
- Test with Google Search Console

**Estimation:** 6 hours  
**Priority:** P1  
**Dependencies:** E5-S3, E5-S4, E5-S5

---

#### E5-S9: Loading States & Error Handling
**As a** user  
**I want to** see loading indicators  
**So that** I know something is happening

**Acceptance Criteria:**
- [ ] Loading spinners on data fetch
- [ ] Skeleton screens
- [ ] Error boundaries
- [ ] User-friendly error messages
- [ ] Retry mechanisms

**Tasks:**
- Create Loading component
- Create Skeleton components
- Add error boundaries
- Handle API errors
- Add retry buttons
- Test error scenarios

**Estimation:** 5 hours  
**Priority:** P1  
**Dependencies:** E5-S7

---

#### E5-S10: Accessibility Implementation
**As a** user with disabilities  
**I want to** use the website  
**So that** I can access information

**Acceptance Criteria:**
- [ ] Semantic HTML
- [ ] ARIA labels
- [ ] Keyboard navigation
- [ ] Focus indicators
- [ ] Color contrast (WCAG AA)
- [ ] Screen reader tested

**Tasks:**
- Audit existing components
- Add ARIA labels
- Ensure keyboard nav
- Fix focus indicators
- Check color contrast
- Test with screen reader
- Fix issues

**Estimation:** 6 hours  
**Priority:** P1  
**Dependencies:** E5-S1 through E5-S6

---

#### E5-S11: Performance Optimization
**As a** developer  
**I want to** optimize performance  
**So that** pages load quickly

**Acceptance Criteria:**
- [ ] Image optimization
- [ ] Code splitting
- [ ] Lazy loading
- [ ] Font optimization
- [ ] Lighthouse score > 85

**Tasks:**
- Use Next.js Image
- Implement lazy loading
- Optimize fonts
- Minimize JS bundles
- Run Lighthouse audit
- Fix performance issues

**Estimation:** 6 hours  
**Priority:** P1  
**Dependencies:** E5-S3, E5-S4, E5-S5

---

#### E5-S12: Mobile Responsive Testing
**As a** mobile user  
**I want to** use the site on my phone  
**So that** I can access it anywhere

**Acceptance Criteria:**
- [ ] All pages work on mobile
- [ ] Touch targets are adequate
- [ ] No horizontal scroll
- [ ] Readable text sizes
- [ ] Fast on 3G

**Tasks:**
- Test on real devices
- Fix mobile issues
- Test on slow connection
- Optimize for mobile
- Document any issues

**Estimation:** 4 hours  
**Priority:** P0  
**Dependencies:** E5-S3, E5-S4, E5-S5, E5-S6

---

### Epic E6: Admin Dashboard

*(Similar detailed breakdown for 14 stories)*

#### E6-S1: Admin Layout & Navigation
#### E6-S2: Dashboard Overview Page
#### E6-S3: Login Page
#### E6-S4: Protected Route Guards
#### E6-S5: Content Editor - Pages List
#### E6-S6: Content Editor - Edit Page
#### E6-S7: WYSIWYG Editor Integration
#### E6-S8: Media Library UI
#### E6-S9: Enquiries Management UI
#### E6-S10: Settings Management UI
#### E6-S11: User Management UI
#### E6-S12: Branding/Theme Editor
#### E6-S13: Admin Analytics Dashboard
#### E6-S14: Admin Notifications

**[Shortened for brevity - each would have full details like above]**

---

### Epic E7: Testing & QA

#### E7-S1: Unit Tests - Backend
**Estimation:** 16 hours

#### E7-S2: Unit Tests - Frontend
**Estimation:** 12 hours

#### E7-S3: Integration Tests - API
**Estimation:** 12 hours

#### E7-S4: E2E Tests - Critical Flows
**Estimation:** 16 hours

#### E7-S5: Security Testing
**Estimation:** 8 hours

#### E7-S6: Performance Testing
**Estimation:** 8 hours

#### E7-S7: Browser Compatibility Testing
**Estimation:** 6 hours

#### E7-S8: Manual QA & Bug Fixing
**Estimation:** 20 hours

---

### Epic E8: Deployment & DevOps

#### E8-S1: Production Environment Setup
**Estimation:** 8 hours

#### E8-S2: SSL Certificate Configuration
**Estimation:** 3 hours

#### E8-S3: CDN Configuration
**Estimation:** 4 hours

#### E8-S4: Monitoring Setup (Sentry, etc.)
**Estimation:** 6 hours

#### E8-S5: Backup Configuration
**Estimation:** 5 hours

#### E8-S6: Documentation & Runbooks
**Estimation:** 8 hours

---

## 3. Development Phases

### Phase 0: Setup & Infrastructure (Week 1-2)
**Duration:** 2 weeks  
**Team:** 2 developers

**Tasks:**
- E1: Complete all setup stories
- E2-S1, E2-S2: Database schemas

**Deliverables:**
- Development environment ready
- CI/CD pipeline working
- Documentation complete

---

### Phase 1: Core Backend (Week 3-5)
**Duration:** 3 weeks  
**Team:** 2-3 backend developers

**Tasks:**
- E2: Authentication & multi-tenancy (all stories)
- E3: Content management (S1-S9)
- E4: Enquiries backend (S1-S5)

**Deliverables:**
- Auth system working
- Multi-tenancy functional
- CMS APIs ready
- Enquiry submission working

---

### Phase 2: Frontend Public Pages (Week 6-8)
**Duration:** 3 weeks  
**Team:** 2-3 frontend developers

**Tasks:**
- E5: All public page stories
- E4-S6: Contact form component

**Deliverables:**
- Home, About, Contact pages
- Responsive design
- Contact form working
- SEO optimized

---

### Phase 3: Admin Panel (Week 9-11)
**Duration:** 3 weeks  
**Team:** 2-3 frontend developers

**Tasks:**
- E6: Admin dashboard (all stories)
- E3: Remaining CMS features

**Deliverables:**
- Admin login
- Content management UI
- Media library
- Enquiry management
- Settings editor

---

### Phase 4: Testing & Polish (Week 12-13)
**Duration:** 2 weeks  
**Team:** Full team

**Tasks:**
- E7: All testing stories
- Bug fixes
- Performance optimization
- Documentation

**Deliverables:**
- Test coverage > 80%
- All critical bugs fixed
- Performance targets met
- Documentation complete

---

### Phase 5: Deployment & Launch (Week 14)
**Duration:** 1 week  
**Team:** DevOps + 1 developer

**Tasks:**
- E8: Deployment stories
- Production deployment
- Monitoring setup
- Pilot customer onboarding

**Deliverables:**
- Production environment live
- 3 pilot customers deployed
- Monitoring active
- Runbooks documented

---

## 4. Task Dependencies

### Critical Path
```
E1 (Setup) 
  → E2-S1,S2 (Schemas)
    → E2-S3,S4,S5 (Auth)
      → E2-S9 (Tenant middleware)
        → E3 (CMS APIs)
          → E5 (Frontend)
            → E6 (Admin)
```

### Parallel Workstreams
1. **Auth & Multi-tenancy:** Can work independently
2. **CMS Backend:** After tenant setup
3. **Enquiries:** After tenant setup
4. **Frontend:** After CMS APIs
5. **Admin UI:** After frontend components

---

## 5. Estimation Guide

### Estimation Framework

**Story Points (Fibonacci):**
- 1 point = 2-3 hours (Simple CRUD, minor fixes)
- 2 points = 4-6 hours (Standard feature)
- 3 points = 1 day (Complex feature)
- 5 points = 2 days (Very complex)
- 8 points = 3-4 days (Epic-level, should split)

**Velocity Assumptions:**
- Junior Developer: 15-20 points/week
- Mid Developer: 25-30 points/week
- Senior Developer: 30-40 points/week

### Total Estimates

**MVP (without products):**
- Setup: 33 hours
- Auth: 58 hours
- CMS: 54 hours
- Enquiries: 37 hours
- Frontend: 81 hours
- Admin: 80 hours
- Testing: 98 hours
- Deployment: 34 hours

**Total: ~475 hours (~12 weeks with 2-3 developers)**

**With Products Feature:**
- Additional: 90 hours
**Total: ~565 hours (~14 weeks)**

---

## 6. Risk Mitigation

### Technical Risks
- **Multi-tenancy complexity:** Start with simple schema-based approach
- **Performance issues:** Implement caching early
- **Security vulnerabilities:** Regular security reviews

### Resource Risks
- **Developer availability:** Build in 20% buffer
- **Skill gaps:** Pair programming, knowledge sharing
- **Scope creep:** Strict MVP definition

### Timeline Risks
- **Dependencies:** Identify early, communicate blockers
- **Testing time:** Don't compress testing phase
- **Deployment issues:** Dry-run deployments

---

**END OF DEVELOPMENT TASK BREAKDOWN**

*This breakdown should be imported into project management tool (Jira, Linear, etc.) and adjusted based on actual team velocity.*
