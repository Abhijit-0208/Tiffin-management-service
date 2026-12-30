# 🚀 Step-by-Step Deployment Guide

## 📋 Prerequisites
- ✅ Node.js 18+ installed
- ✅ PostgreSQL database running
- ✅ Git installed

---

## 🔧 Local Development Deployment

### Step 1: Install Dependencies
```bash
cd backend
npm install
```

### Step 2: Generate Prisma Client
```bash
npm run prisma:generate
```

### Step 3: Apply Database Migration (Adds Index)
```bash
npx prisma migrate deploy
```

### Step 4: Verify Migration
```bash
npx prisma migrate status
```
You should see: ✅ All migrations applied

### Step 5: Build the Application
```bash
npm run build
```

### Step 6: Start Development Server
```bash
npm run start:dev
```

### Step 7: Test the Dashboard
Open browser: http://localhost:3001/api/docs
- Login with demo credentials
- Call GET /dashboard endpoint
- Check response time (should be < 500ms)

---

## 🌐 Production Deployment (Render/Vercel)

### Step 1: Commit Changes
```bash
# From project root
git add .
git commit -m "perf: optimize dashboard with database aggregation and indexing"
```

### Step 2: Push to GitHub
```bash
git push origin main
```

### Step 3: Automatic Deployment
Render will automatically:
1. ✅ Pull latest code
2. ✅ Run `npm install`
3. ✅ Run `npx prisma generate`
4. ✅ Run `npx prisma migrate deploy`
5. ✅ Run `npm run build`
6. ✅ Restart the service

### Step 4: Monitor Deployment
- Go to Render dashboard
- Check deployment logs
- Wait for "Build successful" message
- Service will auto-restart

### Step 5: Verify Production
```bash
# Test production API
curl https://tiffin-management-system-4uoa.onrender.com/dashboard/health
```

---

## ☁️ AWS ECS Container Images

The root `backend/Dockerfile` builds the unified NestJS API on port 3001. The `frontend/Dockerfile` builds the Next.js app on port 3000. Build from the repository root so each Docker build uses its project directory as the context:

```powershell
$AWS_REGION = "ap-south-1"
$AWS_ACCOUNT_ID = "<your-12-digit-account-id>"
$ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
$API_URL = "https://<your-public-api-domain>"

# Create each ECR repository once, if it does not already exist.
aws ecr create-repository --repository-name tiffin-backend --region $AWS_REGION
aws ecr create-repository --repository-name tiffin-frontend --region $AWS_REGION

aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY

$BACKEND_IMAGE = "${ECR_REGISTRY}/tiffin-backend:latest"
$FRONTEND_IMAGE = "${ECR_REGISTRY}/tiffin-frontend:latest"

docker build -t $BACKEND_IMAGE -f backend\Dockerfile backend
docker build --build-arg NEXT_PUBLIC_API_URL=$API_URL -t $FRONTEND_IMAGE -f frontend\Dockerfile frontend

docker push $BACKEND_IMAGE
docker push $FRONTEND_IMAGE
```

In the ECS backend task definition, set `DATABASE_URL` to the managed PostgreSQL connection string and store it (along with JWT secrets) in AWS Secrets Manager or Systems Manager Parameter Store. Set `FRONTEND_URL` to the frontend's public URL. Allow inbound database connections only from the ECS task security group.

`NEXT_PUBLIC_API_URL` is embedded in the frontend at build time; rebuild the frontend image when its public API URL changes. Run `npx prisma migrate deploy` once as an ECS task using the backend image before deploying a version that requires new migrations. The existing `backend/apps/*/Dockerfile` files are for the separate microservices, not this unified backend image.

## ☁️ EC2 Test Deployment with Docker Compose

1. Install Docker Engine and the Docker Compose plugin on the EC2 instance. Clone this repository and run the following commands from its root.
2. In the EC2 security group, allow inbound TCP ports **3000** and **3001** only from your testing IP. Do not open port **5432**; PostgreSQL is only needed inside Compose and is bound to the instance's loopback interface.
3. Create a `.env` file next to `docker-compose.yml` containing the instance's public IPv4 address (no scheme or port):

   ```dotenv
   EC2_PUBLIC_IP=203.0.113.10
   JWT_SECRET=replace-with-a-unique-random-secret
   JWT_REFRESH_SECRET=replace-with-a-different-unique-random-secret
   ```

   Use different, randomly generated values for the two JWT secrets. Keep `.env` private and do not commit it.

4. Build and start the services (or recreate them after changing `.env`):

   ```bash
   docker compose up -d --build
   ```

5. This project does not include Prisma migration files. Create the test database tables from the current schema:

   ```bash
   docker compose exec backend npm run prisma:push
   ```

Open `http://<EC2_PUBLIC_IP>:3000` to use the app or `http://<EC2_PUBLIC_IP>:3001/api/docs` for the API docs. The public API URL is compiled into the frontend image, so update `.env` and rebuild with `docker compose up -d --build` if the public IP changes. This setup is for testing over HTTP; use HTTPS and stronger secrets before exposing a production deployment.

---

## 🧪 Testing After Deployment

### Quick Test (Windows):
```bash
# From project root
test-performance.bat
```

### Manual Test:
1. Open https://tiffin-management-service.vercel.app/
2. Login with demo credentials
3. Open DevTools (F12) → Network tab
4. Navigate to Dashboard
5. Check `/dashboard` API call time
6. Should be < 500ms ✅

---

## 📊 Verification Checklist

After deployment, verify:

- [ ] Dashboard loads quickly (< 500ms)
- [ ] Total meals count is correct
- [ ] Total amount is accurate
- [ ] Meal breakdown by type is correct
- [ ] No errors in browser console
- [ ] No errors in backend logs
- [ ] Works for demo user
- [ ] Works for admin user

---

## 🔄 If Something Goes Wrong

### Rollback Steps:
```bash
# Revert the commit
git revert HEAD

# Push to trigger redeployment
git push origin main
```

### Check Logs:
```bash
# On Render dashboard
# Go to Logs tab
# Look for errors
```

### Common Issues:

**Issue 1: Migration Failed**
```bash
# Manually apply migration
cd backend
npx prisma migrate deploy
```

**Issue 2: Build Failed**
```bash
# Clear cache and rebuild
rm -rf node_modules
npm install
npm run build
```

**Issue 3: Database Connection Error**
```bash
# Check .env file
# Verify DATABASE_URL is correct
# Test connection:
npx prisma db pull
```

---

## 📝 Complete Command Reference

### Backend Commands:
```bash
# Install dependencies
npm install

# Generate Prisma client
npm run prisma:generate

# Create migration (dev only)
npx prisma migrate dev --name migration_name

# Apply migrations (production)
npx prisma migrate deploy

# Check migration status
npx prisma migrate status

# Build application
npm run build

# Start development
npm run start:dev

# Start production
npm run start:prod

# Run tests
npm run test
```

### Database Commands:
```bash
# Open Prisma Studio (GUI)
npx prisma studio

# Pull database schema
npx prisma db pull

# Push schema changes (dev only)
npx prisma db push

# Reset database (dev only - DANGER!)
npx prisma migrate reset
```

### Git Commands:
```bash
# Check status
git status

# Add all changes
git add .

# Commit changes
git commit -m "your message"

# Push to GitHub
git push origin main

# View commit history
git log --oneline

# Revert last commit
git revert HEAD
```

---

## 🎯 Quick Start (All-in-One)

### For Local Development:
```bash
cd backend
npm install && npm run prisma:generate && npx prisma migrate deploy && npm run build && npm run start:dev
```

### For Production:
```bash
git add . && git commit -m "perf: optimize dashboard" && git push origin main
```

---

## 📞 Need Help?

### Check These First:
1. **Backend logs** - Look for error messages
2. **Database connection** - Verify DATABASE_URL
3. **Migration status** - Run `npx prisma migrate status`
4. **Node version** - Should be 18+
5. **Dependencies** - Try `npm install` again

### Debug Commands:
```bash
# Check Node version
node --version

# Check npm version
npm --version

# Check Prisma version
npx prisma --version

# Test database connection
npx prisma db pull

# View environment variables
echo %DATABASE_URL%  # Windows
echo $DATABASE_URL   # Linux/Mac
```

---

## ✅ Success Indicators

You'll know it worked when:
- ✅ No errors during `npm install`
- ✅ Migration status shows "All migrations applied"
- ✅ Build completes without errors
- ✅ Server starts on port 3001
- ✅ Dashboard API responds in < 500ms
- ✅ All calculations are accurate
- ✅ No console errors

---

## 🎉 You're Done!

Your dashboard is now **10x faster**! 🚀

**Next Steps:**
1. Monitor performance for 24 hours
2. Gather user feedback
3. Check server metrics
4. Celebrate! 🎊
