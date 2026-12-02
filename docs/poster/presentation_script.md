# Poster Presentation Script

Approximately six minutes. Follow the numbered sections of the [poster](research_poster.pdf). Pointing cues are not spoken.

## 1. Question and Methods

*Point to the goal and sample / grade / compare / update diagram.*

Our question is whether reinforcement learning with verifiable rewards can make a small mathematical language model more accurate, reliable, and efficient. We also ask which training and inference choices produce those improvements.

For each problem, the model samples four solutions. A rule-based grader assigns one for a correct final answer and zero otherwise. We compare each reward with the group's average and update the model parameters. The reward checks the answer, not every reasoning step.

GRPO divides centered rewards by their group standard deviation and averages token losses within each response. Dr. GRPO removes that reward scaling and uses a fixed maximum-length denominator. Both use a clipped probability-ratio objective. RFT instead imitates model-generated responses whose final answers were correct.

## 2. Experimental Design

*Point to the dataset and method tables.*

We start from Qwen2.5-Math-1.5B base and update all parameters. Training uses 512 Level 3-5 problems from MATH train. Another 300 disjoint problems form our development set, called Dev300; Dev100 is a fixed subset.

External evaluation uses MATH-500, GSM8K-100, and 60 pooled AIME 2025 and 2026 problems. These are not used for parameter updates.

RFT uses the same source-problem pool but retains 967 correct generated responses covering 377 problems, then imitates them for three passes. It is a supervision control, not a compute-matched comparison with RL.

## 3-5. Results and Training Ablations

*Point to the main results, ablation tables, and matched learning-rate comparison.*

After 128 GRPO updates, MATH-500 accuracy rises from 34.8 to 68.8 percent, and GSM8K from 38 to 74 percent. Paired confidence intervals support substantial gains over the original model, but quantify uncertainty across problems, not training seeds.

We vary rewards, generation temperature, group size, KL penalty, and clipping. None of the tested variants beats its corresponding correctness-only control on development accuracy. This supports the simple configuration in our tested range, not a universal claim against shaping or regularization.

Temperature controls generation randomness. KL beta weights the penalty for moving away from a fixed reference policy. Clipping limits the update incentive when token probabilities change too much relative to the generation policy; it is not a hard probability constraint.

At the same learning rate of three times ten to the minus six, GRPO reaches 75 percent development accuracy versus 68.7 percent for Dr. GRPO. The learning-rate table matters because optimizer settings can otherwise confound algorithm comparisons.

## 6-7. Training Progress and Sampled Coverage

*Follow the training curves, then point to pass@k and the length distributions.*

Training reward increases while token entropy and response length decrease. The loss is a policy surrogate, not supervised prediction loss; improving it alone does not demonstrate generalization.

We therefore generate eight solutions for each of the same 100 held-out development problems. Pass@k asks whether k sampled candidates contain any correct answer. It assumes an oracle can recognize correctness and is not the accuracy of a practical selector.

From the base model to GRPO-512, sampled pass@1 rises from about 29 to 73 percent, while pass@8 rises from 79 to 90 percent. The larger gain at one sample suggests stronger reliability, with a smaller improvement in sampled coverage. Responses also become shorter.

## 8. Longer Training and Transfer

*Read across the checkpoint table; all entries here are greedy accuracy.*

More updates do not help every distribution equally. From 128 to 512 updates, GSM8K improves from 74 to 85 percent, while development accuracy falls from 75 to 69 percent. MATH-500 rises from 68.8 to 70.4 percent, but that smaller change is within paired statistical uncertainty. Pooled AIME rises from three to four solved problems out of 60.

Later checkpoints are not universally better or worse. Training duration changes transfer differently across datasets.

## 9. Reliability, Diversity, and Completion

*Point to the all-eight-correct, all-eight-wrong, and cap-hit columns.*

On Dev100, the share of problems with all eight answers correct rises from zero to 47 percent. The share with all eight wrong falls from 21 to 10 percent. Average response length falls from 1,065 to 624 tokens, and hits on the 3,000-token limit fall from 10.6 to 2.1 percent.

These measurements show improved consistency and completion within the budget. Answer entropy decreases too, but agreement alone is not sufficient: the model can repeatedly agree on a wrong answer.

## 10. Which Problems Change?

*Point to the migration heatmap, then the category heatmap.*

Each cell on the left counts problems by how many of eight answers were correct at updates 128 and 512. Moving right relative to the diagonal means more correct samples; moving left means fewer.

All-eight-correct problems increase from 27 to 47, but all-eight-wrong problems also increase slightly, from nine to ten. Greater reliability therefore coexists with regressions and persistent failures. The category heatmap checks how accuracy varies across mathematical topics rather than assuming uniform improvement.

## 11. Does More Inference Pay Off?

*Start with the external voting table, then the two development plots.*

For GRPO-512, eight-candidate voting improves MATH-500 from 70.4 to 71.2 percent at 7.89 times the generated-token cost. GSM8K improves from 85 to 86 percent at 8.43 times the cost. These are small observed gains for substantial extra generation.

Oracle pass@8 tells us whether a correct candidate exists; voting tells us whether we can actually select a correct answer. Their gap identifies an answer-selection problem, not just a generation problem.

The temperature plot shows that more randomness is not automatically better. GRPO-512 voting reaches 84 percent at temperature 0.7 versus 79 percent at either 0.4 or 1.0 on Dev100.

The selection-rule plot compares first-candidate selection, strict majority with first-candidate fallback, and plurality using the same saved candidates. These subset and order averages are retrospective development analyses, not additional external benchmark scores.

## Closing

Verified-answer RL improves accuracy, sampled reliability, and response efficiency in this study. Training fit, transfer, correct-candidate availability, and affordable answer selection remain different outcomes. Next we will scale training data and updates, compare additional objectives and rewards, and run matched-budget ablations.
