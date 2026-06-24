# How to Upload This Project to GitHub

Follow these steps to upload your MobileApp project to GitHub.

## Prerequisites

1. **Git installed** - Check by running: `git --version`
   - If not installed, download from: https://git-scm.com/downloads

2. **GitHub account** - Create one at: https://github.com/signup

## Step-by-Step Instructions

### Option 1: Using GitHub Desktop (Easiest)

1. **Download GitHub Desktop**
   - Go to: https://desktop.github.com/
   - Install and sign in with your GitHub account

2. **Add Your Project**
   - Open GitHub Desktop
   - Click "File" → "Add Local Repository"
   - Browse to: `C:/Users/Admin/Desktop/MobileApp`
   - Click "Add Repository"

3. **Create Repository on GitHub**
   - Click "Publish repository" button
   - Enter repository name: `MobileApp` (or your preferred name)
   - Add description (optional): "React Native Mobile Application"
   - Choose "Public" or "Private"
   - Uncheck "Keep this code private" if you want it public
   - Click "Publish repository"

4. **Done!** Your code is now on GitHub

### Option 2: Using Command Line (Git Bash/PowerShell)

#### Step 1: Initialize Git Repository

Open PowerShell or Git Bash in the MobileApp folder and run:

```bash
cd C:/Users/Admin/Desktop/MobileApp
git init
```

#### Step 2: Add All Files

```bash
git add .
```

#### Step 3: Create First Commit

```bash
git commit -m "Initial commit: React Native mobile app with navigation and screens"
```

#### Step 4: Create Repository on GitHub

1. Go to: https://github.com/new
2. Repository name: `MobileApp` (or your choice)
3. Description: "React Native Mobile Application"
4. Choose Public or Private
5. **DO NOT** initialize with README (we already have one)
6. Click "Create repository"

#### Step 5: Connect Local to GitHub

GitHub will show you commands. Use these (replace YOUR-USERNAME with your GitHub username):

```bash
git remote add origin https://github.com/YOUR-USERNAME/MobileApp.git
git branch -M main
git push -u origin main
```

**Example:**
```bash
git remote add origin https://github.com/johndoe/MobileApp.git
git branch -M main
git push -u origin main
```

#### Step 6: Enter Credentials

- Enter your GitHub username
- For password, use a **Personal Access Token** (not your account password)
  - Create token at: https://github.com/settings/tokens
  - Click "Generate new token (classic)"
  - Select scopes: `repo` (full control)
  - Copy the token and use it as password

### Option 3: Using VS Code (If you have VS Code)

1. **Open the project in VS Code**
   ```bash
   cd C:/Users/Admin/Desktop/MobileApp
   code .
   ```

2. **Initialize Git**
   - Click the Source Control icon (left sidebar)
   - Click "Initialize Repository"

3. **Stage and Commit**
   - Click "+" next to "Changes" to stage all files
   - Enter commit message: "Initial commit"
   - Click the checkmark to commit

4. **Publish to GitHub**
   - Click "Publish to GitHub" button
   - Choose repository name and visibility
   - Sign in to GitHub if prompted
   - Click "Publish"

## Updating Your Repository Later

After making changes to your code:

### Using GitHub Desktop:
1. Open GitHub Desktop
2. Review changes in the left panel
3. Enter commit message
4. Click "Commit to main"
5. Click "Push origin"

### Using Command Line:
```bash
git add .
git commit -m "Description of your changes"
git push
```

### Using VS Code:
1. Click Source Control icon
2. Stage changes (click "+")
3. Enter commit message
4. Click checkmark to commit
5. Click "..." → "Push"

## Common Git Commands

```bash
# Check status of your files
git status

# See commit history
git log

# Create a new branch
git checkout -b feature-name

# Switch branches
git checkout main

# Pull latest changes from GitHub
git pull

# View remote repository URL
git remote -v
```

## Troubleshooting

### "Git is not recognized"
- Install Git from: https://git-scm.com/downloads
- Restart your terminal after installation

### Authentication Failed
- Use Personal Access Token instead of password
- Create at: https://github.com/settings/tokens

### Permission Denied
- Make sure you're the owner of the repository
- Check if you're logged in to the correct GitHub account

### Large Files Warning
- The .gitignore file already excludes node_modules
- Never commit node_modules folder (it's huge!)

## Your Repository URL

After uploading, your repository will be at:
```
https://github.com/YOUR-USERNAME/MobileApp
```

Share this URL with others to show your project!

## Adding a Nice README Badge

Add this to the top of your README.md:

```markdown
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
```

## Next Steps

1. ✅ Upload to GitHub
2. 📝 Add screenshots to README
3. 🏷️ Add topics/tags to repository (react-native, mobile-app, expo)
4. ⭐ Share with others and get stars!

---

**Need Help?**
- GitHub Docs: https://docs.github.com/
- Git Tutorial: https://git-scm.com/docs/gittutorial