# Repository instructions — Git identity

This is the game project owned by GitHub user `goldsouq007`.

An earlier automated workflow used the wrong noreply address, which GitHub linked to an unrelated account. For every future commit created on behalf of the owner, configure **this repository's local Git identity**, not the machine's global identity:

```sh
git config --local user.name "goldsouq007"
git config --local user.email "368254309+goldsouq007@users.noreply.github.com"
git config --local user.useConfigOnly true
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

Check that both effective identities use the owner-specific address before committing. If Git environment variables or an explicit author override would substitute a different identity, remove the unintended override or stop and ask the owner. Do not use `thomas@users.noreply.github.com`: that address is associated with an unrelated GitHub account.

Keep existing game content, commits, history and published files intact. Do not rewrite history or force-push for attribution corrections. The repository's exact-match .mailmap normalizes the affected historic automated commit author in Git commands that support mailmaps; it does not alter the original commit objects.

