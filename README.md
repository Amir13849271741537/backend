# ARTEX backend (Python)

This is the Python half of ARTEX. It searches real papers and returns one JSON report with all nine modules.

Deploy **this folder only** on Vercel. Deploy the other zip on Netlify.

## Put it on GitHub

1. Unzip this file on a computer.
2. On GitHub, create a new empty repository. Name it `artex-backend`.
3. Click **Add file → Upload files**.
4. Upload everything inside this folder: `app.py`, `artex_engine.py`, `requirements.txt`, `vercel.json`, `.python-version`, `.gitignore`, `README.md`.
5. Commit.

## Put it on Vercel

1. Open [vercel.com](https://vercel.com) and sign in with GitHub.
2. **Add New → Project**. Choose `artex-backend`.
3. Framework preset: **Other** (do not pick Next.js).
4. Click **Deploy**. Wait until it says Ready.
5. Copy the link. It looks like `https://artex-backend-xxxx.vercel.app`.

## Check that Python is really running

Open this in the browser (use your own link):

`https://artex-backend-xxxx.vercel.app/health`

You must see:

```json
{"ok": true, "app": "ARTEX", "runtime": "python"}
```

If you see that, the backend link is ready. Paste it into the Netlify site on the first screen.

## What the Python does

`POST /run` with JSON:

```json
{
  "query": "EEG emotion recognition using transformers",
  "idea": "",
  "template_style": "IEEE",
  "draft_type": "Article",
  "doc_type_filter": "All",
  "top_k": 12,
  "papers": []
}
```

The answer is the same report shape as `unified_syllabus_output.json` (`1_literature_search` through `9_knowledge_graph`).
