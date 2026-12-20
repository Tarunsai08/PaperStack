---
id: paper-segment-anything
kind: paper
subject: ml
slug: segment-anything
title: What If You Could Point at Anything and Cut It Out?
subtitle: How Meta's Segment Anything Model turned image segmentation into a promptable foundation task
track: deep-learning
track_order: 20
prerequisites:
- paper-vit
difficulty: intermediate
read_minutes: 12
topics:
- computer-vision
- segmentation
- transformers
- foundation-models
paper_title: Segment Anything
authors:
- Alexander Kirillov
- Eric Mintun
- Nikhila Ravi
- Hanzi Mao
- Chloe Rolland
- Laura Gustafson
- Tete Xiao
- Spencer Whitehead
- Alexander C. Berg
- Wan-Yen Lo
- Piotr Dollár
- Ross Girshick
year: 2023
venue: ICCV
paper_url: https://arxiv.org/abs/2304.02643
glossary:
- term: Promptable Segmentation
  definition: The task of returning an accurate binary mask identifying an object when given a prompt such as a point, box, rough mask, or text.
- term: Amortized Real-time
  definition: Running an expensive calculation once so subsequent user queries run almost instantaneously, costing roughly 50 milliseconds each.
- term: Ambiguity-Aware Prediction
  definition: Designing a model to output multiple valid interpretations of an unclear prompt rather than blending them into an unusable average.
- term: SA-1B
  definition: Segment Anything 1-Billion, a dataset containing 11 million licensed images and 1.1 billion automatically generated masks.
- term: Data Engine
  definition: A multi-stage training pipeline where model predictions assist human annotators, who in turn provide data to train a stronger model.
quiz:
- q: Why did SAM decouple the image encoder from the mask decoder?
  options:
  - Vision Transformers cannot process coordinates and pixels together
  - To run the heavy image encoder once and run prompt queries in 50 milliseconds inside a browser
  - To prevent the network from memorizing specific training labels
  - Because joint training causes gradient explosions on high-resolution images
  answer: 1
  explain: 'Separating the components allows amortized real-time inference: the heavy ViT runs once per image, while the lightweight mask decoder processes user clicks on CPU in roughly 50 ms.'
- q: How does SAM train on ambiguous prompts like a single point on a shirt?
  options:
  - It averages the loss across all three heads against the target mask
  - It forces human annotators to label subparts, parts, and wholes for every point
  - It computes loss across three candidate masks and backpropagates only the minimum loss
  - It discards single-point prompts during training
  answer: 2
  explain: SAM predicts three candidate masks for ambiguous prompts and backpropagates only the minimum loss, allowing each output head to specialize in whole, part, or subpart masks.
- q: What was the status of free-form text prompting in the original SAM paper?
  options:
  - It was a mature feature that outperformed dedicated text-grounding systems
  - It was an exploratory proof-of-concept using CLIP embeddings and remained less reliable than point or box prompts
  - It was never implemented or evaluated
  - It was restricted exclusively to reading text characters inside road signs
  answer: 1
  explain: Text prompting was an exploratory proof-of-concept aligning CLIP embeddings with SAM, but the authors noted it was brittle compared to geometric prompts.
cover_seed: segment-anything
generated_by: gemini-gemini-flash-latest
generated_at: '2026-12-20'
importance_score: 0.95
---

## The hook

For decades, teaching a computer to outline an object required training a separate deep network for every specific target, from lung nodules to road signs. If an object category was not in your training labels, your system acted as if it did not exist.

In 2023, Alexander Kirillov and a team of researchers at Meta asked a radical question. What would it take to build a single vision model that can cut out any object in any image, responding to a user's click in the blink of an eye?

:::analogy
Think of SAM as a **magic pair of scissors**. Instead of needing a different pair of scissors for cotton, leather, paper, and silk, you hand this single tool any fabric in the world. You simply tap your finger against a thread, and the magic scissors immediately snip out the entire patch of interest.
:::

## Before you start

You should understand how images turn into sequences of patch vectors using a [Vision Transformer](article:paper-vit). Familiarity with multi-modal embeddings like [CLIP](article:paper-clip) will help when examining how SAM processes text queries.

## The world before this paper

Image segmentation has always been one of computer vision's most tedious challenges. Unlike image classification, which assigns one label to an entire picture, or bounding box detection, which draws a rough rectangle, segmentation requires deciding whether every individual pixel belongs to an object.

Historically, the field split segmentation into isolated camps:
- **Semantic segmentation** grouped pixels into static categories like road, sky, or building.
- **Instance segmentation** separated distinct object instances, such as Car 1 versus Car 2.
- **Interactive segmentation** let human users click foreground and background points to slowly carve out a boundary.

Every camp relied on fixed datasets. Annotating masks for these datasets was agonizingly slow. Drawing a pixel-accurate boundary around an irregular object took human annotators anywhere from 30 to 90 seconds per shape. Because annotation was so expensive, the largest public datasets topped out at a few million masks across tens of thousands of images.

```mermaid
flowchart LR
  A[Raw Image] --> B[Fixed-Class Network]
  B --> C[Closed-set Masks]
  B -.->|Unseen Category| D[Total Failure]
```

Models trained on these sets struggled outside their comfort zone. If an autonomous driving model met an unlabelled construction barrel or an unusual animal on the road, it lacked the vocabulary to segment it.

:::history
Large language models solved generalization by abandoning fixed classification targets. Instead of training separate models for sentiment, translation, and summarization, researchers trained a single foundation network on next-token prediction across web-scale text. Kirillov and his collaborators asked: could visual segmentation have its own foundation model driven by general prompts?
:::

## The big idea

Instead of predicting predefined object classes, SAM reframes segmentation as **[[Promptable Segmentation]]**. 

The task is simple: given an image and any spatial prompt indicating a target, return a valid mask. The prompt can be a single foreground point, a collection of positive and negative points, a bounding box, a rough freehand mask, or even a text query.

Here is the central puzzle. A high-resolution Vision Transformer takes hundreds of milliseconds on a beefy datacenter GPU to process one image. How could an interactive web tool respond to every user click instantly on a laptop CPU without choking? We will see the architectural split that makes this possible in a moment.

:::insight
Decouple heavy visual perception from lightweight prompt decoding. Scan the image once into a rich spatial representation, then let an ultra-light decoder evaluate user prompts on the fly.
:::

This shift turns segmentation from a closed-set classification problem into an open-ended interactive skill.

```mermaid
flowchart TD
  Img[Input Image] --> HeavyEnc[Heavy ViT Image Encoder]
  HeavyEnc --> ImgEmb[Image Embedding 64x64]
  Prompt[Point Box or Mask Prompt] --> FastPrompt[Prompt Encoder]
  FastPrompt --> Tokens[Prompt Tokens]
  ImgEmb --> Dec[Lightweight Mask Decoder]
  Tokens --> Dec
  Dec --> Masks[3 Disambiguated Masks]
  Dec --> IoU[Predicted IoU Scores]
```

## How it works

The architecture balances two conflicting goals: deep visual comprehension and interactive responsiveness.

SAM resolves this through an asymmetric three-part pipeline that delivers **[[Amortized Real-time]]** execution:
1. A **heavyweight image encoder** that processes the image once.
2. A **prompt encoder** that converts clicks, boxes, or masks into feature vectors.
3. A **lightweight mask decoder** that combines image and prompt representations in real time.

### 1. The heavy image encoder

To understand boundaries, textures, and object hierarchies, SAM uses a standard Vision Transformer pre-trained with masked autoencoding (MAE). The model scales from ViT-Base to ViT-Huge. 

This network processes high-resolution images by dividing them into $16 \times 16$ pixel patches. Because processing a full-resolution image through a global Transformer is computationally demanding, SAM runs this encoder exactly once per image. 

The output is a dense $64 \times 64$ spatial feature map with 256 feature channels per location.

Returning to our **magic pair of scissors**, running the heavy image encoder is like laying out and inspecting the entire bolt of fabric once under a bright light. It takes a moment to scan the weave, but once finished, the scissors understand every contour of the material without rescanning the cloth.

### 2. The prompt encoder

Prompts come in two varieties: sparse and dense.

**Sparse prompts (points, boxes, text):**
- A **point** prompt has an $(x, y)$ coordinate and a label (foreground or background). SAM converts the coordinate into a positional embedding using random Fourier features and adds one of two learned vectors indicating whether it is a foreground click or a background correction.
- A **bounding box** is represented by a pair of point tokens: its top-left corner and bottom-right corner.
- A **text prompt** is mapped into an embedding using an off-the-shelf CLIP text encoder.

**Dense prompts (masks):**
If a user supplies a rough preliminary mask, it enters through a sequence of convolutional layers that downsample it four-fold to match the $64 \times 64$ image embedding. The downsampled mask is then summed directly with the image representation.

### 3. The two-way lightweight mask decoder

The decoder combines the dense image features with the sparse prompt tokens using a modified Transformer decoder block. 

It does not simply project prompt tokens onto the image. Instead, it performs **two-way cross-attention**:
1. Prompt tokens attend to image features, picking up visual context at the prompt locations.
2. Image features attend back to prompt tokens, allowing the prompt to spread its influence across the visual field.

After two rounds of two-way attention, the decoder upsamples the image features. Meanwhile, an output token passes through a small multi-layer perceptron (MLP) to produce dynamic linear weights. SAM computes the dot product between these weights and the upsampled image features at every position to generate the final mask logits.

Because this decoder consists of only a few attention layers and MLPs, it is tiny. It runs on a standard CPU inside a web browser in roughly **50 milliseconds**.

### Resolving ambiguity: the multi-mask head

Now, consider a tricky visual riddle. What happens if you click a single point on the sleeve of a jacket?

Are you asking for the sleeve cuff, the whole jacket, or the person wearing it?

Predict before reading on: what would happen if you trained a standard network with a single output mask on that ambiguous point, when human annotators sometimes label the cuff, sometimes the jacket, and sometimes the whole person?

You might guess the network randomly chooses one. In reality, gradient descent forces the model to hedge its bets. Minimizing pixel loss across conflicting targets produces a faint, blurry smear covering parts of all three interpretations, creating an invalid mask.

SAM solves this with **[[Ambiguity-Aware Prediction]]**.

```
Ambiguous Point Prompt on a Jacket:
- Possibility A: Subpart (The cuff or sleeve)
- Possibility B: Part    (The jacket)
- Possibility C: Whole   (The entire person)
```

:::insight
Never force a model to guess one true answer from an ambiguous prompt. Let it predict candidate answers across semantic scales, and only evaluate the best match during training.
:::

SAM handles this by outputting **three masks simultaneously**, corresponding to subpart, part, and whole. Along with each mask, it predicts an estimated Intersection over Union (IoU) confidence score.

When your finger points at a sleeve cuff, the **magic pair of scissors** avoids jamming over ambiguity by offering three distinct cutouts at once: the cuff, the jacket, and the person.

During training, SAM computes the loss for all three predictions against the ground truth, but **backpropagates only the minimum loss**:

$$\mathcal{L}_{\text{total}} = \min_{i \in \{1, 2, 3\}} \Big( \mathcal{L}_{\text{focal}}(M_i, Y) + \lambda \mathcal{L}_{\text{dice}}(M_i, Y) \Big)$$

Here:
- $M_i$ represents the $i$-th predicted mask probability map.
- $Y$ is the ground-truth binary mask.
- $\mathcal{L}_{\text{focal}}$ is focal loss, which prevents easily classified background pixels from dominating the gradient.
- $\mathcal{L}_{\text{dice}}$ is Dice loss, which measures mask overlap regardless of object size.
- $\lambda$ is a balancing coefficient.

By backpropagating only the minimum loss, the three heads naturally specialize into different semantic layers without fighting each other.

### A tiny worked example

Let us trace how the mask decoder processes an ambiguous point prompt on a toy $2 \times 2$ patch grid with 2 feature dimensions.

```
Patch Layout:
[ Patch (0,0) ] [ Patch (0,1) ]
[ Patch (1,0) ] [ Patch (1,1) ]
```

**Step 1: Image features**  
The heavy encoder runs once, yielding a $2 \times 2$ spatial grid where each location contains a 2-dimensional feature vector:
- Top-left $(0, 0)$: $x_{0,0} = [1.0, 0.0]$
- Top-right $(0, 1)$: $x_{0,1} = [0.0, 1.0]$
- Bottom-left $(1, 0)$: $x_{1,0} = [0.5, 0.5]$
- Bottom-right $(1, 1)$: $x_{1,1} = [0.0, 0.0]$

**Step 2: Prompt encoding**  
You place a positive click inside patch $(0, 1)$.  
Its coordinate maps to a Fourier position vector $p = [0.0, 1.0]$, and the learned foreground point embedding is $e_{\text{fg}} = [0.2, 0.1]$.  
Adding them yields the initial prompt token:

$$t_{\text{prompt}} = p + e_{\text{fg}} = [0.0 + 0.2, 1.0 + 0.1] = [0.2, 1.1]$$

**Step 3: Two-way attention update**  
Inside the lightweight mask decoder, the prompt token attends to the image features. Because $t_{\text{prompt}} = [0.2, 1.1]$ aligns most closely with patch $(0, 1)$ ($x_{0,1} = [0.0, 1.0]$), the updated prompt token refines its values to:

$$t'_{\text{prompt}} = [0.10, 0.95]$$

**Step 4: Dynamic classifier weights**  
An MLP projects the mask token into dynamic classifier weights:

$$w = [0.10, 0.95]$$

We compute the dot product between $w$ and each patch vector $x_{i,j}$ to obtain raw logits $z_{i,j} = w \cdot x_{i,j}$:

| Patch $(i, j)$ | Feature Vector $x$ | Dot Product $w \cdot x$ | Raw Logit $z$ | Sigmoid $\sigma(z) = \frac{1}{1 + e^{-z}}$ | Binary Mask ($\ge 0.60$) |
|---|---|---|---|---|---|
| $(0, 0)$ | $[1.0, 0.0]$ | $(0.10)(1.0) + (0.95)(0.0)$ | $0.100$ | $0.525$ | $0$ |
| $(0, 1)$ | $[0.0, 1.0]$ | $(0.10)(0.0) + (0.95)(1.0)$ | $0.950$ | $0.721$ | $1$ |
| $(1, 0)$ | $[0.5, 0.5]$ | $(0.10)(0.5) + (0.95)(0.5)$ | $0.525$ | $0.628$ | $1$ |
| $(1, 1)$ | $[0.0, 0.0]$ | $(0.10)(0.0) + (0.95)(0.0)$ | $0.000$ | $0.500$ | $0$ |

Predict before checking: if we raise our binary decision threshold to $0.65$, which patches make the cut?

Only patch $(0, 1)$ has a probability of $0.721$, clearing the threshold. Patch $(1, 0)$ scores $0.628$ and drops out. The prompt on $(0, 1)$ successfully singles out its target patch.

:::try-this
Suppose the user adds a negative point (a background correction) directly on patch $(1, 0)$, shifting the dynamic classifier weights from $[0.10, 0.95]$ to $[-0.40, 1.10]$. 

Calculate the new logit and probability for patch $(1, 0)$. 

*(Dot product: $(-0.40)(0.5) + (1.10)(0.5) = 0.35$. Sigmoid: $1 / (1 + e^{-0.35}) \approx 0.587$. The background click suppresses patch $(1, 0)$ further below the positive cutoff!)*
:::

### Building the dataset: the data engine

A model like this cannot learn from a few thousand pictures. It requires unprecedented visual variety. But how do you obtain a billion segmentation masks when annotating masks by hand takes a minute each?

The authors built a **[[Data Engine]]** in three iterative stages, turning our **magic pair of scissors** into an apprentice tailor: first helping human tailors cut faster, then cutting easy shapes automatically while humans handle tricky parts, and finally cutting billions of patches entirely unattended.

```mermaid
flowchart TD
  S1[Stage 1 Assisted Manual] -->|4.3M Masks| Train1[Train SAM]
  Train1 --> S2[Stage 2 Semi-Automatic]
  S2 -->|5.9M Diverse Masks| Train2[Train SAM]
  Train2 --> S3[Stage 3 Fully Automatic]
  S3 -->|1.1 Billion Masks| SA1B[SA-1B Dataset]
```

1. **Assisted-manual stage:** Human annotators clicked points using SAM running directly in their web browsers. Annotators used brush and eraser tools to refine boundaries. As SAM improved, annotation time plummeted from 34 seconds to 14 seconds per mask. This stage collected 4.3 million masks across 120,000 images.
2. **Semi-automatic stage:** To force the model to notice obscure items, an object detector flagged confident masks first. Annotators were then shown images with those masks filled in and asked to outline only the remaining unsegmented objects. This pushed diversity and added 5.9 million masks across 180,000 images.
3. **Fully automatic stage:** With an ambiguity-aware model trained on millions of diverse masks, human intervention was removed entirely. SAM was prompted with a uniform $32 \times 32$ grid of points across every image. Masks were filtered for stability and non-maximal suppression removed duplicates.

This third stage produced **[[SA-1B]]**: 11 million licensed, privacy-preserving high-resolution images containing **1.1 billion automatically generated masks**.

## What they found

The authors tested SAM across 23 diverse segmentation benchmarks without performing any fine-tuning.

```
Point Prompt Evaluation on 23 Datasets:
- SAM outperformed the strongest interactive baseline (RITM) on 16 of 23 datasets.
- In human quality studies, annotators rated SAM masks higher than ground-truth masks on multiple datasets.
- When prompted with bounding boxes from an existing object detector, SAM produced crisper edges than fully supervised instance segmenters.
```

When evaluated using a single point prompt:
- SAM achieved higher mean IoU than dedicated interactive baselines like RITM on 16 out of 23 test sets.
- In human preference evaluations, annotators consistently rated SAM's masks between 7 and 9 out of 10, frequently noting that SAM captured complex object boundaries better than human ground truth.
- On zero-shot edge detection on BSDS500, SAM produced valid edge maps without ever being trained on boundary labels, achieving a 50% precision recall of 0.928.

SAM also scaled smoothly with data volume. An ablation showed that training on 10% of SA-1B (1 million images) achieved results close to the full 11-million image run.

:::warning
A frequent misconception is that SAM is a semantic classifier that knows what objects are called. SAM is class-agnostic. It predicts binary presence masks based on spatial and visual boundaries, not semantic category names.
:::

## What it got wrong (or left open)

While SAM's point-to-mask capabilities were extraordinary, several structural limitations remained:

**Text prompting was brittle.**  
Although the paper demonstrated proof-of-concept text prompts using CLIP alignment, text-based mask selection was unreliable. If you typed "wheel", it often failed or grabbed unrelated circular patterns unless guided by an additional click.

**High computational cost for the image encoder.**  
While the mask decoder runs in 50 ms in a browser, the heavy ViT-Huge image encoder requires substantial GPU compute. Processing streaming video at 30 frames per second was impossible without downsized architectures or caching tricks.

**Fine detail and boundary artifacts.**  
SAM occasionally misses thin structures like bicycle spokes, antennae, or fine hair, sometimes hallucinating small disconnected mask components.

### Interview follow-ups

**Why does SAM output three masks per prompt instead of just one or ten?**  
In human vision, spatial ambiguity rarely nests deeper than three levels: the subpart (a button), the part (a shirt), and the whole (the person). Providing three output heads covers these natural scales while keeping memory and ranking overhead small.

**How does SAM prevent leaking private information in SA-1B?**  
All 11 million photographs were licensed directly from a provider working with photographers, and faces and vehicle license plates were computationally blurred before release.

**Can SAM perform semantic segmentation on its own?**  
Not directly out of the box. SAM is class-agnostic: it identifies where things begin and end, not what they are called. To assign semantic labels, you must compose SAM with a classification or detection backbone, using detectors to generate bounding boxes that prompt SAM.

## What happened next

The release of SAM in April 2023 caused an immediate explosion across computer vision research:

- Researchers combined SAM with open-vocabulary detectors like Grounding DINO to create **Grounded-SAM**, enabling users to detect and cut out objects from complex textual descriptions.
- The community distilled SAM's heavy vision backbone into lightweight models like **MobileSAM** and **FastSAM**, replacing the ViT-H encoder with smaller convolutional or lightweight transformer networks that run in real-time on mobile phones.
- In 2024, Meta released **SAM 2**, extending promptable segmentation to video by adding a memory mechanism that propagates mask predictions across continuous frames.

If SAM handed computer vision a universal pair of scissors, a new engineering puzzle immediately surfaced: how do you adapt such a massive Vision Transformer to specialized tasks like medical scans without burning millions of dollars fine-tuning its entire parameter suite? 

The answer lies in training tiny low-rank adapter matrices alongside frozen foundation weights, explored in [Fine-Tune a Giant by Training a Tiny Add-On](article:paper-lora).

## Key takeaways

- SAM reframes segmentation from fixed-class categorization into promptable mask extraction using points, boxes, and masks.
- The architecture decouples an expensive Vision Transformer image encoder from a lightweight, two-way attention mask decoder that runs in 50 milliseconds inside a web browser.
- The model resolves prompt ambiguity by predicting three distinct hierarchy levels (subpart, part, whole) and backpropagating only the minimum loss during training.
- The SA-1B dataset was collected via a three-stage data engine, generating 1.1 billion masks across 11 million licensed images.
- SAM operates as a class-agnostic visual primitive designed to be composed with detectors, trackers, and multi-modal models.
