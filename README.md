# n8n - Workflow Automation Platform

A repository for n8n workflow automation platform - a fair-code workflow automation solution with native AI capabilities.

## About n8n

**n8n** is a powerful, self-hosted workflow automation platform that lets you:

- 🔗 **Connect 400+ apps and services** through native integrations
- ⚙️ **Build complex workflows** with visual building or custom code
- 🤖 **Integrate AI capabilities** directly into your automations
- 🏠 **Self-host or use cloud** - complete control over your data
- 💻 **Mix visual building with code** - flexible workflow creation

## Key Features

### 1. Visual Workflow Builder
- Drag-and-drop workflow design
- Pre-built nodes for common tasks
- Real-time workflow testing
- Version control for workflows

### 2. 400+ Integrations
- Native connectors for popular services
- HTTP/REST API support
- Webhook support for custom triggers
- OAuth authentication for secure connections

### 3. AI Integration
- LLM integration (OpenAI, Anthropic, etc.)
- AI-powered data processing
- Natural language processing capabilities
- Intelligent workflow automation

### 4. Deployment Options
- **Self-Hosted**: Run on your own infrastructure
- **Docker**: Container-based deployment
- **Cloud**: n8n-managed cloud hosting
- **Kubernetes**: Enterprise-grade deployments

### 5. Code Support
- Custom JavaScript nodes
- Python integration
- SQL query builder
- Expression editor for dynamic values

## Installation

### Prerequisites
- Node.js 18.x or higher
- npm 9.x or higher
- Docker (for containerized deployment)
- PostgreSQL (recommended for production)

### Option 1: Docker (Recommended)

```bash
# Pull the latest n8n image
docker pull n8nio/n8n

# Run n8n container
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -e DB_TYPE=postgresdb \
  -e DB_POSTGRESDB_HOST=postgres \
  -e DB_POSTGRESDB_PORT=5432 \
  -e DB_POSTGRESDB_DATABASE=n8n \
  -e DB_POSTGRESDB_USER=n8n \
  -e DB_POSTGRESDB_PASSWORD=yourpassword \
  n8nio/n8n
```

### Option 2: Docker Compose

```bash
# Create docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: n8n
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: yourpassword
    volumes:
      - postgres_data:/var/lib/postgresql/data

  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: n8n
      DB_POSTGRESDB_USER: n8n
      DB_POSTGRESDB_PASSWORD: yourpassword
    depends_on:
      - postgres

volumes:
  postgres_data:

# Start services
docker-compose up -d
```

### Option 3: npm Install

```bash
# Install n8n globally
npm install -g n8n

# Start n8n
n8n
```

Access n8n at: `http://localhost:5678`

## Quick Start Guide

### 1. First Time Setup
1. Open `http://localhost:5678` in your browser
2. Create admin account
3. Set credentials for integrations
4. Build your first workflow

### 2. Creating a Workflow

1. Click "New Workflow"
2. Click "+" to add nodes
3. Select trigger (e.g., Webhook, Schedule, etc.)
4. Add action nodes (e.g., HTTP Request, Send Email, etc.)
5. Connect nodes with data flowing left to right
6. Test workflow with "Test" button
7. Enable and activate workflow

### 3. Example: Send Email on Webhook

```
[Webhook Trigger] 
    ↓
[Set Email Body]
    ↓
[Send Email Node]
    ↓
[Return Response]
```

## Common Workflows

### Email on Schedule
Send digest emails every morning with daily data

### Lead Enrichment
Capture form submissions → Enrich with external data → Store in database

### Social Media Cross-Post
Write once → Auto-post to Twitter, LinkedIn, Facebook

### Data Synchronization
Sync data between CRM, accounting software, and project management tools

### AI-Powered Automation
Use ChatGPT to generate content → Format → Publish automatically

## Configuration

### Environment Variables

```env
# Server
PORT=5678
NODE_ENV=production

# Database
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=localhost
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=secure_password

# Security
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=secure_password

# API
N8N_PROTOCOL=https
N8N_HOST=yourdomain.com
N8N_PORT=443
```

### Credentials Management

1. Go to Credentials in sidebar
2. Click "New Credentials"
3. Select service (e.g., Gmail, Slack, etc.)
4. Enter API keys/tokens
5. Save credentials securely

## API

### Execute Workflow via Webhook

```bash
curl -X POST http://localhost:5678/webhook/unique_webhook_name \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'
```

### API Endpoints

- `GET /api/v1/workflows` - List workflows
- `POST /api/v1/workflows` - Create workflow
- `GET /api/v1/workflows/:id` - Get workflow details
- `POST /api/v1/workflows/:id/execute` - Execute workflow
- `GET /api/v1/executions` - View execution history

## Troubleshooting

### Port Already in Use
```bash
# Change port
docker run -p 8080:5678 n8nio/n8n
```

### Database Connection Issues
```bash
# Verify PostgreSQL is running
docker ps | grep postgres

# Check logs
docker logs n8n
```

### Workflow Not Triggering
1. Verify trigger is enabled
2. Check webhook URL is correct
3. Review execution logs
4. Test with manual execution first

## Performance Tips

1. **Use batching** for large data sets
2. **Add rate limiting** for API calls
3. **Cache credentials** in memory
4. **Use conditional flows** to reduce unnecessary nodes
5. **Monitor execution times** and optimize slow nodes
6. **Enable pagination** for large data imports

## Security Best Practices

✅ Always use HTTPS in production  
✅ Keep credentials secure and encrypted  
✅ Use strong admin passwords  
✅ Enable authentication and authorization  
✅ Regularly backup workflows and data  
✅ Monitor logs for suspicious activity  
✅ Keep n8n updated to latest version  
✅ Use API tokens instead of passwords  

## Useful Resources

- [Official Documentation](https://docs.n8n.io)
- [Workflow Templates](https://n8n.io/workflows)
- [Community Forum](https://community.n8n.io)
- [Video Tutorials](https://www.youtube.com/@n8n-automation)
- [GitHub Repository](https://github.com/n8n-io/n8n)

## Support

- 📖 [Documentation](https://docs.n8n.io)
- 💬 [Community Support](https://community.n8n.io)
- 🐛 [Report Issues](https://github.com/n8n-io/n8n/issues)
- 💼 [Professional Support](https://n8n.io/services)

## License

n8n is available under a fair-code license. See LICENSE file for details.

---

For the latest version and updates, visit [n8n.io](https://n8n.io)