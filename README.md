# chriskoutroulis.github.io

Public pages for Chris Koutroulis's apps, served by GitHub Pages at https://chriskoutroulis.github.io/.

Each app has its own folder, named after the app, with its own pages:

- `mastersmith-pro/privacy-policy/`: MasterSmith Pro's privacy policy (linked from the app and its Google Play listing).
- `mastersmith-express/privacy-policy/`: MasterSmith Express's privacy policy (the same).

A new app gets a new folder the same way (e.g. `mastersmith-lite/privacy-policy/`) and a line in `index.html`.
Published addresses never change: an app's Play listing and the app itself link to them.
The contact address (the public developer email shown on Google Play) is in each privacy policy and in
`index.html`: when it changes in Play Console, change it everywhere here, and give a policy a new «Effective» date
whenever its content changes.
All pages share `style.css`. Plain HTML, no build step (`.nojekyll`).
