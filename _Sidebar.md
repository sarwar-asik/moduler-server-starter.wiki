## 🔧 Prerequisites

Before running this server, ensure you have the following installed and configured:

### System Requirements

- **Node.js**: Version 18.0 or higher
- **npm**: Version 8.0 or higher (or yarn 1.22+)
- **MongoDB**: Version 5.0 or higher
- **Git**: For version control

### Required Software

#### Database
- **MongoDB Atlas** (recommended for production) or **Local MongoDB installation**
  - Create a database and obtain connection string
  - Ensure MongoDB is running and accessible

#### Development Tools
- **TypeScript**: Globally installed (`npm install -g typescript`)
- **ts-node-dev**: For development (included in devDependencies)
- **Code Editor**: VS Code (recommended with extensions)

### Environment Configuration

#### Required Environment Variables
Create a `.env` file in the app directory with the following variables:

```env
# Essential Configuration
NODE_ENV=development
PORT=3000
SERVER_NAME=my-server
DB_URL=mongodb://localhost:27017/mydatabase

# Security (Required)
JWT_SECRET=your-super-secret-jwt-key
JWT_REFRESH_SECRET=your-super-secret-refresh-key

# Server URLs
SERVER_URL=http://localhost:3000
ALLOWED_ORIGINS=http://localhost:3000
```

#### Optional Services (Configure as needed)

**Email Service (SMTP)**
```env
SMTP_HOST=smtp.your-provider.com
SMTP_PORT=587
SMTP_SERVICE=YourEmailService
SMTP_MAIL=your-email@domain.com
SMTP_PASSWORD=your-email-password
```

**AWS S3 (For file uploads)**
```env
S3_ACCESS_KEY_ID=your-aws-access-key
S3_SECRET_ACCESS_KEY=your-aws-secret-key
S3_BUCKET=your-bucket-name
S3_REGION=your-aws-region
```

**Payment Processing (Stripe)**
```env
STRIPE_SECRET_KEY=your-stripe-secret-key
```

### Network & Security

- **Firewall**: Ensure port 3000 (or your configured port) is open
- **CORS**: Configure allowed origins in environment variables
- **SSL Certificate**: For production HTTPS setup

### Development Environment Setup

#### VS Code Extensions (Recommended)
- TypeScript and JavaScript Language Features
- ESLint
- Prettier
- MongoDB for VS Code
- Thunder Client (for API testing)

#### Global Dependencies
```bash
npm install -g typescript ts-node pm2
```

### Production Requirements

#### Process Manager
- **PM2**: For production process management
  ```bash
  npm install -g pm2
  ```

#### Docker (Optional)
- **Docker**: Version 20.0 or higher
- **Docker Compose**: Version 2.0 or higher

#### Monitoring & Logging
- **Winston**: Configured for file logging (included)
- **Log rotation**: Automatically handled by winston-daily-rotate-file

### Performance Considerations

- **Memory**: Minimum 512MB RAM (2GB+ recommended for production)
- **CPU**: Multi-core processor recommended
- **Storage**: At least 1GB free space for logs and uploads
- **Network**: Stable internet connection for external services

### Quick Verification

Run these commands to verify your setup:

```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Check MongoDB connection (if local)
mongosh --eval "db.runCommand({ping: 1})"

# Check TypeScript
tsc --version

# Verify environment variables
cat .env.example
```

### Common Issues & Solutions

#### Port Already in Use
```bash
# Find process using port 3000
lsof -ti:3000

# Kill process
kill -9 <PID>
```

#### MongoDB Connection Issues
- Verify MongoDB is running: `brew services list | grep mongodb`
- Check connection string format
- Ensure database permissions are correct

#### Environment Variables Not Loading
- Verify `.env` file is in the correct directory (`/app/.env`)
- Check file permissions
- Ensure no trailing spaces in variable names