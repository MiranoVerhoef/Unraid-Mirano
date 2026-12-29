# python-github-backup

Unraid template for the official [python-github-backup](https://github.com/josegonzalez/python-github-backup) image. The image runs once and stops, so the template adds a simple timer around it.

## Accounts

Fill in a GitHub user, an organization, or both. Each one is saved in its own subfolder, and if one fails the other still runs.

## Token

Create a [fine-grained token](https://github.com/settings/personal-access-tokens) with **All repositories** and read-only access to:

- Repository: Contents, Discussions, Issues, Metadata, Pull requests, Webhooks
- User: Followers, Starring, Watching

A fine-grained token covers one owner, so make one for your account and another with the organization as resource owner. The organization may have to approve it first.

## Good to know

- The container runs as `99:100` (nobody:users), so that user must be able to write to the backup folder.
- The token is saved in the git config of each repository while a backup runs and removed when the run ends. Keep the share private.
- This is one current copy. Force-pushes on GitHub also overwrite the branch in the backup, so use snapshots if you want older versions.
- GitHub Actions secrets and container packages are not included.

## Restore

Each repository is a git mirror in `<account>/repositories/<name>/repository`:

```sh
git clone /mnt/user/backups/github/<account>/repositories/<name>/repository <name>
```
