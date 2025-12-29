# API Documentation

Complete REST API documentation for the Portfolio Website, including authentication, endpoints, request/response formats, and integration examples.

## 🔐 Authentication

### JWT Authentication

Most API endpoints require JWT authentication via Bearer token.

#### Login

**Endpoint**: `POST /api/auth/login`

**Request**:
```json
{
  "username": "admin",
  "password": "your_password"
}
```

**Response**:
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "username": "admin",
    "role": "admin"
  }
}
```

**Usage**:
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"your_password"}'
```

### API Key Authentication

Blog API uses API key authentication.

**Header**: `x-api-key: YOUR_BLOG_API_KEY`

## 📝 Projects API

### Get All Projects

**Endpoint**: `GET /api/projects`

**Query Parameters**:
- `status` (optional): `draft` or `published`
- `tag` (optional): Filter by tag
- `featured` (optional): `true` or `false`
- `limit` (optional): Number of projects (default: 20)
- `page` (optional): Page number (default: 1)

**Response**:
```json
{
  "success": true,
  "projects": [
    {
      "_id": "project_id",
      "title": "Project Title",
      "slug": "project-title",
      "description": "Brief description",
      "content": "Full markdown content",
      "featuredImage": "/uploads/project.jpg",
      "tags": ["react", "nextjs"],
      "techStack": ["React", "Next.js", "MongoDB"],
      "liveUrl": "https://example.com",
      "githubUrl": "https://github.com/user/repo",
      "status": "published",
      "featured": true,
      "views": 150,
      "createdAt": "2025-12-29T08:00:00Z",
      "updatedAt": "2025-12-29T08:00:00Z"
    }
  ],
  "pagination": {
    "total": 10,
    "page": 1,
    "pages": 1
  }
}
```

**Example**:
```bash
# Get all published projects
curl http://localhost:3000/api/projects?status=published

# Get featured projects
curl http://localhost:3000/api/projects?featured=true

# Get projects by tag
curl http://localhost:3000/api/projects?tag=react
```

### Get Single Project

**Endpoint**: `GET /api/projects/[slug]`

**Response**:
```json
{
  "success": true,
  "project": {
    "_id": "project_id",
    "title": "Project Title",
    "slug": "project-title",
    "description": "Brief description",
    "content": "Full markdown content",
    "featuredImage": "/uploads/project.jpg",
    "gallery": [
      "/uploads/screenshot1.jpg",
      "/uploads/screenshot2.jpg"
    ],
    "tags": ["react", "nextjs"],
    "techStack": ["React", "Next.js", "MongoDB"],
    "liveUrl": "https://example.com",
    "githubUrl": "https://github.com/user/repo",
    "githubStats": {
      "stars": 150,
      "forks": 25,
      "language": "JavaScript",
      "lastUpdated": "2025-12-20T10:00:00Z"
    },
    "status": "published",
    "featured": true,
    "views": 150,
    "createdAt": "2025-12-29T08:00:00Z",
    "updatedAt": "2025-12-29T08:00:00Z"
  }
}
```

**Example**:
```bash
curl http://localhost:3000/api/projects/my-awesome-project
```

### Create Project (Admin)

**Endpoint**: `POST /api/admin/projects`

**Authentication**: Required (JWT)

**Request**:
```json
{
  "title": "New Project",
  "description": "Brief description",
  "content": "# Project Details\n\nFull markdown content",
  "tags": ["react", "typescript"],
  "techStack": ["React", "TypeScript", "Tailwind CSS"],
  "liveUrl": "https://example.com",
  "githubUrl": "https://github.com/user/repo",
  "status": "published",
  "featured": true
}
```

**Response**:
```json
{
  "success": true,
  "project": { /* project object */ }
}
```

**Example**:
```bash
curl -X POST http://localhost:3000/api/admin/projects \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "New Project",
    "description": "Amazing project",
    "content": "# Details",
    "tags": ["react"],
    "status": "published"
  }'
```

### Update Project (Admin)

**Endpoint**: `PUT /api/admin/projects/[id]`

**Authentication**: Required (JWT)

**Request**: Same as Create Project

### Delete Project (Admin)

**Endpoint**: `DELETE /api/admin/projects/[id]`

**Authentication**: Required (JWT)

**Response**:
```json
{
  "success": true,
  "message": "Project deleted successfully"
}
```

## 📰 Blog API

### Get All Blogs

**Endpoint**: `GET /api/blogs`

**Query Parameters**:
- `status` (optional): `draft` or `published`
- `tag` (optional): Filter by tag
- `category` (optional): Filter by category
- `limit` (optional): Number of posts (default: 20)
- `page` (optional): Page number (default: 1)

**Response**:
```json
{
  "success": true,
  "blogs": [
    {
      "_id": "blog_id",
      "title": "Blog Post Title",
      "slug": "blog-post-title",
      "excerpt": "Brief summary",
      "content": "Full markdown content",
      "featuredImage": "/uploads/blog.jpg",
      "tags": ["javascript", "tutorial"],
      "category": "Development",
      "author": "Your Name",
      "status": "published",
      "publishedAt": "2025-12-29T08:00:00Z",
      "readingTime": 5,
      "views": 250,
      "createdAt": "2025-12-29T08:00:00Z",
      "updatedAt": "2025-12-29T08:00:00Z"
    }
  ],
  "pagination": {
    "total": 20,
    "page": 1,
    "pages": 2
  }
}
```

### Get Single Blog

**Endpoint**: `GET /api/blogs/[slug]`

**Response**:
```json
{
  "success": true,
  "blog": { /* full blog object */ }
}
```

### Create Blog Post (API Key)

**Endpoint**: `POST /api/blog/create`

**Authentication**: API Key (x-api-key header)

**Request**:
```json
{
  "title": "New Blog Post",
  "content": "# Hello World\n\nFull markdown content",
  "excerpt": "Brief summary",
  "tags": ["javascript", "tutorial"],
  "category": "Development",
  "status": "published",
  "featuredImage": "https://example.com/image.jpg"
}
```

**Response**:
```json
{
  "success": true,
  "blog": { /* blog object */ },
  "message": "Blog post created successfully"
}
```

**Example**:
```bash
curl -X POST http://localhost:3000/api/blog/create \
  -H "x-api-key: YOUR_BLOG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Automated Blog Post",
    "content": "# Hello\n\nThis is automated",
    "excerpt": "Auto-posted via API",
    "tags": ["automation"],
    "status": "published"
  }'
```

**JavaScript Example**:
```javascript
async function createBlogPost() {
  const response = await fetch('http://localhost:3000/api/blog/create', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': 'YOUR_BLOG_API_KEY'
    },
    body: JSON.stringify({
      title: 'New Blog Post',
      content: '# Hello World\n\nContent here',
      excerpt: 'Summary',
      tags: ['tech'],
      status: 'published'
    })
  });
  
  const data = await response.json();
  console.log(data);
}
```

**Notion Integration Example**:
```javascript
// n8n workflow or Zapier
const notion = await getNotionPage(pageId);
const markdown = convertToMarkdown(notion.content);

await fetch('https://yourdomain.com/api/blog/create', {
  method: 'POST',
  headers: {
    'x-api-key': process.env.BLOG_API_KEY,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    title: notion.title,
    content: markdown,
    excerpt: notion.excerpt,
    tags: notion.tags,
    status: 'published'
  })
});
```

## 🖼️ Gallery API

### Get All Gallery Items

**Endpoint**: `GET /api/gallery`

**Query Parameters**:
- `category` (optional): Filter by category
- `limit` (optional): Number of items
- `page` (optional): Page number

**Response**:
```json
{
  "success": true,
  "items": [
    {
      "_id": "item_id",
      "title": "Achievement Title",
      "description": "Description",
      "image": "/uploads/award.jpg",
      "category": "Award",
      "date": "2025-12-15T00:00:00Z",
      "url": "https://certificate.com",
      "order": 1,
      "createdAt": "2025-12-29T08:00:00Z"
    }
  ]
}
```

### Upload Gallery Image (Admin)

**Endpoint**: `POST /api/admin/gallery/upload`

**Authentication**: Required (JWT)

**Content-Type**: `multipart/form-data`

**Request**:
```javascript
const formData = new FormData();
formData.append('image', fileInput.files[0]);
formData.append('title', 'Achievement Title');
formData.append('description', 'Description');
formData.append('category', 'Award');
```

**Example**:
```bash
curl -X POST http://localhost:3000/api/admin/gallery/upload \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "image=@/path/to/image.jpg" \
  -F "title=My Achievement" \
  -F "description=Great achievement" \
  -F "category=Award"
```

## 📧 Contact API

### Submit Contact Form

**Endpoint**: `POST /api/contact`

**Request**:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "subject": "Project Inquiry",
  "message": "I'd like to discuss a project..."
}
```

**Response**:
```json
{
  "success": true,
  "message": "Message sent successfully"
}
```

**Example**:
```bash
curl -X POST http://localhost:3000/api/contact \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "subject": "Project Inquiry",
    "message": "Hello, I would like to work with you."
  }'
```

### Get Messages (Admin)

**Endpoint**: `GET /api/admin/messages`

**Authentication**: Required (JWT)

**Query Parameters**:
- `read` (optional): `true` or `false`
- `limit` (optional): Number of messages
- `page` (optional): Page number

**Response**:
```json
{
  "success": true,
  "messages": [
    {
      "_id": "message_id",
      "name": "John Doe",
      "email": "john@example.com",
      "subject": "Project Inquiry",
      "message": "Full message content",
      "read": false,
      "starred": false,
      "ip": "192.168.1.1",
      "userAgent": "Mozilla/5.0...",
      "createdAt": "2025-12-29T08:00:00Z"
    }
  ],
  "pagination": {
    "total": 50,
    "page": 1,
    "pages": 3
  }
}
```

## ⚙️ Configuration API

### Get Public Config

**Endpoint**: `GET /api/config`

**Response**:
```json
{
  "success": true,
  "config": {
    "siteName": "Your Portfolio",
    "siteDescription": "Portfolio website",
    "header": {
      "logo": "Aiyu",
      "navigation": [
        { "label": "Home", "href": "/" },
        { "label": "About", "href": "/about" }
      ]
    },
    "footer": {
      "copyrightText": "© 2025 Your Name",
      "socialLinks": [
        { "platform": "github", "url": "https://github.com/username" }
      ]
    },
    "theme": {
      "name": "VS Code Dark",
      "colors": { /* theme colors */ }
    }
  }
}
```

### Update Config (Admin)

**Endpoint**: `PUT /api/admin/config`

**Authentication**: Required (JWT)

**Request**:
```json
{
  "siteName": "New Site Name",
  "seoTitle": "New SEO Title",
  "openToWork": true
}
```

## 🔍 GitHub Integration API

### Fetch Repository Stats

**Endpoint**: `GET /api/github/repo`

**Query Parameters**:
- `url` (required): GitHub repository URL

**Response**:
```json
{
  "success": true,
  "stats": {
    "stars": 150,
    "forks": 25,
    "language": "JavaScript",
    "openIssues": 5,
    "lastUpdated": "2025-12-20T10:00:00Z",
    "description": "Repository description"
  }
}
```

**Example**:
```bash
curl "http://localhost:3000/api/github/repo?url=https://github.com/user/repo"
```

## 📊 Health Check API

### Health Check

**Endpoint**: `GET /api/health`

**Response**:
```json
{
  "status": "healthy",
  "timestamp": "2025-12-29T08:00:00Z",
  "database": "connected",
  "uptime": 86400,
  "memory": {
    "used": 150,
    "total": 512
  }
}
```

## 🔒 Rate Limiting

All API endpoints are rate-limited to prevent abuse:

- **Public Endpoints**: 100 requests per 15 minutes per IP
- **Admin Endpoints**: 200 requests per 15 minutes per user
- **Contact Form**: 5 submissions per hour per IP
- **Blog API**: 50 requests per hour per API key

**Rate Limit Headers**:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1703845200
```

**Rate Limit Exceeded**:
```json
{
  "success": false,
  "error": "Too many requests",
  "retryAfter": 300
}
```

## ❌ Error Responses

### Standard Error Format

```json
{
  "success": false,
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": { /* additional error info */ }
}
```

### HTTP Status Codes

- **200**: Success
- **201**: Created
- **400**: Bad Request
- **401**: Unauthorized
- **403**: Forbidden
- **404**: Not Found
- **429**: Too Many Requests
- **500**: Internal Server Error

### Common Errors

**Validation Error**:
```json
{
  "success": false,
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {
    "title": "Title is required",
    "email": "Invalid email format"
  }
}
```

**Authentication Error**:
```json
{
  "success": false,
  "error": "Invalid credentials",
  "code": "AUTH_ERROR"
}
```

**Not Found Error**:
```json
{
  "success": false,
  "error": "Resource not found",
  "code": "NOT_FOUND"
}
```

## 🔐 Security Best Practices

1. **Always use HTTPS** in production
2. **Never expose** JWT_SECRET or BLOG_API_KEY
3. **Rotate API keys** regularly
4. **Validate all inputs** on client and server
5. **Use rate limiting** to prevent abuse
6. **Log API usage** for monitoring
7. **Implement CORS** properly
8. **Sanitize user inputs** to prevent XSS

## 📚 Integration Examples

### Notion to Blog Automation (n8n)

```javascript
// n8n HTTP Request Node
{
  "method": "POST",
  "url": "https://yourdomain.com/api/blog/create",
  "headers": {
    "x-api-key": "{{$env.BLOG_API_KEY}}",
    "Content-Type": "application/json"
  },
  "body": {
    "title": "{{$json.title}}",
    "content": "{{$json.content}}",
    "excerpt": "{{$json.excerpt}}",
    "tags": "{{$json.tags}}",
    "status": "published"
  }
}
```

### RSS to Blog Import

```javascript
const Parser = require('rss-parser');
const parser = new Parser();

async function importFromRSS() {
  const feed = await parser.parseURL('https://example.com/rss');
  
  for (const item of feed.items) {
    await fetch('http://localhost:3000/api/blog/create', {
      method: 'POST',
      headers: {
        'x-api-key': process.env.BLOG_API_KEY,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        title: item.title,
        content: item.content,
        excerpt: item.contentSnippet,
        tags: item.categories,
        status: 'published',
        publishedAt: item.pubDate
      })
    });
  }
}
```

## 📚 Additional Resources

- **[Admin Panel Guide](Admin-Panel)** - Managing content via UI
- **[Security Guide](Security-Guide)** - API security best practices
- **[Deployment Guide](Deployment-Guide)** - Production API setup

---

**Next**: [Deployment Guide](Deployment-Guide) →

---

## 📖 Wiki Navigation

| Getting Started | Features | Development | Deployment | Help |
|----------------|----------|-------------|------------|------|
| [Quick Start](Quick-Start) | [Admin Panel](Admin-Panel) | [API Docs](API-Documentation) | [Deploy Guide](Deployment-Guide) | [Common Issues](Common-Issues) |
| [Installation](Installation-Guide) | [Admin Manual](Admin-Panel-Manual) | [API Legacy](API-Documentation-Legacy) | [Security](Security-Guide) | [GitHub](https://github.com/aiyu-ayaan/Aiyu) |
| [Configuration](Configuration) | | [DB Seeding](Database-Seeding) | | |

**[← Back to Home](Home)** | **[← Previous: Admin Panel](Admin-Panel)** | **Next: [Deployment Guide](Deployment-Guide) →**
