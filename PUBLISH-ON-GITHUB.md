# Publishing Math Practice on GitHub Pages

These steps put the app online at a public link, such as `https://your-username.github.io/math-practice/`, that opens on any phone or computer. It is free and needs only a GitHub account.

## What to upload

This folder holds three files. Upload two of them:

| File | Upload? | What it is |
|---|---|---|
| `index.html` | Yes | The whole app |
| `README.md` | Yes | The repository's front page |
| `PUBLISH-ON-GITHUB.md` | No | This guide, for you |

## Option A: in the browser (no tools needed)

1. **Sign in** at [github.com](https://github.com) with the account you want to publish from.
2. **Create a repository.** Click **+** at the top right, then **New repository**.
   - **Repository name:** for example `math-practice`. The name becomes part of the link.
   - **Visibility:** **Public**. On a free account, GitHub Pages works only with public repositories.
   - Leave **Add a README file** unchecked, because you are uploading your own.
   - Click **Create repository**.
3. **Upload the files.** On the new, empty repository page, click the **uploading an existing file** link. Drag in `index.html` and `README.md`, then click **Commit changes**.
4. **Turn on GitHub Pages.** Open the repository's **Settings** tab, then **Pages** in the left sidebar. Under **Build and deployment**:
   - **Source:** **Deploy from a branch**
   - **Branch:** **main**, folder **/ (root)**
   - Click **Save**.
5. **Wait about a minute**, then refresh the Pages settings page. When the site is ready, the page shows **Your site is live at** followed by the link, with a **Visit site** button. The repository's **Actions** tab shows the deployment's progress.
6. **Fix the link in the README.** Open `README.md` in the repository, click the pencil icon, replace `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` with your real link, and commit.

## Option B: from the command line

Use this if you prefer git. Create the empty repository first (steps 1 and 2 above), then run these commands. Replace `YOUR-USERNAME` with your GitHub username, and `math-practice` if you chose another name.

```bash
cd "/Users/amitzvik/Documents/Claude Private/math-practice"
```

```bash
git init -b main
```

Git needs a name and an email for the commit. This Mac has none set, so set them for this folder only. To keep your real email out of the public history, use the private address GitHub gives you under **Settings → Emails** (it ends in `@users.noreply.github.com`).

```bash
git config user.name "Your Name"
```

```bash
git config user.email "ID+username@users.noreply.github.com"
```

```bash
git add index.html README.md
```

```bash
git commit -m "Add Math Practice app"
```

```bash
git remote add origin https://github.com/YOUR-USERNAME/math-practice.git
```

```bash
git push -u origin main
```

When git asks for a password, GitHub needs a personal access token instead of your account password. Create one under **Settings → Developer settings → Personal access tokens**. Then follow steps 4 to 6 above.

## Sharing the link

- **Send the link** in any chat or email. It opens straight into the app with no sign-in.
- **Phone home screen:** to open it like an app, use **Share → Add to Home Screen** in Safari on iPhone, or **⋮ → Add to Home screen** in Chrome on Android.
- **Each person's settings stay on their own device,** including the language they pick.
- **Language:** the app opens in Hebrew the first time. Visitors switch with the globe button at the top of the settings screen, and the app remembers their choice.

## Updating the app later

Replace `index.html` in the repository with the new version: open the repository, click **Add file → Upload files**, drag in the new `index.html` and commit. The site updates within a minute or two. On a phone, you may need to reload the page to see the change.

## Good to know

- **Everything is public.** Anyone with the link can use the app, and anyone can view the repository's files.
- **A shorter link:** if you name the repository `your-username.github.io`, the app is served at `https://your-username.github.io/` with no folder name after it.
- **Removing it:** to take the site offline, go to **Settings → Pages**, set the branch to **None** and click **Save**, or delete the repository under **Settings → General → Danger Zone**.
