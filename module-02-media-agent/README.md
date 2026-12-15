# Module 2: An AI agent that rents its own GPU, and a judge that checks its pictures

Homework 2 of **Production AI Agents for Generative Media** (DataTalks.Club × Nebius, 2026).

**In one sentence:** I built an AI agent that turns a GPU on, makes pictures, and turns it off again,
so I only pay while it works. Then I added a second AI, a "judge", that checks each picture
against a checklist before an expensive video is allowed.

---

## 🧰 What I used

| Part | What | Plain-English role |
|---|---|---|
| **GPU** | NVIDIA **H100**, *spot* (preemptible) pricing, on **Nebius AI Cloud Serverless**, region `eu-north1` | The very fast, very expensive "oven" that draws the pictures. Billed per second |
| **Image model** | **Sana 1.6B** (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`) | The model on the GPU that turns a text prompt into a picture |
| **LLM (the agent's brain)** | **GLM-5.3-Flash** (`zai-org/GLM-5.3-Flash`) on **Nebius Token Factory**, with 2 fallback models if it's busy | Reads the idea, writes image prompts, decides which tool to call. Billed per token (per word piece) |
| **LLM (the judge)** | The same **GLM-5.3-Flash**, *pinned* (no fallback) | Looks at one picture and answers PASS or RETRY |
| **Agent framework** | **PydanticAI** | Python library that connects the LLM to my tools |
| **GPU library** | `nebius-serverless` | Lets Python create, stop and delete GPUs |
| **Storage** | Nebius **Object Storage** bucket (S3-compatible) | A cloud folder where the GPU Job saves its pictures |
| **Laptop setup** | Windows 10 + **WSL (Ubuntu)**, Jupyter, `uv` | The Nebius CLI only runs on Linux/macOS, so I used Linux inside Windows |

---

## Part 1: The agent rents its own GPU (`03-gpu-tools.ipynb`)

**The idea I used:** *Leo's birthday card. A red bicycle with a big bow on its handlebars, on a sunny lawn,
balloons tied to a fence, children's-book style. No people, no faces, no text, no logos.*

### A. Endpoint: turn on, draw one picture, turn off
The agent pressed 3 buttons (**tool calls**):
`start_endpoint` → `generate_image` → `stop_endpoint`

- Getting the GPU ready took about **4 minutes** (find a machine → boot → download the software → load the model).
- Drawing the picture took **a few seconds**.
- Cost: about **$0.16 for one picture**. Almost all of it was the warm-up.

### B. Job: draw several pictures in one go
A **Job** is a GPU that does one task and **stops by itself**.
- I told the agent to write **6** prompts, but my code allows **at most 4** per Job.
- The code refused the first try (no GPU started, $0). The agent sent 4 prompts, and **one Job made 4 pictures**.
- The Job ran **206 seconds** → $0.1185 in total → **about $0.03 per picture** (H100 spot at $2.07/hour).

👉 Same warm-up cost, shared by 4 pictures = about **5× cheaper per picture** than the Endpoint.

### What the pictures showed
Only **1 of 4** pictures put the bow on the handlebars. The others put it on the balloons or the fence,
and one had gibberish letters in a corner. Nobody checked them automatically, which is why Part 2 exists.

---

## Part 2: A judge checks pictures before a video (`04-judge-loop.ipynb`)

A video costs about **20 minutes of H100**, so a bad picture must be stopped *before* the video.
In this part, the picture and video tools were **replayed** (recorded results, no GPU).
The agent and the judge were real LLM calls.

**The checklist (brief):**
- ✅ Must show: a telescope, snow, a starry night sky
- ❌ Must not show: people or faces, readable text or letters, logos

**Test pictures with known answers:** one good picture, one with a girl in it, and one with a tiny signature in a corner.

| Test | What I did | Result |
|---|---|---|
| Shorter checklist | Removed "no text" and "no logos" | **2 of 3 passed**: the picture with the signature slipped through |
| Consistency | Asked the judge 5× about each picture (15 answers) | **15 / 15** matched the right answer |
| Only one try | `Card(max_batches=1)` | **2 reviews**, both RETRY → **no video was made** |

In the last test the agent asked for a second batch, but the code said no. It then explained
why there was no video. That is the safety rule working, not an error.

---

## 📊 My homework answers
| Q | Answer |
|---|---|
| Q1: tool calls with an Endpoint | 3 |
| Q2: pictures from the Job | 4 |
| Q3: cost per picture | $0.03 |
| Q4: PASS with the shorter checklist | 2 |
| Q5: matching verdicts out of 15 | 15 |
| Q6: reviews with one batch | 2 (no video) |

---

## 💡 What I learned
1. **Most GPU money goes to warm-up, not to the work.** Batching many pictures in one Job shares that cost.
2. **A prompt is a request; code is a rule.** Limits that protect money (max 4 pictures, no video without PASS,
   always turn the GPU off) must live in code, because the AI can ignore instructions.
3. **A judge only checks what you tell it to check.** Remove a rule, and bad pictures pass.
4. **Test a judge before trusting it**, on pictures where you already know the answer.

---

## 📖 Jargon, explained simply
| Word | Meaning |
|---|---|
| **Agent** | An AI (LLM) that can press buttons (tools) to get things done |
| **Tool / tool call** | A Python function the agent may use / one use of it |
| **LLM** | Large Language Model: the "brain" that reads and writes text |
| **Token** | A small piece of a word. LLM services charge per token |
| **GPU** | A chip that does the heavy maths for image and video models |
| **Endpoint** | A GPU that stays on and waits for requests. It bills until someone stops it |
| **Job** | A GPU that runs one task and stops by itself |
| **Spot / preemptible** | Cheaper GPU that the cloud can take back at any time |
| **Cold start / warm-up** | Time to get a GPU ready: boot, download the software, load the model |
| **Amortization** | Spreading a fixed cost (warm-up) over many items, so each one is cheaper |
| **Bucket** | A cloud folder for files |
| **Brief** | The checklist: what a picture must and must not show |
| **Judge** | A second AI that checks a picture against the brief and answers PASS or RETRY |
| **False acceptance** | The judge passes a bad picture (expensive: a wasted video) |
| **Gate** | Plain code that blocks the video unless the picture got PASS |
| **`ModelRetry`** | The code telling the agent "that's not allowed, try again" |
| **`try / finally`** | Python for "no matter what happens, run this cleanup" |
| **Replay** | Fake tools that return recorded results, so no GPU is used |

---

## 🧹 Safety and cost
- Every Endpoint was stopped and deleted, and the Job ended by itself (checked with `nebius ai endpoint list` / `nebius ai job list`).
- Total spend for this module: well under **$1** of GPU, plus a few cents of LLM tokens.
- No passwords or API keys are in this repo (`.env` is never uploaded).
