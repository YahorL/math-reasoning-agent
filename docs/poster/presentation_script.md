# Poster Presentation Script

Approximately four to five minutes. Follow the seven sections of the current [poster](research_poster.pdf).

## 1. Motivation and Setup

Our project asks whether answer-only reinforcement learning can improve a small mathematical model's accuracy, consistency and generation efficiency. Correct final answers provide inexpensive rewards, but neither a long explanation nor a correct answer guarantees sound reasoning. We therefore evaluate these properties separately.

We use Qwen2.5-Math-1.5B base with full-parameter updates. Training uses 512 MATH Level 3-5 problems. Dev300 is another 300 disjoint MATH training-split problems; Dev100 is a fixed subset. External evaluation uses MATH-500, GSM8K-100 and 60 pooled AIME 2025 and 2026 problems.

## 2. Block Pseudocode

Follow the blue and green online paths. The policy generates four responses per problem, graded one or zero by final-answer correctness. GRPO centers the rewards and divides by group reward standard deviation. Dr. GRPO centers them without that division.

Both calculate the current-to-old token probability ratio, then the clipped token objective. GRPO averages within each response; Dr. GRPO uses a fixed maximum-length denominator. The resulting loss updates the model parameters before fresh rollouts are generated.

The gold RFT path is different. We sample eight responses per training problem once, retain correct terminated deduplicated targets, and perform supervised imitation for three passes. Its updates use assistant-token cross-entropy, not reward advantages or probability-ratio clipping. RFT retains 967 responses from 377 of the same source problems; training compute is not matched.

## 3-4. Optimization and Training Controls

At matched learning rates, the algorithm gap changes. At LR 3e-6, GRPO reaches 75 percent development accuracy versus 68.7 percent for Dr. GRPO after 128 updates.

Our reward, temperature, group-size, KL and clipping variants do not beat their corresponding correctness-only anchors. These are findings within the tested settings, not universal rankings. Training reward rises while entropy and response length fall. Groups containing both correct and incorrect answers decline from 52.7% in the first pass to 33.4% in the fourth, reducing the share of groups with a relative correctness signal.

## 5. Generalization and Cases

GRPO-128 raises MATH-500 accuracy from 34.8 to 68.8 percent. By 512 updates it reaches 70.4 percent, while GSM8K reaches 85 percent. However, development accuracy falls from 75 to 69 percent between updates 128 and 512. Longer training therefore transfers unevenly; the small MATH-500 increment is within paired statistical uncertainty.

The category heatmap shows topic-level differences. The adjacent RFT comparison separates accuracy from response cost. The selected examples below illustrate both directions: RL-512 fixes a polynomial factor using degree reduction, while RFT returns the wrong answer 8. On the probability case, RFT and RL-128 return 9/34 correctly, but RL-512 states 1/4. These are selected examples, not error-frequency estimates.

## 6. Reliability Versus Coverage

With eight samples on the same Dev100 problems, sampled pass@1 increases from about 29 to 73 percent, while oracle pass@8 increases from 79 to 90 percent. The larger improvement in single-sample reliability is distinct from correct-candidate availability.

All-eight-correct problems rise from zero to 47 percent, and token-cap hits fall from 10.6 to 2.1 percent. The migration heatmap also shows regressions and persistent failures; answer consistency alone does not establish correctness.

## 7. Inference and Closing

Eight-sample voting increases GRPO-512 MATH-500 accuracy from 70.4 to 71.2 percent at 7.89 times the generated-token cost. GSM8K improves from 85 to 86 percent at 8.43 times the cost. Temperature and selection rules matter, but extra sampling does not automatically give efficient gains.

Our takeaway is that verifiable-answer RL improves accuracy, reliability and response efficiency, while transfer and selection remain separate challenges. Our future plan is to scale training data and updates, compare additional objectives and rewards, and conduct matched-budget optimization, sampling and selection ablations with reasoning-error audits.
