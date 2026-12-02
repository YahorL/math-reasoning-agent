# Poster Presentation Guide

This guide follows the seven sections of the [poster](research_poster.pdf). Use the overview for a short introduction and the section notes to explain individual figures and answer questions. The numbers describe our displayed runs, not a universal ranking of methods.

## Overview

We study whether reinforcement learning with automatically checked final-answer rewards improves mathematical accuracy, consistency and generation length. We compare GRPO with Dr. GRPO and a rejection fine-tuning (RFT) control, then study training settings, checkpoints and inference-time sampling. Our main model is Qwen2.5-Math-1.5B base, with full-parameter updates.

The main story is that RL improves performance over the base model in these runs, but gains vary by benchmark and checkpoint. Sampling shows improved consistency, while choosing among more answers costs additional output tokens.

## 1. Motivation and Experimental Setup

The reward checker grades the final answer. This is practical, but a correct final answer does not prove that every step in the explanation is valid. We examine answer accuracy, sampled consistency and selected reasoning examples separately.

Training uses 512 MATH training-split problems at levels 3-5. **Dev300** is our name for 300 other MATH training-split problems, disjoint from those 512; **Dev100** is a fixed subset of Dev300. Development results guide settings and checkpoint comparisons, so they are not untouched test estimates. External benchmarks are MATH-500, GSM8K-100, and AIME 2025 and 2026 pooled into 60 problems. Because benchmark results have also been inspected repeatedly, do not claim all later choices were made without seeing them.

The quadratic example illustrates the kind of problem and answer being evaluated; it is not another benchmark result.

## 2. Methods: From Rewards to Updates

Follow the blue and green paths from top to bottom. For each problem, the policy samples four answers and the checker assigns each a binary correctness reward. Rewards `[1, 0, 1, 0]` have mean 0.5 and centered rewards `[0.5, -0.5, 0.5, -0.5]`.

GRPO divides the centered reward by the group reward standard deviation plus a stabilizer; Dr. GRPO uses centered rewards without that division. The current-to-old policy probability ratio enters a clipped token objective. Clipping limits the contribution of changes outside the objective's bounds; it is not a hard constraint on the model's probabilities. GRPO averages token contributions within each response, while the shown Dr. GRPO formulation uses a fixed maximum-length denominator. The loss updates model parameters, after which RL generates fresh samples.

The gold RFT path starts from the same 512 source problems. We sample eight answers per problem once, retain correct, terminated and deduplicated responses, and train by assistant-token cross-entropy for three passes. There are 967 retained responses from 377 problems. RFT and RL do not have matched training compute, so differences cannot be attributed to the objective alone.

## 3. Matched Algorithms

The table compares development accuracy at five matched learning rates. At 3e-6 and 128 updates, GRPO reaches 75.0% and Dr. GRPO 68.7% on Dev300; at 2e-6 they reach 70.0% and 71.3%, respectively. These are development comparisons for the displayed configurations, not a universal ranking.

- **Matched training reward:** optimizer updates versus mean binary correctness reward. Lines compare training trajectories at learning rate 3e-6. Higher training reward describes sampled training answers, not held-out accuracy.
- **Matched response length:** optimizer updates versus generated tokens per response. A shorter response is not automatically a correct or more efficient proof.

## 4. Training Controls and Dynamics

The tables change one setting at a time around its corresponding anchor. Temperature T controls sampling randomness; G is the number of solutions generated per problem. KL beta weights a penalty relative to a reference policy; clip epsilon controls the clipped objective's ratio bounds. Reward variants change the reward signal. None of the listed variants beats its own displayed anchor on Dev300. Group-size runs use the same problem pool but differ in token budget and updates, so they are not equal-compute comparisons.

- **Training reward:** correctness reward over optimizer updates for the 512-update GRPO run. The upward trend reflects its sampled training answers, not necessarily generalization.
- **Mixed-reward groups:** a group is mixed when its four answers include both correct and incorrect results. The vertical axis is the percentage of groups; the horizontal axis is cumulative generated training output tokens. Gray shows individual batches; blue is a trailing four-batch mean. Mixed groups offer a relative correctness distinction within the group. Their fraction falls from 52.7% in the first pass to 33.4% in the fourth, mainly as more groups become all-correct. This does not prove that filtering or curriculum sampling would improve training. Output-token counts exclude prompts, backward computation and evaluation.
- **Token entropy:** token-distribution entropy during training. Its decline indicates a more concentrated distribution; it is not a direct measure of answer correctness or calibrated uncertainty.
- **Response length:** average generated tokens per sampled training response. Interpret the trend alongside accuracy and truncation.

## 5. Generalization and Examples

The first table compares the base model, RFT and 128-update RL variants using greedy evaluation; columns identify the method and learning rate. The second follows the main GRPO run across checkpoints. Base MATH-500 accuracy is 34.8%; GRPO at update 128 reaches 68.8% and at update 512 reaches 70.4%. Over the same latter interval GSM8K-100 rises from 74% to 85%, while Dev300 falls from 75% to 69%. Later training transfers unevenly across datasets. AIME has only 60 pooled problems, so each problem noticeably changes the percentage. NR means a condition was not run.

The difficulty table breaks MATH-500 down by its original level labels for base, RFT, GRPO-128, Dr. GRPO-128 and GRPO-512; both 128-update RL methods use learning rate 3e-6. Level 5 has 134 problems: accuracy is 29.9% for base, 42.5% for GRPO-128 and 47.0% for GRPO-512. It is the lowest-accuracy level for these GRPO checkpoints, while the base model scores lower on Level 1. Level labels are dataset-provided difficulty categories, not measured structural complexity. RFT and Dr. GRPO breakdowns are reconstructed from saved greedy response records.

- **Category heatmap:** rows are MATH-500 subjects, columns are the base model or GRPO checkpoints, and cells give accuracy in percent. Category sample sizes vary.
- **RFT versus RL-512 table:** mean output tokens and cap-hit counts on MATH-500 complement the accuracy table. RFT generates longer outputs and reaches the cap more often. A cap hit means generation reached the maximum token limit; it does not establish that the mathematics was wrong.

The polynomial example illustrates a fix: RL-512 uses degree reduction and obtains 4; RFT outputs 8. In the probability example, RL-128 and RFT give 9/34, while RL-512 states 1/4 and has an answer-extraction issue. These selected cases illustrate possible behavior, not its frequency.

## 6. Reliability and Coverage

These analyses use eight sampled answers per policy on the same Dev100 questions, at temperature 1 and a 3,000-token generation cap.

- **Oracle pass@k:** the percentage of questions with at least one correct answer among k sampled candidates, estimated from the saved samples. It measures correct-answer availability under an oracle; it does not mean a deployed selector can identify the correct answer. Base-to-RL-512 improves by about 44 percentage points at sampled pass@1 and 11 at pass@8.
- **Response-length distributions:** each curve describes non-truncated generated response lengths for one policy. The horizontal axis is output tokens. Cap-hit rates appear separately because truncated responses are excluded from the curves.
- **Sampled distribution table:** all-eight-correct and all-eight-wrong are question-level outcomes. Answer entropy describes sampled-answer variability; mean tokens and cap-hit percentage describe generation. All-eight-correct rises from 0% for the base model to 47% for RL-512; cap hits fall from 10.6% to 2.1%. Consistency alone does not prove correctness.
- **Problem-level migration heatmap:** each cell counts Dev100 questions by the number correct out of eight at update 128 (vertical axis) and update 512 (horizontal axis). Off-diagonal cells show changed outcomes. All-correct rises from 27 to 47, while all-wrong changes from 9 to 10: improvements coexist with regressions and persistent failures.

## 7. Inference and Closing

The table compares greedy output with eight-sample voting at temperature 0.7, using strict majority with first-candidate fallback. Token ratio is total voting output tokens divided by that policy's greedy output tokens; it excludes input tokens and other computation. For GRPO-512, voting raises MATH-500 accuracy from 70.4% to 71.2% at 7.89 times the output tokens, and GSM8K-100 from 85% to 86% at 8.43 times.

- **Sampling temperature:** Dev100 vote accuracy versus temperature for the base model and GRPO checkpoints, using eight candidates. It compares tested settings, not a universal best temperature.
- **Selection rule:** Dev100 selected accuracy versus candidate budget for first answer, majority with first fallback, and plurality on RL-256 at temperature 0.4. Curves are retrospective subset/order averages of saved candidates, not independent new generations or external benchmark scores.

Close by emphasizing that RL improved accuracy and sampled reliability in these experiments, with uneven checkpoint transfer and small voting gains relative to output-token cost. The plan is to scale data and updates, compare more RL objectives and reward designs, use matched training and inference budgets, and investigate reasoning errors and other ablations.
