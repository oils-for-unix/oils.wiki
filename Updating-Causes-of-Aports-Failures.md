The master list of root causes for `regtest/aports` failures is:

- <https://op.oils.pub/aports-build/published.html>

How do you update causes?  This doc describes how.


TODO:

- right now testing it requires SSH access
  - We can download the `.wwz` files via HTTP
- we can move `regtest/aports.md` docs to this wiki, people can easily update them


## Updating the Source
 
First update [regtest/aports/cause.awk](https://github.com/oils-for-unix/oils/blob/master/regtest/aports/cause.awk).

For example, you can link to bug `#2339` with a line like:
 
    patterns["#2339"] = "requires a signal or hook name"

This will "grep" each package build log for a string.  If the string appears, then the package failure is assigned this root cause.

### Test Locally 
 
Suppose you built packages with `aports-run.sh`.  Then you will have `_tmp/aports-report/$APORTS_EPOCH` locally, and you can test it like this:
 
     $ regtest/aports-html.sh merge-diffs _tmp/aports-report/2025-08-07-fix/


### Retrieve Latest Resusults for Testing

But most people will **not** have run a packaeg build locally.  Then you **don't** have `_tmp/aports-report/$APORTS_EPOCH`
 
So first sync the latest report from the `op.oils.pub` web server:
 
    $ regtest/aports-html sync-wwz 2025-08-26-ifs.wwz
 
Then extract it to a new "epoch":
 
    $ regtest/aports-html extract 2025-08-26-ifs.wwz 2025-09-06-edit
 
Then re-generate HTML:
 
    $ regtest/aports-html.sh write-all-reports _tmp/aports-report/2025-09-06-edit
 
You can now iterate on `cause.awk`, generating new HTML.

###  Redeploy
 
Edit the function `regtest/aports-html.sh published-html` to include a link to `2025-09-06-edit`.

Then do:

    $ regtest/aports-html.sh make-wwz _tmp/aports-report-2025-09-06-edit  # creates .wwz file

    $ regtest/aports-html.sh deploy-wwz-op _tmp/aports-report-2025-09-06-edit.wwz  # upload it

Now look at:
 
- <https://op.oils.pub/aports-build/published.html>


## Related

- [[Tips on Reducing Bugs to Small Test Cases]]


