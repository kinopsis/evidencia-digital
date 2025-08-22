# Multi-Tenant Digital Evidence Platform - AI First

## Overview

A multi-tenant digital evidence management platform built with an AI-first approach, designed to help organizations manage facial recognition blacklists, License Plate Recognition (LPR) blacklists, and generate comprehensive reports. The system supports multiple tenant isolation with role-based access control and consolidated management capabilities.

### Key Features
- Multi-tenant architecture with complete data isolation
- AI-powered facial recognition and LPR processing
- Role-based access control (Admin, Supervisor, Analyst, Tenant Manager)
- Consolidated blacklist management across tenants
- Automated report generation with AI insights
- Real-time evidence processing and analysis

## Technology Stack & Dependencies

- **Frontend**: Next.js 14 with App Router
- **Backend**: Next.js API Routes + Supabase Edge Functions
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth with Row Level Security (RLS)
- **AI Services**: OpenAI API, Custom Computer Vision models
- **File Storage**: Supabase Storage
- **Real-time**: Supabase Realtime subscriptions
- **Deployment**: Vercel + Supabase Cloud

## Architecture

### Multi-Tenant Architecture Pattern

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Next.js Web App]
        MOBILE[Mobile App Future]
    end
    
    subgraph "Application Layer"
        API[Next.js API Routes]
        EDGE[Supabase Edge Functions]
        AUTH[Supabase Auth]
    end
    
    subgraph "AI Processing Layer"
        FACE[Facial Recognition AI]
        LPR[LPR Processing AI]
        REPORT[Report Generation AI]
    end
    
    subgraph "Data Layer"
        DB[(Supabase PostgreSQL)]
        STORAGE[Supabase Storage]
        CACHE[Redis Cache]
    end
    
    WEB --> API
    API --> EDGE
    API --> AUTH
    EDGE --> FACE
    EDGE --> LPR
    EDGE --> REPORT
    API --> DB
    API --> STORAGE
    
    classDef ai fill:#e1f5fe
    classDef data fill:#f3e5f5
    classDef app fill:#e8f5e8
    
    class FACE,LPR,REPORT ai
    class DB,STORAGE,CACHE data
    class API,EDGE,AUTH app
```

### Tenant Isolation Strategy

```mermaid
graph LR
    subgraph "Tenant A"
        TA_DATA[Tenant A Data]
        TA_USERS[Tenant A Users]
        TA_BLACKLISTS[Tenant A Blacklists]
    end
    
    subgraph "Tenant B"
        TB_DATA[Tenant B Data]
        TB_USERS[Tenant B Users]
        TB_BLACKLISTS[Tenant B Blacklists]
    end
    
    subgraph "Global Management"
        GM_CONSOLE[Consolidated View]
        GM_REPORTS[Global Reports]
    end
    
    RLS[Row Level Security] --> TA_DATA
    RLS --> TB_DATA
    RLS --> TA_USERS
    RLS --> TB_USERS
    
    TENANT_MANAGER[Tenant Manager Role] --> GM_CONSOLE
    GM_CONSOLE --> TA_BLACKLISTS
    GM_CONSOLE --> TB_BLACKLISTS
```

## Component Architecture

### Core Components Hierarchy

```
App/
├── layout.tsx (Root Layout)
├── (auth)/
│   ├── login/
│   └── signup/
├── (dashboard)/
│   ├── layout.tsx (Dashboard Layout)
│   ├── page.tsx (Dashboard Home)
│   ├── evidence/
│   │   ├── upload/
│   │   ├── processing/
│   │   └── results/
│   ├── blacklists/
│   │   ├── facial/
│   │   ├── lpr/
│   │   └── management/
│   ├── reports/
│   │   ├── generate/
│   │   ├── templates/
│   │   └── history/
│   └── admin/
│       ├── users/
│       ├── tenants/
│       └── settings/
└── (tenant-manager)/
    ├── consolidated/
    ├── analytics/
    └── management/
```

### Key Components Definition

#### Authentication Components
- `AuthProvider`: Manages authentication state and tenant context
- `RoleGuard`: Protects routes based on user roles
- `TenantProvider`: Provides tenant-specific context

#### Evidence Processing Components
- `EvidenceUploader`: Handles file uploads with progress tracking
- `AIProcessor`: Coordinates AI analysis workflows
- `ResultsViewer`: Displays processed evidence results

#### Blacklist Management Components
- `FacialBlacklistManager`: CRUD operations for facial blacklists
- `LPRBlacklistManager`: CRUD operations for LPR blacklists
- `ConsolidatedView`: Tenant manager's consolidated blacklist view

## Data Models & Database Schema

### Core Tables Structure

```sql
-- Tenants table
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Users table with tenant association
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  email VARCHAR(255) UNIQUE NOT NULL,
  role user_role NOT NULL,
  full_name VARCHAR(255),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Evidence table
CREATE TABLE evidence (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  file_path VARCHAR(500) NOT NULL,
  file_type VARCHAR(50) NOT NULL,
  processing_status processing_status DEFAULT 'pending',
  ai_analysis JSONB DEFAULT '{}',
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  processed_at TIMESTAMP WITH TIME ZONE
);

-- Facial blacklist table
CREATE TABLE facial_blacklist (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  face_encoding VECTOR(512), -- For facial recognition embeddings
  image_url VARCHAR(500),
  risk_level risk_level DEFAULT 'medium',
  tags TEXT[],
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- LPR blacklist table
CREATE TABLE lpr_blacklist (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  license_plate VARCHAR(20) NOT NULL,
  vehicle_description TEXT,
  reason TEXT,
  risk_level risk_level DEFAULT 'medium',
  country_code VARCHAR(3) DEFAULT 'COL',
  is_active BOOLEAN DEFAULT true,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Reports table
CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  title VARCHAR(255) NOT NULL,
  report_type report_type NOT NULL,
  parameters JSONB DEFAULT '{}',
  generated_data JSONB DEFAULT '{}',
  file_url VARCHAR(500),
  status report_status DEFAULT 'generating',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  completed_at TIMESTAMP WITH TIME ZONE
);
```

### Custom Types

```sql
-- User roles
CREATE TYPE user_role AS ENUM ('admin', 'supervisor', 'analyst', 'tenant_manager');

-- Processing status
CREATE TYPE processing_status AS ENUM ('pending', 'processing', 'completed', 'failed');

-- Risk levels
CREATE TYPE risk_level AS ENUM ('low', 'medium', 'high', 'critical');

-- Report types
CREATE TYPE report_type AS ENUM ('facial_matches', 'lpr_matches', 'consolidated', 'activity', 'compliance');

-- Report status
CREATE TYPE report_status AS ENUM ('generating', 'completed', 'failed');
```

## Row Level Security (RLS) Policies

### Tenant Data Isolation

```sql
-- Enable RLS on all tenant-specific tables
ALTER TABLE evidence ENABLE ROW LEVEL SECURITY;
ALTER TABLE facial_blacklist ENABLE ROW LEVEL SECURITY;
ALTER TABLE lpr_blacklist ENABLE ROW LEVEL SECURITY;
ALTER TABLE reports ENABLE ROW LEVEL SECURITY;

-- Tenant isolation policy
CREATE POLICY tenant_isolation ON evidence
  USING (tenant_id = get_current_tenant_id());

CREATE POLICY tenant_isolation ON facial_blacklist
  USING (tenant_id = get_current_tenant_id());

CREATE POLICY tenant_isolation ON lpr_blacklist
  USING (tenant_id = get_current_tenant_id());

-- Tenant manager can access all tenants
CREATE POLICY tenant_manager_access ON facial_blacklist
  FOR SELECT
  TO authenticated
  USING (
    EXISTS (
      SELECT 1 FROM users 
      WHERE users.id = auth.uid() 
      AND users.role = 'tenant_manager'
    )
  );
```

## AI Processing Layer Architecture

### Facial Recognition Workflow

```mermaid
flowchart TD
    A[Image Upload] --> B[Face Detection]
    B --> C[Face Extraction]
    C --> D[Feature Encoding]
    D --> E[Blacklist Comparison]
    E --> F{Match Found?}
    F -->|Yes| G[Generate Alert]
    F -->|No| H[Store Results]
    G --> I[Notify Users]
    H --> J[Update Database]
    I --> J
    
    subgraph "AI Models"
        B1[MTCNN/RetinaFace]
        C1[Face Alignment]
        D1[FaceNet/ArcFace]
        E1[Cosine Similarity]
    end
    
    B -.-> B1
    C -.-> C1
    D -.-> D1
    E -.-> E1
```

### LPR Processing Workflow

```mermaid
flowchart TD
    A[Image/Video Upload] --> B[Vehicle Detection]
    B --> C[License Plate Detection]
    C --> D[OCR Processing]
    D --> E[Text Validation]
    E --> F[Blacklist Check]
    F --> G{Match Found?}
    G -->|Yes| H[Generate Alert]
    G -->|No| I[Store Results]
    H --> J[Update Database]
    I --> J
    
    subgraph "AI Models"
        B1[YOLO/SSD]
        C1[Plate Detection CNN]
        D1[CRNN/Tesseract]
        E1[Regex Validation]
    end
    
    B -.-> B1
    C -.-> C1
    D -.-> D1
    E -.-> E1
```

## API Endpoints Reference

### Authentication Endpoints

| Method | Endpoint | Description | Roles |
|--------|----------|-------------|--------|
| POST | `/api/auth/login` | User authentication | All |
| POST | `/api/auth/logout` | User logout | All |
| POST | `/api/auth/refresh` | Token refresh | All |
| GET | `/api/auth/profile` | Get user profile | All |

### Evidence Management

| Method | Endpoint | Description | Roles |
|--------|----------|-------------|--------|
| POST | `/api/evidence/upload` | Upload evidence files | Admin, Supervisor, Analyst |
| GET | `/api/evidence` | List evidence | Admin, Supervisor, Analyst |
| GET | `/api/evidence/[id]` | Get evidence details | Admin, Supervisor, Analyst |
| POST | `/api/evidence/[id]/process` | Trigger AI processing | Admin, Supervisor |
| DELETE | `/api/evidence/[id]` | Delete evidence | Admin |

### Blacklist Management

| Method | Endpoint | Description | Roles |
|--------|----------|-------------|--------|
| GET | `/api/blacklist/facial` | List facial blacklist | Admin, Supervisor, Analyst |
| POST | `/api/blacklist/facial` | Add facial entry | Admin, Supervisor |
| PUT | `/api/blacklist/facial/[id]` | Update facial entry | Admin, Supervisor |
| DELETE | `/api/blacklist/facial/[id]` | Delete facial entry | Admin |
| GET | `/api/blacklist/lpr` | List LPR blacklist | Admin, Supervisor, Analyst |
| POST | `/api/blacklist/lpr` | Add LPR entry | Admin, Supervisor |
| PUT | `/api/blacklist/lpr/[id]` | Update LPR entry | Admin, Supervisor |
| DELETE | `/api/blacklist/lpr/[id]` | Delete LPR entry | Admin |

### Tenant Manager Endpoints

| Method | Endpoint | Description | Roles |
|--------|----------|-------------|--------|
| GET | `/api/tenant-manager/blacklists/consolidated` | Consolidated blacklists | Tenant Manager |
| GET | `/api/tenant-manager/analytics` | Cross-tenant analytics | Tenant Manager |
| GET | `/api/tenant-manager/tenants` | Manage tenants | Tenant Manager |

### Reports

| Method | Endpoint | Description | Roles |
|--------|----------|-------------|--------|
| POST | `/api/reports/generate` | Generate report | Admin, Supervisor |
| GET | `/api/reports` | List reports | Admin, Supervisor, Analyst |
| GET | `/api/reports/[id]` | Get report details | Admin, Supervisor, Analyst |
| GET | `/api/reports/[id]/download` | Download report | Admin, Supervisor, Analyst |

## Business Logic Layer

### Evidence Processing Service

```typescript
interface EvidenceProcessingService {
  uploadEvidence(file: File, metadata: EvidenceMetadata): Promise<Evidence>
  processWithAI(evidenceId: string): Promise<ProcessingResult>
  getFacialMatches(evidenceId: string): Promise<FacialMatch[]>
  getLPRMatches(evidenceId: string): Promise<LPRMatch[]>
}
```

### Blacklist Management Service

```typescript
interface BlacklistService {
  // Facial blacklist operations
  addFacialEntry(entry: FacialBlacklistEntry): Promise<void>
  searchFacialMatches(faceEncoding: number[]): Promise<FacialMatch[]>
  
  // LPR blacklist operations
  addLPREntry(entry: LPRBlacklistEntry): Promise<void>
  searchLPRMatches(licensePlate: string): Promise<LPRMatch[]>
  
  // Consolidated operations (Tenant Manager only)
  getConsolidatedFacialBlacklist(): Promise<ConsolidatedFacialEntry[]>
  getConsolidatedLPRBlacklist(): Promise<ConsolidatedLPREntry[]>
}
```

### Report Generation Service

```typescript
interface ReportService {
  generateFacialMatchReport(params: FacialReportParams): Promise<Report>
  generateLPRMatchReport(params: LPRReportParams): Promise<Report>
  generateConsolidatedReport(params: ConsolidatedReportParams): Promise<Report>
  generateActivityReport(params: ActivityReportParams): Promise<Report>
  scheduleReport(reportConfig: ScheduledReportConfig): Promise<void>
}
```

## Role-Based Access Control

### Role Hierarchy

```mermaid
graph TD
    TM[Tenant Manager] -->|Can access all tenants| GLOBAL[Global Data]
    
    subgraph "Tenant Level"
        ADMIN[Admin] -->|Full tenant control| TENANT_DATA[Tenant Data]
        SUPERVISOR[Supervisor] -->|Limited management| TENANT_DATA
        ANALYST[Analyst] -->|Read-only access| TENANT_DATA
    end
    
    ADMIN -->|Can manage| SUPERVISOR
    ADMIN -->|Can manage| ANALYST
    SUPERVISOR -->|Can view work of| ANALYST
```

### Permission Matrix

| Feature | Admin | Supervisor | Analyst | Tenant Manager |
|---------|-------|------------|---------|----------------|
| Upload Evidence | ✅ | ✅ | ✅ | ❌ |
| Process Evidence | ✅ | ✅ | ❌ | ❌ |
| Create Blacklist Entries | ✅ | ✅ | ❌ | ❌ |
| View Blacklist | ✅ | ✅ | ✅ | ✅ (All tenants) |
| Generate Reports | ✅ | ✅ | ❌ | ✅ (All tenants) |
| Manage Users | ✅ | ❌ | ❌ | ✅ (All tenants) |
| Tenant Settings | ✅ | ❌ | ❌ | ✅ |

## State Management Architecture

### Global State Structure

```typescript
interface AppState {
  auth: {
    user: User | null
    tenant: Tenant | null
    isAuthenticated: boolean
    permissions: Permission[]
  }
  
  evidence: {
    items: Evidence[]
    processing: ProcessingJob[]
    filters: EvidenceFilters
    pagination: PaginationState
  }
  
  blacklists: {
    facial: FacialBlacklistEntry[]
    lpr: LPRBlacklistEntry[]
    consolidated?: ConsolidatedBlacklist // Only for tenant managers
  }
  
  reports: {
    items: Report[]
    generating: GeneratingReport[]
    templates: ReportTemplate[]
  }
  
  ui: {
    theme: 'light' | 'dark'
    sidebarCollapsed: boolean
    notifications: Notification[]
  }
}
```

### State Management with Zustand

```typescript
// Auth Store
const useAuthStore = create<AuthState>((set, get) => ({
  user: null,
  tenant: null,
  isAuthenticated: false,
  
  login: async (credentials) => {
    const { user, tenant } = await authService.login(credentials)
    set({ user, tenant, isAuthenticated: true })
  },
  
  logout: async () => {
    await authService.logout()
    set({ user: null, tenant: null, isAuthenticated: false })
  }
}))

// Evidence Store
const useEvidenceStore = create<EvidenceState>((set, get) => ({
  items: [],
  processing: [],
  
  uploadEvidence: async (files) => {
    const results = await evidenceService.upload(files)
    set(state => ({ items: [...state.items, ...results] }))
  },
  
  processEvidence: async (evidenceId) => {
    const job = await evidenceService.process(evidenceId)
    set(state => ({ processing: [...state.processing, job] }))
  }
}))
```

## Real-time Features

### WebSocket Events

```typescript
interface RealtimeEvents {
  // Evidence processing updates
  'evidence:processing': { evidenceId: string, status: ProcessingStatus }
  'evidence:completed': { evidenceId: string, results: ProcessingResults }
  
  // Blacklist alerts
  'blacklist:facial_match': { evidenceId: string, matches: FacialMatch[] }
  'blacklist:lpr_match': { evidenceId: string, matches: LPRMatch[] }
  
  // Report generation
  'report:completed': { reportId: string, downloadUrl: string }
  'report:failed': { reportId: string, error: string }
  
  // System notifications
  'notification:new': { type: string, message: string, tenantId?: string }
}
```

### Supabase Realtime Subscriptions

```typescript
// Evidence processing updates
const evidenceSubscription = supabase
  .channel('evidence-updates')
  .on('postgres_changes', {
    event: 'UPDATE',
    schema: 'public',
    table: 'evidence',
    filter: `tenant_id=eq.${tenantId}`
  }, (payload) => {
    updateEvidenceStatus(payload.new as Evidence)
  })
  .subscribe()

// Blacklist match alerts
const alertsSubscription = supabase
  .channel('blacklist-alerts')
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'alerts'
  }, (payload) => {
    showAlert(payload.new as Alert)
  })
  .subscribe()

## Security Considerations

### Data Protection
- **Encryption at Rest**: All sensitive data encrypted using AES-256
- **Encryption in Transit**: TLS 1.3 for all API communications
- **Key Management**: Supabase Vault for secure key storage
- **Data Retention**: Configurable retention policies per tenant

### Access Control
- **Row Level Security**: Database-level tenant isolation
- **JWT Tokens**: Short-lived access tokens with refresh mechanism
- **API Rate Limiting**: Tenant-specific rate limits
- **Audit Logging**: Complete audit trail for all operations

### AI Model Security
- **Model Versioning**: Secure model deployment pipeline
- **Input Validation**: Strict validation for all AI inputs
- **Output Sanitization**: Sanitize AI-generated content
- **Model Access Control**: Restricted access to AI processing endpoints

### Compliance
- **GDPR Compliance**: Right to deletion, data portability
- **Data Sovereignty**: Region-specific data storage options
- **Privacy by Design**: Minimize data collection and processing
- **Regular Security Audits**: Automated and manual security testing

## Performance Optimization

### Database Optimization
- **Indexing Strategy**: Optimized indexes for tenant-specific queries
- **Connection Pooling**: Efficient database connection management
- **Query Optimization**: Optimized queries for multi-tenant scenarios
- **Partitioning**: Table partitioning by tenant for large datasets

### AI Processing Optimization
- **Model Caching**: Cache frequently used AI models
- **Batch Processing**: Process multiple items efficiently
- **Async Processing**: Background processing for heavy AI tasks
- **Resource Scaling**: Auto-scaling for AI workloads

### Frontend Optimization
- **Code Splitting**: Route-based code splitting
- **Image Optimization**: Next.js Image component with optimization
- **Caching Strategy**: Aggressive caching for static content
- **Progressive Loading**: Lazy loading for heavy components

## Testing Strategy

### Unit Testing
- **Framework**: Jest + React Testing Library
- **Coverage**: Minimum 80% code coverage
- **AI Mocking**: Mock AI services for predictable testing
- **Database Mocking**: Mock Supabase clients for isolated tests

```typescript
// Example unit test for blacklist service
describe('BlacklistService', () => {
  beforeEach(() => {
    jest.clearAllMocks()
    mockSupabaseClient.from.mockReturnValue(mockQueryBuilder)
  })
  
  it('should add facial blacklist entry with proper tenant isolation', async () => {
    const entry = { name: 'Test Subject', tenant_id: 'tenant-1' }
    mockQueryBuilder.insert.mockResolvedValue({ data: entry, error: null })
    
    const result = await blacklistService.addFacialEntry(entry)
    
    expect(mockQueryBuilder.insert).toHaveBeenCalledWith(entry)
    expect(result).toEqual(entry)
  })
  
  it('should search facial matches within tenant scope', async () => {
    const mockMatches = [{ id: '1', similarity: 0.95 }]
    mockQueryBuilder.select.mockReturnValue(mockQueryBuilder)
    mockQueryBuilder.eq.mockReturnValue(mockQueryBuilder)
    mockQueryBuilder.gte.mockResolvedValue({ data: mockMatches, error: null })
    
    const matches = await blacklistService.searchFacialMatches([0.1, 0.2])
    
    expect(mockQueryBuilder.eq).toHaveBeenCalledWith('tenant_id', currentTenant.id)
    expect(matches).toEqual(mockMatches)
  })
})
```

### Integration Testing
- **API Testing**: Test complete API workflows
- **Database Testing**: Test with real database instances
- **AI Integration**: Test AI model integration pipelines
- **Authentication Flow**: Test complete auth workflows

### End-to-End Testing
- **Framework**: Playwright
- **Multi-tenant Testing**: Test tenant isolation
- **Role-based Testing**: Test different user roles
- **AI Workflow Testing**: Complete AI processing workflows

### Performance Testing
- **Load Testing**: Test system under expected load
- **Stress Testing**: Test system limits
- **AI Performance**: Test AI processing performance
- **Database Performance**: Test query performance under load
```






















































































































