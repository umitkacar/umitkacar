<p align="center">
  <picture>
    <source media="(max-width: 650px)" srcset="assets/hero-en-phone.svg">
    <img src="assets/hero-en.svg" width="100%" alt="Ümit Kaçar. A fingerprint between two worlds: Kovan-Z, personal AI, open source, and Mesh-Z, company AI, for business. AI agents that prove what they did.">
  </picture>
</p>

<p align="center">
  <b>English</b> &nbsp;·&nbsp; <a href="README.tr.md">Türkçe</a> &nbsp;·&nbsp;
  <a href="https://scholar.google.com/citations?user=QoXPPocAAAAJ&hl=en">Google Scholar</a> &nbsp;·&nbsp;
  <a href="mailto:kacarumit.phd@gmail.com">E-mail</a>
</p>

# I build AI agents that prove what they did

I'm **Dr. Ümit Kaçar** (Umit Kacar, PhD). For years I worked on one question: **is this really the person?** I looked for the answer in ears, fingerprints and faces. My PhD at Istanbul Technical University was about recognising people by their ears.

Today I ask AI agents the same kind of question: **did you really do it?** Two products come out of that.

| | Kovan-Z | Mesh-Z |
|---|---|---|
| **For** | one person | a company |
| **What it does** | shows all your agents in one place | runs agents as one accountable team |
| **Code** | public, Apache 2.0 | private, commercial |
| **Phone** | iPhone, Android on its way | iPhone and Android |
| **Start** | [Kovan-Z](https://github.com/umitkacar/kovan-z) | [Mesh-Z](https://github.com/umitkacar/mesh-z) |

## Kovan-Z, personal AI

<a href="https://github.com/umitkacar/kovan-z"><img src="assets/kovan-z-en.gif" width="100%" alt="Kovan-Z: one terminal for your coding agents. A hive with its queen, and worker bees between the comb and the flowers."></a>

Claude Code, Codex and three more agents are running in five terminals. One of them has been waiting for your answer for ten minutes. Which one?

Kovan-Z shows them all in one list: who is working, who is done, who needs you. It runs on Ubuntu and macOS, reaches your other computers over SSH, and speaks English and Turkish.

```sh
curl -fsSL https://raw.githubusercontent.com/umitkacar/kovan-z/main/install.sh | sh
```

<p align="center">
  <img src="assets/app-hive-en.png" width="31%" alt="The phone app: one agent needs you, and its question stands there with Allow and Deny">
  <img src="assets/app-answer-en.png" width="31%" alt="The talk with an agent: its latest message, and its question with the whole command">
  <img src="assets/app-terminal-en.png" width="31%" alt="The live terminal of an agent on the phone">
</p>

The phone app, Hive-Z, lets you look into a live terminal and answer an agent with one tap. There is no account and no server in between: the phone talks to your own computer.

<p align="center">
  <a href="https://github.com/umitkacar/kovan-z"><img src="assets/button-kovan-en.svg" height="46" alt="Get Kovan-Z"></a>
  &nbsp;
  <a href="https://github.com/umitkacar/kovan-z-app"><img src="assets/button-phone-en.svg" height="46" alt="The phone app"></a>
</p>

<sub>Kovan-Z is an alpha, version 0.9. The iPhone app is not in the App Store yet; you install it with Xcode.</sub>

## Mesh-Z, company AI

<p>
<a href="https://github.com/umitkacar/mesh-z">
  <picture>
    <source media="(max-width: 650px)" srcset="assets/mesh-z-en-phone.svg">
    <img src="assets/mesh-z-en.svg" width="100%" alt="Mesh-Z: one accountable AI team for your company. Every agent has a name. Every result comes with evidence.">
  </picture>
</a>
</p>

In a company, somebody answers for every piece of work. AI agents should be no exception. In Mesh-Z each agent has a name and a job, and signs what it says. A task closes only with evidence, and never by the agent that did the work.

We have set up company AI at two companies, **CW** and **ROFA**.

Mesh-Z is a commercial product and its code is private. The software runs on the company's own computers, and its phone app connects only to them. The agents are Claude Code and Codex, cloud services of Anthropic and OpenAI.

<p align="center">
  <a href="https://github.com/umitkacar/mesh-z"><img src="assets/button-mesh-en.svg" height="46" alt="Meet Mesh-Z"></a>
  &nbsp;
  <a href="mailto:kacarumit.phd@gmail.com?subject=Mesh-Z"><img src="assets/button-write-en.svg" height="46" alt="Write to me"></a>
</p>

## How work gets verified

<p>
<picture>
  <source media="(max-width: 650px)" srcset="assets/engine-en-phone.svg">
  <img src="assets/engine-en.svg" width="100%" alt="An animated Petri net. A task is running and its test has passed, but the gate to Verified stays closed because the review is missing. When the review has passed too, the gate opens.">
</picture>
</p>

**Multi-agent architecture.** One agent writes, another one checks. The roles are given out before the work begins, and nobody grades their own homework.

**Petri nets.** A circle is a place, a bar is a step, and the tokens show where the work stands. A step can happen only when all of its tokens are there. There is no shortcut to *verified*, because the drawing has none.

**Agent State Engine.** This is the idea as code, a preview in the public Kovan-Z repository. It says what an agent is doing, and it lets a task become *verified* only after a test and a review of that same work. The net has 87 reachable states, and exactly one of them leads to *verified*. A test in the repository walks through them all. The picture shows the core of the net.

[How it works](https://github.com/umitkacar/kovan-z/blob/main/docs/agent-state-v2.md) · [The net, in Rust](https://github.com/umitkacar/kovan-z/blob/main/src/observe/petri.rs)

## Teaching at Istanbul Technical University

<p>
<picture>
  <source media="(max-width: 650px)" srcset="assets/course-en-phone.svg">
  <img src="assets/course-en.svg" width="100%" alt="Istanbul Technical University, autumn 2026. Writing code is not proving it can be trusted. 14 weeks, 2 PhD and 4 master's students.">
</picture>
</p>

I teach the master's course **Biometric Systems** to two PhD and four master's students. In fourteen weeks we go through fingerprint, face, iris, ear and liveness detection, and the term ends with a project.

The students build with AI agents. So multi-agent architecture, Petri nets and the Agent State Engine are part of the course too.

## Results you can look up

| Year | Result | Source |
|---|---|---|
| 2019 | **Top performer overall** in the Unconstrained Ear Recognition Challenge: ScoreNet, among 13 approaches from 12 institutions | [paper](https://arxiv.org/abs/1903.04143) |
| 2023 | **Category win** for our team at LivDet-2023, contactless fingerprints, four-finger systems | [paper](https://arxiv.org/abs/2310.00659) |
| 2019 | ScoreNet, ear recognition by deep cascade score fusion, *IET Biometrics* | [paper](https://doi.org/10.1049/iet-bmt.2018.5065) |
| 2018, 2019 | Telling twins apart by voice and ear | [first](https://arxiv.org/abs/1801.09056), [second](https://arxiv.org/abs/1911.05625) |
| 2013 | Ear recognition on an ARM chip, *IEEE EUROCON* | [paper](https://doi.org/10.1109/EUROCON.2013.6625258) |

## What else I do

- **Biometrics:** face, fingerprint, iris, ear and voice; liveness and deepfake detection; checking identity documents.
- **AI on small devices:** models for phones and microcontrollers, with ONNX Runtime, ncnn, Core ML and STM32.
- **Images:** segmentation, automatic labelling, synthetic data, photo editing.
- **In the field:** crops and weeds, steel defects, driver assistance, camera security.

Also on my GitHub: code for [ear segmentation](https://github.com/umitkacar/biometric-ear-segmentation), and collected resources on [TinyML](https://github.com/umitkacar/awesome-tinyml), [vision models](https://github.com/umitkacar/awesome-vision-models) and [coding interviews](https://github.com/umitkacar/awesome-interview).

**2011** master's at ITU → **2013** ear recognition on a chip → **2019** PhD and the ear challenge → **2023** LivDet → **2026** Kovan-Z, Mesh-Z and the course

## Let's talk

Your own agents in one place? [Get Kovan-Z](https://github.com/umitkacar/kovan-z). It is free. Company AI that can answer for its work? [Write to me](mailto:kacarumit.phd@gmail.com?subject=Mesh-Z).
