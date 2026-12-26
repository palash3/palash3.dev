# Blog Map

A blog with a simple list of posts as its homepage, and a map of Bangalore in the style of a map app. On the map, topics are areas of the city and posts are pins. The map shows only roads and lakes, drawn from OpenStreetMap data served free by OpenFreeMap (no API key). It's plain HTML with no build step, so it runs on GitHub Pages as-is.

## Files

```
index.html             the homepage: banner, profile and list of posts
map.html               the map (its list of posts lives in the script near the top)
map-banner.jpg         still picture of the map, used as the homepage banner
posts/start-here.html  first post, and the template for new posts
.nojekyll              tells GitHub Pages to serve the files exactly as they are
CNAME                  your custom domain (edit it, see below)
```

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `blog`. Leave it empty.
2. Upload these files: on the repository page, click **Add file → Upload files**, drag in everything from this folder (the `posts` folder too) and click **Commit changes**.
   Or from a terminal:
   ```
   git init
   git add .
   git commit -m "First version of the blog"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/blog.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then click **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/blog/`.

## Connect your domain

1. Open `CNAME` and replace its single line with your domain, for example `palash3.dev`, then commit.
2. At your domain registrar, add DNS records:
   - For `palash3.dev`: a **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`
   - For the bare domain `palash3.dev`: four **A** records pointing to
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
3. In **Settings → Pages**, enter the domain under *Custom domain*. Once the DNS check passes, tick **Enforce HTTPS**.

DNS changes can take anywhere from a few minutes to a few hours to work.

## Add a post

1. Copy `posts/start-here.html` to a new file, for example `posts/tuning-pfc-and-ecn.html`, and write the post.
2. In `index.html`, add the post to the "Recent posts" list, or link its title if it's already there.
3. In `map.html`, find the `posts` list near the top of the script and set that post's `url`:
   ```js
   { id: 'post-4', topic: 'pfc', ..., lng: 77.639, lat: 12.9125, url: 'posts/tuning-pfc-and-ecn.html' }
   ```
   Posts with an empty `url` show a "Coming soon" label.
4. To add a new pin, add an entry to `posts`. `lng` and `lat` are its place on the map: right-click a spot on openstreetmap.org and choose *Show address* to get them.
5. Commit and push. The site updates within a minute or two.

Every pin has its own link: `yoursite.com/map.html#post-4` opens the map with that post selected. The homepage banner is a still picture, so replace `map-banner.jpg` when you want new pins to show there.
