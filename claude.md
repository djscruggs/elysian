# Ghost Architecture Analysis

## Overview
Ghost is a **single-tenant blogging platform** built on Node.js with a traditional MVC architecture. Each Ghost installation serves one blog with its own database, users, and content.

## Core Architecture

### Database Layer
- **ORM**: Bookshelf.js on top of Knex.js
- **Schema**: Defined in [schema.js](versions/6.2.0/core/server/data/schema/schema.js)
- **Primary Tables**:
  - `posts` - Blog posts and pages (distinguished by `type` field)
  - `users` - Staff/author accounts
  - `members` - Newsletter subscribers/paid members
  - `tags` - Content categorization
  - `newsletters` - Email newsletter configuration
  - `settings` - Global configuration (key-value pairs)
  - `roles` / `permissions` - RBAC system

### Key Design Patterns

#### Single Instance = Single Blog
- All data belongs to one blog
- Settings are global to the instance (see [default-settings.json](current/core/server/data/schema/default-settings/default-settings.json))
- No `blog_id` or tenant identifier anywhere in schema
- URLs/routing assume single domain

#### Content Model
- **Posts** can be type `post` or `page`
- Support for both Mobiledoc and Lexical editors
- Rich metadata via `posts_meta` table (1:1 relationship)
- Many-to-many relationships: `posts_tags`, `posts_authors`, `posts_products`
- Content stored as JSON (mobiledoc/lexical) and rendered HTML

#### User & Permissions System
- **Users table** ([user.js](versions/6.2.0/core/server/models/user.js)) represents staff/authors
- **Members table** represents subscribers (different from staff)
- **Roles**: Owner, Administrator, Editor, Author, Contributor
- **One role per user** (enforced in code)
- Permission checks in [permissible() methods](versions/6.2.0/core/server/models/post.js:1386-1448)
- Context-based: `{internal, public, user, api_key}`

#### Settings Architecture
- Key-value store grouped by category
- Groups: `core`, `site`, `theme`, `members`, `portal`, `email`, etc.
- Loaded into cache at startup
- No multi-tenancy support

### API Layer

#### Structure
- **Admin API** - Full CRUD for authenticated users
- **Content API** - Read-only public access
- Located in [api/endpoints/](current/core/server/api/endpoints/)

#### Key Endpoints
- `/posts` - Blog content
- `/users` - Staff management
- `/members` - Subscriber management
- `/settings` - Configuration
- `/authentication` - Login/session management

#### Serialization
- Input/output serializers in [serializers/](current/core/server/api/endpoints/utils/serializers/)
- Handle data transformation between API and DB

### Models

#### Base Model Pattern
All models extend `ghostBookshelf.Model` with:
- **Lifecycle hooks**: `onSaving`, `onSaved`, `onUpdated`, `onDestroying`
- **Event emission**: `emitChange()` for pub/sub
- **Permission checks**: `permissible()` static method
- **Filtering**: `enforcedFilters()`, `defaultFilters()`, `extraFilters()`
- **Relations**: Bookshelf-relations plugin

#### Post Model ([post.js](versions/6.2.0/core/server/models/post.js))
- Complex lifecycle management
- Status transitions: draft → scheduled → published → sent
- Revision tracking (mobiledoc and lexical)
- Event emissions on status changes
- Visibility system: public, members, paid, tiers

#### User Model ([user.js](versions/6.2.0/core/server/models/user.js))
- Password hashing on save
- Gravatar integration
- Role assignment (single role only)
- Owner transfer logic
- Session management

### Permissions System

#### Architecture ([permissions/index.js](versions/6.2.0/core/server/services/permissions/index.js))
- Role-Based Access Control (RBAC)
- Permissions stored in DB, loaded into cache
- Action-based: `browse`, `read`, `edit`, `add`, `destroy`
- Object-based: `post`, `user`, `tag`, `setting`, etc.

#### Permission Checks
```javascript
// Pattern used throughout:
canThis(context).action.resource(id)
```

#### Context Types
- **Internal**: Full access (system operations)
- **Public**: Limited read access
- **User**: Based on user's role
- **API Key**: Integration permissions

### Routing & URL Structure

#### Frontend Routes
- Subdomain-agnostic (single blog per instance)
- Dynamic routing configuration
- Theme-based template resolution

#### Current Limitations
- No subdomain routing
- No multi-blog awareness
- Single domain assumption throughout

## Multi-Tenancy Gaps

### Missing Infrastructure
1. **No blog/tenant identifier** in any table
2. **No blog-scoped queries** - all data is global
3. **No subdomain routing** - single domain assumption
4. **No cross-blog permissions** - users belong to one blog
5. **Settings are global** - cannot vary by blog
6. **No blog switcher** - UI assumes single blog

### What Would Need to Change
1. **Database**: Add `blog_id` to 50+ tables
2. **Models**: Filter all queries by blog context
3. **Permissions**: Add blog-level and cross-blog checks
4. **API**: Blog context in every request
5. **Routing**: Subdomain detection and resolution
6. **Settings**: Per-blog configuration
7. **Sessions**: Multi-blog user sessions
8. **Admin UI**: Blog switcher and cross-blog navigation

## Key Files Reference

### Database
- [schema.js](versions/6.2.0/core/server/data/schema/schema.js) - Complete DB schema
- [default-settings.json](current/core/server/data/schema/default-settings/default-settings.json) - Default configuration

### Models
- [post.js](versions/6.2.0/core/server/models/post.js) - Post/page model
- [user.js](versions/6.2.0/core/server/models/user.js) - Staff user model
- [base/index.js](versions/6.2.0/core/server/models/base/) - Base model class

### API
- [endpoints/](current/core/server/api/endpoints/) - All API endpoints
- [authentication.js](current/core/server/api/endpoints/authentication.js) - Login/auth

### Permissions
- [permissions/index.js](versions/6.2.0/core/server/services/permissions/index.js) - Permission service

## Deployment Considerations

### Current Deployment Model
- One Ghost instance = One blog
- Separate database per instance
- Separate file storage per instance
- Separate domain/subdomain per instance

### Strengths
- Complete data isolation
- Independent scaling
- No multi-tenancy complexity
- Easier to reason about

### Weaknesses for Multi-Blog Platform
- No shared authentication
- No centralized user management
- No cross-blog features (aggregated RSS, etc.)
- Higher resource overhead per blog

## Conclusion

Ghost is **fundamentally designed as single-tenant**. Building multi-tenancy would require:
- Rewriting 500+ files
- Complete database restructure
- New permission model
- Extensive testing and migration

**Recommendation**: For a multi-blog platform, consider a **separate instances** approach with a meta-layer for:
- Centralized authentication/user management
- Blog provisioning automation
- Aggregated features (combined RSS, user dashboard)
- Shared billing/subscription management

This preserves Ghost's architecture while adding multi-tenancy at the infrastructure level rather than application level.
