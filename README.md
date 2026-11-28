<div align="center">

<img src="docs/assets/git-swapping-mark.svg" width="96" height="96" alt="Git Swapping two-profile mark" />

# Git Swapping

**English** · [Español](docs/es/README.md) · [Italiano](docs/it/README.md)

**Every repository, the right account.**

Per-repository Git profiles for PowerShell.

[![v0.1.0-alpha.3](https://img.shields.io/badge/release-v0.1.0--alpha.3-256b56?style=flat-square)](docs/releases/v0.1.0-alpha.3.md) [![CI](https://github.com/karatekah/git-swapping/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/karatekah/git-swapping/actions/workflows/ci.yml) [![Windows](https://img.shields.io/badge/platform-Windows-64748b?style=flat-square)](#requirements) [![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%7C%207-365b8c?style=flat-square)](#requirements)

[Quick start](#quick-start) · [Commands](#commands) · [Alpha.3 notes](docs/releases/v0.1.0-alpha.3.md) · [Report a bug](https://github.com/karatekah/git-swapping/issues)

</div>

---

Assign a profile once, then work in each project with its own local identity. **Experimental alpha:** GitHub HTTPS remotes, local configuration and explicit checks.

## What the alpha includes

- **Local identities.** Set `user.name` and `user.email` inside the repository, preserving global Git settings.
- **Profile selection.** Match the repository owner or explicitly link a profile to a shared repository in the development version.
- **Fetch and push checks.** Inspect both effective URLs and update an explicit push URL when present. Both must point to the same repository.
- **Complete updates.** Validate before writing, respect Git's config lock and replace the local configuration only after every staged write succeeds.
- **Useful failures.** Missing remotes, unsupported URLs, conflicting identities and failed commands raise errors instead of printing success.
- **Private account data.** Keep real profiles in ignored `profiles.psd1`; the repository only ships an example.

## Requirements

- Windows with Windows PowerShell 5.1 or PowerShell 7.
- Git 2.31 or later, available in `PATH`.
- A working GitHub HTTPS authentication setup, such as Git Credential Manager.
- A normal working repository with one `origin` fetch URL and at most one explicit push URL.

The script uses atomic file replacement on the local filesystem. Configuration symlinks are rejected. Bare repositories, SSH, GitHub Enterprise hosts and multiple URLs are outside this alpha's scope.

## Quick start

These instructions use `main`, which includes the installer and interactive profile management introduced in `v0.1.0-alpha.3`.

```powershell
git clone https://github.com/karatekah/git-swapping.git
cd git-swapping
.\install.ps1
git-profile list
```

The installer prompts for profile labels, commit names and emails, and GitHub usernames. Choose labels such as `personal` or `work`. You can use a GitHub-provided `noreply` email for your commits.

The command is available immediately and on future starts of the PowerShell host where you installed it. Run the installer in each PowerShell edition or host you use. It reuses an existing `profiles.psd1` and backs up an existing PowerShell profile before changing it.

## Work in your own repository

For an existing GitHub project, use `git clone HTTPS_URL` and enter the cloned directory. Git sets up `origin` during the clone. For a new local project, first create an empty GitHub repository under the account you want to use. Inside your project directory, run the following commands, replacing the sample URL with yours.

```powershell
git init -b main
git remote add origin https://github.com/your-account/project.git
```

In the development version, run `git-profile start` inside the repository before your first commit. It selects the profile matching the owner of `origin`, previews any changes, and asks before saving. It shows the repository, profile, current branch, and push URL. For a new project on `main`, add your initial files, commit, and publish the branch. Replace `README.md` with the files you created.

```powershell
git-profile start
git add README.md
git commit -m "Initial commit"
git push -u origin main
```

## Work in a shared repository

Accept the invitation using the GitHub account you plan to use, or make sure that account already has write access. Clone the shared repository over HTTPS and enter the clone. If you already have the clone, start in that directory.

```powershell
git clone https://github.com/organization/project.git
cd project
git-profile start
```

The first time, choose the account with access and enter `y` if the preview matches what you intend. Later runs reuse the saved profile and ask for confirmation only when configuration needs updating. Press Enter to cancel. If you clone a private repository and your credential manager has multiple accounts, put the username before `@github.com` in the clone URL to indicate the intended account.

`start` leaves you on your current branch. If you are already on `main` and the project allows direct pushes, commit your changes and run `git push origin main`. If the project requires a pull request, create a branch with `git switch -c fix-login`, commit, push it with `git push -u origin fix-login`, and open the pull request. With read access and permission to fork, clone your fork and prepare it using the workflow for your own repository.

## Apply a profile explicitly

`git-profile use -Auto -WhatIf` previews a saved collaboration profile or a profile matching the owner of `origin`. `git-profile use -Auto` applies it directly. Use `git-profile use personal` to specify a profile or `git-profile use work -Repository organization/project` to explicitly bind a collaborator account. If the repository in `origin` changes, `start` stops so you can review the destination and explicitly bind the intended account again. `git-profile status` shows detailed local diagnostics.

## Commands

| Command | Purpose |
| --- | --- |
| `git-profile` or `git-profile help` | Show usage and version |
| `git-profile list` | List configured profiles, including outside a repository |
| `git-profile add PROFILE` | Create a profile by entering its commit identity and GitHub username |
| `git-profile edit PROFILE` | Edit a saved profile. Press Enter to keep a field's current value |
| `git-profile remove PROFILE` | Remove a saved profile after confirming |
| `git-profile current` | Show local identity and the effective fetch/push URLs of `origin` |
| `git-profile start` | Prepare the current repository and confirm any local changes |
| `git-profile use PROFILE` | Validate and apply the selected profile to the repository |
| `git-profile use PROFILE -Repository OWNER/REPO` | Apply and save a collaborator profile for this clone |
| `git-profile use -Auto` | Apply the saved collaboration profile or select by the owner of `origin` |
| `git-profile use -Auto -WhatIf` | Preview the profile, identity and effective URLs without writing. Also works with an explicit profile |
| `git-profile check` | Verify the expected profile, `origin` destinations, default push remote, and effective author and committer identities |
| `git-profile status` | Show the expected profile and effective identities, and identify the source of conflicting settings |
| `git-profile audit [FOLDER]` | Recursively report the expected profile and configuration issues for each Git working tree |

Run `list`, `add`, `edit`, or `remove` from any directory. These commands manage the accounts in local `profiles.psd1`. To apply an edited identity to a repository, run `git-profile use PROFILE` inside that repository. At the removal prompt, enter `y` to confirm or press Enter to cancel. Removing a saved profile leaves previously applied identities and URLs in their repositories. If the list is empty, `add` can create a new profile.

Errors throw a PowerShell exception; automation can use `try` / `catch`. The function never calls `exit` to close your terminal. `use` confirms that configuration was saved; run `check` to detect additional identity overrides.

In the development version, `git-profile audit 'C:\Projects'` checks the folder and its subfolders offline, with read-only access. It starts in the current folder when you omit the path and skips linked subdirectories. An `OK` result means the local configuration passed the checks. Each `Review` has a `NextAction` to take in that working tree. An identity override or a conflicting remote takes priority. Audit recommends `git-profile use -Auto -WhatIf` after checking the proposed URLs. The following command includes the full reasons.

```powershell
git-profile audit 'C:\Projects' | Where-Object Result -eq 'Review' | Format-List *
```

If `git push` with no arguments selects a destination other than `origin`, `check` and `status` report the Git setting responsible and its source. Remote selection is checked offline. `use` requires `origin` to be defined directly in the local Git config. If an `includeIf.hasconfig:remote.*.url` rule depends on remote URLs, set `origin` to the intended HTTPS account before running `use`.

## Identity and authentication

Commit identity, a remote's username and the credential used for authentication are separate. `check` validates local configuration without network access. A successful fetch demonstrates read access; it does not establish push permissions or prove which stored credential was used.

Git Swapping does not change global settings, delete credentials or switch the active account in GitHub CLI (`gh`). Existing commits keep their original metadata. To protect your email, use the `noreply` address provided by GitHub for future commits.

## Architecture and stack

| Component | Implementation |
| --- | --- |
| CLI | One dot-sourced PowerShell function in `git-profile.ps1` |
| Installation | `install.ps1` sets up accounts and registers the function |
| Profiles | Local PowerShell data file parsed as literal data, with UTF-8 support |
| Git operations | Installed Git executable with checked return codes |
| Configuration update | Staged config, exclusive lock and atomic replacement |
| Verification | Real disposable Git repositories, without network or stored credentials |
| CI | Windows PowerShell 5.1 and PowerShell 7 on GitHub Actions |

## Development

The test suite requires Git 2.32 or later to isolate the user's Git configuration. No package installation is required:

```powershell
powershell -NoProfile -File .\tests\git-profile.Tests.ps1
# With PowerShell 7 installed:
pwsh -NoProfile -File .\tests\git-profile.Tests.ps1
```

Tests isolate Git configuration and identities, exercise both profiles and verify failure paths, locks and unchanged configuration after failed updates. They never use real account data or contact GitHub.

## Documentation and next steps

- [Spanish overview](docs/es/README.md) · [Italian overview](docs/it/README.md)
- [Alpha.3 scope and verification](docs/releases/v0.1.0-alpha.3.md)
- [Changelog](CHANGELOG.md)
- Planned: broader Windows usage feedback. SSH and other providers need separate authentication design before implementation.

If you move or rename the clone, run `install.ps1` from its new location. Keep a backup of your local `profiles.psd1` before deleting the clone because Git excludes that file.

---

[Made by Karatekah](https://github.com/karatekah)
