
# Make branch before writing code

```Shell
git branch
//→ *master (make sure your on the master)

git checkout -b your-branch-name
```

### sample
```Shell
git checkout -b fix-contact-page-layout
```
<br />

  

# Upload to Github
```Shell
git add file-name-here

git status    // check which file you will upload 

git commit -m "commit message here"

git push origin HEAD
```

### sample
```Shell
git add Header.jsx

git commit -m "Added hamburger menu on the header"

git push origin HEAD
```