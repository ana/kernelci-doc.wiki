## Why run automated bisections?

KernelCI periodically monitors a series of kernel trees (mainline, stable, next...), and builds them when it detects some changes in them.  It then runs some tests (boot at least) with the resulting kernels on a variety of platforms.  When a test fails, it compares the results with previous kernels from that same branch on the same platform.  If it was working previously, then KernelCI has detected a new failure and stores it as a _regression_.

As there may have been a topic branch merge with many commits between the last working revision and the now failing one, a bisection is needed in order to isolate the individual commit that introduced the failure.  At least this is the idea, it can get more complicated if several different failures were introduced or if the branch got rebased.

## How does it work?

The KernelCI automated bisection is implemented as a [Jenkins Pipeline job](https://github.com/kernelci/kernelci-core/blob/master/jenkins/bisect.jpl), with some functionality in Python.

The current status of automated bisection is as follows:

* triggered for each regression found
* only run with plain ramdisk boot tests for now
* only run on mainline, stable and a few maintainer trees
* several checks are in place to avoid false positives due to board issues:
  * check the initial good and bad revisions coming from the found regression
  * when the bisection finds a commit, check that it does fail 3 times
  * revert the found commit in-place and check that it does boot 3 times
  * when started manually, it's also possible to test each kernel iteration several times
* send an email to a fixed list of recipients who will manually report the result if it appears valid

## Where are the results?

We've been monitoring the results for a couple of months and haven't had any false positives so far.  There are a few minor things that can be improved, but we're now considering automatically generating the list of recipients including:

* kernelci-build-reports mailing list
* author, committer, signed-off-by, reviewed-by individuals from the found "bad" commit
* mailing list(s) associated with the tree being bisected
* maintainer and/or mailing list associated with the areas of the code touched by the commit found

One thing to note about reporting the found commit is that in many cases the actual problem lies somewhere else and was merely unmasked by a new change.  So we need to be careful with how the results are reported as the author of a commit is not necessarily responsible for the kernel failure.  Sometimes it can also be the result of separate valid changes that fail when merged together etc...

## What's left to do?

Potential improvements to the automated bisection are:
* extend to linux-next (which gets rebased on a daily basis and has typically many more bugs than mainline)
* extend to stable-rc (branches get rebased when pushed to the tree)
* extend to test plans other than boot (with fixed version of the test to run while iterating kernel revisions)
* possibility to manually start semi-automatic bisections for special cases