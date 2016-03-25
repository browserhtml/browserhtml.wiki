`perspective-ui` is our 3rd dogfoodable prototype UI. It's the result of hundreds of rounds of concepting, design iteration and prototyping. It was preceded by [[tabstrip-ui]] and [[synthesis-ui]].

Images:

- [01](https://slack-files.com/T03955LHZ-F0G9F36Q1-d4ddfd1d0f)
- [02](https://slack-files.com/T03955LHZ-F0G9F37J5-c67a0726a5)
- [03](https://slack-files.com/T03955LHZ-F0G9G45DE-3e9e0115ef)

## Philosophy

- Treat everything as a hypothesis to be tested.
- Build prototypes to cheaply validate hypotheses. Build the smallest thing that will validate your hypothesis.
- Learn, then scale. Don't scale first, then learn the hard way that you built the wrong thing. If you scale before you figure out product fit, you'll end up burning through the resources you could have used to pivot.
- Don’t design in your head. Design is not a set of logical propositions, but an iterative process of finding “goodness of fit”. What works in your head may not work in real life. What doesn’t work in your head may often work in real life. (This is especially true of complex systems like tabs, which have to be “lived in”).
- Be pragmatic. The goal is not perfection, but continuous improvement.
- Iterate as quickly as possible.
- Design around jobs-to-be-done, not features:
  - **Don’t**: add a feature just because “it’s something browsers have”.
  - **Don’t**: go for checklist feature-parity.
  - **Do**: think about the context of the user and the jobs that they need done.
  - Through years of user research on browsers, we have an idea of the needs people have. For example, instead of asking “do we need bookmarks?”, ask “what jobs are bookmarks supposed to do and what jobs do users actually need done?”. Some jobs we’ve identified from user research:
    - “I go to this website all the time”. How can we pave the cowpaths?
    - “I need to file this away for later”. How can we make it easy to store and retrieve information on the web?
- MAYA - Most Advanced Yet Acceptable.

## Who is our user?

- Our pilot audience is designers, front-end developers, engineers.
- We design for our user, not for everyone.

The design hypotheses of perspective-ui are:

## Give the window back to the web.

Hypothesis: web apps are at an immediate disadvantage with native, simply because their user experience has to compete for attention with the gobs of grey controls at the top of browsers.

- This is a large enough problem that products like Slack will create an app wrapper _just_ so they can have an ordinary title bar.
- The web should feel native.
- Let’s give the window back to the web. When a website is active, it should own the *whole* experience. Our browser should *become* the site that you’re browsing.
- Avoid putting controls at the top, since objects at the top are perceived as “owning” experiences below, from an information architecture point of view.
- Prefer direct interaction through touch and gestures to controls.
- Radically simplify the UI. Using user research, intuition and iterative design, reduce visible controls to only those that are needed most.
- Use color matching to blend any controls that remain.

## Less, but better

- Hypothesis: being a competitive browser for our audience isn't about features, but about being streamlined and unburdened of cruft.
- The main thing is not to lard up the user interface.
- Our goal should not be to have many features, but to have very few features, each offering high impact.

## Everything has an address, everything is a search

- Hypothesis: URLs are the web's unfair advantage but they're also difficult to use.
- The ability to share anything by its address creates amazing emergent behaviors, like viral gifs and videos.
- On the other hand, URLs are confusing and difficult to use. They're long, full of jargon and if you type one little letter wrong, the URL breaks.
- Let's double down on the web's unfair advantage. Everything should have an address (including features in Browser.html itself).
- At the same time, the location bar should be smart and forgiving. Conversations over command lines. The location bar should treat input as a fuzzy search. If I mis-type my `ww.facbook.com`, my browser should be able to figure it out.

## Fix tab explosions

- Hypothesis: Mozilla user data shows the bulk of users have either 8 tabs or 100s. We think this is because the current tab UI breaks down after 8. Users will prune tabs to try to fit within the interface, but at a certain point, declare “tab bankruptcy”.
- You should never have to feel anxiety over tab explosions.
- You shouldn't have to prune tabs just to keep things manageable.
- A vertical sidebar list is naturally scaleable UX paradigm. It leverages native scrolling, instead of strange overflow menus.
- We open tabs at the top, so the list becomes reverse-chronological (like your email inbox).
- In future, we may explore features like adding date headers to the sidebar, tab archiving and other ways of scaling tabs.
- It's not about multitasking, it's about saving for later.

## Modes

A high-level [flowchart of modes in perspective UI](https://slack-files.com/T03955LHZ-F0GBTMQE7-e489b7f34b).