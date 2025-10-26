TODO:

- right now testing it requires SSH access
  - We can download the `.wwz` files via HTTP
- we can move `regtest/aports.md` docs to this wiki, people can easily update them


 ## Updating Causes
 
 See [regtest/aports/cause.awk](https://github.com/oils-for-unix/oils/blob/master/regtest/aports/cause.awk).
 
 Faster way to test it:
 
     $ regtest/aports-html.sh merge-diffs _tmp/aports-report/2025-08-07-fix/


## Related

- [[Tips on Reducing Bugs to Small Test Cases]]


