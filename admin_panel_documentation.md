# Admin Panel Documentation

## Overview
The admin panel provides tools for:
- User management
- Feedback analysis
- Activity monitoring 
- Data export

Accessible only to users with 'admin' role.

## Architecture

```mermaid
graph TD
    A[Admin Layout] --> B[UsersTable]
    A --> C[UserModal] 
    A --> D[UserFeedbackTable]
    B -->|Edit Click| C
    C -->|Save| E[API Route]
    D -->|View| F[Feedback API]
    E --> G[MongoDB]
    F --> G
```

## Key Components

### User Feedback Flow

1. Users submit feedback via application
2. Feedback stored in MongoDB with:
   - User ID
   - Type (suggestion/bug/compliment)
   - Message
   - Timestamp
   - Status (open/in-progress/resolved)
3. Admins view feedback via `/admin/user-feedback`
4. System performs user lookup with fallback:
   - Tries to find user in database
   - If not found, shows partial user ID
   - Preserves all feedback data
5. System tracks feedback analysis metrics including:
   - Response times
   - Resolution rates
   - Feedback categories distribution

### UsersTable
Displays paginated list of users with sorting and filtering capabilities.

Props:
```typescript
interface UsersTableProps {
  users: User[];
  onEdit: (user: User) => void;
  onDelete: (id: string) => void;
  page: number;
  totalPages: number;
  onPageChange: (page: number) => void;
}
```

### UserModal
Form for creating/editing users with validation.

Example usage:
```tsx
<UserModal
  open={isModalOpen}
  onClose={() => setIsModalOpen(false)}
  user={selectedUser}
  onSubmit={handleUserSubmit}
/>
```

## API Endpoints

### GET /api/admin/users
Returns paginated user list:
```json
{
  "users": [
    {
      "id": "123",
      "email": "user@example.com",
      "role": "user",
      "createdAt": "2025-05-01T12:00:00Z"
    }
  ],
  "totalPages": 5
}
```

### POST /api/admin/users
Creates new user:
```json
{
  "email": "new@example.com",
  "password": "secure123",
  "role": "user"
}
```

### GET /api/admin/feedback
Returns paginated feedback list with user data:

```json
{
  "feedbacks": [
    {
      "id": "65d3a8b7e4b3d6f5a2c7e1f2",
      "userId": "65d3a8b7e4b3d6f5a2c7e1f3",
      "userEmail": "user@example.com",
      "userName": "John Doe",
      "type": "suggestion",
      "status": "open",
      "message": "Add more pronunciation exercises",
      "createdAt": "2025-05-08T02:46:00Z",
      "adminNotes": "Pending review",
      "resolvedAt": null
    }
  ],
  "totalPages": 3
}
```

Query Parameters:
- `page`: Page number (default: 1)
- `type`: Filter by feedback type (suggestion|bug|compliment)
- `status`: Filter by status (open|in-progress|resolved)
- `sort`: Sort field (createdAt|type|status)
- `order`: Sort order (asc|desc)

## Database Migrations

### add-user-roles.ts
Adds role field to all existing users:
```typescript
await db.collection('users').updateMany(
  { role: { $exists: false } },
  { $set: { role: 'user' } }
);
```

### create-first-admin.ts
Creates initial admin user if none exists:
```typescript
const adminExists = await db.collection('users').findOne({ role: 'admin' });
if (!adminExists) {
  await db.collection('users').insertOne({
    email: 'admin@example.com',
    password: await hash('admin123', 10),
    role: 'admin',
    createdAt: new Date()
  });
}
```

## Role-Based Access Control

Middleware example:
```typescript
export async function isAdmin(req: NextRequest) {
  const session = await getServerSession(authOptions);
  if (session?.user.role !== 'admin') {
    throw new Error('Unauthorized');
  }
}
```

## Redis Integration

Cache configuration for admin endpoints:
```typescript
const adminCache = {
  ttl: 300, // 5 minutes
  key: (req: NextRequest) => {
    const searchParams = req.nextUrl.searchParams;
    return `admin:users:${searchParams.get('page')}`;
  }
};
```

## Monitoring

### Acessando Métricas de Cache

1. **Via API Directamente**:
```bash
curl http://localhost:3000/api/cache-metrics
```

2. **Via Interface Admin**:
- Acesse `/admin/cache-metrics` no navegador
- Visualização gráfica das métricas
- Filtros por período e tipo de cache

3. **Programaticamente**:
```typescript
async function getCacheMetrics() {
  const res = await fetch('/api/cache-metrics');
  return await res.json();
}
```

### Exemplo Completo de Resposta:
```json
{
  "overview": {
    "hits": 142,
    "misses": 38,
    "hitRate": "78.89%"
  },
  "byType": {
    "transcription": {
      "hits": 85,
      "misses": 12,
      "hitRate": "87.63%"
    },
    "analysis": {
      "hits": 57,
      "misses": 26,
      "hitRate": "68.67%"
    }
  },
  "timeline": [
    {
      "hour": "2025-05-08T00:00:00Z",
      "hits": 15,
      "misses": 3
    },
    {
      "hour": "2025-05-08T01:00:00Z",
      "hits": 22,
      "misses": 5
    }
  ]
}
```

### Visualização na Interface:
```mermaid
pie
    title Cache Hit Rate
    "Hits" : 78.89
    "Misses" : 21.11
```
