Write a new post

cd ~/jsonvoorhees
hugo new content posts/my-post-title.md
Creates the file with front matter filled in. The filename becomes the URL, so keep it lowercase and hyphenated.
Preview while writing

hugo server -D
Opens at http://localhost:1313. Live-reloads as you save. -D shows drafts. Ctrl-C to stop.


Publish
Set draft: false in the post's front matter, then:

blogdeploy
git add -A && git commit -m "new post" && git push
First command puts it live. Second backs it up. They're independent — pushing to git alone changes nothing public.

Front matter reference

---
title: "Fable's log4shell"     # double quotes if it has an apostrophe
date: 2026-09-23T10:00:00-04:00
draft: false                    # true = invisible on the live site
weight: 1                       # pins to top of list; omit for normal posts
tags: ["fable", "prompt-injection"]
cover:
  image: "/images/thumb.png"
---

Images

mkdir -p static/images
cp ~/Desktop/shot.png static/images/
Reference as ![alt](/images/shot.png). Leading slash required.
Edit an existing page
bash
open content/about.md          # or disclosure.md, or posts/whatever.md
Then blogdeploy as usual. Nothing special about the standalone pages.


Config changes
hugo.toml. Menu entries, site title, theme params. Remember [[menu.main]] blocks go last in the file.

Check the live site

curl -sSI https://jsonvoorhees.sh/ | head -1
200 is good.
When something doesn't appear
Ninety percent of the time it's draft: true. hugo server -D shows drafts, blogdeploy skips them silently with no error. Check the front matter first.
One gotcha specific to your setup: date in the future also hides a post from the build. If hugo new stamps it with a time later than your deploy, it won't publish until that time passes.