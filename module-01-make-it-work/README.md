# Module 1: Make it work. Kuttan's Day (GPU media worker)

DataTalks.Club, Production AI Agents for Generative Media (2026).

I generated **10 watercolor storybook images** of one baby elephant, Kuttan,
through a day in Kerala, in **one run** on a rented cloud GPU. I measured the
run and projected the cost per image.

## Setup

| | |
|---|---|
| Model | Sana 1.6B (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`) |
| Modality | Image, 512x512 |
| How I ran it | Nebius Serverless AI **Endpoint**, called from my laptop |
| GPU | NVIDIA L40S, preemptible (spot) |
| Seed | 7 for all 10 images |
| Notebook | `nb-first-generation-local.ipynb` (from the course repo, cells 2 and 4 edited) |

## Idea
Test whether one character description plus a fixed seed keeps the **same
character** across 10 different scenes: sunrise, lotus pond, boat, tea hills,
kingfisher, monsoon rain, lantern festival, banyan tree, beach, moon.

## Results

| | |
|---|---|
| Generation times (s) | 3.12, 3.22, 3.15, 3.27, 3.28, 3.00, 3.16, 3.20, 3.47, 3.46 |
| **Median per image** | **3.21 s** |
| Price used | about $0.81/hour (cost estimate on the Endpoint form) |
| Cost per image, `c` | 3.21 s x $0.000225/s = about $0.00072 |
| Fixed cost per run, `F` | about 180 s startup + load = about $0.041 |
| **Projected cost per image at N = 1000** | `F/N + c` = **about $0.00076** |

The times are measured **on my laptop in India, network included**. The GPU in
Finland (eu-north1) did the work, so a good share of each 3.2 s is the round
trip. The course author measured about 1.2 s.

**Startup caveat:** I estimated startup from the console (Create at about 21:08,
status Running at about 21:11). The model was already loaded when my wait cell
ran, so it reported only 0.6 s. The exact model-load time is not measured.

## Self-hosting vs a per-call API
fal sells the same model at $0.001 per megapixel. A 512x512 image is 0.26 MP,
so about **$0.00026 per image**. That is below my cost `c` of about $0.00072, so
the breakeven is **never (0)**. A small, fast model is cheaper to call than to
host. Self-hosting pays off for big, slow models or very high volume.

## What I observed about consistency
- **Kept:** grey baby elephant, big pink ears, watercolor style.
- **Drifted:** face (eyes open or closed), body shape, red cord that became a
  scarf or hat, and the bell (sometimes floating or hanging from a tree).
- **Lost:** the white lotus "behind his ear" **leaked into the backgrounds**.
- **Text:** the model wrote "Kuttan" in the corners despite "no text".

A prompt plus a seed **describes** a character. It does not **lock** one.

## Files
- `nb-first-generation-local.ipynb`: the notebook I ran
- `metrics.json`: model, seed, GPU, the 10 latencies, wait time
- `asset-000.png` to `asset-009.png`: the 10 images

## Clean-up
The Endpoint was stopped after the run. No token or `.env` file is in this repo.
