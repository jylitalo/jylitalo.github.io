---
title: "Changing git repository for flux"
date: 2026-12-06T12:00:00+02:00
categories: ["index", "homelab", "git", "secret", "fluxcd"]
---
When you need to change git repository that your fluxcd is using, there are couple things that you do and places
to modify.

1. Add new remote your current gitops repository (`git remote add [new] [url]`)
2. Push repository into content into new location
3. Edit `url` in `clusters/homelab/flux-system/gotk-sync.yaml` (`url: ssh://HOSTNAME/REPOSITORY.git` as an example)
4. Commit modified `gotk-sync.yaml` into repository and push it into new url and old url
5. Issue `flux create secret git flux-system --url=ssh://NEW_URL --private-key-file=SSH_KEY --export > SECRET.yaml`
6. Depending how you want to handle things, select one of the options:
   - `kubectl apply -f SECRET.yaml`
   - [SOPS encrypt](/posts/sops-age) file into `clusters/homelab/flux-system/flux-system.sops.yaml`, `git commit && git push` to new url

Regardless on what you did on 6th step, don't commit SECRET.yaml into git repository in plain text.
