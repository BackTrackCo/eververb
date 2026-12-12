# eververb

The catalog of Claude Code plugins by BackTrack PBC (Claude Code calls a catalog a marketplace). Each plugin lives in its own repository, and this catalog lists where.

## Plugins

- `everjobs`: Job Search, from [BackTrackCo/everjobs](https://github.com/BackTrackCo/everjobs).

## Install

Ask your agent to install the everjobs plugin from the eververb catalog. From a terminal:

```sh
claude plugin install everjobs --marketplace BackTrackCo/eververb
```

In a Claude Code session:

```text
/plugin install everjobs --marketplace BackTrackCo/eververb
```

## Updates

Claude Code gets a new version of a plugin from this catalog by itself only when auto-update is on for eververb. everjobs asks you one time, after its first report. If you answer no, it does not ask again. You can turn auto-update on or off at any time in `/plugin`, on the Marketplaces tab, under eververb.

## Releases

Each plugin entry pins one commit of its repository in `sha`, so a merge to a plugin's `main` is not a release. To release, open a pull request here that moves the pin to a tested commit. To roll back, revert that pull request. To test a commit before you move the pin, install the plugin from its own repository's dev catalog (for everjobs, `everjobs-dev`).
