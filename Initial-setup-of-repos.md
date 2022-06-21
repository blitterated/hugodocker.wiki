This if for the setup of __this__ repo, not project repos using this tool.

### setup src/ directory

```sh
git init
git config user.name "blitterated"
git config user.email "blitterated@protonmail.com"
git add Dockerfile
git add .gitignore
git add .dockerignore
gc -m "Initial commit"
git remote add origin ghblit:blitterated/hugodocker.git
git push -u origin master
```

### clone and setup wiki

Setup wiki with Homepage on GH first

```sh
git clone ghblit:blitterated/hugodocker.wiki.git
git config user.name "blitterated"
git config user.email "blitterated@protonmail.com"
```

