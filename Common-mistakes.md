This page lists some things users might get wrong and strategies for finding out what is wrong. Keeping such a list might help us waste less time when the next person comes along and makes a mistake we had to investigate before.

* In `~/.authsource.gpg` the `# -*- epa-file-encrypt-to: ("jonas@bernoul.li") -*-` line has to be properly marked as a comment using the `#`. See [#186](https://github.com/magit/forge/issues/186).
* Don't forge to suggest setting `auth-source-debug` to `trivia` as described [in the manual](https://www.gnu.org/software/emacs/manual/html_node/auth/Help-for-users.html).