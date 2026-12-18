# Sealpoint

Check website files for exposed keys and risky settings before you publish. Sealpoint runs 30 text checks in your browser and explains each warning in plain language. It can also add a few browser protections to a separate copy of a static HTML page.

**[Open Sealpoint](https://sealpoint-flax.vercel.app/)** · [Download editor plugins](https://sealpoint-flax.vercel.app/Sealpoint-Plugins.zip) · [Run offline](#run-offline)

## Try it in a minute

1. Open Sealpoint and select **Try an example**. You can try it without installing anything or selecting your own files.
2. Look for **SP204**. The example has debug mode turned on, which can show visitors details intended for developers.
3. Select **Save summary** to download the findings as text. Select **Clear results** to start again.

## Check your own website

1. **Make a backup.** Export the project from your editor or hosting service. Extract any ZIP file first. Sealpoint reads saved files, so a web address alone will not work.
2. **Choose what to check.** Select **Choose a folder** for a project or **Choose a file** for a single page, script or settings file. If your browser does not support folders, check individual files.
3. **Read the result.** For a folder, select **Show local path** to locate the file. The line number tells you where to look in your editor. The rule ID identifies the type of warning.
4. **Fix and repeat.** Review each warning in context. If a real private key was exposed, disable it with the provider, replace it and check recent activity. Deleting the text alone leaves the old key usable. Save your changes and check again.

| Result | What to do |
| --- | --- |
| No warning patterns found | Continue with the **Safety guide**. The check covers only the text it could read. |
| Review before publishing | Read the suggested fixes. Check with a developer if you are unsure whether a warning applies. |
| Check incomplete | Review skipped items and the limits below. Try a smaller folder or individual files. |
| File or folder not checked | Check the file format and size, then select the original text files again. |

### Download a protected copy

Choose a single trusted static HTML file such as `index.html`. If it qualifies, review **Changes in your copy** and select **Download protected copy**. Sealpoint can add a UTF-8 declaration, limit sharing of the referring page address, block legacy embedded objects and restrict changes to the page's base address.

The original stays unchanged. The copy keeps the original scripts, forms and content. Test it in a private copy of your site with the same filenames and assets. Check navigation, images, forms and embedded content before replacing anything. If the download is unavailable, review warnings or the explanation under **Manual changes needed** or **No automatic change**.

## What the checks cover

- **16 credential patterns** look for signs of exposed secrets such as private keys, payment keys, access tokens, private webhook URLs and signing secrets. If you find a real secret, revoke or rotate it with its provider, update your deployment and review access logs. Removing it from the latest file alone leaves earlier copies exposed.
- **14 configuration patterns** flag settings such as debug mode, disabled certificate checks and permissive access rules. Confirm each warning in context before making changes.
- Results show the rule and line number. Keep real secrets out of screenshots, issue reports and chat messages. Use the **Safety guide** to review domain access, account recovery and server settings separately.

## Privacy and limits

- Selected file contents are processed in the browser. The hosted page and plugin download make ordinary web requests. For sensitive projects, use a trusted offline copy.
- Saved summaries omit filenames and matched text. A protected HTML download contains your page's content. Clearing the results does not delete downloads.
- Use UTF-8 text up to 2 MB per file, 50,000 lines and 20,000 characters per line. A folder can contain up to 200 files and 10 MB of supported text. The check stops at 100 warnings.
- Pattern checks can miss issues and flag harmless examples. They cannot establish whether a breach occurred, check a running server, verify access to private records or validate payment logic.
- **Releases** contains practice cases. Use **Run simulation** to explore a changed build or **Verify file** to compare a file with a trusted SHA-256 fingerprint. A matching fingerprint only confirms that the bytes match the reference.

## Run offline

1. On this repository's main page, choose **Code → Download ZIP** and extract the archive.
2. Open `public/index.html` in a current desktop browser. You can disconnect from the internet before selecting your files.
3. For editor tools, use the included `public/Sealpoint-Plugins.zip` directly.

If your browser restricts local HTML files, open a terminal in the extracted folder containing `public` and run the following command with Python 3 installed.

~~~sh
python3 -m http.server 3000 --bind 127.0.0.1 --directory public
~~~

On Windows, use `py` in place of `python3` if needed. Visit [the local page](http://127.0.0.1:3000/) in your browser. Press Ctrl+C in the terminal to stop the server.

## Optional editor tools

Extract the plugin ZIP outside the website being checked. Review the files before installing. The archive includes a VS Code extension and a `Sealpoint` folder. See `Sealpoint/editor/README.md` inside the ZIP for setup, permissions and removal instructions.

**VS Code and compatible editors** — Open the command palette, run **Extensions: Install from VSIX**, and choose the extracted `.vsix` file. Open a trusted project, save your changes and run **Sealpoint: Scan Saved Workspace**. Read the results in **Problems**.

**Terminal and coding assistants** — Use a patched Node.js 24 release, version 24.7 or later. For coding assistant connections, install the matching command-line tool first (`codex`, `claude` or `agy`). The standalone scanner and watch command need only Node.js. Open a terminal in the extracted `Sealpoint` folder. Replace `/path/to/site` with the folder for the project you want to check. Run only the commands you need.

| Task | Command |
| --- | --- |
| Check saved files once | `node editor/scan.cjs "/path/to/site"` |
| Repeat checks until Ctrl+C | `node watch.mjs "/path/to/site"` |
| Install the Codex skill | `node integrate.mjs codex-plugin` |
| Connect Codex | `node integrate.mjs codex "/path/to/site"` |
| Connect Claude Code | `node integrate.mjs claude "/path/to/site"` |
| Connect Antigravity using the agy CLI | `node integrate.mjs antigravity "/path/to/site"` |
| Print settings for a graphical MCP client | `node integrate.mjs config "/path/to/site"` |

The terminal, watch command and assistant tools identify files by number by default. To see the paths privately, run `node editor/scan.cjs "/path/to/site" --show-paths` locally before changing any files. Numbers can change when a folder changes. Keep that output private. VS Code shows the location in your editor.

After connecting an assistant, restart it and check for `sealpoint_scan` and `sealpoint_plan`. Confirm the project path before using either tool. Some connections persist across projects. Assistants may send file paths and findings to their model provider.
