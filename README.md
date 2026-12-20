# fundd*

A funding platform for Zimbabwe: one place to discover grants, loans and equity, check whether you qualify, and turn a call's requirements into a dated application plan.

## What's in the app

- **Funder directory**: 139 records from the FUNDD* content pack (Dec 2026), covering 28 government ministries with ministers and portraits, 50 embassies in Harare with flags, 16 banks with their logos, 5 development finance institutions and 40 African investors.
- **Ministry profiles**: a full-screen page for each ministry with the minister's photo, mandate, contact details and related calls, plus a share button that saves a 1080×1920 JPEG with the FUNDD* logo.
- **Funding calls**: featured and recent calls with ticket sizes, fit badges, WhatsApp sharing and bookmarks. These calls are samples with fictional funders, for testing the flow.
- **Backwards schedule**: one tap turns a call's document list into tasks dated from T−30 to a T−2 internal submission target, with an hours-per-week check.
- **Dashboard, calendar and notifications**: today's next step, document vault health, deadline runway and followed funders.
- **Floating menu**: an icon rail that expands into a drawer with live details, in light and dark themes.

Saved calls, checklists, the vault and follows are kept in the viewer's browser only. There are no accounts yet.

## Run it locally

It's a static site with no build step:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` straight from disk won't load the directory, because the page fetches `directory.json`.

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root. The `.nojekyll` file is already in place.

## Files

| Path | Contents |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `directory.json` | Funder directory (ministries, embassies, banks, DFIs, investors) |
| `img/` | Minister portraits, platform photos, diagrams and icons |
| `flags/` | Embassy flags |
| `logos/` | Bank logos |
| `logo.png` | FUNDD* wordmark |

## Data notes

Directory entries come from public sources listed in each record's `src` field. Fields marked "Not publicly listed" in the content pack are left out. Funding calls, amounts and dates are illustrative samples. Logos, flags and portraits belong to their owners.
