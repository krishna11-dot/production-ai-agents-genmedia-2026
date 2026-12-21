# Module 3: Factory Scale Challenge (Homework 3)

**In one sentence:** I made **200 personalised pictures** (one per child) on a cheap
cloud GPU, **stopped one worker on purpose**, let a **replacement finish only the missing
pictures**, **proved nothing was drawn twice**, had an **AI judge** check every picture,
and reported the **time, cost and quality**.

Course: *Production AI Agents for Generative Media* (DataTalks.Club × Nebius), 2026.

---

## The results at a glance

| What | Result |
|---|---|
| Pictures made | **200 / 200** (every child got a picture) |
| Pictures the judge accepted (PASS) | **113 / 200 (56%)** |
| Time, first Job → final result | **96.2 minutes** |
| GPU Jobs running at the same time | **1** (one after another) |
| Estimated cost (GPU + judge) | **$0.90** |
| Cost per accepted picture | **≈ $0.008** (less than 1 cent) |
| Pictures drawn twice after the interruption | **0** |

---

## The idea: "Monsoon Veranda Stories" 🌧️🏡

Every picture follows one **template**: *a happy child joyfully using their new gift on a cozy
Kerala-style wooden veranda, gentle monsoon rain, coconut palms, soft watercolor style.*
Only the **child** and the **gift** change from order to order.

> **Template** = one design. **Personalisation** = filling it in for each order
> (like one birthday-card design with a different name and present on each card).

---

## What I used

| Part | What | Simple meaning |
|---|---|---|
| **GPU** | NVIDIA **H100**, **Spot** price, Nebius **Serverless Jobs**, region eu-north1 | A very fast rented "oven" that draws the pictures. **Spot** = much cheaper, but Nebius can take it back at any time |
| **Image model** | **Sana**, inside the course **container** `santa-worker:v0.1.0` | The program that turns a text prompt into a picture. The **container** is a ready-packed box with everything it needs |
| **Judge** | **Gemma 3 27B** on Nebius **Token Factory** | A second AI that looks at each picture and says **PASS** or **RETRY** |
| **Storage** | A Nebius **bucket** (Object Storage) | A cloud folder where every picture is saved, so it survives after the GPU switches off |
| **Laptop** | Windows 10 + **WSL (Ubuntu)** + JupyterLab | The Nebius command-line tool only runs on Linux, so I used Linux inside Windows |

> **Job** = a GPU that does one task and **switches itself off** when finished, so billing stops by itself.

---

## What I did, stage by stage

### Stage 1: Prepare the 200 orders (free)
- The course gave a list of 200 children with only **id, name, age, wishlist**.
- The worker also needs **wish**, **greeting** and **prompt**, so I wrote them for every child from my template.
- **Only the first gift:** Kate wished for "microphone, music player, riding boots, Lego set" → I used **"microphone"**.
  One clear object is easier to draw *and* to judge.
- **Age word:** 1–3 → toddler, 4–12 → child, 13–18 → teenager.
- **Checked the rows before paying** (*input validation*): 200 rows, 200 unique IDs, nothing empty,
  accepted by the course's `load_kids`.

### Stage 2: Set limits before starting (free)
I decided three "stop" rules (*run limits / guardrails*) **before** renting any GPU:

| Limit | My value | Why |
|---|---|---|
| 💰 Budget | $4 | The plan was estimated at about $1 |
| ⏰ Deadline | 180 min | One GPU, trays one after another |
| ⭐ Minimum pass rate | 50% | In the lesson, the judge passed only 48% even on simple scenes, so a 70% floor would stop too early |

### Stage 3: Split the work (free)
**8 trays of 25 orders**, no child in two trays (*disjoint shards*). With one GPU slot, the trays ran **one at a time**.

### Stage 4: A small test first (about $0.09, not counted in the homework)
I drew just **3 pictures** to check the idea before paying for 200:

| Child | Verdict | What the picture showed |
|---|---|---|
| Emma, telescope | ✅ PASS | A child looking through a brass telescope on a rainy veranda |
| Paul, telescope | ✅ PASS | Almost the same picture as Emma's (same seed + nearly the same prompt) |
| Henry, guitar | 🔁 RETRY | A happy toddler with a guitar, but a **fake artist signature** in the corner. The judge caught it |

### Stage 5: The planned interruption (the heart of the homework) 🔌
1. Tray 1's worker got 25 orders and **paused after 5 pictures**.
2. I **cancelled** it, pretending Nebius had taken the Spot GPU back.
3. I saved the 5 finished pictures' IDs **and their fingerprints**.
4. A **replacement** Job got **only the 20 missing orders** (k06–k25).
5. **Proof:**
   - The replacement's own log listed the 20 IDs it drew → **0 of them** were among the first 5 → **0 redraws**.
   - The first 5 pictures' fingerprints were **identical** before and after → **nobody touched them**.

> **Fingerprint (SHA-256 hash)** = a short code made from a file's bytes. Change one pixel and the code changes.

### Stage 6: A *real* Spot failure (not planned!) 🚑
Tray 2's Job **failed during startup** and made 0 pictures. My notebook noticed and sent **the same 25 orders
to a recovery Job**, which finished them all. Its failed attempt still counts in the cost.

### Stage 7: The judge checked every picture 👩‍⚖️
Each picture was compared with a checklist (*brief*):
**Must show:** a child using this gift · **Must not show:** lettering or logos.

| After tray | PASS so far |
|---|---|
| 1 | 13 / 25 |
| 2 | 26 / 50 |
| 4 | 54 / 100 |
| 6 | 85 / 150 |
| 8 | **113 / 200** |

The pass rate stayed above my 50% floor the whole time, so the run finished normally (`queue_completed`).

### Stage 8: Measure and report
- **Time:** from the first Job's creation to the final summary, waits included → **96.2 min**.
- **Cost:** for **every** Job (the cancelled one, the replacement, the failed one and the recovery included):
  `(finished − created) seconds ÷ 3600 × Spot price`, plus the judge's fees → **$0.90**.
- Everything is in **`summary.json`**.

---

## Problems I hit, and how I fixed them 🔧

| # | What went wrong | What it meant | Fix |
|---|---|---|---|
| 1 | The Nebius CLI installer said **"MINGW64 os is not supported"** | The tool doesn't run on Windows (or Git Bash) | Installed **WSL (Ubuntu)** and ran everything there |
| 2 | The CLI asked me to **log in again** | The login had expired | Logged in again in the browser |
| 3 | The judge check gave **401 Unauthorized** | My Token Factory key had been revoked | Created a new key and put it in the `.env` file |
| 4 | The judge gave **400: "Conversation roles must alternate user/assistant…"** | Gemma on Token Factory refuses a **system** message, and the course judge sends its rules as one | Sent the judge's rules **inside the user message** instead (one message, no system role) |
| 5 | Tray 2's Job **FAILED** during startup | A real Spot problem | The notebook sent tray 2's 25 orders to a **recovery Job** |
| 6 | Then the notebook crashed: **"No finish time is available for Job g2"** | A Job that fails during startup has no "finished at" time, so my cost helper couldn't time it | Used the end time of the Job's last **operation** instead (the same trick the course's cost code uses) |
| 7 | The real bill looked **higher than my estimate** | The price page said Spot H100 "**from** $0.79/h"; my Jobs paid the *current* Spot price, which was higher | Kept **$0.90** as the estimate the question asks for, and noted the difference below |

**About the cost:** my account balance dropped by about **$2.60** for the whole evening
(including the $0.09 test), so the actual Spot price was roughly **$2/hour**, not $0.79.
**Lesson:** a "from" price is the **minimum**, not a promise.

---

## What I learned 💡

1. **Getting ready costs more than drawing.** Each tray drew 25 pictures in about 3 minutes,
   but each Job lived 6–9 minutes because of startup and model loading. Bigger trays share that warm-up.
2. **Proving a clean resume needs two checks:** no ID on both lists (0 redraws) **and** unchanged fingerprints.
3. **Spot really does fail**, and "send only the missing IDs to a new Job" is a simple, reliable fix.
4. **Same prompt + fixed seed = same picture.** Two kids with identical prompts got identical pictures and
   verdicts, and Henry's guitar got the *same* RETRY in the test and in the real run.
5. **Image models are bad at "no".** The prompt said "no text, no logos", yet Sana sometimes added a fake
   signature. The judge caught it.
6. **The prompt and the judge must ask for the same thing.** I judged only the gift I asked Sana to draw;
   judging all four of Kate's gifts would fail a correct picture.
7. **Check quality early.** The small test cost $0.09 and confirmed the idea before I paid for 200 pictures.

---

## Words used in this project (glossary) 📖

| Word | Simple meaning |
|---|---|
| **Batch** | Many orders done together |
| **Job** | A cloud GPU task that stops by itself when done |
| **Spot / preemptible** | Cheap GPU that the cloud can take back at any time |
| **Preemption** | The cloud taking your Spot GPU back |
| **Container** | A ready-packed box with a program and everything it needs |
| **Bucket** | A cloud folder for files |
| **Shard / tray** | The part of the list one worker owns |
| **Resume** | Finish the work after an interruption, without redoing finished items |
| **Fingerprint (SHA-256)** | A short code that changes if a file changes |
| **Warm-up / cold start** | Time to get a GPU ready: find a machine, download the container, load the model |
| **Judge** | An AI that checks each picture against a checklist |
| **Brief** | The checklist: what a picture must and must not show |
| **PASS / RETRY** | Judge says "good to send" / "make it again" |
| **Pass rate** | PASS ÷ pictures reviewed |
| **Cost per PASS** | Total money ÷ accepted pictures |
| **Guardrail / run limit** | A rule that stops the run early (budget, deadline, pass rate) |
| **Seed** | The random starting point of an image model; the same seed gives repeatable pictures |

---

## Files in this folder

| File | What it is |
|---|---|
| `homework3.ipynb` | The whole run, step by step, with all outputs |
| `summary.json` | The homework summary for all attempts |

No passwords, API keys or tokens are included (the `.env` file is never uploaded).
