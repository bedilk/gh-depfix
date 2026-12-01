# gh-depfix

Set up [depfix](https://github.com/bedilk/depfix-agents) (Dependabot for APIs) in one command.

```bash
gh extension install bedilk/gh-depfix

gh depfix enable                 # the repository you're in
gh depfix enable OWNER/NAME      # another repository
gh depfix enable --org my-org    # every active repository of an organization or account
gh depfix status                 # is it set up, and is it working?
```

`enable` opens a pull request named **Enable depfix** that adds `.github/workflows/depfix.yml`, and turns on *Settings → Actions → General → Allow GitHub Actions to create and approve pull requests*. Merge the pull request: depfix then runs every Monday, or from the **Actions** tab whenever you like.

Nothing to install in your repository, no API key, no secret. Your `gh` login needs the `workflow` scope (`gh auth refresh -s workflow`).
