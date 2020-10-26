Please add your tips and tricks here.

----

# Using SSH identities

Given an SSH identity such as

```
$ cat ~/.ssh/config
Host gh
     HostName github.com
     User git
```

`git` knows how to deal with the `gh` host alias, for example:

```
$ git clone gh:magit/forge
```

## Teaching Forge about SSH identities

Forge needs a little bit of help though.  You need to add a new entry
to `forge-alist`.

The entry for `github.com` looks like this:

```emacs-lisp
("github.com"
 "api.github.com"
 "github.com"
 forge-github-repository)
```

You need to add another entry for `gh`, which is very similar to the
`github.com` entry, should come *after* that, and looks like this:

```emacs-lisp
("gh"
 "api.github.com"
 "github.com"
 forge-github-repository)
```

## Using Git URL rewriting instead

Given the above SSH identity you might want to consider using Git's
URL rewriting functionality instead.  To do so remove the respective
configuration from `~/.ssh/config`, and then add something like this
to `~/.config/git/config`:

```
[url "git@github.com:"]
	insteadOf = gh:
```

If you use this approach, then you do not have to (and should not) add
an entry for `gh` to `forge-alist`.

## Accessing private repositories or organization

Please ensure your access token has the necessary permissions. The API would likely return a 404 to not disclose private repositories. Example for Github these scopes are required:
```
  - ~repo~ grants full read/write access to private and public
    repositories.
  - ~user~ grants access to profile information.
  - ~read:org~ grants read-only access to organization membership.
```