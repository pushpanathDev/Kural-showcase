<h1 align="center">Kural (குரல்)</h1>

<p align="center"><b>உங்கள் குரல். உங்கள் ஊர். உங்கள் குறள்.</b><br><i>Your voice. Your village. Your right.</i></p>

<p align="center"><a href="https://kural.pushpanath.dev"><b>kural.pushpanath.dev</b></a> &nbsp;·&nbsp; a live pilot for Thiruvallur district, Tamil Nadu</p>



---

> **"thanni varala 4 days achu"**
>
> No water for four days. Type it just like that, drop a pin, and Kural does the rest.

Most of us know the feeling. A streetlight stays dead for a month. You complain, and then nothing. No answer, no ticket, no idea who even handles it.

Kural fixes the silence. Say it in **Tamil, Tanglish or English**. It reaches the **right office**. You **watch every step**. And if nobody moves it, **it moves up**, all the way to the District Collector.

<p align="center">
  <img src="assets/readme/home.png" alt="Kural home page with the living map and live numbers" width="640"><br>
  <sub>The home page: a living map of Tamil Nadu, with real numbers.</sub>
</p>

---

## Kural in numbers

<div align="center">

| **3** | **393 MB** | **₹0** | **0.983** |
|:---:|:---:|:---:|:---:|
| small models | peak memory, on a 512 MB server | monthly hosting cost | Tamil to Tanglish matching score |

</div>

<div align="center">

| **0.861** | **0.825** | **5 min** | **3** |
|:---:|:---:|:---:|:---:|
| text model, category score | photo model score | how often the free server is woken | languages, one form |

</div>

---

## How it started

The idea came first: a way to report a local problem and actually see what happens to it.

Then came the project. With teammates at Vellore Institute of Technology, I built a first version. Then came the paper, presented at my first IEEE conference, ICIITCEE: [*AI-Driven Query Management and Issue Resolution System for Smart Villages*](https://ieeexplore.ieee.org/document/11394120).

In the Q&A, someone asked why we used small models instead of generative AI. I wrote about that moment [on Medium](https://medium.com/@pushpanathmr/the-question-that-stuck-with-me-after-my-first-ieee-conference-why-not-use-generative-ai-cb7ad59ea8bf). My answer shaped everything here:

> **Build what actually works where it will be used.**

Kural is that idea, rebuilt from scratch as a live service, with models small enough to run on a free server.

---

## See it

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/readme/report.png" alt="Report form with Tanglish text, photo and map pin" width="100%"><br><sub><b>Report.</b> Words, a photo and a map pin.</sub></td>
    <td width="50%" valign="top"><img src="assets/readme/complaint.png" alt="Complaint page with progress and history" width="100%"><br><sub><b>Follow it.</b> Every step, in order.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/readme/queue.png" alt="Officer queue with filters and overdue badges" width="100%"><br><sub><b>Officer queue.</b> What needs action now.</sub></td>
    <td width="50%" valign="top"><img src="assets/readme/queue-map.png" alt="The officer queue shown on a map" width="100%"><br><sub><b>Queue map.</b> The same queue, on a map.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/readme/stats.png" alt="Officer stats with status and category charts" width="100%"><br><sub><b>Officer stats.</b> Fix times and open work.</sub></td>
    <td width="50%" valign="top"><img src="assets/readme/admin.png" alt="District overview with the taluk map" width="100%"><br><sub><b>Admin.</b> The district at a glance.</sub></td>
  </tr>
</table>

_The screenshots use demo data._

---

## A complaint's journey

![How a complaint travels: you report, models suggest, duplicate check, routing and fixing, you decide, with an escalation ladder if nobody acts](assets/readme/complaint-flow.png)

**You report. Kural routes. An officer fixes. You decide.** Miss the fix time and the complaint climbs: office head, then supervisor, then the District Collector.

The models only suggest, and **nothing is ever rejected automatically**. You check the suggestion before sending, and officers can correct it.

---

## The three small models

Small on purpose, and tested on data they never saw. Here is what each one does, how it scored, and where it still stumbles.

### The reader

**Understands what you wrote.** It suggests a category, whether it's a complaint, an emergency or a question, and how urgent it is.

<div align="center">

| Category | Type | Severity |
|:---:|:---:|:---:|
| **0.861** | **0.882** | **0.723** |

</div>

_Weak spot: severity, and Tanglish is harder than English._

### The looker

**Checks the photo.** Road, electricity, garbage, water, or nothing wrong. The photo only supports the text. If they disagree, the officer gets a flag.

<div align="center">

| Overall | Water | Roads | No problem |
|:---:|:---:|:---:|:---:|
| **0.825** | **0.974** | **0.901** | **0.565** |

</div>

_Weak spot: a clean bin can look like a garbage problem._

### The matcher

**Spots duplicates.** If a neighbour already reported the same thing, you can add your voice to theirs instead of opening a second ticket.

<div align="center">

| Tamil to Tanglish | Tanglish to English | Duplicate pairs |
|:---:|:---:|:---:|
| **0.983** | **0.948** | **0.777** |

</div>

_Weak spot: two differently worded "no water" reports once slipped past it. A miss costs an extra ticket, never a lost complaint._

**The trick behind all three:** no PyTorch on the server. The text model shrank from **448.5 MB to 112.7 MB**, and the photo model is just **15.3 MB**.

_All scores are on a locked test set. The text data had to be generated, because no public set of Tamil and Tanglish village complaints exists. My own code set the labels before a word was written._

---

## Built with

Next.js · React · Tailwind · FastAPI · PostgreSQL with PostGIS and pgvector · Supabase · ONNX Runtime · Vercel · Render

---

## Source code

The source lives in a private repository. This page is the showcase: what Kural does, how it is built, and what I learned. If you'd like a walkthrough of the code, the models or the deployment, get in touch.

## Credits

- District boundaries: [geoBoundaries](https://www.geoboundaries.org), ODbL.
- Local bodies, wards and taluks: [Local Government Directory (LGD)](https://lgdirectory.gov.in).
- Taluk town locations: © OpenStreetMap contributors, ODbL.
- Photo model training data: the Urban Issues dataset, QR4Change, the Stagnant Water dataset (Mendeley), the Chennai Street-Light dataset, Intel Image Classification and Natural Images.
- My ICIITCEE paper: [AI-Driven Query Management and Issue Resolution System for Smart Villages](https://ieeexplore.ieee.org/document/11394120) (IEEE Xplore).

---
<h3 align="center">Designed · Developed · Trained · Deployed · Debugged </h3>
<p align="center">
<b> by one and only me.</b><br>
<br>
Also the UI, the models, the servers, the 1 a.m. bug fixes and the tea.<br>
<i>Special thanks to: me. Cast: one laptop and a very patient free server.</i>
</p>
<!-- <br> -->

> ### Please note
> **Kural is an independent pilot. It is not an official Government of Tamil Nadu service.**