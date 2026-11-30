---
title: "My Homelab"
layout: page
section: essays
permalink: /essays/my-homelab/
---
My homelab runs on a computer that cost me five dollars.

It's a Dell OptiPlex 9020 with a 2014 Core i5 and 16GB of RAM. I run it like production anyway. Nothing on it gets changed by hand. Every change is a pull request, and git is the only way in.

This post is the tour: how it got this way, how it runs, what I've broken, and what lives on it. It's also the page I'll link to whenever I mention something "running on my homelab," which I do a lot.

## A digression: the five-dollar computer

I used to work at McGarrah Jessee in Austin. Every year, IT held a garage sale: all the decommissioned equipment, sold to employees at reasonable prices, run over a couple of days like a silent auction. For most people it was a chance at a cheap iMac or MacBook. I think most of the families there were furnished from old McGarrah Jessee Macs.

That's only relevant because of what happened after. The developers sat on the other side of the wall from IT. When the sale ended, we'd round the corner, ready to help them get rid of all the old Dell OptiPlexes that hadn't sold.

So nearly every year I became the proud owner of one or two OptiPlexes of various generations, for five bucks each or so. They'd have thrown them away otherwise. At one point I had six or seven. Between moves and trying to slim down, I'm down to two.

`orb` is the one with the best specs. I put a twenty-something-dollar stick of RAM in it, and that's everything I've spent on `orb` itself. That's a big part of why it runs everything: it has cost me nearly nothing.

## Three strikes

Before `orb` ran Kubernetes, it ran three separate Docker Compose stacks, each kept current by its own cron job that ran `git pull`.

There's a rule I love from Martin Fowler's *Refactoring*, one of my absolute favorite books. He credits it to Don Roberts:

> The first time you do something, you just do it. The second time you do something similar, you wince at the duplication, but you do the duplicate thing anyway. The third time you do something similar, you refactor.

*Three strikes and you refactor.* The third Compose stack was the third strike. That's when I stopped being happy with how I was managing things and finally bit the bullet on k3s.

Looking back, my homelab went through the same history the industry did, just faster. I remember dragging files onto servers over FTP. I remember the DevOps guy's setup script that you'd run on every new EC2 instance, and then you'd SSH in and `git pull` every single time. Then config management (Ansible is still how `orb` gets k3s installed), then Docker, then Kubernetes and Helm, and then GitOps, where you stop pushing deploys from your laptop and a controller pulls the desired state out of git instead. My cron jobs were the `git pull` era. `orb` today is the GitOps era.

## How it runs

```
PR to main ──▶ CI checks ──▶ merge ──▶ Argo CD sees the change ──▶ k3s
```

That's the whole loop. **Argo CD** watches a git repo. When `main` changes, it makes the cluster match. If I want to change something, I open a pull request. If I want to roll something back, I `git revert` the merge. Upgrades show up as pull requests from **Renovate**, and I merge them like anything else.

If `orb` died tomorrow, I'd rebuild it in three steps: an Ansible playbook installs k3s, a bootstrap script installs Argo CD, and Argo recreates everything else from git. The data comes back from backups.

I don't touch it directly, ever. Not at 11pm, not when something's broken. At home everything is sev seven million. Nobody's on an incident call, so there's never a reason to take a shortcut. And the shortcut doesn't actually save time, because the moment I change something by hand, the repo no longer describes what's running. It all has to go through git, or the repo stops being true.

## What it's built on

Each of these is a choice someone at work might question, so each one is written down in the repo with its reason.[^decisions] The short versions:

- **k3s, not full Kubernetes.** I'm hosting a handful of containers, and none of them need more than one pod. k3s is real, conformant Kubernetes that ships with an ingress controller and local storage already in the box. It's one node with no high availability, and that's fine.
- **Argo CD**, because I already use it at work, and its UI shows the whole resource tree and what's in sync.
- **A new folder is a new app.** An ApplicationSet turns every directory under `apps/` into a deployed application with no registration step. Most services are about 40 lines of config.
- **Guardrails on what an app can do.** App changes can't create cluster-wide resources or touch system namespaces. That limits how much damage a bad pull request can do, whether I wrote it or Claude did.
- **Real certificates, nothing exposed.** Every service gets an `https://<name>.orb.wizardhut.xyz` address with a real Let's Encrypt certificate. The DNS record points at a private IP, so nothing is reachable from the internet unless I'm on my home network or on Tailscale.
- **Secrets never touch the repo.** Not even encrypted. The repo refers to secrets in 1Password by name, and External Secrets pulls them into the cluster.
- **Monitoring lives somewhere else.** Monitoring that runs on the box it's monitoring goes blind when that box fails, so metrics, logs and alerts go to Grafana Cloud's free tier.
- **Cloud resources go through git too.** The few things Argo can't manage (a GCP project, a container registry, backup storage, alert rules) are declared in OpenTofu and changed by pull request, with a `plan` that shows the diff first.[^tofu]
- **Backups are part of each app.** Each app declares its own backup in git, next to the storage it protects, so a new service's backup gets reviewed in the same pull request. Backups are encrypted on `orb` and shipped to Google Cloud Storage hourly. I've done a test restore.

The theme is enterprise rigor at homelab scale. I want the habits of a real production system without the parts that only make sense when you have a team and a pager.

## Things I've broken

At home I'm the only user, and I have a tremendous tolerance for downtime. That makes the homelab a good place to practice getting into trouble and back out of it. Some highlights:

- **Wrong order.** I merged a deployment before the image it needed existed. Kubernetes did exactly what I told it to and kept looking for an image that wasn't there.
- **The network.** I misconfigured something on my home network and cut things off.
- **I rate-limited myself out of my own password manager.** This one's worth telling properly.

1Password limits how often a service account can read secrets, and on my plan there's a daily budget shared by the whole account. External Secrets, when it fails to sync a secret, retries about every seven minutes. Forever. It has no retry cap.

In the first week, refreshing about 20 secrets every hour was enough to blow through the budget on its own, so everything moved to a daily refresh. Then a few days later I merged a change that asked for a 1Password field I hadn't created yet. That one broken secret retried around nine times an hour, at five reads a try, which comes to about 1,100 reads a day. That's more than the whole budget, so every other secret that tried to sync failed too. And for about 44 hours, nothing looked broken, because pods keep using the last secret that synced successfully.

I'm always phenomenally embarrassed when I get myself rate-limited. I picture some engineer on the other end being woken up and angry that we hit some limit. I know, being on my side of things, that it's automated, and at most it shows up in a metric somewhere. But respecting rate limits matters, and abusing them can get you cut off from a tool altogether.

So now there's a rule: **every retry needs a budget and an alert.** The field gets created before the change that reads it merges, and an alert fires if a secret has been failing for 30 minutes, which is about 25 reads in instead of 1,000.

## Where the agents fit

I've built almost all of this with Claude Code. That needs some context, because "built it with AI" sounds a lot like the TikTok of the guy yelling "Shut up, shut up, build me a one million B2B SaaS. No mistakes."

That's not what this is. I've been doing this work for 12 years, and for the last five I've done it by hand at a company that runs on Kubernetes. To me an agent is one more layer of abstraction on the same path that went from FTP to cron jobs to containers to GitOps. You pass your intent through an LLM, then pass its output through the same checks you'd put on an intern's pull request. That only works if you already know what correct output looks like.

The homelab is also where I let it run further than I would at work. Claude has read-only access to the cluster and a skill for standing up new services the way the repo expects. It opens the pull requests and CI checks them. At work I'm careful about what I merge. Here I'll merge all day, because if it goes down, I'm the only one who notices. The experiment isn't whether I follow best practices; that's the baseline. The experiment is the harness: which tools and guardrails produce good results across front end, back end, DevOps and SRE work. I'll write about that properly in its own post.

## What runs on it

Most of what I run came out of amateur radio, plus one thing I built out of spite.

### The radio stack

- **[w3wiz.xyz](https://w3wiz.xyz)** is my radio website: a blog about radio, plus live data from my station. I wanted at least one site hosted on the homelab and open to the public, so this one goes out through a Cloudflare Tunnel instead of opening a port. Merging to the site's `main` builds an image and opens a pull request against the homelab repo, which merges itself once CI passes.
- **Fireball** is the event hub that ties the rest together. Contacts, weather and other events go in; posts to Discord, receipts on a thermal printer and screens on an e-ink display come out. It'll get its own page on w3wiz.xyz soon.
- **Wavelog** is my logbook. It keeps track of the contacts I make (mostly FT8), which states and countries I've worked, and syncs everything to the sites that confirm contacts. I wrote up [where my contacts go](https://w3wiz.xyz/notes/where-my-contacts-go) on the radio site.

### Chase

We have noisy dog neighbors. I wanted to know whether they actually barked enough to count as a violation under the city ordinance. After a couple of afternoons sitting there with a timer, I decided it was a perfect machine learning problem, and a chance to build a really cool Grafana dashboard.

An omnidirectional mic hangs out my window. Chase keeps a rolling buffer of audio and scores every second or so with Google's YAMNet model. When it hears barking, it starts tracking: bouts turn into episodes, and repeated episodes turn into violations, using thresholds from the ordinance. Audio leaves the buffer only when it's part of an episode, and every clip is kept with context and a fingerprint. It all lands on a dashboard, and it's backed up every hour.

It hasn't hit a violation yet, and I'm still tuning the rules against real data. The plan is that when two violations happen within a day, it emails me a PDF I can forward to the city, with times, dates and links to the recordings.

This has not been popular with the dog owners I know. It's a great example of me over-solving a problem with technology.

### The standards

| | What it is |
|---|---|
| **Home Assistant** | Home automation. Everybody needs to install it. |
| **Jellyfin** | A media server, reading from the NAS. Also mandatory. |
| **Homepage** | A dashboard of everything running on the box. |
| **Uptime Kuma** | Checks that everything is up and tells me when it isn't. |

## What's next

Two Lenovo ThinkCentre M920q mini PCs are on their way to join `orb`, which will make it a real cluster. When they're in, this post gets an update.

None of this is necessary. It's a five-dollar computer with production habits, and a place to break things where it doesn't matter.

[^decisions]: In a file called `docs/decisions.md`, which is the most enterprise thing in my house.
[^tofu]: OpenTofu is the open-source fork of Terraform. It's the same language, so it's the same skill either way.
