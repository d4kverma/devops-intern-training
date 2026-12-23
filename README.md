<h1 align="center">DevOps Intern Training Program</h1>

<p align="center">
  <b>Hands-on workbooks that turn everyday DevOps work into guided practicals.</b><br>
  Every lab starts from a real ticket, ends with a checklist a mentor can sign off, and stretches the intern one step further.
</p>

<p align="center">
  <img alt="Level" src="https://img.shields.io/badge/level-1%20%C2%B7%20Foundations-2ea44f">
  <img alt="Tracks" src="https://img.shields.io/badge/tracks-2-blue">
  <img alt="Practicals" src="https://img.shields.io/badge/practicals-59-blue">
  <img alt="Capstones" src="https://img.shields.io/badge/capstones-2-orange">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0%20%C2%B7%20Dec%202026-lightgrey">
</p>

---

## Contents

- [About the program](#about-the-program)
- [Tracks](#tracks)
- [Learning path](#learning-path)
- [How every practical works](#how-every-practical-works)
- [Track 1: Git and GitHub](#track-1-git-and-github)
- [Track 2: Docker](#track-2-docker)
- [Before you start](#before-you-start)
- [Submitting your work](#submitting-your-work)
- [Assessment](#assessment)
- [For mentors](#for-mentors)
- [Ground rules](#ground-rules)
- [Feedback and contributions](#feedback-and-contributions)

---

## About the program

This program prepares new DevOps interns for real client work. It does not teach tools in
isolation. Each practical is built around a situation an engineer actually meets: a disk that
fills up at 2 AM, a password committed to Git, a 1 GB image, a broken `main` branch, or a
security review that finds every container running as root.

By the end of Level 1 an intern can:

- work in a team repository with branches, pull requests, reviews and protected branches
- automate testing, releases and image builds with GitHub Actions
- build small, secure, cache-friendly container images and run multi-service stacks
- debug containers, networks and Git history calmly, using evidence rather than guesswork
- recover from the common incidents: a lost commit, a broken merge, a leaked secret, a full disk

## Tracks

| # | Track | Workbook | Practicals | Effort | Capstone |
|:-:|---|---|:-:|:-:|---|
| 1 | **Git and GitHub** | [PDF, 68 pages](git-and-github/git-and-github-hands-on-practicals.pdf) | 30 in 6 modules | ~22.5 h + 10 h capstone | `site-check`: a team project with a protected, automated release |
| 2 | **Docker** | [PDF, 37 pages](docker/docker-hands-on-practicals.pdf) | 29 in 6 modules | ~27 h + 2–3 day capstone | `ShopLite`: containerize a full e-commerce platform end to end |

## Learning path

```
  Track 1: Git and GitHub                          Track 2: Docker
  ───────────────────────                          ───────────────
  M1 Foundations ─► M2 Undo & recover              M1 CLI & lifecycle ─► M2 Images & Dockerfile
        │                                                 │
  M3 Branching & merging                           M3 Volumes ─► M4 Networking
        │                                                 │
  M4 Teamwork on GitHub ─► M5 Protection & CI      M5 Compose ─► M6 Registry, security & ops
        │                                                 │
  M6 Troubleshooting                               Capstone: ShopLite
        │                                                 ▲
  Capstone: site-check ───────────────────────────────────┘
```

Take **Git and GitHub first**. Every Docker practical is submitted through a Git repository, and
Docker practical 28 builds and pushes images with GitHub Actions, which Track 1 teaches.

## How every practical works

Each practical follows the same structure, so interns always know what is expected.

| Part | Purpose |
|---|---|
| **Scenario** | The request as a team lead or client would send it |
| **Objective** | The skill being built |
| **Tasks** | Commands to type and files to create. Type them, don't paste them: muscle memory matters |
| **Expected result** | The checklist the mentor ticks before sign-off |
| **Stretch challenge** | A question or extension that tests understanding, not copying |

---

## Track 1: Git and GitHub

From the first commit to a protected, automated release. Most practicals continue in one practice
repository (`devops-practice`), so they are meant to be done in order. Modules 4 and 5 are done
with a buddy who reviews your pull requests.

| Module | Focus | Practicals | Time |
|---|---|:-:|:-:|
| 1. Git foundations | Identity, the daily commit loop, `.gitignore`, publishing and cloning | 1–4 | 2.2 h |
| 2. Undoing and recovering | Restore, amend, stash, reset, reflog, revert | 5–8 | 2.2 h |
| 3. Branching and merging | Merges, conflicts, rebase, interactive rebase, cherry-pick | 9–13 | 3.5 h |
| 4. Remotes and teamwork | Pull requests, reviews, CODEOWNERS, forks, tags and releases, branching models | 14–19 | 4.9 h |
| 5. Protection and automation | GitHub Actions, matrix builds, rulesets, signed commits, secret scanning, environments, reusable workflows | 20–25 | 5.0 h |
| 6. Troubleshooting and advanced Git | Detached HEAD, line endings, hooks, bisect, history clean-up, Git LFS, worktrees, submodules | 26–30 | 4.7 h |
| Capstone | Team of 2–3 ships `site-check` with a professional workflow | – | 10 h |

<details>
<summary><b>All 30 Git and GitHub practicals</b></summary>

| No. | Practical | Level | Time |
|:-:|---|---|:-:|
| 1 | Set up Git and create the practice repo | Beginner | 30 min |
| 2 | The daily loop: status, diff, add, commit | Beginner | 40 min |
| 3 | Keep secrets and junk out with `.gitignore` | Beginner | 30 min |
| 4 | Publish the repo and clone it like a teammate | Beginner | 30 min |
| 5 | Discard, unstage and amend | Beginner | 30 min |
| 6 | Stash work for an urgent request | Beginner | 30 min |
| 7 | Reset, then recover with the reflog | Intermediate | 45 min |
| 8 | Revert a bad change that is already pushed | Intermediate | 30 min |
| 9 | Branches, fast-forward and 3-way merges | Beginner | 40 min |
| 10 | Resolve a merge conflict | Intermediate | 45 min |
| 11 | Rebase a feature branch | Intermediate | 40 min |
| 12 | Clean up commits with interactive rebase | Intermediate | 45 min |
| 13 | Cherry-pick a fix to a release branch | Intermediate | 40 min |
| 14 | Open your first pull request | Beginner | 45 min |
| 15 | Code review, suggested changes and CODEOWNERS | Intermediate | 50 min |
| 16 | Rejected pushes, fetch, pull and force-with-lease | Intermediate | 55 min |
| 17 | Contribute through a fork | Intermediate | 45 min |
| 18 | Version numbers, tags and releases | Intermediate | 40 min |
| 19 | Compare GitHub Flow, Git Flow and trunk-based work | Advanced | 60 min |
| 20 | Your first CI workflow: lint and test | Intermediate | 50 min |
| 21 | Matrix builds and caching | Intermediate | 40 min |
| 22 | Protect main and sign your commits | Intermediate | 55 min |
| 23 | Secret scanning and Dependabot | Intermediate | 45 min |
| 24 | Secrets, environments and approvals | Advanced | 50 min |
| 25 | Reusable workflows and automatic releases | Advanced | 60 min |
| 26 | Detached HEAD and line endings | Intermediate | 40 min |
| 27 | Stop mistakes early with Git hooks | Intermediate | 45 min |
| 28 | Main is broken: bisect, blame and revert the merge | Advanced | 60 min |
| 29 | A leaked password and a huge file in history | Advanced | 75 min |
| 30 | Worktrees, submodules and subtrees | Advanced | 60 min |

</details>

**Capstone: `site-check`.** A client manages about 20 websites and only learns one is down when a
customer calls. The team builds a small command-line tool that checks a list of URLs, and runs the
project the way auditors expect: issues and a milestone, a protected `main`, signed Conventional
Commits, reviewed pull requests, CI on several versions, Dependabot and push protection, and
releases published automatically from tags. On day 4 the mentor triggers three unannounced
incidents: a merge conflict, a bad merge that passes CI, and a leaked key.

---

## Track 2: Docker

Twenty-nine labs based on real work scenarios, from the first `docker run` to multi-architecture
images built, scanned and pushed by a pipeline. Keep one working folder per practical, for
example `docker-practicals/p07-flask-dockerfile/`, because later labs reuse earlier files.

| Module | Focus | Practicals | Time |
|---|---|:-:|:-:|
| 1. Docker CLI and container lifecycle | Run, inspect, debug and limit containers | P01–P05 | 3 h |
| 2. Images and Dockerfile | Lean, cache-friendly, secure images | P06–P12 | 6 h |
| 3. Volumes and data persistence | Named volumes, bind mounts, backup, tmpfs | P13–P16 | 3 h |
| 4. Networking | DNS, isolation, network debugging | P17–P19 | 2.5 h |
| 5. Docker Compose | Multi-service stacks, overrides, scaling, monitoring | P20–P24 | 6 h |
| 6. Registry, security, debugging and ops | Ship, scan, troubleshoot, automate, clean up | P25–P29 | 6 h |
| Capstone | Containerize the `ShopLite` platform end to end | – | 2–3 days |

<details>
<summary><b>All 29 Docker practicals</b></summary>

| No. | Practical | Level | Time |
|:-:|---|---|:-:|
| P01 | Install Docker and run your first container | Beginner | 30 min |
| P02 | Serve a static site with Nginx and port mapping | Beginner | 30 min |
| P03 | Container lifecycle and restart policies | Beginner | 40 min |
| P04 | Debug a running container: exec, inspect, cp and logs | Beginner | 40 min |
| P05 | Environment variables, resource limits and OOM kills | Beginner | 40 min |
| P06 | Image management and reclaiming disk space | Beginner | 30 min |
| P07 | Write your first Dockerfile: a Flask API | Beginner | 45 min |
| P08 | Layer caching and `.dockerignore` | Intermediate | 45 min |
| P09 | Multi-stage build: shrink a 1 GB frontend image | Intermediate | 60 min |
| P10 | ENTRYPOINT vs CMD, ARG vs ENV and image labels | Intermediate | 45 min |
| P11 | Harden an image: non-root user, health check, read-only | Intermediate | 45 min |
| P12 | Code review: fix a broken Dockerfile | Intermediate | 60 min |
| P13 | Keep database data safe with a named volume | Beginner | 40 min |
| P14 | Bind mounts for live development | Beginner | 30 min |
| P15 | Back up and restore a volume | Intermediate | 45 min |
| P16 | Shared volumes, a log sidecar and tmpfs | Intermediate | 40 min |
| P17 | User-defined bridge networks and DNS | Beginner | 40 min |
| P18 | Network isolation for a three-tier app | Intermediate | 45 min |
| P19 | Network debugging with netshoot | Intermediate | 45 min |
| P20 | First Compose file: Flask and Redis visit counter | Beginner | 45 min |
| P21 | Production-like stack: Nginx, Node API and Postgres | Intermediate | 90 min |
| P22 | Dev vs prod: override files and profiles | Intermediate | 60 min |
| P23 | Scale a service behind a load balancer | Intermediate | 45 min |
| P24 | Container monitoring stack: Prometheus, Grafana and cAdvisor | Advanced | 90 min |
| P25 | Push images to a registry with a tagging strategy | Intermediate | 60 min |
| P26 | Scan images for vulnerabilities and gate the pipeline | Intermediate | 60 min |
| P27 | Troubleshooting lab: six on-call tickets | Advanced | 90 min |
| P28 | CI/CD: build, scan and push multi-arch images | Advanced | 90 min |
| P29 | Log rotation and disk housekeeping | Intermediate | 45 min |

</details>

**Capstone: `ShopLite`.** A client wants their small e-commerce platform in containers before it
moves to AWS. The intern owns it end to end: a multi-stage React frontend under 60 MB, a non-root
API with a health check, Postgres and Redis, an Nginx reverse proxy as the only published service,
dev and prod Compose overrides, a Trivy scan with zero fixable CRITICAL findings, a CI pipeline
that builds, scans and pushes tagged images, a tested database backup and restore, and a README
with an architecture diagram. It ends with a live demo.

---

## Before you start

| Requirement | Used in |
|---|---|
| Git 2.40 or newer (Git Bash on Windows) | Both tracks |
| A GitHub account with two-factor authentication, and an SSH key | Both tracks |
| GitHub CLI (`gh`) | Git practical 14 onwards |
| Visual Studio Code, with the `code` command in your terminal | Both tracks |
| Python 3.12 or newer | Git practical 8 onwards |
| Git LFS | Git practical 29 |
| A buddy (another intern) | Git modules 4 and 5 |
| One Ubuntu 22.04 or 24.04 lab VM: 2 vCPU, 4 GB RAM, 30 GB disk, sudo access | Docker track |
| Docker Engine 25 or later with the Compose v2 plugin (`docker compose`) | Docker track |
| A Docker Hub account. AWS lab credentials are optional (P25) | Docker track |
| Linux shell basics: files, permissions, pipes, `systemctl` | Docker track |

## Submitting your work

1. Create one **private** repository per track and add your mentor as a collaborator, for example
   `git-practicals-<github-user>` and `docker-practicals-<github-user>`.
2. Use one folder per practical (`p01-setup/`, `p07-flask-dockerfile/`, …).
3. In each folder, add a `NOTES.md` with the commands you ran, the important output as text, one
   thing that went wrong, and your answer to the stretch challenge.
4. Add screenshots only where the result is visual: the GitHub website, Grafana, a browser.
   Hide tokens and email addresses.
5. A practical counts as complete when every expected-result item is ticked. Mentors review in
   batches, module by module.

## Assessment

| | Git and GitHub | Docker |
|---|---|---|
| **Per practical** | Mentor checklist, Pass or Redo | Mentor checklist, complete when every item is ticked |
| **Capstone** | Team project marked out of 100 across product, planning, commits, reviews, protection, CI, releases, incidents and demo | Individual project marked out of 100 across Dockerfiles, Compose design, security, CI/CD, data, documentation and demo |
| **Result** | Pass mark 70. A real secret in history or a merge that bypasses the ruleset caps the result at 60 | 85+ ready for client projects · 70–84 ready with mentoring · below 70 repeat the weakest module and demo again |
| **Self-assessment** | Skills grid: Not yet / With help / Alone | Seven "I can…" statements to tick when confident |

## For mentors

- Sign off each practical against its **expected result** checklist only. Don't accept "it
  worked on my machine": ask for the output in `NOTES.md`.
- Use the **stretch challenge** as the conversation starter in review. It shows whether the
  intern understood the practical or only copied the commands.
- Review module by module, not practical by practical, so interns get feedback in useful batches.
- The incidents in the Git capstone are meant to be unannounced. Prepare the bad-merge pull
  request in advance.

## Ground rules

> Practise only on your own lab machine and your own practice repositories. Never run
> `prune`, `rm -f` or force pushes on shared or production systems, and never put real
> passwords, keys or client data in any repository, not even a private one.

Each workbook ends with a one-page command cheat sheet and its golden rules, for example:

- **Git.** One commit, one purpose. Undo pushed work with `git revert`. Use
  `--force-with-lease`, never plain `--force`. When `main` is broken, restore it first and
  investigate second. If a secret leaks, change it first and clean up second.
- **Docker.** Pin image versions. Keep secrets out of images. Run as non-root. Data lives in
  volumes, not containers. Always set log rotation. If you had to `docker exec` in to fix
  something, the real fix belongs in the image or the config.

## Feedback and contributions

Found a command that no longer works, a step that is unclear, or a scenario worth adding?
Open an issue with the track, the practical number and what you expected. Corrections are
released as new workbook versions.

---

<p align="center"><sub>Prepared by Deepak Verma · Version 1.0 · December 2026</sub></p>
