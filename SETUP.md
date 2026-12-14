# Setup: publish the tracker on GitHub Pages

These steps are written so Claude Code (or a person) can run them end to end.
Replace `casniki` with the GitHub account or organization that will own the
repo, and `stateauth.lluh.us` with the hostname you want.

## 0. Prerequisites

- `git` and the GitHub CLI `gh` installed and logged in (`gh auth status`).
- This folder's contents: `index.html`, `data.json`, `README.md`, `LICENSE`,
  `.nojekyll`, `SETUP.md`.

## 1. Create the repo and push

```powershell
cd <this folder>
git init -b main
git add .
git commit -m "LLU State Authorization Tracker: initial publish"
gh repo create casniki/llu-state-authorization --public --source . --remote origin --push `
  --description "Where Loma Linda University stands on distance-education state authorization, state by state"
```

## 2. Enable GitHub Pages (branch main, root)

```powershell
gh api -X POST repos/casniki/llu-state-authorization/pages `
  -f "source[branch]=main" -f "source[path]=/"
```

Wait a minute, then check:

```powershell
gh api repos/casniki/llu-state-authorization/pages --jq .html_url
```

The site is live at https://casniki.github.io/llu-state-authorization/ once the
first Pages build finishes (Actions tab shows "pages build and deployment").

## 3. Optional: custom hostname

1. At the lluh.us DNS provider, add a CNAME record:
   `stateauth` -> `casniki.github.io`
2. Add the hostname to the repo and push:

```powershell
"stateauth.lluh.us" | Out-File -Encoding ascii -NoNewline CNAME
git add CNAME
git commit -m "Add custom hostname"
git push
```

3. Tell Pages about it and enforce HTTPS (the certificate can take a few
   minutes to issue; rerun the second command if it fails the first time):

```powershell
gh api -X PUT repos/casniki/llu-state-authorization/pages -f cname=stateauth.lluh.us
gh api -X PUT repos/casniki/llu-state-authorization/pages -F https_enforced=true
```

## 4. Verify

- Open the site. The map should render and New York should be selected.
- If the panel says "Could not load data.json", the JSON is invalid or the
  file is not at the repo root. `python -m json.tool data.json` will point to
  the error.

## 5. Routine update

```powershell
# after editing data.json
git add data.json
git commit -m "Update state authorization data (YYYY-MM-DD)"
git push
```

Pages redeploys automatically within a minute or two.

## 6. Link from the LLU website

Replace the static map and list on the LLU State Authorization page with a
short intro and a link to the hosted tracker, so the Drupal page no longer
needs editing when a state changes.
