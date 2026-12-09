# Seen Twice — Passion Project

An installation and its dev-log website, kept in one repository.

| Folder | What's in it |
| --- | --- |
| [`installation/`](installation/) | The installation itself: code, patches and media it runs on |
| [`website/`](website/) | The dev-log site (Astro), deployed to GitHub Pages |
| [`docs/`](docs/) | Pitch, research, sketches and other process material |

## Website

```bash
cd website
npm install
npm run dev        # http://localhost:4321/passion-project/
```

Pushing changes under `website/` to `main` deploys the site to
https://abhyka.github.io/passion-project/ via
[`.github/workflows/deploy-website.yml`](.github/workflows/deploy-website.yml).

## Large files

Keep big media (video, audio, project binaries) out of plain git. Install
[Git LFS](https://git-lfs.com) before committing them:

```bash
brew install git-lfs && git lfs install
git lfs track "*.mp4" "*.mov" "*.wav" "*.psd"
```
