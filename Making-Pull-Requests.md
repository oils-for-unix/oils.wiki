Back to [[Contributing]]

Most people use Github pull requests to send patches.  These guidelines will help me review PRs more quickly:


1. Please use Github's UI to **request review** , so I know when a pull request is ready to review.  (This is a new thing as of 2025-11)
2. What should be in the commit description?
   a. How did you test it?  Often this is via spec tests, but not always.
   b. What new tests pass?
3. I will use Github's system to make comments.  After addressing them, please:
   a. push the commits so I can see them
   b. reply with a message, like "All done", or "I disagree because ..."

If you only push commits, I won't look at the PR again, because I'll assume it's in progress.

I aim for a **initial response in 24 hours**, so feel free to ping me after that.  (As of 2025-11, the delay has been a bit longer on occasion.  But still feel free to ping me.)

## TODO

- Instructions on using the CI
- Types of tests and our standards for testing

Note: Send PRs from `oils-for-unix/oils` and not your own fork, so that Github Actions can get our $TOIL_KEY, and publish HTML results to https://op.oilshell.org/ 




