Welcome to the shUnit2 wiki. **Feel free to contribute** recommendations and solutions for unit testing with shUnit2.

## Background
shUnit2 was originally developed to provide a consistent testing solution for [log4sh][log4sh], a shell based logging framework similar to [log4j](http://logging.apache.org/log4j/). During the development of that product, I repeatedly ran into the problem of having things work just fine under one shell (`/bin/bash` on Linux to be specific), and then not working under another shell (`/bin/sh` on Solaris). Although I had some simple tests that I ran, I finally decided to develop a more robust unit test framework after releasing multiple brown-bag releases.

Rather than reinvent the wheel again, I chose to base the shUnit2 framework as much as possible on JUnit. I wanted something that was both incredibly easy to use, but that was as well incredibly powerful. I knew that the code would be built only for log4sh at the start, but hoped that someday I could release the code as a separate project. Now that the code is stable and mature enough, I have done just that.

You might ask why I didn't just use the already existing [ShUnit](http://shunit.sourceforge.net/) product. I took a look at it, but wasn't really happy with how it worked or how little it reflected the way JUnit and other unit test frameworks function. I tried contacting the author, but after a few weeks of no response, I figured that it was probably better just to write my own.

## Overview
shUnit2 has been developed under the Bourne Again Shell (`/bin/bash`) on Linux, but _great care_ has been taken to make sure it works under the other Unix shells to insure maximum compatibility. If you like what you see, or have any suggestions on improvements, please feel free to drop me an email.

_Supported Operating Systems_
  * [Cygwin](http://www.cygwin.com/) (under Microsoft Windows XP)
  * [FreeBSD](http://www.freebsd.org/) (user supported)
  * Linux ([Ubuntu](http://www.ubuntu.com/))
  * [Mac OS X](http://www.apple.com/macosx/)
  * [Solaris](http://www.sun.com/software/solaris/) 8-10 and [OpenSolaris](http://www.opensolaris.org/)

_Tested Shells_
  * Bourne Shell (**`sh`**)
  * [BASH](http://www.gnu.org/software/bash/) – GNU Bourne Again SHell (**`bash`**)
  * [DASH](http://gondor.apana.org.au/~herbert/dash/) (**`dash`**)
  * [Korn Shell](http://www.kornshell.com/) (**`ksh`**)
  * [pdksh](http://web.cs.mun.ca/~michael/pdksh/) – the Public Domain Korn Shell (**`pdksh`**)
  * [Zsh](http://www.zsh.org/) - (**`zsh`**)

## Downloading
There are two current release series of shUnit2 available. The 2.0 series is the stable release, and it contains only bug fixes. The 2.1 series is meant for new features and is still under active development. The 2.1 series of shUnit2 has its own set of unit tests, and should be considered fine for daily use.

If you would like to verify the GPG signatures of the releases, please take a look at my [GnuPG Info](http://forestent.com/wiki/Info:GnuPG) page. **TODO(20170924:kward):** Fix the link!

⚠️ As of 2017-09-24, all release links are broken as they were hosted on the now defunct http://googlecode.com. It is recommended to use the most recent release if at all possible. A new 2.1.7 release will be made soon for those who need to package shUnit2.

### 2.1.x release series
Release | Date | Known Issues
------- | ---- | ------------
2.1.7 | Active development (as of 2017-09-24) |
[2.1.6](http://shunit2.googlecode.com/files/shunit2-2.1.6.tgz) | Sun May 1 2011 |
[2.1.5](http://shunit2.googlecode.com/files/shunit2-2.1.5.tgz) | Wed Oct 29 2008 |
[2.1.4](http://shunit2.googlecode.com/files/shunit2-2.1.4.tgz) | Fri Jul 11 2008 |
[2.1.3](http://downloads.sourceforge.net/shunit2/shunit2-2.1.3.tgz) | Sun May 10 2008 | Doesn't work with **`zsh`** versions prior to 4.0.
[2.1.2](http://downloads.sourceforge.net/shunit2/shunit2-2.1.2.tgz) | Mon Dec 31 2007 |
[2.1.1](http://downloads.sourceforge.net/shunit2/shunit2-2.1.1.tgz) | Fri Jul 13 2007 |
[2.1.0](http://downloads.sourceforge.net/shunit2/shunit2-2.1.0.tgz) | Mon Apr 23 2007 |

### 2.0.x release series
Release | Date
------- | ----
[2.0.3](http://downloads.sourceforge.net/shunit2/shunit2-2.0.3.tgz) | Thu Jul 12 2007
[2.0.2](http://downloads.sourceforge.net/shunit2/shunit2-2.0.2.tgz) | Mon Apr 23 2007
[2.0.1](http://downloads.sourceforge.net/shunit2/shunit2-2.0.1.tgz) | Wed Feb 21 2007
[2.0.0](http://downloads.sourceforge.net/shunit2/shunit2-2.0.0.tgz) | Mon Feb 19 2007

[log4sh]: https://github.com/kward/log4sh