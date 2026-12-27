# Creative Research Thinking (Grounded in Literature)

Novelty that reviewers accept is novelty that is *positioned*: the idea is clearly different from named prior work, motivated by a documented gap, and testable. Use these methods to generate ideas, then ground and stress-test them.

## Contents
- Gap taxonomy
- Ideation techniques
- Stress-test
- Idea-card format
- Quality guardrails

## Gap taxonomy (look for these while reading)

| Gap type | Where it shows up | Example prompt to yourself |
|---|---|---|
| Evidence gap | "Future work" and "limitations" sections | What do authors say they couldn't do? |
| Contradiction gap | Two studies disagree | What differs: dataset, scale, assumptions, metric? |
| Context gap | Works in lab/simulation/one region | Does it hold at field scale, on edge hardware, in other climates, with real users? |
| Methodological gap | Everyone uses the same benchmark or model | What would a different method/metric reveal? |
| Scale/cost gap | Great accuracy, impractical compute/energy/cost | Can it be made cheap, light, or low-power? |
| Integration gap | Components studied in isolation | What breaks when A and B run together? |
| Robustness/safety/ethics gap | Average-case results only | Adversarial, failure-mode, fairness, regulatory aspects? |
| Replication gap | Single-source claim | Can it be reproduced independently? |

## Ideation techniques

1. **Cross-domain transfer** - Import a mature method from another field. (Control theory into network congestion; epidemiology models into malware spread; structural health monitoring ideas into software observability.) Ask: "Who else has this structural problem, and how did they solve it?"
2. **Assumption inversion** - List the field's silent assumptions (data is plentiful, latency is irrelevant, the model is trusted, the environment is stationary) and flip one. What changes?
3. **Constraint relaxation / tightening** - Remove a constraint (what if memory were unlimited?) or add a hard one (what if it must run on a 1 mW budget?). Extremes expose hidden structure.
4. **Method recombination** - Pair two methods that haven't been combined (e.g., physics-informed models + federated learning; digital twin + reinforcement learning; additive manufacturing + topology optimisation). Check the literature for existing combinations first.
5. **Scale/context shift** - Move a technique up or down a scale (device -> system -> city) or into an adjacent application.
6. **Failure-first thinking** - Ask how the leading approach fails in the real world; propose research on the failure mode or a detector for it.
7. **Metric challenge** - Question what is being measured. A better metric or benchmark is often a major contribution.
8. **SCAMPER for technical systems** - Substitute, Combine, Adapt, Modify, Put to another use, Eliminate, Reverse.
9. **Convergence of trends** - Pair two rising technologies and ask what each one unlocks for the other (e.g., a new sensor class + on-device ML).
10. **Practitioner-researcher bridge** - Take a documented industry pain point (from standards bodies, case studies, post-mortems) and ask what academic method hasn't been applied to it.

When the user is stuck, offer 2-3 techniques applied to their topic rather than listing all ten.

## Stress-test (apply to every idea before presenting it)

- **Novel?** Search for prior art with 2-3 differently worded queries and check "cited by" of the closest paper. Name the nearest 2-3 prior works and state precisely how this idea differs.
- **Significant?** Who benefits and what changes if it works? Is it more than incremental parameter tuning?
- **Feasible?** Data, equipment, compute, expertise, time. Could a student/team of this size do it?
- **Testable?** What result would show it works, and what would show it fails? Name metrics, baselines and datasets/benchmarks.
- **Ethical/safe/legal?** Human subjects, safety-critical systems, dual-use, privacy, licensing.
- **Risky where?** Identify the single biggest risk and a fallback.

## Idea-card format

```
### [Working title]
**Research question:** one sentence, answerable.
**Why it's open:** the gap, with citation(s) showing it exists.
**Core idea / approach:** 2-4 sentences. Technique used: [e.g., cross-domain transfer].
**Nearest prior work:** 2-3 citations and how this differs.
**Evaluation:** metrics, baselines, datasets or test setup.
**Expected contribution:** what a reviewer would count as new.
**Main risk / fallback:**
**Support level:** Supported by literature | Inference | Speculative proposal
```

Present 3-5 cards, ordered from safest to boldest, and say which you'd pick and why.

## Quality guardrails

- Creativity lives in the *question and the combination*; the background facts feeding it must be cited and verified.
- Never claim "first" or "no prior work" without a documented search; use "to the best of my search".
- Avoid buzzword stacking ("blockchain + AI + IoT + 6G") unless each element does necessary work.
- Prefer one sharp, answerable question over a sprawling programme.
- For student projects, add a minimal viable version and a stretch version.
