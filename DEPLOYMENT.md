# UNIOSUN Islamic CICS - Vercel Deployment Guide

This guide provides step-by-step instructions for deploying the UNIOSUN Islamic CICS Cooperative Society Management System to Vercel.

## 📋 Prerequisites

Before deploying, ensure you have:

- [x] A Vercel account ([sign up here](https://vercel.com))
- [x] A GitHub account
- [x] A Neon PostgreSQL database ([create one here](https://neon.tech))
- [x] Your codebase ready with all changes committed

## 🗄️ Step 1: Set Up Neon Database

### 1.1 Create Neon Project

1. Go to [Neon Console](https://console.neon.tech)
2. Click "Create Project"
3. Choose a project name (e.g., "uniosun-islamic-cics")
4. Select your region (preferably close to your users)
5. Click "Create Project"

### 1.2 Get Connection String

1. In your Neon dashboard, navigate to "Connection Details"
2. Copy the connection string - it looks like:
   ```
   postgresql://user:password@host/dbname?sslmode=require
   ```
3. **Save this connection string** - you'll need it for Vercel

### 1.3 Initialize Database Schema

You have two options:

#### Option A: Using Neon SQL Editor (Recommended)

1. In Neon dashboard, go to "SQL Editor"
2. Open the `server/db/schema.sql` file from your project
3. Copy the entire contents
4. Paste into the SQL Editor
5. Click "Run" to execute

#### Option B: Using psql Command Line

```bash
psql 'your-connection-string-here' -f server/db/schema.sql
```

### 1.4 Verify Tables Created

In the SQL Editor, run:
```sql
SELECT table_name FROM information_schema.tables WHERE table_schema = 'public';
```

You should see: `users`, `loans`, `withdrawals`, `monthly_deductions`

## 📦 Step 2: Push Code to GitHub

### 2.1 Initialize Git (if not already done)

```bash
git init
git add .
git commit -m "Initial commit - Ready for Vercel deployment"
```

### 2.2 Create GitHub Repository

1. Go to [GitHub](https://github.com)
2. Click "New Repository"
3. Name it (e.g., "uniosun-islamic-cics")
4. **Keep it Private** (contains sensitive code)
5. Click "Create Repository"

### 2.3 Push to GitHub

```bash
git remote add origin https://github.com/yourusername/your-repo-name.git
git branch -M main
git push -u origin main
```

## 🚀 Step 3: Deploy to Vercel

### 3.1 Import Project

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "Add New" → "Project"
3. Click "Import" next to your GitHub repository
4. Vercel will automatically detect the configuration

### 3.2 Configure Project Settings

**Framework Preset**: Vercel should auto-detect (or select "Other")

**Root Directory**: Leave as `./` (root)

**Build & Output Settings**:
- Build Command: `npm run vercel-build` (auto-detected from package.json)
- Output Directory: `client/build` (auto-detected)
- Install Command: `npm install` (default)

### 3.3 Add Environment Variables

Click "Environment Variables" and add the following:

| Name | Value | Notes |
|------|-------|-------|
| `DATABASE_URL` | Your Neon connection string | From Step 1.2 |
| `JWT_SECRET` | A strong random string (min 32 chars) | Generate one! |
| `NODE_ENV` | `production` | Required |
| `REACT_APP_API_URL` | `/api` | Relative path for Vercel |

#### Generate JWT Secret

Run this command to generate a secure JWT secret:

```bash
# On Linux/Mac
openssl rand -base64 32

# On Windows (PowerShell)
[Convert]::ToBase64String((1..32 | % { Get-Random -Minimum 0 -Maximum 256 }))
```

### 3.4 Deploy

1. Click "Deploy"
2. Wait for the build to complete (usually 2-5 minutes)
3. Once deployed, you'll get a URL like: `your-project.vercel.app`

## ✅ Step 4: Verify Deployment

### 4.1 Test the Application

1. Visit your Vercel URL
2. You should see the login page
3. Try registering a new user
4. Verify the database connection is working

### 4.2 Check API Health

Visit: `https://your-project.vercel.app/api/health`

Should return:
```json
{"status": "ok"}
```

### 4.3 Check Database Connection

Visit: `https://your-project.vercel.app/api/db`

Should return the current timestamp from PostgreSQL

## 🔧 Step 5: Post-Deployment Configuration

### 5.1 Create Admin User

1. Register through the UI: `https://your-project.vercel.app`
2. Use the email: `admin@uniosun.edu.ng`
3. Set a strong password
4. Manually update the user role in the database:

```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@uniosun.edu.ng';
```

### 5.2 Configure Custom Domain (Optional)

1. In Vercel Dashboard, go to your project → "Settings" → "Domains"
2. Add your custom domain
3. Follow DNS configuration instructions
4. Wait for DNS propagation (can take up to 48 hours)

### 5.3 Set Up Monitoring

1. Enable Vercel Analytics (Project → Analytics)
2. Monitor deployment logs (Project → Deployments → View Logs)
3. Set up error tracking if needed

## 🔄 Step 6: Managing Updates

### 6.1 Make Code Changes

```bash
# Make your changes
git add .
git commit -m "Description of changes"
git push origin main
```

Vercel will **automatically redeploy** on every push to main!

### 6.2 Rollback if Needed

1. Go to Vercel Dashboard → Your Project → "Deployments"
2. Find a previous successful deployment
3. Click "..." → "Promote to Production"

## 🐛 Troubleshooting

### Build Fails

**Error**: "Build failed" or npm install errors

**Solution**:
- Check the build logs in Vercel dashboard
- Ensure all dependencies are in `package.json`
- Try building locally first: `npm run build`

### Database Connection Fails

**Error**: "Error connecting to database"

**Solution**:
- Verify `DATABASE_URL` in Vercel environment variables
- Check Neon database is running
- Ensure connection string includes `?sslmode=require`
- Check IP allowlist in Neon (should allow all for Vercel)

### API Routes Not Working

**Error**: 404 on `/api/*` routes

**Solution**:
- Verify `api/index.js` exists
- Check `vercel.json` routing configuration
- Ensure `server/index.js` exports the app

### Frontend Can't Connect to API

**Error**: Network errors or CORS issues

**Solution**:
- Verify `REACT_APP_API_URL` is set to `/api` in Vercel
- Check browser console for actual errors
- Ensure CORS is configured in `server/index.js`

### Environment Variables Not Working

**Error**: `undefined` when accessing `process.env.*`

**Solution**:
- Redeploy after adding environment variables
- For React variables, ensure they start with `REACT_APP_`
- Check spelling and case sensitivity

## 📊 Monitoring & Maintenance

### Check Logs

```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# View logs
vercel logs your-project-url
```

### Database Backups

Neon automatically backs up your database. To manually export:

1. Go to Neon Dashboard
2. Navigate to your database
3. Use SQL Editor to export data or use pg_dump

### Performance Optimization

- Monitor response times in Vercel Analytics
- Optimize database queries if needed
- Consider adding database indexes for frequently queried fields
- Enable caching where appropriate

## 🔐 Security Best Practices

- ✅ Never commit `.env` file
- ✅ Use strong JWT_SECRET (changed from default)
- ✅ Keep dependencies updated
- ✅ Monitor Vercel security alerts
- ✅ Use HTTPS only (Vercel provides this automatically)
- ✅ Regularly backup database
- ✅ Implement rate limiting (already configured)
- ✅ Keep Neon connection string private

## 📞 Support

### Vercel Support
- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Community](https://github.com/vercel/vercel/discussions)

### Neon Support
- [Neon Documentation](https://neon.tech/docs)
- [Neon Discord](https://discord.gg/neon)

## ✨ Success Checklist

- [ ] Neon database created and schema initialized
- [ ] Code pushed to GitHub
- [ ] Vercel project created and configured
- [ ] Environment variables set in Vercel
- [ ] Application successfully deployed
- [ ] Can access the application at Vercel URL
- [ ] Database connection working
- [ ] Admin user created
- [ ] Testing completed successfully
- [ ] (Optional) Custom domain configured

---

**Congratulations!** 🎉 Your UNIOSUN Islamic CICS system is now live on Vercel!
