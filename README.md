# dependabot-anywhere-fixture

Test fixture for [dependabot-anywhere](https://github.com/ExaDev/dependabot-anywhere). It pins outdated and vulnerable dependencies on purpose, so do not use it for anything else and do not merge its pull requests.

The `Update` workflow runs the same updates on an x64 runner and an arm64 runner, each under its own branch prefix. Both should propose the same changes, and running it again should open nothing new.
