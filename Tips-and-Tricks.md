Please add your tips and tricks here. If you prefer, you can instead [create](https://github.com/magit/forge/discussions/new?category=show-and-tell) a show & tell "discussion".

Also see the list of [show & tell "discussions"](https://github.com/magit/forge/discussions/categories/show-and-tell).

----

## Host petnames

You might want to use `gh:` instead of having to type `github.com/` over
and over again.

There are at least two methods to achieve that when using Git and Magit.
Make sure to *not* combine the two approaches for the same host.

Regardless of what approach you chose, test with something like:

```
$ git clone gh:magit/forge
```

If that works, it should also work in Magit; without any Magit specific
configuration.

(Before v0.4, Magit needed some extra configuration for the second approach
to work.  If any entries remain in `forge-alist`, which reference an alias,
then please remove that.)

### SSH identities

To refer to `github.com` as `gh` add to `~/.ssh/config`:

```
Host gh
     HostName github.com
     User git
```

See [ssh_config(5)#Hostname](https://man.openbsd.org/ssh_config#Hostname).

### Git URL rewriting

To refer to `github.com` as `gh` add to `$XDG_CONFIG_HOME/git/config` or
`~/.gitconfig`:

```
[url "git@github.com:"]
	insteadOf = gh:
```

See [git-clone(1)](https://git-scm.com/docs/git-clone)
and [git-config(1)#FILES](https://git-scm.com/docs/git-config#FILES).

## Accessing private repositories or organization

Please ensure your access token has the necessary permissions. The API
would likely return a 404 to not disclose private
repositories. Example for Github these scopes are required:

- `repo` grants full read/write access to private and public
  repositories.
- `user` grants access to profile information.
- `read:org` grants read-only access to organization membership.

It's also worth validating that (if applicable) you enable SSO for the token in question (image below redacted).

![image](https://github.com/user-attachments/assets/5b78168b-7522-4464-b04b-e08d320bfa43)


## Accessing unsecured forges

Initially only secured forges (those using tls) were supported (because I
assumed that nobody would forgo securing their gitlab and github instances,
or even that doing so would be impossible.)

Nowadays (forge v0.4.0) it isn't much more complicated to use unsecured
instances than those that are properly configured.  In addition to the usual
setup, you only have to add the `APIHOST` *and* `WEBHOST` of the respective
entry of `forge-alist` to `ghub-insecure-hosts`.

For example, for an entry

```elisp
("example.com" "example.com/api/v4" "www.example.com" forge-gitlab-repository)
```

use

```elisp
(add-to-list 'ghub-insecure-hosts "example.com/api/v4")
(add-to-list 'ghub-insecure-hosts "www.example.com")
```

*(An earlier kludge for unsecured forges made it necessary that you defined a new
`forge-repository`-derived class.  If you have done that in the past and want to
move to the simpler setup described above, then you must first remove all
repositories that already use that class from the database, and adjust all the
entries of `forge-alist` that reference that class.)*

## Accessing private forge through zero trust proxy

To access a private forge through a zero-trust proxy, an additional
access token must be attached to requests. Let `tmp-access-token` be
a function that returns access token in a string. We can advise
function `ghub--headers` to inject the access token:

```elisp
(advice-add 'ghub--headers :around
            (lambda (original-fun headers host &rest r)
              (if (string-match-p (regexp-quote "zero-trust.forge") host)
                  (push (cons "access-token" (tmp-access-token)) headers)
                nil)
              (apply original-fun headers host r)))
```
