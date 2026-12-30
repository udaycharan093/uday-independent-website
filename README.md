# Uday — independent personal website
Standalone static website. No ChatGPT, framework, build step or external scripts. Every file is yours.

## Open and edit on Windows
Extract ZIP, open folder in VS Code (File → Open Folder) and double-click index.html in File Explorer. Change data.js for public biography, skills, projects, media and resources. Edit CSS variables in style.css to change colors; edit HTML for layout. Refresh browser after saving.

Use editor.html to add a public YouTube playlist, lecture or Instagram reel: select type, paste direct HTTPS link and title, add to draft, then Download data.js and replace the original file. The editor only downloads a file and does not write to GitHub, authenticate, or store passwords. Preserve JSON field names; do not put private information in any public site file.

Add projects by copying an object in data.js with a unique lowercase hyphenated ID and relevant RTL, DV or Embedded tags. Add resources with public links you have permission to share. Keep academic and training projects accurately labelled; no fake media are included.

## GitHub Pages
In your repository, commit every website file including .nojekyll to main at root. For standard free GitHub Pages hosting the repository must be public; confirm you are comfortable publishing all source and content before changing visibility. Private repository can hold/edit files and run locally without publication. From repository Settings → Pages choose Deploy from a branch, main / root, Save. Wait for successful deployment; GitHub displays URL. Updates: edit files and commit; Pages rebuilds. Never commit access tokens or passwords.

## Editing with Git
Clone your existing private repository in a terminal:
```
git clone https://github.com/udaycharan093/uday-independent-website.git
cd uday-independent-website
```
Open this folder in VS Code. After changes:
```
git status
git add .
git commit -m "Update website content"
git push origin main
```
Use supported GitHub authentication. Review `git status` before committing; don't include your private records, credentials or unrelated files.

## Privacy and limitations
This site is separate from UdayVerse, not connected to ChatGPT or paid services. No server, private workspace, database, automatic job radar, payments, cloud sync or contact form. Technical labs are educational visualizations, not actual SystemVerilog execution or measured hardware traces. Social links open externally. Hosting terms and availability depend on GitHub; custom domains may cost money. No paid ChatGPT plan is needed to open or edit the files.

Pages: home, portfolio, learning, resources, YouTube, Instagram, contact, content editor. data.js is editable content, style.css styles, app.js rendering, lab.js educational models, editor.js local export. .nojekyll is GitHub Pages compatibility; icon.svg is original monogram. Optional source test: node test.cjs (Node is not needed to open/publish).
