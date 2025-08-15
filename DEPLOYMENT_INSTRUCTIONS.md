# GitHub Pages Deployment Instructions

## 🎯 Quick Setup

### Method 1: GitHub CLI (Recommended)
```bash
# Navigate to deployment folder
cd privacy-policy-deployment

# Initialize git repository
git init
git add .
git commit -m "Initial privacy policy deployment"

# Create GitHub repository (replace [username] with your GitHub username)
gh repo create attention-trainer-privacy --public --source=. --remote=origin --push

# Enable GitHub Pages
gh api repos/:owner/attention-trainer-privacy/pages \
  --method POST \
  --field source.branch=main \
  --field source.path=/
```

### Method 2: Manual Setup
1. **Create GitHub Repository**:
   - Go to https://github.com/new
   - Repository name: `attention-trainer-privacy`
   - Make it public
   - Don't initialize with README (we have our own)

2. **Upload Files**:
   - Drag and drop all files from `privacy-policy-deployment/` folder
   - Or use git commands:
     ```bash
     cd privacy-policy-deployment
     git init
     git add .
     git commit -m "Initial privacy policy deployment"
     git branch -M main
     git remote add origin https://github.com/[username]/attention-trainer-privacy.git
     git push -u origin main
     ```

3. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: "Deploy from a branch"
   - Branch: "main"
   - Folder: "/ (root)"
   - Click Save

## 🔗 Final URL
Your privacy policy will be available at:
`https://[username].github.io/attention-trainer-privacy/privacy-policy.html`

## ✅ Verification
1. Wait 5-10 minutes for GitHub Pages to build
2. Visit the URL to confirm it works
3. Copy the URL for Chrome Web Store submission

## 📝 Update Chrome Web Store Submission
Once deployed, update:
- `chrome-store-submission/SUBMISSION_CHECKLIST.md`
- Chrome Web Store listing form → Privacy Policy URL field

---

**Next Step**: Run the deployment commands above!
