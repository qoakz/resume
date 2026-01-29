# Setup Guide - Resume Repository

## ✅ Repository Setup Complete!

Your resume repository has been successfully pushed to GitHub at: **https://github.com/qoakz/resume**

## 📋 What's Included

- ✅ `README.md` - Repository description and links
- ✅ `resume.md` - Markdown version of your resume
- ✅ `index.html` - Beautiful HTML version for GitHub Pages
- ✅ `LICENSE` - MIT License (open source)
- ✅ `.gitignore` - Git ignore rules
- ✅ `.github/workflows/deploy.yml` - GitHub Pages deployment workflow

## 🚀 Enable GitHub Pages

To make your resume live at `https://qoakz.github.io/resume/`:

1. Go to your repository: https://github.com/qoakz/resume
2. Click on **Settings** (top menu)
3. Scroll down to **Pages** (left sidebar)
4. Under **Source**, select:
   - **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**
6. Wait 1-2 minutes for GitHub Pages to deploy
7. Your resume will be live at: **https://qoakz.github.io/resume/**

## 📝 Updating Your Resume

To update your resume in the future:

```bash
cd C:\Users\Dell\resume-portfolio
# Make your changes to resume.md or index.html
git add .
git commit -m "Update resume"
git push
```

GitHub Pages will automatically update within a few minutes!

## 🔗 Open Source Links

- **Repository**: https://github.com/qoakz/resume
- **GitHub Pages**: https://qoakz.github.io/resume/ (after enabling Pages)
- **Raw Markdown**: https://raw.githubusercontent.com/qoakz/resume/main/resume.md

## 📄 Adding PDF Version

If you want to add a PDF version:

1. Place your PDF file in the repository as `resume.pdf`
2. Run:
   ```bash
   git add resume.pdf
   git commit -m "Add PDF resume"
   git push
   ```

## 🎨 Customization

You can customize the HTML resume by editing `index.html`. The styles are embedded in the `<style>` tag, so you can easily modify colors, fonts, and layout.

---

**Your resume is now open source and ready to share!** 🎉

