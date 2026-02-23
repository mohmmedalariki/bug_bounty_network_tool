# Git

Exploit exposed `.git` directories on web servers to dump source code.

## Tools

- **[[git-dumper]]** → dump a git repo from a misconfigured website
- **[[GitTools]]** → 3 tools for exploiting exposed .git repos
- **[[gitjacker]]** → leak git repos from misconfigured websites
- **[[GitHunter]]** → search a git repo for interesting content
- **[[dvcs-ripper]]** → rip exposed SVN/GIT/HG repos
- **[[Gato]]** → GitHub Actions self-hosted runner attack tool
- **[[zizmor]]** → static analysis for GitHub Actions security

## Workflow

1. Check for `/.git/HEAD` on target → if 200, repo is exposed
2. Dump with [[git-dumper]] → `git-dumper https://target.com/.git/ output/`
3. Search dumped repo with [[GitHunter]] for secrets/configs
4. Check GitHub Actions with [[zizmor]] for misconfigurations
