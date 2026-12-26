# Zihan Liu — Personal Website

Personal homepage, portfolio, and blog. Plain HTML/CSS, no build step.

## Deploy on GitHub Pages

1. Create a public repo named `zihanliu-se.github.io` on GitHub.
2. Push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Personal website"
   git branch -M main
   git remote add origin https://github.com/zihanliu-se/zihanliu-se.github.io.git
   git push -u origin main
   ```
3. Site goes live at https://zihanliu-se.github.io within a few minutes.

## Write a blog post

Copy `blog/welcome.html` to a new file in `blog/`, edit the content,
then add a link entry in the Blog section of `index.html`.
