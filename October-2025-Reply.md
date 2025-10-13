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

- Bram

