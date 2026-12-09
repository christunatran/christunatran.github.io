# week 11 comments: the 6 ungraded posts

carrie's 9 week 11 comments run 44–130 words (avg ~96): affirm the concept in your own words, then one concrete next step sized to how far along they are. drafts below are ~100–115 words each.

none of these posts have comments yet. the link jumps to the reply box.

---

## ally — [Week 11 Final Project Idea](https://itp.nyu.edu/classes/cc-f26-carrie/week-11-final-project-idea-2/#respond) (posted 12/2)

i like that your project turns the camera into something that decides which parts of your face need hiding, and then hands that decision back to the user through a gesture. the act of revealing is where the meaning lives, so it's worth thinking about what it feels like to have to work for it. for a next step, look at ml5's faceMesh rather than bodyPose: it gives you landmarks for the lips, eyes and nose, so you can anchor your flowers to specific features. also, in your emoji sketch `showMonkey` never gets set back to `true`, so once it disappears it's gone for good. you'll want a way to toggle it back.

## jinny — [Week 11 Final Project Ideas](https://itp.nyu.edu/classes/cc-f26-carrie/week-11-final-project-ideas/#respond) (posted 12/1)

clothing as "an outside organ of our body" is a great way to put it, and i like that you want this to be about identity rather than just picking an outfit. right now the project has three hard parts stacked on top of each other: color sensing through arduino, body detection, and the matching algorithm itself. i'd pick the one that matters most to your idea and get that working first. your technical experiment is still the class template for drawing a line between two index fingers, so it doesn't yet test your own question. try the riskiest part next: can a sensor reliably tell your cutouts apart, or can you pin a clothing image to shoulder points?

## lily — [Week 11Final Project Idea + Experiment](https://itp.nyu.edu/classes/cc-f26-carrie/week-11final-project-idea-experiment/#respond) (posted 12/1)

this is a really strong post. i love the core idea that framing something is what starts to define it, and that the flower glitches because being defined hurts. your reflection on the ml5 loading error, the declaration order and the mirrored text is exactly the kind of documentation that will help you later. one thing to think about: `gotHands` only saves coordinates when exactly two hands are detected, so the frame freezes when one leaves the camera. you could hold the last position and fade the frame out instead, which might even read as the photo being taken. looking forward to seeing your real flower photos in there.

## oscar — [wk 11](https://itp.nyu.edu/classes/cc-f26-carrie/wk-11/#respond) (posted 12/2)

nice work getting the charge-and-release mechanic working before adding hardware. testing with only two platforms is a smart way to isolate the core interaction. one thing i'd think about: what does the pressure sensor give you that a touchscreen doesn't? the physical effort of pressing and releasing is the most interesting part of your idea, so it's worth designing around that — maybe how hard you press matters, not just how long you hold. i also wouldn't treat the charge bar not predicting the landing as a flaw; learning the timing by feel is part of what makes the original fun. serial communication is your next risk, so start it early.

## audrey — [Week 11 Final Project Development pt.1](https://itp.nyu.edu/classes/cc-f26-carrie/week-11-final-project-experiment/#respond) (posted 12/3)

i love the flip you made from your midterm: you're no longer the crow, and the crow decides for itself. taking out the score and replacing it with trust stages turns it from a game you win into a relationship you tend to, which is a much more interesting thing to make. your experiment is well documented too, with real counts for how often each word was recognized. on the microphone question, you may find p5.speech holds the mic while it's listening. if so, you could run the volume check only between recognition results, or use another input for "calm." worth testing early, since both are central to the piece.

---

## audrey — [Week 12 Final Project Development pt.2](https://itp.nyu.edu/classes/cc-f26-carrie/week-12-final-project-pt2/#respond) (posted 12/3)

**this post is empty.** the title and category are set, but there's no body text at all — looks like a placeholder she saved and hasn't filled in. nothing to comment on yet. a nudge if you want one:

> hi audrey, your week 12 post looks like it saved without any content — the page is blank below the title. could you re-publish it when you get a chance? your week 11 pt.1 post came through fine.

---

## still missing

- **kelvin (gl3199)** — no week 11 post. last post is week 10 media (11/22). also missing weeks 3, 7 and 9.
- **oscar** — no week 10 post; he went from week 9 straight to week 11.
