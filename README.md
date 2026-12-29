# LLD-Cyber organisation defaults

This public repository holds the organisation's profile page and the files that other LLD-Cyber repositories use by default.

| File | What it does | Applies to |
|---|---|---|
| `profile/README.md` | Front page at [github.com/lld-cyber](https://github.com/lld-cyber) | The organisation |
| `SECURITY.md` | How to report a vulnerability | Every repository without its own |
| `.github/ISSUE_TEMPLATE/config.yml` | Sends security reports away from public issues | Every repository without its own issue templates |
| `.github/PULL_REQUEST_TEMPLATE.md` | Security checklist for changes | Every repository without its own |
| `.github/CODEOWNERS` | Who is asked to review | This repository only |

GitHub doesn't copy these files into other repositories. A repository that adds its own version uses that version instead.

## Before you change anything here

- Everything in this repository is public. Keep out secrets, customer details and internal information.
- Work on a branch and open a pull request.
- This repository has no workflows on purpose, so GitHub Actions can stay switched off.
