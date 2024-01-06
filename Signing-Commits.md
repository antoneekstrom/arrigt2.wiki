The arrIgT repository requires all commits to be signed and verified.

## Signing with SSH

You will need to configure git to use SSH as format when signing your commits.

```
git config --global gpg.format ssh
```

You also need to tell git where your public SSH key is. It is usually located in `~/.ssh`.

```
git config --global user.signingKey ~/.ssh/id_ed25519.pub
```

To sign a commit, you can either use the `-S` when committing, or configure git to automatically sign all commits.

```
git config --global commit.gpgSign true
```

## Retroactively Signing Commits

If you have accidentally pushed commits that were unsigned, you can perform an interactive rebase to retroactively sign your previous commits.

```
git rebase --exec 'git commit --amend --no-edit -n -S' -i <commit-hash>
```

This will sign all commits up to (excluding) the given commit hash. You will then have to force-push these changes with `git push -f`.

See this answer on StackOverflow for more information: https://stackoverflow.com/a/58599218.

## Further Reading

- [GitLab | Sign commits with your SSH key](https://docs.gitlab.com/ee/user/project/repository/signed_commits/ssh.html)
