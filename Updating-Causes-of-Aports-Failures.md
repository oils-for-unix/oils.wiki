The master list of root causes for `regtest/aports` failures is:

- <https://op.oils.pub/aports-build/published.html>

How do you update causes?  This doc describes how.


TODO:

- right now testing it requires SSH access
  - We can download the `.wwz` files via HTTP
- we can move `regtest/aports.md` docs to this wiki, people can easily update them


## Updating Causes
 
First update [regtest/aports/cause.awk](https://github.com/oils-for-unix/oils/blob/master/regtest/aports/cause.awk).
 
Fast way to test it:
 
     $ regtest/aports-html.sh merge-diffs _tmp/aports-report/2025-08-07-fix/

### Update `cause.awk`, re-generate HTML
 
Suppose you want to edit `regtest/aports/cause.awk` to add new causes.  For example, you can link to bug `#2339` with a line like:
 
    patterns["#2339"] = "requires a signal or hook name"
 
 First sync the latest report from the `op.oils.pub` web server:
 
    $ regtest/aports-html sync-wwz 2025-08-26-ifs.wwz
 
 Then extract it to a new "epoch":
 
    $ regtest/aports-html extract 2025-08-26-ifs.wwz 2025-09-06-edit
 
 Then re-generate HTML:
 
    $ regtest/aports-html.sh write-all-reports _tmp/aports-report/2025-09-06-edit
 
 You can iterate on `cause.awk`, generating new HTML.

###  Redeploy
 
 And then upload a new report as before.  You can similarly edit the function
 `regtest/aports-html.sh published-html` to include a link.
 
 - <https://op.oils.pub/aports-build/published.html>


## Related

- [[Tips on Reducing Bugs to Small Test Cases]]


