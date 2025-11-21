# AWS Quick Start Guide

## ✅ Yes, you can deploy to AWS!

Your app is already deployed on Render, and AWS deployment is very similar. Here's the quickest way:

## 🚀 Fastest Path: AWS Amplify (10 minutes)

### Step 1: Push to GitHub
```bash
git add .
git commit -m "Prepare for AWS deployment"
git push
```

### Step 2: Deploy to Amplify
1. Go to [AWS Amplify Console](https://console.aws.amazon.com/amplify/)
2. Click "New app" → "Host web app"
3. Connect your GitHub repository
4. Amplify will auto-detect your Vite app
5. Add environment variable: `VITE_API_URL` = your backend URL
6. Click "Save and deploy"

### Step 3: Deploy Backend (if using Amplify for backend)
- Option A: Use same Amplify app (configure build settings for backend)
- Option B: Use Elastic Beanstalk (see below)

---

## 🎯 Alternative: Elastic Beanstalk for Backend

If you want to deploy backend separately:

### Backend Deployment (Elastic Beanstalk)

1. **Install EB CLI** (if not installed):
   ```bash
   pip install awsebcli
   ```

2. **Initialize EB**:
   ```bash
   cd CarProject/backend
   eb init -p node.js --region us-east-1
   ```

3. **Create environment**:
   ```bash
   eb create car-backend-env
   ```

4. **Deploy**:
   ```bash
   eb deploy
   ```

5. **Get URL**:
   ```bash
   eb open
   ```
   Copy the URL and use it as `VITE_API_URL`

### Frontend Deployment (S3 + CloudFront)

1. **Build frontend**:
   ```bash
   cd CarProject
   npm install
   npm run build
   ```

2. **Upload to S3**:
   - Create S3 bucket in AWS Console
   - Enable static website hosting
   - Upload `dist/` folder contents

3. **Set up CloudFront** (optional):
   - Create CloudFront distribution
   - Point to S3 bucket
   - Use CloudFront URL for your app

---

## 📋 What You Need

- AWS Account (free tier available)
- Your code pushed to GitHub/GitLab
- Backend URL (from Render or new AWS deployment)

---

## 🔗 Key Differences from Render

| Render | AWS |
|--------|-----|
| `render.yaml` config | `amplify.yml` or Elastic Beanstalk config |
| Free tier spins down | AWS free tier more generous |
| Auto-deploy from Git | Auto-deploy from Git (Amplify) |
| Simple environment vars | Simple environment vars |

---

## 💡 Recommendation

**Start with AWS Amplify** - It's the closest to Render's simplicity:
- ✅ One-click deployment
- ✅ Auto-deploy from Git
- ✅ Free tier
- ✅ HTTPS included
- ✅ Environment variables support

Then move to separate services (S3 + EB) if you need more control.

---

## 📚 Full Guide

See `AWS_DEPLOYMENT.md` for detailed instructions on all deployment options.

---

## ⚠️ Important Notes

1. **Environment Variables**: Make sure to set `VITE_API_URL` in your AWS deployment settings
2. **Backend URL**: Update frontend to point to your new AWS backend URL
3. **CORS**: Your backend already has CORS configured for `origin: '*'`, so it should work
4. **Data Persistence**: Your backend uses `data.json` file - for production, consider using a database (RDS, DynamoDB)

---

Ready to deploy? Start with AWS Amplify - it's the easiest! 🚀


