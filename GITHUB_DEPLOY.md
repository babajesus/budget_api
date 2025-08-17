# 🚀 Deploy Your Budget API to GitHub + Free Hosting

## Step 1: Upload to GitHub (5 minutes)

### 1. Create GitHub Repository
1. Go to [github.com](https://github.com)
2. Click **"New"** button (green button)
3. Name: `budget-tracker-api`
4. Make it **Public**
5. Click **"Create repository"**

### 2. Upload Your Files
**Option A: Upload via Web (Easiest)**
1. In your new repo, click **"uploading an existing file"**
2. Drag and drop all 7 files from your budget folder:
   - `budget_api.py`
   - `requirements.txt`
   - `Procfile`
   - `README.md`
   - `DEPLOY.md`
   - `.gitignore`
   - `GITHUB_DEPLOY.md` (this file)
3. Write commit message: "Initial API commit"
4. Click **"Commit changes"**

**Option B: Use Git Commands**
```bash
git init
git add .
git commit -m "Initial API commit"
git remote add origin https://github.com/yourusername/budget-tracker-api.git
git push -u origin main
```

---

## Step 2: Deploy to Free Hosting (10 minutes)

### 🌐 Option A: Railway.app (Recommended)
1. Go to [railway.app](https://railway.app)
2. Click **"Start a New Project"**
3. Choose **"Deploy from GitHub repo"**
4. Select your `budget-tracker-api` repo
5. Railway auto-detects Python and deploys!
6. Get your URL: `https://yourapp.railway.app`

### 🌐 Option B: Render.com
1. Go to [render.com](https://render.com)
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub repo
4. Settings:
   - **Runtime**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn budget_api:app`
5. Click **"Create Web Service"**
6. Get your URL: `https://yourapp.onrender.com`

### 🌐 Option C: Heroku (Classic)
```bash
# Install Heroku CLI first
heroku login
heroku create your-budget-api
git push heroku main
heroku open
```

---

## Step 3: Test Your Live API

### Your API will be available at:
- Railway: `https://yourapp.railway.app`
- Render: `https://yourapp.onrender.com`  
- Heroku: `https://your-budget-api.herokuapp.com`

### Test Commands:
```bash
# Replace YOUR_API_URL with your actual URL

# Get balance
curl https://YOUR_API_URL/balance

# Add income
curl -X POST https://YOUR_API_URL/income \
  -H "Content-Type: application/json" \
  -d '{"amount": 1000, "description": "Salary"}'

# Get transactions
curl https://YOUR_API_URL/transactions
```

---

## 🎯 What You'll Have:

✅ **GitHub Repository** - Your code is backed up and public
✅ **Live API URL** - Anyone can use your budget tracker
✅ **Free Hosting** - No monthly costs
✅ **Auto-Deploy** - Push to GitHub = auto-updates
✅ **Professional Portfolio** - Show employers your API skills

---

## 🔗 Share Your API:

**GitHub Repo**: `https://github.com/yourusername/budget-tracker-api`
**Live API**: `https://yourapp.railway.app`

People can now use your budget tracker from anywhere! 🌍

---

## 🆘 Need Help?

If you get stuck on any step:
1. Check the error messages carefully
2. Try the alternative hosting platforms
3. Your files are already set up correctly - just follow the upload steps!

**You've got this!** 💪
