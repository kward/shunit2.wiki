_These instructions describe how to make an shUnit2 release. This document covers the creation of the 2.1.8 release._

# Prerequisites

## GnuPG

Install `gnupg` (only required once).

```
$ brew install gnupg
```

Configure `git` to use the correct key by adding the following to `~/gitconfig`.

```
[user]
  name = Kate Ward
  email = kate.ward@forestent.com
  signingkey = 4E1B251C
```

# Steps

## Ensure all code is checked into the correct branch
A release will be cut by branching the codebase, which means all code must be checked in.

Verify you are on the correct branch by looking for the '*' next to the branch name. For the 2.1.x series, the code should be on the `2.1.x` branch.

```
$ git branch
  2.0.x
* 2.1.x
  master
```

Verify that you have the latest code checked out locally.

```
$ git pull
Already up to date.
```

Verify that all the code is checked in.

```
$ git status
On branch 2.1.x
Your branch is up to date with 'origin/2.1.x'.

nothing to commit, working tree clean
```

## Prepare for the release

Create the new release notes by copying the release notes from the previous release and editing accordingly.

```
$ cp doc/RELEASE_NOTES-2.1.7.md doc/RELEASE_NOTES-2.1.8.md
$ subl doc/RELEASE_NOTES-2.1.8.md
…
```

Update the `SHUNIT_VERSION` value in `shunit2`.

```
$ subl shunit2
…
```

Check in the new release notes and updated `shunit2` code.

```
$ git add shunit2 doc/RELEASE_NOTES-2.1.8.md
$ git commit -m 'Prepping for the 2.1.8 release.'
$ git push
```

Verify the build on Travis CI at https://travis-ci.org/github/kward/shunit2.

