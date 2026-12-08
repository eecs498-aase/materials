---
theme: ../theme
title: 'L23: What Your Hackathon 1 Sessions Show'
info: |
  EECS 498 AASE, Lecture 23
  Applied Agentic Software Engineering, UMich Fall 2026
transition: fade
mdc: true
layout: none
class: story
---

# What Your Hackathon 1 Sessions Show

<img class="story-still" src="./assets/slides/card-title-0.png" />

<style>
:global(.story) { background: #fff; }
:global(.story h1) { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; margin: 0; }
:global(.story img.story-still) { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; }
</style>

<!--
Direction: About 1 minute. No clicks.

This is Lecture 23, What Your Hackathon 1 Sessions Show, and it is a look back at the whole course. A few slides first, then most of the hour on the data from Hackathon 1.
-->

---
layout: none
class: story
---

# A software engineering course

<v-switch>
  <template #0><img class="story-still" src="./assets/slides/l23-course-0.png" /></template>
  <template #1><img class="story-still" src="./assets/slides/l23-course-1.png" /></template>
  <template #2><img class="story-still" src="./assets/slides/l23-course-2.png" /></template>
  <template #3><img class="story-still" src="./assets/slides/l23-course-3.png" /></template>
  <template #4><img class="story-still" src="./assets/slides/l23-course-4.png" /></template>
</v-switch>


<!--
Direction: About 3 minutes. 4 clicks.

From the first lecture, this was a software engineering course that happens to use coding agents.

Click. Engineering, not vibe coding. Vibe coding is prompting until something runs and shipping it without understanding it. This course was against that from day one.

Click. Know how the tools work. A harness like Aider builds a request, sends it to a model and acts on the reply, so nothing the tool did should be magic.

Click. Know how the models work. A model sees only its context, returns text the harness interprets, and is limited by a context window and a cost per call.

Click. Apply design, planning and testing. With that understanding, the job is the one engineers have always had: decide what to build, build it in steps you can check, and prove it works.
-->

---
layout: none
class: story
---

# Engineered or vibe coded

<v-switch>
  <template #0><img class="story-still" src="./assets/slides/l23-contrast-0.png" /></template>
  <template #1><img class="story-still" src="./assets/slides/l23-contrast-1.png" /></template>
  <template #2><img class="story-still" src="./assets/slides/l23-contrast-2.png" /></template>
  <template #3><img class="story-still" src="./assets/slides/l23-contrast-3.png" /></template>
  <template #4><img class="story-still" src="./assets/slides/l23-contrast-4.png" /></template>
</v-switch>


<!--
Direction: About 3 minutes. 4 clicks. This is the lens for the sessions page.

Two columns: engineered on the left, vibe coded on the right. Keep them in mind for the rest of the hour.

Click. A design you can defend, against prompt until it runs.

Click. Small steps, each checked, against one giant request.

Click. Tests before trust, against tests last, or never.

Click. Reads every change, against says yes to everything.
-->

---
layout: none
class: story
---

# Explore the sessions yourself

<img class="story-still" src="./assets/slides/l23-link-0.png" />


<!--
Direction: About 50 minutes on the sessions page and lecture.html. Leave this slide up while laptops come out; the page is unlisted, so this slide is the only way to find it. Send the emails partway through (docs/research/hackathon-1/student-reports.md).

Open eecs498-aase.github.io/hackathon-1-sessions on your laptop. It has every session from that night, numbered, with no names. Look through them and decide which look engineered and which look vibe coded, and guess where yours landed. Your own report and number come by email partway through, so you can find your row and compare.
-->

---
layout: none
class: story
---

# What to carry forward

<v-switch>
  <template #0><img class="story-still" src="./assets/slides/l23-carry-0.png" /></template>
  <template #1><img class="story-still" src="./assets/slides/l23-carry-1.png" /></template>
  <template #2><img class="story-still" src="./assets/slides/l23-carry-2.png" /></template>
  <template #3><img class="story-still" src="./assets/slides/l23-carry-3.png" /></template>
</v-switch>


<!--
Direction: About 3 minutes. 3 clicks.

Here is what the class's sessions say to carry into anything you build with an agent.

Click. A design you can defend. One page you could explain line by line, whoever typed it.

Click. Read each change before yes. The median gap between inputs was eleven seconds, which is not enough time to read a diff.

Click. Keep the plan in the file. Most designs never changed once code started, while the planning moved into the chat where a clear or a restart loses it.
-->

---
layout: none
class: story
---

# Hackathon 1 and Hackathon 3

<v-switch>
  <template #0><img class="story-still" src="./assets/slides/l23-compare-0.png" /></template>
  <template #1><img class="story-still" src="./assets/slides/l23-compare-1.png" /></template>
</v-switch>


<!--
Direction: About 3 minutes. 1 click. Add anything decided about Thursday since this deck was written.

When: Hackathon 1 started Thu Sep 24 at 7:00 PM. Hackathon 3 is in class, Thu Dec 10 at 3:00 PM, in this room. Length: Hackathon 1 was 120 minutes, and Thursday is 90 minutes, from 3:00 to 4:30. Now look at design at Hackathon 1's pace. The class took about 45 minutes to commit a design. At the same share of the time, Thursday's design would take 34 minutes, more than a third of the session.

Click. Budget fifteen minutes for the design. That is the share the Hackathon 1 brief planned, twenty minutes out of a hundred and twenty.
-->

---
layout: none
class: story
---

# A plan for 90 minutes

<v-switch>
  <template #0><img class="story-still" src="./assets/slides/l23-plan90-0.png" /></template>
  <template #1><img class="story-still" src="./assets/slides/l23-plan90-1.png" /></template>
  <template #2><img class="story-still" src="./assets/slides/l23-plan90-2.png" /></template>
  <template #3><img class="story-still" src="./assets/slides/l23-plan90-3.png" /></template>
  <template #4><img class="story-still" src="./assets/slides/l23-plan90-4.png" /></template>
</v-switch>


<!--
Direction: About 4 minutes. 4 clicks.

Here is a plan for Thursday built from what we saw today.

Click. Commit a one-page design in fifteen minutes, then start building.

Click. Build one whole path first: one request from input, to model, to result, before a second feature.

Click. Read each change before you say yes.

Click. Test each step, push before 4:30. On Thursday the room closes, so whatever is not pushed at 4:30 does not count.
-->

---
layout: none
class: story
---

# Questions

<img class="story-still" src="./assets/slides/deck-questions-0.png" />


<!--
Direction: The rest of the time is questions.

Questions.
-->

---
layout: none
class: story
---

# Go To Ann Arbor

<img class="story-still" src="./assets/slides/l23-annarbor-0.png" />


<!--
Direction: The last slide. Leave it up as people leave.

One last thing before you go. Go To Ann Arbor lets you explore Ann Arbor in 3D, on foot, by car, by bike or by helicopter. It was made by mrubens on Lamp, an app that builds things like this from a description using ChatGPT or Claude. Try it at lamp.dev/mrubens/go-to-ann-arbor.
-->
