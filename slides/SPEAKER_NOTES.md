# EvidenceLens — 10-minute talk track

Open `slides/index.html` in a browser. Arrow keys / Space to advance, **F** fullscreen, **P** print to PDF.
Budget: **10:00 total**, leaving ~1 min buffer for the live demo switch.

---

### Slide 1 — Title · 0:00–0:40
"Hi, I'm Shubham. My project is EvidenceLens. As AI assistants start telling people they've made a mistake during a physical task, I asked a simple question: how can a person actually *check* that advice, and *push back* when it's wrong? EvidenceLens is a prototype built around that."

### Slide 2 — Problem · 0:40–2:00
"Systems like AiGet and EgoVoice watch a first-person video and decide when to speak. As they move from describing to *correcting* — 'that screw is in the wrong hole' — the person is stuck: hands busy, no view of what the model looked at, no way to argue.
Two things go wrong. They over-trust a confident but wrong diagnosis; or they object and the model just caves — sycophancy. Both are documented in our class readings, which I'll come back to."

### Slide 3 — Background & gap · 2:00–3:30
"Prior work clusters in three areas. Physical-world assistance focuses on *proactive timing* — when and what to say. Trust-and-explanation work shows fluent output isn't truth. And steering work lets humans see and shape model reasoning.
The gap: all of this helps the AI *decide to speak*. None makes a physical-task error diagnosis something you can inspect and contest at the level of one claim. That's my two research questions — RQ1 on evidence inspection, RQ2 on the challenge loop."

### Slide 4 — Approach · 3:30–4:40
"My core idea: the unit of interaction is a single claim tied to a moment in the video. The model must cite frames, the user can open them and dispute one claim, and the model decides again — revise, uphold, or abstain.
Five design goals drive it. The two I'll highlight: DG3, the model is allowed to say 'I can't tell' and give no correction; and DG5, a cutoff hides later footage and speech, so an instructor's later fix can't leak into the diagnosis."

### Slide 5 — System · 4:40–6:00
"Here's the pipeline. Upload a clip; ffmpeg samples 16 timestamped frames; Whisper transcribes the speech; a cutoff drops anything after the decision point. GPT-4.1 returns a structured diagnosis where every claim cites frame IDs. A validator rejects any ID that isn't in that upload. The user inspects, challenges, and a second model call reassesses.
Why a general multimodal model? There's no training data for this task — I needed image-plus-text reasoning with structured output, not a trained detector."

### Slide 6 — Demo 1 · 6:00–7:00  ⟶ SWITCH TO LIVE APP if possible
"Let me show it. [If live: upload the bolts clip, Analyze.] Notice each claim has evidence chips — clicking one seeks the video to that exact frame. That's RQ1: you verify the claim yourself instead of trusting the sentence."

### Slide 7 — Demo 2 · 7:00–8:00
"Now the challenge. [Attach a frame, type an objection, submit.] The model reassesses and shows before/after with its reason and cited frames. Across my clips I got all three outcomes: it *revised* on a HoloAssist clip when I gave a supported objection and recovered an error it had missed; it *upheld* against a wrong objection and explained why; and it *abstained* on an occluded clip."

### Slide 8 — Findings · 8:00–8:50
"Honestly: it mostly held its ground, which is the anti-sycophancy behavior I wanted. But in one run it revised and described a frame that wasn't there — a *valid* citation with a *false* description. That's the key limitation: checking that a frame exists isn't checking that it supports the claim. Outcomes also varied run to run, which matters for trust. No user study, so no claims about real users."

### Slide 9 — Eval & future · 8:50–9:40
"If I evaluated one thing first: plain advice versus advice with evidence links, on labeled HoloAssist errors with some diagnoses deliberately unsupported — do people catch them, and do they click the evidence? I'd test this first because the whole design assumes people open the evidence; if they don't, RQ1 fails regardless of the model.
Future work: a support-check not just an ID-check; requiring new evidence to justify a revision; denser sampling; and eventually live smart-glasses use."

### Slide 10 — Close · 9:40–10:00
"Takeaway: contestable AI advice needs two things together — interfaces that send people to the evidence, and checks that hold the model to what the evidence shows. Contributions are the claim-level inspect-and-contest interaction, a working prototype with a leakage guard and validation, and an honest walkthrough that surfaces a real failure. Thank you — happy to take questions."

---

## Timing cheat-sheet
| Section | Slides | Time |
|---|---|---|
| Intro + motivation | 1–2 | 2:00 |
| Background + gap + RQs | 3 | 1:30 |
| Approach + system | 4–5 | 2:30 |
| Live demo | 6–7 | 2:00 |
| Findings | 8 | 0:50 |
| Eval + future | 9 | 0:50 |
| Close + Q&A hook | 10 | 0:20 |

## If the live demo risks failing
- Keep the app pre-loaded with the bolts clip already analyzed in another tab.
- Slides 6–7 already contain screenshots, so you can present them as-is and narrate.
- Back up: the revise result on `holo_dslr_audio.mp4` is the most reliable; have it ready.
- **Close the `.env` file / API key before screen sharing.**

## Likely questions (prep)
- *Isn't this just XAI?* No — XAI explains; here the user can **act on and overturn** the claim, and the model must defend or withdraw it.
- *Why not auto-verify the citation?* That's exactly the proposed support-check; I deliberately don't claim the system does it.
- *How is it different from EgoVoice/AiGet?* They decide when/what to say; I handle the post-diagnosis contest. (Say "to my knowledge" — I note in the paper this needs a method-level comparison.)
- *Non-determinism?* Real limitation; future work re-runs the challenge and flags disagreement.
