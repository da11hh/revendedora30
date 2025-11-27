# UP Vendas Clone

### Overview
This project is a clone of UP Vendas, a fintech platform for direct sales management. It automates payment splitting and multi-level commission distribution for resellers. The platform offers financial management, branding customization, and order tracking, supporting a multi-tenant architecture with hierarchical levels for administration, company management, reseller operations, and end-customer interactions.

### User Preferences
I prefer clear and concise explanations. When making changes, please outline the proposed modifications and their impact before proceeding. I value iterative development and detailed explanations for complex features. Do not make changes to files related to `changelogs`, `update logs`, or `date-wise entries`.

### System Architecture
The system utilizes a modern web stack with a multi-tenant architecture supporting four hierarchical levels: Platform (Admin Master), Company/Brand, Reseller/Consultant, and End Customer. This ensures segregated data and customizable experiences.

- **Frontend**: React, TypeScript, and Vite, with UI components styled using `shadcn-ui` and Tailwind CSS. React Query manages data fetching.
- **Backend**: Supabase, leveraging PostgreSQL for the database and Edge Functions for serverless logic.
- **UI/UX**: Provides dynamic branding capabilities (accent color, palette, logos with automatic color extraction). Includes comprehensive admin and reseller dashboards for product management, sales tracking, and financial oversight. Realtime synchronization of branding changes via Supabase Realtime subscriptions.
- **Key Features**:
    - Automated multi-level commission calculation and distribution with dynamic tiers.
    - Payment link generation for resellers.
    - Financial management, including withdrawal processing with D+1 (PIX), D+30 (Card), and D+0 (Cash) rules.
    - Real-time stock updates, order tracking, and a Point of Sale (POS) system supporting PIX, Card, and Cash payments.
    - Store builder interface for resellers with drag-and-drop customization and product filtering.
    - Smart inventory management with best-selling product tracking, configurable low stock thresholds, and real-time alerts via toast notifications and a notification bell.
    - Reseller analytics dashboard showing monthly sales volume, reseller profit, and company profit breakdown per reseller with expandable monthly history.

### External Dependencies
- **Supabase**: PostgreSQL database and Edge Functions. Requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
- **Stripe**: Payment processing and automated payment splitting. Requires `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, and `STRIPE_WEBHOOK_SECRET`.
- **shadcn-ui**: Component library for UI development.
- **React Query**: Data fetching, caching, and state management.
- **Vite**: Build tool and development server.
- **npm**: Package manager.

### Replit Environment Setup
**Date**: November 26, 2025 (Fresh GitHub Import)

The project has been successfully configured to run in the Replit environment:

#### Server Architecture
- **Frontend**: Runs on port 5000 (Vite dev server)
  - Host: `0.0.0.0` (configured for Replit proxy)
  - Configured with `allowedHosts: true` to work with Replit's iframe proxy
  - Vite config already properly set up for Replit environment
- **Backend**: Express server runs on port 3001 (localhost)
  - Handles payment processing via Stripe
  - Manages webhooks for payment confirmations
  - Provides test endpoints for financial features
  - Located at `server/index.ts`

#### Workflow Configuration
- **Name**: Start application
- **Command**: `npm run dev` (runs both frontend and backend concurrently using concurrently package)
- **Output Type**: Webview on port 5000
- **Status**: Running successfully

#### Environment Variables (Required)
To fully enable the application, the following environment variables need to be configured:
- `VITE_SUPABASE_URL`: Supabase project URL
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Supabase anon/public key
- `STRIPE_SECRET_KEY`: Stripe secret API key
- `STRIPE_PUBLISHABLE_KEY`: Stripe publishable key
- `STRIPE_WEBHOOK_SECRET`: Stripe webhook signing secret

**Note**: Currently the app runs with a stub Supabase client until credentials are provided.

#### Deployment Configuration
- **Target**: Autoscale (stateless web application)
- **Build**: `npm run build`
- **Run**: `bash -c "npm run server & npx vite preview --host 0.0.0.0 --port 5000"`
  - Backend server starts on port 3001
  - Frontend preview serves on port 5000

#### Initial Setup Completed
- ✅ Dependencies installed successfully (558 packages)
- ✅ Vite configuration already optimized for Replit (allowedHosts: true, host: 0.0.0.0)
- ✅ Workflow configured and running
- ✅ Both frontend and backend servers operational
- ✅ Landing page loads correctly with access type selection (Administrador/Revendedor)
- ✅ Deployment configuration set up for Autoscale

### Recent Changes
**Date**: November 27, 2025

#### Product Request System (NEW)
Sistema de solicitação de produtos para revendedores:

1. **Nova aba "Estoque da Empresa"** (em Minha Loja):
   - Mostra TODOS os produtos disponíveis da empresa
   - Produtos organizados por categoria usando Accordion
   - Cada produto exibe: imagem, nome, referência, preço, estoque
   - Clique no produto abre modal de solicitação

2. **ProductRequestModal** (`src/components/modals/ProductRequestModal.tsx`):
   - Modal para solicitar produtos da empresa
   - Campos: quantidade desejada, observações (opcional)
   - Salva na tabela `product_requests` no Supabase

3. **Página Admin "Solicitações"** (`/admin/product-requests`):
   - Lista todas as solicitações de produtos
   - Mostra: data, produto, quantidade, revendedor (nome/telefone/email), status
   - Filtros por status e busca
   - Dropdown para alterar status (pending → approved → fulfilled)

4. **Tabela product_requests** (necessário criar no Supabase):
   - Campos: id, reseller_id, product_id, quantity, status, notes, admin_notes, created_at, updated_at
   - Status: pending, approved, rejected, fulfilled
   - SQL disponível em: `docs/supabase-product-requests-table.sql`

#### Admin Navigation Menu
Current items: Dashboard, Produtos, **Solicitações**, Revendedores, Configurar Comissões, Analytics, Personalização

---

**Date**: November 26, 2025

#### Reseller Platform Modifications
1. **Removed Pages from Reseller Area**:
   - Products (Produtos)
   - Withdrawals (Saques)
   - Payment Links (Links de Pagamento)

2. **Added Payment Link Sharing Feature** (in "Minha Loja" page):
   - "Link de Pagamento" option in sell product modal
   - Product preview with image before sharing
   - WhatsApp share button with pre-filled message
   - Native Share API support with fallback
   - Copy link to clipboard button
   - Generated links use format: `/produto/:productId?reseller=:resellerId`

3. **New Public Pages**:
   - `/produto/:productId` - Product view page for shared payment links
   - `/checkout/:linkToken` - Checkout page
   - `/store/:storeSlug` - Storefront page
   - `/order-success/:orderId` - Order success page
   - `/track-order/:orderId` - Order tracking page

#### Reseller Navigation Menu
Current items: Dashboard, Vendas, Financeiro, Minha Loja, Equipe