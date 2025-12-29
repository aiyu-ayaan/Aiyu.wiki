# Portfolio Website Wiki

Welcome to the comprehensive documentation for the Portfolio Website project! This wiki provides detailed information about the project's features, setup, configuration, and usage.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Next.js](https://img.shields.io/badge/Next.js-15.0-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0-blue?logo=react)](https://reactjs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6.0-green?logo=mongodb)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](https://www.docker.com/)

## 📚 Quick Navigation

### Getting Started
- **[Quick Start Guide](Quick-Start)** - Get running in 5 minutes! ⚡
- **[Installation Guide](Installation‐Guide)** - Step-by-step installation instructions
- **[Configuration](Configuration)** - Environment variables and settings
- **[Docker Setup](Docker-Setup)** - Running with Docker (recommended)
- **[Manual Setup](Manual-Setup)** - Traditional Node.js installation

### Features & Usage
- **[Admin Panel](Admin-Panel)** - Complete admin panel documentation
- **[Content Management](Content-Management)** - Managing projects, blogs, and gallery
- **[Theme Customization](Theme-Customization)** - Creating and applying themes
- **[GitHub Integration](GitHub-Integration)** - Repository statistics and automation

### Development
- **[API Documentation](API-Documentation)** - REST API endpoints and usage
- **[Database Seeding](Database-Seeding)** - How to populate initial data
- **[Architecture](Architecture)** - Project structure and design patterns
- **[Database Schema](Database-Schema)** - MongoDB collections and models
- **[Contributing Guide](Contributing-Guide)** - How to contribute to the project

### Deployment
- **[Deployment Guide](Deployment-Guide)** - Production deployment options
- **[Security Guide](Security-Guide)** - Security best practices and hardening
- **[SEO Optimization](SEO-Optimization)** - Search engine optimization tips
- **[Monitoring](Monitoring)** - Health checks and performance monitoring

### Troubleshooting
- **[Common Issues](Common-Issues)** - Frequently encountered problems
- **[FAQ](FAQ)** - Frequently asked questions
- **[Debugging](Debugging)** - Debugging tips and tools

## 🎯 What is this Project?

A modern, responsive, and **fully customizable** portfolio website built with Next.js 15, Tailwind CSS, and MongoDB. This project showcases skills, detailed project case studies, blogs, and provides a way for visitors to contact you. It features a comprehensive **Admin Panel** for managing all content without touching code.

**Perfect for**: Developers, designers, freelancers, and tech professionals looking for a production-ready portfolio solution.

## ✨ Key Features

- 🎨 **21 Pre-built Themes** with live editor
- 🔧 **Complete Admin Panel** - No code changes needed
- 📝 **Blog System** with Markdown support
- 🖼️ **Gallery Management** with image optimization
- 📊 **GitHub Integration** for repository stats
- 🔒 **Enterprise Security** with Docker hardening
- 📱 **Fully Responsive** design
- ⚡ **SEO Optimized** with sitemap and meta tags
- 🚀 **Docker Ready** for easy deployment
- 📧 **Contact Form** with email integration

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/aiyu-ayaan/Aiyu.git
cd Aiyu

# Configure environment
cp .env.example .env
# Edit .env with your credentials

# Using Docker (Recommended)
npm run docker:build
npm run docker:up
npm run docker:verify

# 🚨 IMPORTANT: Seed database (FIRST TIME ONLY)
curl http://localhost:3000/api/seed

# Access at http://localhost:3000
# Admin Panel: http://localhost:3000/admin
```

**⚠️ Critical First Step**: After installation, you **MUST** visit `http://localhost:3000/api/seed` to populate the database with initial data. See [Quick Start Guide](Quick-Start) for details.

## 📖 Documentation Structure

This wiki is organized into the following sections:

1. **Getting Started** - Installation, configuration, and initial setup
2. **Features & Usage** - Detailed feature documentation and usage guides
3. **Development** - Technical documentation for developers
4. **Deployment** - Production deployment and optimization
5. **Troubleshooting** - Common issues and solutions

## 🤝 Getting Help

- **Issues**: Report bugs in [GitHub Issues](https://github.com/aiyu-ayaan/Aiyu/issues)
- **Discussions**: Ask questions in [GitHub Discussions](https://github.com/aiyu-ayaan/Aiyu/discussions)
- **Email**: Contact the maintainer at ayaan35200@gmail.com

## 📝 Recent Updates

- ✅ Added 21 pre-built theme presets
- ✅ Enhanced Docker security with crypto miner prevention
- ✅ Implemented blog automation API
- ✅ Added GitHub statistics integration
- ✅ Improved image optimization with HEIC support
- ✅ Added comprehensive admin panel features

## 🌟 Contributors

This project is maintained by [Aiyu Ayaan](https://github.com/aiyu-ayaan) and the open-source community.

**Want to contribute?** Check out our [Contributing Guide](Contributing-Guide)!

---

**Last Updated**: December 2025  
**Version**: 1.0.0  
**License**: MIT
