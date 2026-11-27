# Transition Tracker (demo)

One card per child (Child1, Child2…) for a nursery SEND advisor. Each card tracks which specialists still owe a report (contacted → follow-up → received → challenged → revised), plus teacher, own, parent and assessment notes.

**Demo only: use fictional data. Don't put real children's details in here.**

## Put it on GitHub Pages
1. Create a **public** repo (this one: `TransitionTracker`) and upload `index.html`.
2. Go to Settings → Pages → Deploy from branch → `main` / root.
3. Open `https://dougwinch2-stack.github.io/TransitionTracker/`. It finds the repo by itself and seeds the demo children.

## Let it save to `data.json` in the repo
1. Go to GitHub → Settings → Developer settings → Fine-grained tokens → Generate. Choose **only this repo** and give it **Contents: Read and write**.
2. In the app, open **Settings**, paste the token and choose **Save & load from GitHub**. It creates `data.json` and commits each change about a second after you make it.
3. Anyone else who opens the link sees the latest `data.json` without being able to edit it. Their edits stay in their own browser unless they also have a token.

The token is stored only in that browser and never goes into the repo.

## Next: Supabase
The data shape maps straight onto tables: `children`, `notes`, `specialists` and `requests` (child × specialist, with the date fields). Only the storage section of `index.html` has to change.
