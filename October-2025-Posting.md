Hello!  I posted a request for help yesterday, and got a number of e-mails!

- <https://lobste.rs/s/a3wcu0/who_s_hiring_q4_2025#c_pwnd05> - *Language Engineer / Debugger of Other People’s Cursed Shell Programs / Writer*
- <https://news.ycombinator.com/item?id=45446865> - I truncated this posting due to length limits.  The one above has a bit more detail.

I'm going review each mail and respond.  But I'll also include a link to this page, which includes info relevant to everyone who's interested.

(Note: this page may be **continually** updated, as I respond to e-mails.)


## Details

- **Language Engineer** 
  - A primary goal of our NLnet grants is to get more people involved in the Oils code!
  - Oils is a traditional AST / tree-walk interpreter in many ways.  It's also pretty elaborate, and some things are specific to the shell language
- **Debugger of Other People’s Cursed Shell Programs**
  - A great way to get familiar with the code is to debug concrete test cases.  This can be hard! 
  - I also describe Oils as *Crafting Interprters Plus ~30 Unix System Calls*, and am happy to elaborate
- **Writer**
  - We also want to pay people to **tell others** about what they're doing!
  - This can help attract contributors, and it also makes the project understandable to funders like NLnet
  - We take writing seriously -- it is **normal** for writing about a bug to take longer than finding and fixing it!  
  - Some contributors want to improve their technical writing skills, so this is a nice opportunity to be paid for self-improvement.

Note: not everyone has to wear all these hats.  But if you only wear one hat, you might find that the project doesn't have anything for you to do at a given moment.  Sometimes our progressed is bottlenecked on finding bugs, fixing bugs, or writing / attracting new contributors.

## Funding

We kicked off the 50K euro grant in August, and so far we've paid out 5K euros (10 percent).

The funding technically lasts a year, until August 2026.

But I am happy with the fact that we have 41 disagreements in Alpine (~20 bugs maybe) -- I didn't know this until a few weeks ago.

So I think if we get down to the last Alpine bugs in 6 or 9 months, we could apply for another grant to do the same thing with
Debian, so we have more funding.  (There were 3 grants before this, so totaling 150K euros)

I actually wasn't sure what bugs would be surfaced -- but so far they are ALL good bugs, that ONLY a concerted effort like this would fix.

My **long term** goal is for **others** to be able to apply for grants to work on Oils, independently, without my direct involvement.  Right now there are several areas of the project that only I've touched (which is natural, because I worked on it for 6 years before receiving any funding)

### Details About Payment

As mentioned, for the 4th grant, contributors are being paid 50 euros/hour.  The hours are self-reported, and include meetings, debugging, testing, writing, etc. as well as writing code.


NLnet pays you directly, in increments of 2500 euros (which would be 50 hours).  But we can also pay out of Github sponsors, and we
recently received a $4K donation, which I mention in the upcoming blog post.

### NLnet Prefers to Pay Contributors Outside the USA

NLnet has requested that 60% of the funds (30K euros) go to non-US contributors, leaving 20K euros for US contributors.

(Note: I live in the USA, so I am part of the disfavored group!  That is OK with me)

## Dilemma for Contributors

Our funding situation may create a dilemma / risk for contributors.  It's hard to tell if you'll be able to help the project / advance its  goals, without first spending a bunch of **time** on it!

And I also get a lot of inbound interest about the project.  It's hard for me to tell if contributors will stick around!  

Though that's one reason I chose these very concrete bug fixes to advertise.  We have mostly the hard bugs left, and if you can fix a bug, or reduce it to a small test case, then you've certainly contributed!

<!--
* You could spend a lot of time, and not get to 50 hours / 2500 euros
  * You can probably be paid **once** less than 2500 euros, but this depends on a small group of people who are busy (NLnet, which has 8 employees or so)
-->


## This Job is Unusual

I'm actually  surprised by how many people responded to my ad!  :-)  From both lobste.rs and Hacker News


Sometimes I describe Oils as a **"luxury"** project :-)  Unlike many software engineering jobs, we have the luxury of doing things to a high standard


### Contributors Should Self-Select, As With Other Open Source Projects



## Problems / Warnings

### It's mostly the hard bugs that are left!

For example, the discussion on Zulip about [bug 2335](https://github.com/oils-for-unix/oils/issues/2335)

### Some Tasks Are Bottlenecked On Me

A goal of the NLnet grants is to reduce this problem!  And we have specific milestones for it, like writing a dev guide.


### There's a ton to read: Zulip, Github Bugs, Blog Posts, ...

Many people get overwhelmed by Zulip!

I regret that this this is the case, but the subject matter is inherently specialized and dense.

If you try to follow say the Rust project, you will experience a similar or greater amount of overwhelming detail.


## Concrete Examples of Work

### dtc package test failure -> printf %b bug in OSH -> Lexer Fix

We start with failures from the `regtest/aports` harness, which I call **failurs**.

- <https://aolsen.ca/writings/reproducing-dtc-failure>

* Symptom



## Blog Post: Links to Explain Oils in 2025

TODO: I have a draft, and plan to publish this soon.



## Links

- [[Where Contributors Have Problems]] - More info for self-selecting

