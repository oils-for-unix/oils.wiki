
**NOTE: This wiki breaks rendering the table**

** ---->> the working version is at: https://github.com/oilshell/oil/issues/1142**


## Oil Usage

|       Task    |  Usage  |
| -------------  | ------------- |
| **Running a script as initially written for other shells.** </br>(Usually not even minimal quoting/spacing adjustments needed. A bit more may only be required due to implementing the "Common Subset" of consistent and sane shell execution compatibility. For example, if the script was using some inconsistent associative array patterns, or relied on dynamic parsing.) </br>Also already working:</br> Oil language idioms with negligible impact on shell execution compatibility (`proc` and Oil expressions in `const`, `var`, `setvar`) | Execute script in osh interpreter:</br>`osh my.sh`</br></br> Or, adapt script, and let it begin with: </br>```#!/usr/bin/env oil``` | 
| **...to lint shell fragilities.** <br/> * Improved scripts will run with less errors in other shells.</br> (The example enables all strict options at once. Individual strict_* options allow fixing issue by issue.) | Add a line near the top of the script, to set a shell option with error fallback:</br> <!-- the pipe symbol seemed to break the markdown markup: -->"shopt --set strict:all  2>/dev/null &vert;&vert; true"</br> *After that* execute the script in osh:</br>`osh my.sh` |
| **...to allow using the Oil language idioms.**  <br/> * Only a minimized amount of legacy syntax will break. </br>(Mostly only some quoting/spacing adaption needed, except where [Simple Word Evaluation](http://www.oilshell.org/release/latest/doc/simple-word-eval.html) now requires adding explicit split/glob functions to previously correctly unquoted variables)</br> Also useful to source libs? | Adapt script to begin with: </br>`#!/usr/bin/env oil` </br> `shopt --set oil:upgrade` |
| Coming pretty close to the Oil interpreter. </br>(Intersection of osh & strict & oil.) | `#!/usr/bin/env oil` </br>  `shopt --set oil:upgrade strict:all`</br><!-- prevent line breaks: --> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| **Using all of the Oil interpeter.** </br>(Have everything parsed as Oil syntax,</br> only unavoidable Oil language warts remaining.)  | Adapt script to begin with:</br> `#!/usr/bin/env oil` </br> `shopt --set oil:all`</br></br> Or, simply use:</br> `#!/bin/oil` |


## Related

- [[Gradually Upgrading Shell to Oil]]
