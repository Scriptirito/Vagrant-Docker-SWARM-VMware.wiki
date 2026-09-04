# Wiki Setup

This directory is a **GitHub-compatible wiki**: Markdown pages, `Home.md` as the landing page, `_Sidebar.md` / `_Footer.md` for navigation chrome, and `[[Wiki Links]]` between pages.

GitHub and Gitea both treat a wiki as a **separate Git repository** (not a `wiki/` folder inside the code repo).

## Layout rules

| File | Role |
| --- | --- |
| `Home.md` | Front page (`/wiki` or `/wiki/Home`) |
| `_Sidebar.md` | Left nav (GitHub; Gitea if wiki sidebar is enabled) |
| `_Footer.md` | Footer on each page |
| `Page-Name.md` | Page titled **Page Name** (spaces → hyphens in the filename) |
| `[[Page Name]]` | Link to that page |
| `[[label\|Page Name]]` | Custom link text |

Do **not** add a `README.md` if you only want GitHub wiki pages: GitHub would publish it as another wiki page.

Page titles should avoid `/` `\ : * ? " < > |` so they stay valid wiki slugs.

## Attach to GitHub

On the code repository: **Settings → Features → Wikis**.

Clone (after GitHub creates the empty wiki, often by saving a first page in the UI):

```bash
git clone https://github.com/<owner>/<repo>.wiki.git
```

Replace that clone’s contents with these files, commit, push to `master` (GitHub wikis historically use `master`).

Or add a remote here:

```bash
cd ~/Documents/Projects/vagrant-docker-swarm-vmware-wiki
git remote add origin https://github.com/<owner>/<repo>.wiki.git
git push -u origin master
```

## Attach to Gitea

The code remote for this lab (at wiki authoring time) was:

`https://gitea.scriptirito.com/Software/Vagrant-Docker-SWARM-VMware-Dev.git`

Gitea wiki clone URL is typically:

```text
https://gitea.scriptirito.com/Software/Vagrant-Docker-SWARM-VMware-Dev.wiki.git
```

Enable the wiki on the repository, then push this repo to that URL. Gitea renders `Home.md` and usually `_Sidebar.md` similarly to GitHub.

## Editing locally

1. Edit Markdown in this folder.
2. Commit on the wiki Git remote (not the application repo) unless you deliberately keep a mirror.
3. Keep content aligned with `Vagrantfile` and `scripts/` when those change.

## What this is not

These pages are documentation, not Vagrant provisioners. Publishing the wiki does not change lab behavior.
