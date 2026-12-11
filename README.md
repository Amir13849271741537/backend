# ARTEX backend (Python)

Vercel only works when these files are in the **root** of the GitHub repo, not inside another folder.

You must see these names on the first page of the GitHub repo:

- `main.py`
- `artex_engine.py`
- `requirements.txt`
- `pyproject.toml`
- `.python-version`

If the first page shows only a folder named `artex-backend`, Vercel will show 404. Move the files up, or set Vercel **Root Directory** to that folder.

## Deploy again

1. On GitHub, delete the old files (especially `vercel.json` and `app.py` if they are there).
2. Upload the files from this zip. They must sit at the top of the repo.
3. On Vercel, open the project → **Deployments** → **Redeploy**.
4. Framework must be **FastAPI** or **Other**. Do not choose Next.js. Output directory must be empty.
5. Open `https://YOUR-LINK/health`

You should see:

```json
{"ok": true, "app": "ARTEX", "runtime": "python"}
```

The home page `/` shows the same JSON. That is correct. It is not a normal website.

Then paste that Vercel link into the Netlify app, on the Link tab.
