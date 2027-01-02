# Backup for Git repositories with their issues and pull requests

amberbackup is meant to back up GitHub repositories in full. Besides the Git history, that includes issues, pull requests, releases, labels and milestones.

## why

A git clone saves the code and its history. Issues, comments on pull requests and release notes exist only on GitHub. If an account is suspended or an organisation deleted, they are no longer accessible.

amberbackup is meant to store this data as JSON files next to a mirror of the repository.

## scope

The project is at an early stage. It will be written in Rust and build on zunder and forgemap. So far the repository holds the basic setup and a few shell scripts I used to try out mirroring repositories. Exporting issues and pull requests is still missing, and there is no installable package.
