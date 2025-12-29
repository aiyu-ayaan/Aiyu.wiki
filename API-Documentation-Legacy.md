# API Documentation (Legacy - See Wiki)

> **📚 This documentation has been migrated to the GitHub Wiki for better organization and searchability.**
>
> **Please visit**: **[API Documentation Wiki](https://github.com/aiyu-ayaan/Aiyu/wiki/API-Documentation)**
>
> The wiki version includes:
> - Complete REST API reference
> - Authentication examples
> - Request/Response formats
> - Integration tutorials
> - Rate limiting details
> - Security best practices

---

## Quick Reference

For the complete and up-to-date API documentation, see:

### Wiki Pages
- **[API Documentation](https://github.com/aiyu-ayaan/Aiyu/wiki/API-Documentation)** - Complete API reference
- **[Database Seeding](https://github.com/aiyu-ayaan/Aiyu/wiki/Database-Seeding)** - Initial data population
- **[Security Guide](https://github.com/aiyu-ayaan/Aiyu/wiki/Security-Guide)** - API security
- **[Admin Panel](https://github.com/aiyu-ayaan/Aiyu/wiki/Admin-Panel)** - UI alternative to API

### Quick Links
- Authentication: `POST /api/auth/login`
- Projects: `GET /api/projects`
- Blogs: `GET /api/blogs`
- Gallery: `GET /api/gallery`
- Contact: `POST /api/contact`
- Health Check: `GET /api/health`

---

## Authentication Overview

The API supports two methods:
1. **JWT Token** - For admin panel access
2. **API Key** - For blog automation (`x-api-key` header)

See the [API Documentation](API-Documentation) for detailed authentication examples.

---

**For complete documentation, visit the [Home](Home) page**

---

## 📖 Wiki Navigation

| Getting Started | Features | Development | Deployment | Help |
|----------------|----------|-------------|------------|------|
| [Quick Start](Quick-Start) | [Admin Panel](Admin-Panel) | [API Docs](API-Documentation) | [Deploy Guide](Deployment-Guide) | [Common Issues](Common-Issues) |
| [Installation](Installation-Guide) | [Admin Manual](Admin-Panel-Manual) | [API Legacy](API-Documentation-Legacy) | [Security](Security-Guide) | [GitHub](https://github.com/aiyu-ayaan/Aiyu) |
| [Configuration](Configuration) | | [DB Seeding](Database-Seeding) | | |

**[← Back to Home](Home)** | **See Current: [API Documentation](API-Documentation)**
