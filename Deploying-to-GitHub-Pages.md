### Deploying to GitHub Pages

1. `$ npx browserslist@latest --update-db`

2. Build: `$ npm run build` [production]

3. Make sure git knows about the generated folder `public/`:

`git add public && git commit -m "Initial public subtree commit"`

3. Use subtree push to send it to the gh-pages branch on GitHub:

`git subtree push --prefix public origin gh-pages`

4. Done! Published at: https://ryanamaral.com/tweb
