# Poster Presentation Script

Approximately six minutes. Follow the numbered sections of the [poster](research_poster.pdf); pointing cues are not spoken.

## Opening and Goal

*Point to Section 1.*

Our project asks whether reinforcement learning with verifiable rewards can make a small language model more reliable at mathematical reasoning. Instead of rewarding whether a response sounds convincing, we reward whether its final answer is correct.

Our hypothesis is that this can improve the probability of producing correct solutions, but the gains will depend on optimization, training duration, and how we sample and select answers. We therefore study not just accuracy, but also response length, answer diversity, and inference cost.

## Implementation and Data

*Follow the training-flow diagram in Section 1.*

We start from the Qwen2.5-Math-1.5B base model. For each training problem, the policy samples four solutions. A rule-based grader compares the extracted final answers with the reference answer, assigning a reward of one or zero. GRPO uses the relative rewards within each group to update the model parameters. These experiments use full-parameter updates, not LoRA or a learned reward model.

We compare GRPO with Dr. GRPO, which changes advantage normalization and loss aggregation. We also include the original model without RL and supervised fine-tuning controls.

Training uses 512 Level 3-5 problems from MATH train. Another 300 disjoint problems form the development set; Dev100 is a fixed subset of that development set. External evaluation uses MATH-500, GSM8K-100, and AIME 2025 and 2026. These external sets are not used for parameter updates.

## Main Results and Supervision Controls

*Point to Sections 2 and 3. AIME is pooled across 2025 and 2026, totaling 60 problems. NR means that model was not evaluated on AIME, not zero accuracy.*

The clearest result is the improvement over the original model. On MATH-500, accuracy rises from 34.8 percent to 70.4 percent after 512 GRPO updates. On GSM8K-100, it rises from 38 to 85 percent. The paired 95 percent confidence intervals for these gains are 30.6 to 40.6 and 36 to 58 percentage points, respectively. These quantify uncertainty across problems, not training seeds. The pooled AIME score rises from two to four solved problems out of 60.

Supervised adaptation is not automatically better. The original human-solution SFT run in Section 2 reaches 47.8 percent on MATH-500. The matched three-pass SFT run in Section 3 reaches 46.2 percent, while rejection-sampling fine-tuning, or RFT, reaches 61.8 percent. RFT is also supervised training, but uses the base model's own correct responses. Its targets may fit the model's generation style better, but it also has 967 targets from 377 problems versus 512 human solutions. Both train for three full passes: 96 optimizer updates for SFT and 183 for RFT. These are small controls, not fully tuned or compute-matched alternatives to RL. We have not isolated which difference explains the gain. On Dev300, RFT hits the token cap 249 times versus 209 for matched SFT, so better stopping does not explain its advantage.

## What Changes the Training Outcome

*Point to the control tables in Sections 4 and 5, then the curves in Section 6.*

The learning-rate table shows why optimizer settings matter when comparing algorithms. At the same learning rate of three times ten to the minus six, GRPO reaches 75 percent development accuracy after 128 updates, compared with 68.7 percent for Dr. GRPO. The method ranking and size of the gap change across learning rates, so we should not attribute every difference to the objective alone.

We also test reward shaping, sampling temperature, group size, KL regularization, and clipping. None of the tested variants beats its corresponding correctness-only anchor on development accuracy. That is evidence about these tested settings, not a claim that those techniques cannot help.

The training curves show reward increasing while entropy and response length fall. The loss is a policy surrogate, not ordinary supervised prediction loss, so lower loss alone is not our success criterion. We need held-out evaluation.

## Reliability Is Different From Coverage

*Point to Sections 7 through 10.*

The pass-at-k plot asks whether at least one of k sampled answers is correct. On the same Dev100 problems, sampled pass-at-one improves from about 29 to 73 percent, while pass-at-eight improves from 79 to 90 percent.

This suggests a large increase in reliability, with a smaller increase in sampled solution coverage. It does not establish that RL creates entirely new reasoning skills. The response-length distributions show that responses also become shorter; the hatched bars show that hits on the 3,000-token limit fall from 10.6 to 2.1 percent on this matched sampled evaluation.

Longer training does not help every evaluation equally. From 128 to 512 updates, development accuracy falls from 75 to 69 percent, while GSM8K rises from 74 to 85 percent. The MATH-500 increase is small and its paired confidence interval includes zero. There is no single checkpoint that is best on every measure.

The problem-level plots show that aggregate scores hide both fixes and regressions. Our reviewed examples also show why a correct final answer should not be confused with a fully justified proof.

## Inference Choices and Closing

*Point to Section 11: external table first, then the two Dev100 plots.*

Extra sampling has a cost. On external MATH-500, eight-candidate voting raises the final GRPO model from 70.4 to 71.2 percent, at roughly eight times the generated-token cost.

The 70.2 percent shown below the table is the share of problems where the eight candidates have a strict majority, not the accuracy of that majority.

The two smaller plots investigate selection on Dev100. On the left, GRPO-512 voting reaches 84 percent at temperature 0.7, compared with 79 percent at either 0.4 or 1.0. More randomness is not automatically better.

On the right, at a fixed GRPO-256 checkpoint and temperature 0.4, plurality selection reaches about 89.2 percent versus 82.25 percent for majority voting with first-candidate fallback. This is a retrospective average over subsets and ordering of saved candidates, not an external benchmark result or a new training run.

Our takeaway is that verifiable-answer RL substantially improves this small model, but training fit, reliable solving, available correct candidates, and affordable answer selection are different outcomes. Next we plan to scale training data and updates, compare additional objectives, and continue controlled reward and optimization ablations.

## Short Answers for Discussion

**Does the reward verify the reasoning?** No. It grades the extracted final answer. A correct answer can still accompany an invalid proof.

**Is pass-at-eight the accuracy of our deployed solver?** No. It assumes an oracle can identify whether any candidate is correct. Voting accuracy measures an actual selector.

**Why can development and external accuracy move in different directions?** They measure different problem distributions. The observed trajectories do not establish a single cause; we report them separately rather than choosing one universal best checkpoint.

**How strong is the evidence?** These are controlled, single-training-seed comparisons. The development set guides tuning, and the external benchmarks have been inspected during the project, so they are not untouched confirmation sets.
