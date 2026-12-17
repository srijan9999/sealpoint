# Sealpoint

Sealpoint checks an existing website for possible exposed credentials and risky settings. It runs 22 text-pattern checks in your browser. You can try it without an account or API key.

[Fix the Vercel login error](#fix-the-vercel-login-error) · [Deploy](#deploy-on-vercel) · [Try it locally](#run-locally) · [Use the checker](#check-a-website) · [Install plugins](#install-the-plugins)

## Fix the Vercel login error

> Failed to link srijan9999/sealpoint. You need to add a Login Connection to your GitHub account first.

Vercel needs a GitHub login connection on your personal Vercel account. A public repository and GitHub access for a coding assistant do not establish this connection.

1. [Sign in to Vercel](https://vercel.com/login) using your usual method. If you already have a project, use the account that owns it.
2. Open [**Account Settings → Authentication**](https://vercel.com/account/authentication). You can also select your profile picture, then **Settings → Authentication**.
3. Under **Add New**, choose **GitHub**. On GitHub, verify the username before authorizing Vercel. For this original repository, the owner is **srijan9999**. If you are deploying a fork, use the account that owns your fork.
4. Return to **Authentication** and verify that the expected GitHub account appears. Reload the Vercel import or project settings page and retry the connection.

**If GitHub is already listed**, check the connected username and the Vercel account you are using. If the wrong account is selected, switch to the intended account. Avoid disconnecting your only way to sign in. If the identity is tied to another Vercel account you cannot access, use [Vercel Help](https://vercel.com/help).

**If the repository is missing after sign-in**, check the separate repository permission. On Vercel's import screen, select the correct GitHub owner. Click **Adjust GitHub App Permissions** or **Configure GitHub App**. Alternatively, open [Installed GitHub Apps](https://github.com/settings/installations) and choose **Configure** beside **Vercel**. Under **Repository access**, add `sealpoint` to the selected repositories, preserve other existing selections, and save. Refresh the import screen.

Never put a GitHub password, access token or Vercel credential into this repository, a chat or a website file.

## Deploy on Vercel

Use **one** of these paths. If you already created a Sealpoint project, connect that project to avoid creating a duplicate.

### Existing project

1. Open the [Vercel dashboard](https://vercel.com/dashboard) and select the correct team and project.
2. Open **Settings → Git → Connected Git Repository**.
3. Choose **Connect Git Repository**, select GitHub and connect `srijan9999/sealpoint`. If that repository is already connected, leave it in place.
4. Check the settings below. Open **Deployments** and look for the latest commit from `main`. If it is missing, use **Create Deployment** from the deployments menu and select `main`.

### New project

1. [Import Sealpoint on Vercel](https://vercel.com/new/import?s=https%3A%2F%2Fgithub.com%2Fsrijan9999%2Fsealpoint). If the link opens the general [New Project](https://vercel.com/new) page, choose the GitHub owner, search for `sealpoint` and click **Import**.
2. Select your Vercel team and enter a project name. If you are using your own fork, import that repository instead.
3. Confirm the settings below and click **Deploy**.

### Project settings

| Setting | Value |
| --- | --- |
| Framework preset | Other |
| Root directory | Repository root (`./`). Keep `vercel.json` at this level. |
| Output directory | `public`, supplied by [vercel.json](vercel.json) |
| Install and build commands | Leave overrides off. The site is already built. |
| Environment variables | None required |
| Production branch | `main` |

### Verify and share

1. Wait for the production deployment to show **Ready**. Open the production domain listed in the project overview. The exact `.vercel.app` address is assigned by Vercel.
2. Open the same address in a private browser window. If it asks for a Vercel login, check that you copied the production domain and review the project's **Deployment Protection** settings before sharing.
3. Select **Try an example**. Look for warning **SP204** about debug mode. Select **Clear results**.
4. Open **Plugins → Download plugins**. Confirm that `Sealpoint-Plugins.zip` downloads.
5. Share the public production address. Keep dashboard, authorization and deployment claim links private.

With Git connected and automatic deployments enabled, pushes to `main` normally create production deployments. Check the commit in **Deployments** after each update. If the page goes blank after editing HTML, see [Maintenance](#maintenance).

## Run locally

1. [Download the repository ZIP](https://github.com/srijan9999/sealpoint/archive/refs/heads/main.zip) and extract it. Or use `git clone https://github.com/srijan9999/sealpoint.git`.
2. Open a terminal in the extracted folder containing `vercel.json`.
3. With Python 3 installed, run the command below. On Windows, replace `python3` with `py` if needed.

~~~sh
python3 -m http.server 3000 --bind 127.0.0.1 --directory public
~~~

4. Visit [http://127.0.0.1:3000](http://127.0.0.1:3000). Keep the terminal open while using the site. Press **Ctrl+C** to stop.

This local server serves only the public folder. It does not apply Vercel's response headers. For a quick offline check, you can also open `public/index.html` directly and use the plugin ZIP alongside it.

## Check a website

1. Back up your website and extract any ZIP first. Use files you have permission to review. Avoid real customer records and financial statements.
2. Select **Choose a folder** to check multiple files, or **Choose a file** for a single page or script. Selected files are read locally. Your hosting provider can still see ordinary requests for the site and plugin ZIP.
3. Read the warnings and review skipped files. **Save summary** omits filenames and matching text. If a private key was exposed, revoke and replace it through the provider and review activity logs.
4. For a trusted static HTML page, select the file individually. If a copy is available, review the changes and select **Download protected copy**. It preserves the original scripts. Test links, forms, layout and sign-in on a private staging site before replacing anything.
5. Open **Safety guide** for further checks. Its optional `_headers` download is for supported static hosts such as Netlify and Cloudflare Pages. This Vercel deployment uses `vercel.json`.

**Limits.** The browser accepts up to 200 files, 10 MB of supported text in total and 2 MB per file. It stops at 100 warnings. A clean result cannot certify a site or determine whether a breach occurred. Review server permissions, dependencies, authentication, payment logic and hosting separately. The **Releases** examples are simulations.

## Install the plugins

[Download the plugin ZIP](https://raw.githubusercontent.com/srijan9999/sealpoint/main/public/Sealpoint-Plugins.zip) and extract it outside the website being checked. Review the files before installing. The archive includes a VSIX and a `Sealpoint` folder with detailed instructions in `editor/README.md`.

**VS Code and compatible editors** — Open the command palette, run **Extensions: Install from VSIX**, choose `Sealpoint-Guard-0.4.0.vsix` and open a trusted project. Save all files and run **Sealpoint: Scan Saved Workspace**.

**Terminal and coding assistants** — Use a supported, patched Node.js 24 release (24.7 or later). Open a terminal in the extracted `Sealpoint` folder. Replace `/path/to/site` with the actual path of a specific project. Run only the commands for the tools you use.

| Goal | Command |
| --- | --- |
| Check saved files once | `node editor/scan.cjs "/path/to/site"` |
| Repeat local checks until Ctrl+C | `node watch.mjs "/path/to/site"` |
| Install the Codex skill | `node integrate.mjs codex-plugin` |
| Connect Codex to the site | `node integrate.mjs codex "/path/to/site"` |
| Connect Claude Code | `node integrate.mjs claude "/path/to/site"` |
| Connect Antigravity with the agy CLI | `node integrate.mjs antigravity "/path/to/site"` |
| Print settings for a graphical MCP client | `node integrate.mjs config "/path/to/site"` |

Restart your client and confirm that `sealpoint_scan` and `sealpoint_plan` appear. Verify the configured folder before running either tool. A coding assistant may transmit file paths and findings to its model provider. A Codex profile connection can remain available across projects.

## Maintenance

This repository contains the published website, its plugin download and Vercel configuration. The full development toolkit is distributed separately.

- [public/index.html](public/index.html) contains the interface and checker.
- [public/Sealpoint-Plugins.zip](public/Sealpoint-Plugins.zip) is served as a download. If you replace it, update the SHA-256 fingerprint shown in the Plugins section.
- [vercel.json](vercel.json) selects the public folder and sets response headers. Changes to inline scripts or styles require matching SHA-256 hashes in **both** the HTML content security policy and the response policy in `vercel.json`. Test the updated deployment before sharing it.

Official references include [Vercel login methods and connections](https://vercel.com/docs/accounts#login-methods-and-connections) and [Vercel for GitHub](https://vercel.com/docs/git/vercel-for-github).
