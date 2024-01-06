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

## Further Reading

- [GitLab | Sign commits with your SSH key](https://docs.gitlab.com/ee/user/project/repository/signed_commits/ssh.html)
