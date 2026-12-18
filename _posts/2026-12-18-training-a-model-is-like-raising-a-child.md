---
title: "Training a Model Is Like Raising a Child"
date: 2026-12-18
research_kind: perspective
categories:
  - Research Blog
  - AI Research
  - Large Language Models
tags:
  - training
  - learning
  - reasoning
  - consciousness
  - AI philosophy
excerpt: "The more I think about how models learn, the more I find myself questioning how humans learn, think, and become who they are."
read_time: "6 min read"
layout: distill
last_modified_at: 2026-12-18T08:00:00-08:00
---

The more I work on AI, the more I feel that training a model is a lot like raising a child. And the more I think about how models learn, the more I find myself questioning how humans learn, think, and become who they are.

After all, a human being is a perfect example of a model that learns well: the right initialization, good-quality trajectories, and a rich environment to learn in.

## Same start, different teachers

I sometimes think of pre-training as the general education we receive before college. We learn languages, mathematics, history, and some basic knowledge about the world. We don't know yet what we will specialize in, but we come out with a set of general abilities.

Mid-training is a bit like adjusting the curriculum. By mixing data from different domains, we can shape what a model knows and what it is particularly good at.

Then comes post-training. SFT teaches a model through examples and demonstrations, much like parents and teachers showing a child what to do. RL is closer to learning through practice: trying things out and getting feedback.

Put two children in very different environments, with different teachers, expectations, and reward systems, and they will likely grow into very different people. The same applies to models.

<figure class="post-figure post-figure--doodle">
<svg viewBox="0 0 660 260" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A doodle of one seed with two dashed arrows leading to two potted plants. The left plant grows straight up under a sun. The right plant bends sideways toward a window and has a small flower.">
<defs>
<filter id="roughA" x="-5%" y="-5%" width="110%" height="110%"><feTurbulence type="fractalNoise" baseFrequency="0.03" numOctaves="2" seed="7" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="2.2" xChannelSelector="R" yChannelSelector="G"/></filter>
</defs>
<style>.hw{font-family:'Caveat','Cormorant Garamond',cursive;fill:#4e4338}.hw-s{font-family:'Caveat','Cormorant Garamond',cursive;fill:#8a7b6b}</style>
<g filter="url(#roughA)" fill="none" stroke-linecap="round" stroke-linejoin="round">
<path d="M 40 222 H 620" stroke="#b5a594" stroke-width="1.2"/>
<!-- seed and the two ways it can go -->
<path d="M 330 44 c 7 2, 7 12, 0 15 c -7 -3, -7 -13, 0 -15" stroke="#9a7048" stroke-width="1.7" fill="#f3ebe0"/>
<path d="M 314 60 C 270 70, 235 95, 215 130 M 346 60 C 390 70, 425 95, 445 130" stroke="#8a7b6b" stroke-width="1.4" stroke-dasharray="5 5"/>
<path d="M 225.8 122.4 L 215 130 L 216.2 116.9 M 434.2 122.4 L 445 130 L 443.8 116.9" stroke="#8a7b6b" stroke-width="1.4"/>
<!-- sun -->
<path d="M 70 57 a 13 13 0 1 0 0.1 0 M 70 38 V 46 M 70 94 V 102 M 38 70 H 46 M 94 70 H 102 M 47 47 L 53 53 M 87 87 L 93 93 M 93 47 L 87 53 M 47 93 L 53 87" stroke="#9a7048" stroke-width="1.6"/>
<!-- left plant: straight -->
<path d="M 126 186 H 174 L 168 222 H 132 Z" stroke="#4e4338" stroke-width="1.6" fill="#f3ebe0"/>
<path d="M 150 186 V 92" stroke="#4e4338" stroke-width="1.6"/>
<path d="M 150 160 C 160 148, 176 148, 180 152 C 174 162, 160 164, 150 160 M 150 160 C 140 148, 124 148, 120 152 C 126 162, 140 164, 150 160 M 150 135 C 159 124, 172 124, 176 128 C 170 137, 159 139, 150 135 M 150 135 C 141 124, 128 124, 124 128 C 130 137, 141 139, 150 135 M 150 112 C 157 103, 167 103, 170 106 C 165 114, 157 115, 150 112 M 150 112 C 143 103, 133 103, 130 106 C 135 114, 143 115, 150 112 M 150 92 C 144 84, 148 76, 150 72 C 152 76, 156 84, 150 92" stroke="#6b7a52" stroke-width="1.6"/>
<!-- window -->
<path d="M 578 60 H 622 V 120 H 578 Z M 600 60 V 120 M 578 90 H 622" stroke="#9a7048" stroke-width="1.6"/>
<!-- right plant: leaning toward the window -->
<path d="M 476 186 H 524 L 518 222 H 482 Z" stroke="#4e4338" stroke-width="1.6" fill="#f3ebe0"/>
<path d="M 500 186 C 500 160, 510 135, 548 112" stroke="#4e4338" stroke-width="1.6"/>
<path d="M 503 158 C 492 148, 478 150, 474 156 C 482 164, 494 164, 503 158 M 517 134 C 512 120, 518 108, 524 104 C 530 114, 526 128, 517 134 M 532 121 C 542 126, 548 138, 546 144 C 536 142, 530 132, 532 121" stroke="#6b7a52" stroke-width="1.6"/>
<path d="M 555 101 a 6 6 0 1 0 0.1 0" stroke="#a8543f" stroke-width="1.7"/>
</g>
<text x="330" y="30" class="hw" font-size="19" text-anchor="middle" style="fill:#9a7048">same seed</text>
<text x="150" y="248" class="hw" font-size="19" text-anchor="middle">one environment</text>
<text x="500" y="248" class="hw" font-size="19" text-anchor="middle">a very different one</text>
</svg>
<figcaption>The same seed, grown in two different places.</figcaption>
</figure>

So along with knowledge, we are also shaping how they respond to the world.

## The density of experience

There has always been a debate about human intelligence. How much of it comes from genetics, and how much from education, family background, or life experience? I tend to put more weight on life experience.

In AI, a larger model generally has more capacity to represent and store knowledge. But more capacity doesn't mean the model learns more. The quality of the data it sees matters a lot.

This is also why so much effort in AI today goes into creating high-quality training data. A well-organized trajectory can teach a model much more than a collection of correct answers.

I think the same applies to humans, and I like to call it the *density of experience*.

Living longer doesn't necessarily mean having a richer life. Someone could spend ten years repeating roughly the same year, while someone else could spend three years exploring very different environments, meeting different people, and facing unfamiliar problems.

<figure class="post-figure post-figure--doodle">
<svg viewBox="0 0 660 215" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A doodle of two timelines. The long one, ten years, carries ten identical circles. The short one, three years, carries six different shapes.">
<defs>
<filter id="roughB" x="-5%" y="-5%" width="110%" height="110%"><feTurbulence type="fractalNoise" baseFrequency="0.03" numOctaves="2" seed="16" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="2.2" xChannelSelector="R" yChannelSelector="G"/></filter>
</defs>
<style>.hw{font-family:'Caveat','Cormorant Garamond',cursive;fill:#4e4338}.hw-s{font-family:'Caveat','Cormorant Garamond',cursive;fill:#8a7b6b}</style>
<g filter="url(#roughB)" fill="none" stroke-linecap="round" stroke-linejoin="round">
<!-- ten years -->
<path d="M 60 78 H 600" stroke="#4e4338" stroke-width="1.6"/>
<path d="M 87 68 a 10 10 0 1 0 0.1 0 M 141 68 a 10 10 0 1 0 0.1 0 M 195 68 a 10 10 0 1 0 0.1 0 M 249 68 a 10 10 0 1 0 0.1 0 M 303 68 a 10 10 0 1 0 0.1 0 M 357 68 a 10 10 0 1 0 0.1 0 M 411 68 a 10 10 0 1 0 0.1 0 M 465 68 a 10 10 0 1 0 0.1 0 M 519 68 a 10 10 0 1 0 0.1 0 M 573 68 a 10 10 0 1 0 0.1 0" stroke="#4e4338" stroke-width="1.6" fill="#f3ebe0"/>
<!-- three years -->
<path d="M 60 172 H 228" stroke="#9a7048" stroke-width="1.6"/>
<path d="M 78 163 a 9 9 0 1 0 0.1 0" stroke="#4e4338" stroke-width="1.6" fill="#f3ebe0"/>
<path d="M 105 162 L 115 181 L 95 181 Z" stroke="#6b7a52" stroke-width="1.6" fill="#f3ebe0"/>
<path d="M 123 163 H 141 V 181 H 123 Z" stroke="#9a7048" stroke-width="1.6" fill="#f3ebe0"/>
<path d="M 159 161 L 162 169 L 170 169 L 164 174 L 166 182 L 159 177 L 152 182 L 154 174 L 148 169 L 156 169 Z" stroke="#a8543f" stroke-width="1.6" fill="#f3ebe0"/>
<path d="M 186 161 L 196 172 L 186 183 L 176 172 Z" stroke="#6b7a52" stroke-width="1.6" fill="#f3ebe0"/>
<path d="M 211 181 C 199 172, 203 162, 211 168 C 219 162, 223 172, 211 181 Z" stroke="#a8543f" stroke-width="1.6" fill="#f3ebe0"/>
</g>
<text x="60" y="40" class="hw" font-size="20">ten years</text>
<text x="600" y="40" class="hw-s" font-size="17" text-anchor="end">roughly the same year, ten times</text>
<text x="60" y="138" class="hw" font-size="20" style="fill:#9a7048">three years</text>
<text x="250" y="178" class="hw-s" font-size="17">new places, new people, new problems</text>
</svg>
<figcaption>More years is not always more experience.</figcaption>
</figure>

In learning terms, I think we benefit from both dense signals and diverse, non-redundant ones. Repetition helps us reinforce what we already know, while diversity exposes us to things we couldn't have learned from the environment we are already in.

There is also a difference between reading about something and actually experiencing it. You can read ten books about starting a company. But building one yourself exposes you to far more signals: uncertainty, pressure, failure, human relationships, and the consequences of your own decisions. Many of these signals are hard to write down, let alone quantify.

Language is a lossy compression of experience. Reading is still far better than having no exposure at all, but there are things we can only fully understand by living through them.

## Learning how to think

Where does reasoning come from?

My intuition is that it starts with memorization. We see examples and remember them. Over time we start to recognize patterns, and then we learn to carry those patterns over to new situations.

As children, we memorize multiplication tables. Later, we learn to solve equations. Eventually, we may be able to work on mathematical problems that we have never seen before.

At what point did memorization become reasoning?

<figure class="post-figure post-figure--doodle">
<svg viewBox="0 0 660 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A doodle of a slope rising from left to right with three stops: a memorized multiplication fact, a simple equation, and a problem no one showed us. Two dashed lines ask whether the boundary between memorizing and reasoning is here, or here.">
<defs>
<filter id="roughC" x="-5%" y="-5%" width="110%" height="110%"><feTurbulence type="fractalNoise" baseFrequency="0.03" numOctaves="2" seed="23" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="2.2" xChannelSelector="R" yChannelSelector="G"/></filter>
</defs>
<style>.hw{font-family:'Caveat','Cormorant Garamond',cursive;fill:#4e4338}.hw-s{font-family:'Caveat','Cormorant Garamond',cursive;fill:#8a7b6b}</style>
<g filter="url(#roughC)" fill="none" stroke-linecap="round" stroke-linejoin="round">
<path d="M 60 215 C 220 215, 300 150, 610 95" stroke="#4e4338" stroke-width="1.8"/>
<path d="M 240 152 V 226 M 432 98 V 196" stroke="#a8543f" stroke-width="1.4" stroke-dasharray="5 5"/>
<path d="M 149 202 a 6 6 0 1 0 0.1 0 M 329 155 a 6 6 0 1 0 0.1 0 M 524 106 a 6 6 0 1 0 0.1 0" stroke="#9a7048" stroke-width="1.7" fill="#f3ebe0"/>
</g>
<text x="149" y="186" class="hw" font-size="21" text-anchor="middle">7 × 8 = 56</text>
<text x="149" y="240" class="hw-s" font-size="17" text-anchor="middle">memorize it</text>
<text x="329" y="138" class="hw" font-size="21" text-anchor="middle">2x + 3 = 11</text>
<text x="352" y="192" class="hw-s" font-size="17" text-anchor="middle">reuse a pattern</text>
<text x="612" y="76" class="hw" font-size="21" text-anchor="end">a problem no one showed us</text>
<text x="546" y="146" class="hw-s" font-size="17" text-anchor="middle">reason it out</text>
<text x="240" y="142" class="hw" font-size="18" text-anchor="middle" style="fill:#a8543f">here?</text>
<text x="432" y="216" class="hw" font-size="18" text-anchor="middle" style="fill:#a8543f">or here?</text>
</svg>
<figcaption>It's one slope, and it's hard to say where the line is.</figcaption>
</figure>

I don't think there is a clear boundary between the two. Reasoning may be a higher-order ability that develops as we absorb our past experiences, combine them, and extend them to new cases. I wondered about the same boundary, from the side of memory, in [an earlier post]({% post_url 2026-11-18-how-do-we-learn-to-think-reflections-on-training-ai %}).

A lot of what we are doing in AI post-training today reminds me of this process. When we train a model to reason, to reflect, and to correct itself, we are trying to teach it how to approach a problem, which goes beyond answering any single question.

Perhaps what we call independent thinking is largely the ability to reorganize what we have learned and apply it in ways we were never explicitly taught. And perhaps human creativity works in a similar way.

## Learning what to want

Something I find even more interesting is how humans form their goals.

Most people are not born knowing what they want to do with their lives. Some may have unusually strong interests from a young age, but for many of us, goals develop gradually. Our parents teach us what is important. Schools teach us what success looks like. Society rewards certain behaviors more than others, and the people around us influence what we find desirable.

Eventually, we develop our own preferences, values, and ambitions, and we feel that these are our own choices. But how much of that is really independent of our environment?

Imagine the same person growing up in a completely different family, country, or social environment. Would they still have the same ambitions? Would they even have the same definition of a good life?

In AI, we spend a lot of time designing reward functions to shape a model's behavior. Humans seem to go through something similar, except that our reward signals are much more complex, mostly implicit, and constantly changing. We don't even fully understand our own reward systems.

Of course, humans can make choices that change their environments. But the preferences that guide those choices were themselves shaped by earlier environments. It's a chicken-and-egg problem: our environment shapes us, our actions shape the environments we encounter next, and the process continues throughout our lives.

<figure class="post-figure post-figure--doodle">
<svg viewBox="0 0 660 215" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A doodle of a loop between two bubbles, my environment and what I want. The environment shapes what I want, and what I want picks the next environment. A note in the middle asks which came first.">
<defs>
<filter id="roughD" x="-5%" y="-5%" width="110%" height="110%"><feTurbulence type="fractalNoise" baseFrequency="0.03" numOctaves="2" seed="31" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="2.2" xChannelSelector="R" yChannelSelector="G"/></filter>
</defs>
<style>.hw{font-family:'Caveat','Cormorant Garamond',cursive;fill:#4e4338}.hw-s{font-family:'Caveat','Cormorant Garamond',cursive;fill:#8a7b6b}</style>
<g filter="url(#roughD)" fill="none" stroke-linecap="round" stroke-linejoin="round">
<ellipse cx="165" cy="110" rx="92" ry="29" stroke="#4e4338" stroke-width="1.7" fill="#f3ebe0"/>
<ellipse cx="495" cy="110" rx="80" ry="29" stroke="#4e4338" stroke-width="1.7" fill="#f3ebe0"/>
<path d="M 230 84 C 290 40, 380 40, 432 82" stroke="#9a7048" stroke-width="1.8"/>
<path d="M 418 78.5 L 432 82 L 425.7 69" stroke="#9a7048" stroke-width="1.8"/>
<path d="M 432 138 C 380 180, 290 180, 230 138" stroke="#9a7048" stroke-width="1.8"/>
<path d="M 244 140.5 L 230 138 L 237.3 150.3" stroke="#9a7048" stroke-width="1.8"/>
</g>
<text x="165" y="117" class="hw" font-size="22" text-anchor="middle">my environment</text>
<text x="495" y="117" class="hw" font-size="22" text-anchor="middle">what I want</text>
<text x="331" y="38" class="hw-s" font-size="18" text-anchor="middle">shapes</text>
<text x="331" y="196" class="hw-s" font-size="18" text-anchor="middle">picks the next one</text>
<text x="336" y="116" class="hw" font-size="18" text-anchor="middle" style="fill:#a8543f">which came first?</text>
</svg>
<figcaption>The environment shapes what I want, and what I want picks the next environment.</figcaption>
</figure>

Humans still have agency. But I don't think that agency exists independently of our learning history. What we experience as free will may, at least in part, be something that emerges from this long and complicated learning process.

## From reaction to consciousness

I remember a debate from high school about the difference between humans and animals. One argument was that animals simply react to external stimuli, while humans can think independently. That ability to think was supposed to be what separates us from other animals.

Years later, working on AI has made me revisit that debate.

If a system can learn from examples, accumulate knowledge, generalize to unfamiliar situations, reflect on its mistakes, and adjust its behavior based on feedback, at what point does reaction become thinking? Is it really a different kind of process, or is it a difference in complexity? More and more, I lean towards the latter.

Humans show what an intelligent agent can become when it is placed in a rich, open-ended environment. From birth, we receive a continuous stream of multimodal information. We interact with the world, watch other people, try things and fail, and we build up memories over decades. Compared to that, the environments in which we train most AI models are still quite limited.

I also wonder whether consciousness is something that develops gradually, rather than something a system either has or doesn't have.

<figure class="post-figure post-figure--doodle">
<svg viewBox="0 0 660 205" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A doodle of a light switch with on and off positions on the left, and a slider running from a little to a lot on the right, asking whether consciousness is something a system has or doesn't, or something that grows bit by bit.">
<defs>
<filter id="roughE" x="-5%" y="-5%" width="110%" height="110%"><feTurbulence type="fractalNoise" baseFrequency="0.03" numOctaves="2" seed="42" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="2.2" xChannelSelector="R" yChannelSelector="G"/></filter>
</defs>
<style>.hw{font-family:'Caveat','Cormorant Garamond',cursive;fill:#4e4338}.hw-s{font-family:'Caveat','Cormorant Garamond',cursive;fill:#8a7b6b}</style>
<g filter="url(#roughE)" fill="none" stroke-linecap="round" stroke-linejoin="round">
<!-- switch -->
<path d="M 133 30 H 187 Q 195 30 195 38 V 132 Q 195 140 187 140 H 133 Q 125 140 125 132 V 38 Q 125 30 133 30 Z" stroke="#4e4338" stroke-width="1.7" fill="#f3ebe0"/>
<path d="M 150 58 H 170 V 112 H 150 Z" stroke="#4e4338" stroke-width="1.5"/>
<path d="M 151 59 H 169 V 84 H 151 Z" stroke="#9a7048" stroke-width="1.5" fill="#9a7048"/>
<!-- slider -->
<path d="M 390 85 H 600" stroke="#4e4338" stroke-width="1.7"/>
<path d="M 390 78 V 92 M 432 80 V 90 M 474 80 V 90 M 516 80 V 90 M 558 80 V 90 M 600 78 V 92" stroke="#4e4338" stroke-width="1.4"/>
<path d="M 495 73 a 12 12 0 1 0 0.1 0" stroke="#9a7048" stroke-width="1.8" fill="#f3ebe0"/>
</g>
<text x="207" y="76" class="hw-s" font-size="17">on</text>
<text x="207" y="104" class="hw-s" font-size="17">off</text>
<text x="390" y="118" class="hw-s" font-size="17" text-anchor="middle">a little</text>
<text x="600" y="118" class="hw-s" font-size="17" text-anchor="middle">a lot</text>
<text x="300" y="92" class="hw-s" font-size="19" text-anchor="middle">or</text>
<text x="160" y="176" class="hw" font-size="19" text-anchor="middle">has it, or doesn't</text>
<text x="495" y="176" class="hw" font-size="19" text-anchor="middle" style="fill:#9a7048">grows bit by bit?</text>
</svg>
<figcaption>A switch, or something that turns up slowly?</figcaption>
</figure>

Being able to reason about or describe an experience does not prove that a model actually experiences anything, and we still don't know what gives rise to subjective experience. But I don't see a compelling reason to assume that consciousness must be exclusive to biological systems.

## AI and the human ego

What I find most fascinating about AI is the way it challenges the human ego, and that has very little to do with productivity or automation.

For a long time, humans have tried to define what makes us different from everything else. We have pointed to language, reasoning, creativity, independent thinking, and consciousness. Yet many of the abilities we once considered uniquely human are turning out to be learnable by non-biological systems, at least in some form.

My own belief is that the differences between human and artificial intelligence may ultimately be more quantitative than qualitative: differences in architecture, capacity, memory, learning mechanisms, and, perhaps most importantly, the richness of experience.

Today's AI is not equivalent to a human. I'm just not convinced there is an unbridgeable gap between the two.

Maybe humans are not as special as we once thought. We may be intelligent agents shaped by a very rich environment, with decades of learning and feedback behind us. And in trying to understand how to build intelligence, we may finally be beginning to understand our own.
