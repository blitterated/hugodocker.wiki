# Using Docker to build a blog with Hugo

Uses Arch because that distro has the most up to date versions of Hugo available.

## Start from scratch with Arch

### Run a basic Arch instance

Open a port for the Hugo server and bind mount the current host directory to the container's `blog/` directory.

```sh
docker run -it --rm --init \
           -v "$(pwd)":/blog \
           -w /blog  --name hugo \
           -p 1313:1313 \
           archlinux /bin/bash
```

Update package lists

```sh
pacman -Syy
```

Install Hugo

```sh
yes | pacman -S hugo
```

Install Git

```sh
yes | pacman -S git
```

### Start following the [Hugo Getting Started Tutorial](https://gohugo.io/getting-started/quick-start/) at step \#2

#### Create a new site ([#2](https://gohugo.io/getting-started/quick-start/#step-2-create-a-new-site))

```sh
hugo new site quickstart
```

__NOTE:__ If you get an error like the following, trying blowing away your local archlinux image and pulling down the latest. Then rerun.

```
hugo: /usr/lib/libstdc++.so.6: version `GLIBCXX_3.4.30' not found
```

#### Add a theme ([#3](https://gohugo.io/getting-started/quick-start/#step-3-add-a-theme))

```sh
cd quickstart
git init
git submodule add https://github.com/theNewDynamic/gohugo-theme-ananke.git themes/ananke
```

Add theme to config

```sh
echo theme = \"ananke\" >> config.toml
```

#### Add some content ([#4](https://gohugo.io/getting-started/quick-start/#step-4-add-some-content))

```sh
hugo new posts/my-first-post.md
```

Edit the file. I did this on the host in the mapped directory

```sh
vim quickstart/content/posts/my-first-post.md
```

Add some content below the generated front matter. It should look something like this:

```
---
title: "First Post"
date: 2022-05-05T23:02:02+00:00
draft: true
---
Welcome to the First Post.
```

#### Start the Hugo server ([#5](https://gohugo.io/getting-started/quick-start/#step-5-start-the-hugo-server))

We'll need to bind to all IPs within the container with `--bind "0.0.0.0"` or else the site will be unreachable from the host.

```sh
hugo server -D --bind "0.0.0.0"
```

#### Browse the running website on the host

[http://localhost:1313](http://localhost:1313)

