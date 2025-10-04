# Multi-Tenant Blog Platform Development Plan

## Executive Summary

This document outlines the development plan for creating a multi-tenant blogging platform based on Ghost. After analyzing Ghost's architecture, we recommend a **separate instances approach** rather than modifying Ghost's core for multi-tenancy.

## Architecture Decision

### Why Not Modify Ghost Core?

Ghost is fundamentally designed as **single-tenant**:
- No `blog_id` or tenant identifier in 50+ database tables
- Global settings architecture
- Single-domain routing assumptions
- Permission system assumes one blog per installation

**Effort to modify**: 500+ files, complete database restructure, 6+ months of development

### Recommended: Separate Instances with Meta-Layer

Deploy individual Ghost instances per blog with a centralized management layer.

**Advantages**:
- ✅ Complete data isolation (security)
- ✅ Independent scaling per blog
- ✅ Use Ghost as-is (updates, community support)
- ✅ Simpler to build and maintain
- ✅ No cross-blog data leakage risks

**Trade-offs**:
- Resource overhead (mitigated by containerization)
- Infrastructure complexity (solved with orchestration)

## System Architecture

### Components

```
┌─────────────────────────────────────────────────────┐
│                   Load Balancer                     │
│            (Subdomain → Instance Router)            │
└─────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
        ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Ghost      │  │   Ghost      │  │   Ghost      │
│  Instance 1  │  │  Instance 2  │  │  Instance N  │
│  (blog1.*)   │  │  (blog2.*)   │  │  (blogN.*)   │
└──────────────┘  └──────────────┘  └──────────────┘
        │                 │                 │
        └─────────────────┼─────────────────┘
                          ▼
                ┌──────────────────┐
                │  Shared Database │
                │  (Per-instance)  │
                └──────────────────┘

┌─────────────────────────────────────────────────────┐
│              Meta-Layer (New Service)               │
│  - User Management & Auth                           │
│  - Blog Provisioning                                │
│  - Billing & Subscriptions                          │
│  - Cross-blog RSS Aggregation                       │
│  - Admin Dashboard                                  │
└─────────────────────────────────────────────────────┘
```

## Feature Requirements

### 1. User Creates Blog Flow

```
User Journey:
1. Visit platform landing page
2. Click "Create Your Blog"
3. Fill form: subdomain, email, password
4. System provisions Ghost instance
5. User redirected to their blog admin
```

**Form Fields**:
- Blog subdomain (validate uniqueness, DNS-safe)
- User email (unique across platform)
- Password (secure requirements)
- Blog name (can change later)

### 2. Monolithic Login System

**Requirements**:
- Single sign-on across all user's blogs
- After login, show blog selector
- Session management across subdomains
- OAuth/social login support

**Technical Approach**:
- Meta-layer handles authentication
- Issues JWT tokens with blog access list
- Ghost instances validate tokens via API key
- Shared session store (Redis)

### 3. User Access Control

#### Blog-Level Access
- Owner: Full control
- Editor: Edit/publish content
- Writer: Create/edit drafts
- Viewer: Read-only access

#### Post-Level Permissions
- **Write**: Create/edit specific post
- **Edit**: Modify existing post
- **Comment**: Add comments only

**Implementation**:
- Store in meta-layer database
- Pass permissions to Ghost via API calls
- Use Ghost's existing role system within each instance

### 4. Combined RSS Feed

**Requirements**:
- Aggregated feed from all user's blogs
- Public feed option (all blogs in network)
- Filtered feeds (by tag, category, blog)

**Implementation**:
- Meta-layer endpoint: `/api/feeds/all.rss`
- Query all Ghost instances via Content API
- Merge and sort by date
- Cache with configurable TTL

## Technical Stack

### Meta-Layer Service

**Framework**: Node.js + Express (matching Ghost)
**Database**: PostgreSQL
**Cache**: Redis
**Queue**: Bull (for async provisioning)

**Core Tables**:
```sql
-- Users (platform-wide)
users (
  id, email, password_hash, name,
  created_at, updated_at
)

-- Blogs
blogs (
  id, subdomain, name, owner_id,
  ghost_instance_id, status,
  created_at, updated_at
)

-- Blog Access
blog_users (
  id, blog_id, user_id, role,
  created_at
)

-- Post Permissions
post_permissions (
  id, blog_id, post_id, user_id,
  permission_type, -- 'write', 'edit', 'comment'
  created_at
)

-- Subscriptions/Billing
subscriptions (
  id, blog_id, plan, status,
  stripe_subscription_id,
  created_at, updated_at
)
```

### Infrastructure Options

#### Option A: Docker + Kubernetes
```yaml
# Per-blog deployment
- Ghost container
- MySQL/PostgreSQL container
- Nginx sidecar
- Shared volume for media
```

**Pros**: Production-ready, scalable, auto-healing
**Cons**: Complex setup, higher cost

#### Option B: Docker Compose (Dev/Small Scale)
```yaml
services:
  meta-layer:
    build: ./meta-layer
    ports: ["3000:3000"]

  ghost-template:
    image: ghost:5-alpine
    # Used for provisioning new instances

  traefik:
    image: traefik:v2.10
    # Dynamic routing by subdomain
```

**Pros**: Simple, good for development
**Cons**: Limited scaling, manual management

#### Option C: Serverless (AWS/Vercel)
- Ghost on ECS Fargate (per blog)
- Meta-layer on Lambda/Vercel
- RDS for databases
- CloudFront for CDN

**Pros**: Auto-scaling, pay-per-use
**Cons**: Cold start issues, vendor lock-in

### Recommended: Hybrid Approach
- **Development**: Docker Compose
- **Production**: Kubernetes (GKE/EKS/AKS)
- **Meta-layer**: Always-on service
- **Ghost instances**: On-demand deployment

## Provisioning Flow

### Automated Blog Deployment

```javascript
// Meta-layer provisioning service
async function provisionBlog(subdomain, userId) {
  // 1. Validate subdomain availability
  await validateSubdomain(subdomain);

  // 2. Create database
  const dbName = `ghost_${subdomain}`;
  await createDatabase(dbName);

  // 3. Deploy Ghost instance
  const instance = await deployGhostContainer({
    subdomain,
    dbName,
    envVars: {
      url: `https://${subdomain}.yourdomain.com`,
      database__client: 'mysql',
      database__connection__host: 'db',
      database__connection__user: 'ghost',
      database__connection__password: process.env.DB_PASSWORD,
      database__connection__database: dbName
    }
  });

  // 4. Configure routing
  await configureSubdomain(subdomain, instance.ip);

  // 5. Create admin user via Ghost API
  await createGhostAdmin(instance, userId);

  // 6. Store blog metadata
  await db.blogs.create({
    subdomain,
    owner_id: userId,
    ghost_instance_id: instance.id,
    status: 'active'
  });

  // 7. Send welcome email
  await sendWelcomeEmail(userId, subdomain);

  return instance;
}
```

### Deployment Strategies

#### Strategy 1: Pre-warmed Pool
- Keep 5-10 Ghost instances ready
- Assign to new blogs instantly
- Replenish pool in background

#### Strategy 2: On-Demand
- Create instance when requested
- ~30-60 second wait time
- Lower resource usage

#### Strategy 3: Hybrid
- Use pool for quick starts
- Fall back to on-demand if pool empty

## Development Phases

### Phase 1: Meta-Layer Foundation (2-3 weeks)
- [ ] Set up project structure
- [ ] User authentication system
- [ ] Database schema and migrations
- [ ] Blog provisioning API
- [ ] Admin dashboard (basic)

**Deliverable**: Users can register and create blogs

### Phase 2: Ghost Integration (2-3 weeks)
- [ ] Docker/K8s Ghost deployment
- [ ] Automated provisioning script
- [ ] Subdomain routing (Traefik/Nginx)
- [ ] Ghost API integration
- [ ] SSO between meta-layer and Ghost

**Deliverable**: Fully automated blog creation

### Phase 3: Access Control (1-2 weeks)
- [ ] Blog-level permissions
- [ ] Post-level permissions
- [ ] User invitation system
- [ ] Role management UI

**Deliverable**: Multi-user collaboration

### Phase 4: Aggregation Features (1-2 weeks)
- [ ] Combined RSS feed
- [ ] Cross-blog search
- [ ] Unified analytics dashboard
- [ ] Content discovery feed

**Deliverable**: Platform-wide features

### Phase 5: Billing & Production (2-3 weeks)
- [ ] Stripe integration
- [ ] Subscription plans
- [ ] Usage monitoring
- [ ] Production deployment
- [ ] Monitoring & logging

**Deliverable**: Production-ready platform

## File Structure

```
multi-blog-platform/
├── meta-layer/
│   ├── src/
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   ├── blogs/
│   │   │   ├── users/
│   │   │   ├── permissions/
│   │   │   └── feeds/
│   │   ├── services/
│   │   │   ├── provisioning/
│   │   │   ├── ghost-api/
│   │   │   └── billing/
│   │   ├── models/
│   │   ├── middleware/
│   │   └── utils/
│   ├── migrations/
│   ├── tests/
│   └── package.json
│
├── infrastructure/
│   ├── docker/
│   │   ├── ghost-template/
│   │   ├── meta-layer/
│   │   └── docker-compose.yml
│   ├── kubernetes/
│   │   ├── ghost-deployment.yaml
│   │   ├── meta-layer-deployment.yaml
│   │   ├── ingress.yaml
│   │   └── services.yaml
│   └── terraform/
│       ├── aws/
│       └── gcp/
│
├── admin-dashboard/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── api/
│   └── package.json
│
├── scripts/
│   ├── provision-blog.sh
│   ├── backup-blog.sh
│   └── migrate-blog.sh
│
└── docs/
    ├── API.md
    ├── DEPLOYMENT.md
    └── ARCHITECTURE.md
```

## API Design

### Meta-Layer Endpoints

#### Authentication
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/me
```

#### Blogs
```
GET    /api/blogs              # List user's blogs
POST   /api/blogs              # Create new blog
GET    /api/blogs/:id
PATCH  /api/blogs/:id
DELETE /api/blogs/:id
GET    /api/blogs/:id/status   # Provisioning status
```

#### Permissions
```
GET    /api/blogs/:id/users
POST   /api/blogs/:id/users    # Invite user
DELETE /api/blogs/:id/users/:userId
PATCH  /api/blogs/:id/users/:userId/role

GET    /api/posts/:id/permissions
POST   /api/posts/:id/permissions
DELETE /api/posts/:id/permissions/:userId
```

#### Feeds
```
GET    /api/feeds/user/all.rss          # User's all blogs
GET    /api/feeds/network/all.rss       # Platform-wide
GET    /api/feeds/blog/:subdomain.rss   # Specific blog
```

### Ghost Integration
```
# Proxy to specific Ghost instance
GET    /api/proxy/:subdomain/*
```

## Security Considerations

### Data Isolation
- ✅ Each blog has separate database
- ✅ No shared tables between blogs
- ✅ File storage isolated per blog

### Authentication
- ✅ JWT tokens with short expiry
- ✅ Refresh token rotation
- ✅ Rate limiting on auth endpoints
- ✅ bcrypt password hashing

### Permissions
- ✅ Check blog access on every request
- ✅ Validate user has permission for action
- ✅ Audit log for sensitive operations

### Infrastructure
- ✅ Network isolation between instances
- ✅ Secrets in environment variables
- ✅ TLS/SSL for all connections
- ✅ Regular security updates

## Scaling Strategy

### Vertical Scaling (Per Blog)
- Start: 512MB RAM, 0.5 CPU
- Medium: 1GB RAM, 1 CPU
- Large: 2GB RAM, 2 CPU

### Horizontal Scaling (Platform)
- Meta-layer: Auto-scale based on request count
- Ghost instances: One per blog (isolated)
- Database: Read replicas for popular blogs

### Resource Management
- Idle timeout: Suspend blogs inactive >30 days
- Auto-upgrade: Move popular blogs to better resources
- Quotas: Limit posts/media per plan tier

## Monitoring & Observability

### Metrics to Track
- Blog provisioning time
- API response times
- Database query performance
- Error rates per service
- Resource usage per blog

### Tools
- **APM**: New Relic / DataDog
- **Logs**: ELK Stack / CloudWatch
- **Uptime**: Pingdom / UptimeRobot
- **Errors**: Sentry

### Alerts
- Provisioning failures
- High error rates
- Resource exhaustion
- Security events

## Cost Estimation

### Infrastructure (Monthly)
- Kubernetes cluster: $100-500
- Database (managed): $50-200
- Storage (100GB): $10-50
- CDN/Bandwidth: $20-100
- Monitoring tools: $50-200

**Total per month**: $230-1,050 (base + per blog)

### Per Blog Costs
- Compute: $5-20/month
- Storage: $1-5/month
- Backups: $1-3/month

**Break-even**: 50-100 blogs at $10-20/month pricing

## Next Steps

### Immediate Actions
1. **Set up development environment**
   - Clone Ghost repository
   - Create meta-layer project structure
   - Set up Docker Compose for local development

2. **Build MVP (4-6 weeks)**
   - User registration/login
   - Blog provisioning (manual first)
   - Basic subdomain routing
   - Simple admin dashboard

3. **Test with pilot users**
   - 5-10 beta testers
   - Gather feedback
   - Iterate on UX

4. **Production deployment**
   - Choose cloud provider
   - Set up CI/CD
   - Configure monitoring
   - Launch marketing site

### Success Metrics
- Blog creation time < 60 seconds
- 99.9% uptime per blog
- < 2% provisioning failure rate
- Sub-second page load times

## References

### Ghost Documentation
- [Ghost Architecture](claude.md)
- [Ghost API Docs](https://ghost.org/docs/admin-api/)
- [Ghost Docker](https://ghost.org/docs/install/docker/)

### Similar Platforms
- WordPress.com (multi-tenant WordPress)
- Substack (individual instances)
- Ghost(Pro) (managed separate instances)

### Technologies
- [Docker](https://docs.docker.com/)
- [Kubernetes](https://kubernetes.io/docs/)
- [Traefik](https://doc.traefik.io/traefik/)
- [Ghost Admin API](https://ghost.org/docs/admin-api/)

---

**Last Updated**: 2025-10-04
**Status**: Planning Phase
**Owner**: Development Team