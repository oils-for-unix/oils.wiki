## 2025-10-13

Hello!  I posted a request for help on October 2nd, and got **over 30** responses!

- <https://lobste.rs/s/a3wcu0/who_s_hiring_q4_2025#c_pwnd05> - *Language Engineer / Debugger of Other People’s Cursed Shell Programs / Writer*
- <https://news.ycombinator.com/item?id=45446865> - The `lobste.rs` has a bit more detail than this one

I replied to several people with [[October 2025 Posting]], but not everybody.

What happened is that a few people showed up and just started getting stuff done, which I really appreciate !!!

## FAQ: How do I know if I can contribute?

The shortest way to answer this is to give some concrete examples.


In the job ad, I included these links, so people can **self-select** into the project.

- <https://op.oils.pub/aports-build/published.html>
- <https://github.com/orgs/oils-for-unix/projects/1/views/1>

I don't really expect those links to make sense to most people!  

But I know that some people have been following the project for a long time, and may have worked on similar projects, so they may understand it.  (The project is 9.5 years old now!)

### Teaching me something is a good sign

- Andriy noticed that [the ulimit -n bug #2335](https://github.com/oils-for-unix/oils/issues/2335) has the symptom "errno EINVAL Invalid Argument", and told us so on the linked **Zulip thread**!
  - And he additionally taught me that the `ulimit -n` sets a limit for the maximum descriptor **number** (e.g. 32), not the maximum number of open file descriptors.  That pointed the way toward the **root cause** of the bug.

- Bram encountered build failures with the [[Contributing]] instructions
  - Then he fixed our build scripts to include [-std=gnu99](https://github.com/oils-for-unix/oils/commit/0e857c3c3a05777fb611a4ee9e3f620538797910) and [other flags](https://github.com/oils-for-unix/oils/commit/7d6b7ca925ac8429f05cbe233903113f3e5cac1c)
  - It turns out that this error is related to stricter GCC 15 on Fedora and Arch, compared to GCC 12 on Debian, which I use.  I remember trying to fix this last year, and didn't know this!

Andriy and Bram have also fixed other things since then.

(The existing grant contributors Aidan, Koichi, Melvin, and Samuel have all taught me things as well -- getting things done in a way that I wouldn't have necessarily done myself!)

### FAQ: Will We Run Out of Money / This isn't a "normal" Job

F






