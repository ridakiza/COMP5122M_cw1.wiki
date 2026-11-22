# Task (b): Predicting "More Concerned than Excited"

**The question (14 marks):** can we predict who is more concerned than excited about AI (Q31)? And what matters more for that: who people are (demographics) or what else they think about the world (wider attitudes)?

**How it will be marked (High band):** a well-built pipeline, a target that is justified *and* checked with other versions, a clear comparison of models and of groups of input questions, a good explanation of the result, a look at where the best model goes wrong, and honest limitations. As in task (a), the model won't be very accurate and that's fine.

## The plan at a glance

1. **Define the target**: what exactly counts as "concerned".
2. **Choose the inputs**: which questions count as demographics and which as wider attitudes.
3. **Blind-guess baseline**: the score to beat.
4. **Train the models**: at least two.
5. **Test the models**: on people they have never seen.
6. **Demographics vs attitudes**: which group of questions predicts better.
7. **Where the best model fails**: who it gets wrong, and why.

Steps 1–3 set up a fair test, 4–6 measure the result, and 7 explains the mistakes.

## Step 1: Define what we're predicting

Q31 has three answers: *more concerned than excited*, *more excited than concerned*, and *equally both*. The brief warns that "equally" is the most common answer (about 47% of people), so how we handle the three answers matters a lot.

```mermaid
flowchart LR
    C[More concerned than excited] --> Y[YES: concerned, about 35%]
    E[Equally concerned and excited] --> N[NO: not concerned, about 65%]
    X[More excited than concerned] --> N
    D[Don't know / Refused] --> O[Left out of this task]
```

In short: the model only answers one question, "is this person more concerned than excited, yes or no?"

- **Main choice: a yes/no target.** Yes = more concerned than excited. No = everyone else ("equally" and "more excited" together). **Why:** it is exactly the question the brief asks ("is someone more concerned?"), and it gives a usable split of roughly one-third yes, two-thirds no.
- **"Don't know" / "Refused" on Q31: left out.** In task (a) we kept "Don't know" because it was an input. Here it would be the thing we're guessing, and a "Don't know" person isn't "not concerned", so counting them as "no" would be wrong.
- **What this means for scoring:** "no" is the bigger group, so always guessing "not concerned" gets about 65% accuracy but only 50% balanced accuracy. That 65% sounds good but means nothing, which is the trap the brief points at. So the main scores are **balanced accuracy** (right for each group, averaged so both count equally) and **F1 for the "concerned" group** (how well we find concerned people without too many false alarms), not plain accuracy.
- **Weights:** same as task (a): learn without survey weights, report scores with and without them, and say which we chose.
- **Split:** 80% to learn from, 20% to test on. The brief says to keep the same mix of **countries and of the target** in both parts (called stratifying), so the share of concerned people is the same in each.

**Sensitivity check (the brief asks for this):** we redo the whole thing with two other target definitions and see if the conclusion changes.

- **"Equally" dropped:** only *more concerned* vs *more excited*. A cleaner contrast, but it throws away about half the people.
- **All three answers kept:** predict concerned / equally / excited, like the four age groups in task (a).

If "demographics vs attitudes" comes out the same way under all three definitions, the finding is solid. If it flips, that is a finding in itself and we report it.

## Step 2: Choose the inputs

The brief asks: do **demographics** (who people are) or **wider attitudes** (what else they think about the world) matter more? So we sort the inputs into named groups ("blocks") and test each block on its own and together. We pick the questions ourselves from the data dictionary, so each one needs a reason.

```mermaid
flowchart LR
    A["A: Demographics<br/>age, gender, education,<br/>income, religion, internet"] --> V1[A only]
    A --> V3[A + B]
    B["B: Wider attitudes<br/>threats, trust in people,<br/>economy, democracy"] --> V2[B only]
    B --> V3
    V3 --> V4[A + B + country]
    C["C: Country<br/>where they live"] --> V4
```

In short: instead of one model with everything, we build four versions that see different groups of questions, so we can tell which group does the work.

- **Block A – Demographics:** age group, gender, education level (all cleaned in Part I), income (above or below the country's middle, so it means the same everywhere), how important religion is, and how often people use the internet. **Why:** the standard "who people are" questions, asked in (almost) every country.
- **Block B – Wider attitudes:** how big a threat people see in false information online, climate change, the global economy, infectious disease and terrorism; whether most people can be trusted; how the national economy is doing; and satisfaction with democracy. **Why:** these are the "worldview" topics the brief names. People who worry about one threat may worry about AI too, and people who trust others or institutions may feel safer about new technology.
- **Block C – Country:** kept separate, because it is neither a personal trait nor an attitude, and countries differ a lot on Q31. We report results with and without it.
- **Left out of the main model, on purpose:** the other AI questions (Q30 heard about AI, Q32 trust to regulate). They are so close to the target that they would win easily and hide the demographics-vs-attitudes question. We add them as an extra check in step 6.

**Traps and how we handle them:**

- **Ideology** (left–right) isn't asked in India, Indonesia or Kenya and uses a different scale in Japan and South Korea. Main model: left out. Alternative: add it, only for the countries that have it.
- **Climate detail questions** (Q38–43) are only asked in nine countries, and **urbanicity** in eight, so they are left out.
- **Internet use** isn't asked in Australia: we add a "not asked" category instead of dropping Australians.
- **Australia** stores age and gender in separate columns: already merged in Part I.
- **"Don't know"** on an input stays as its own answer, like task (a).

## Step 3: Blind-guess baseline

Same idea as task (a): a computer rule that ignores everyone's answers, so we know the score to beat.

- **Rule 1 – always guess the biggest group:** about 35% of people (leaving out "Don't know") are more concerned, so always guessing "not concerned" gets **about 65% accuracy but only 50% balanced accuracy**, and 0 F1 for the concerned group (it never finds a single one).
- **Rule 2 – random guessing** at the real rates: about 50% balanced accuracy, showing what pure luck looks like.
- **Rule 3 – country only:** guess each person's answer from their country's most common answer. This is a tougher, smarter baseline. If a model can't beat "just knowing the country", the personal questions add little.

Each sensitivity-check target (step 1) gets its own baselines, because the bar changes when the groups change.

**In code:** `DummyClassifier(strategy="most_frequent")` and `strategy="stratified"`, plus a one-line country lookup.

## Step 4: Train the models

The brief asks for **at least two models**. We use the same pair as task (a), so the two tasks read consistently.

- **Model 1 – logistic regression.** Gives each answer a weight that pushes towards "concerned" or away from it. **Why:** easy to read, so we can see which questions matter and in which direction, which is exactly what "demographics or attitudes?" needs.
- **Model 2 – random forest.** Many small decision trees that vote. **Why:** picks up combinations (e.g. older *and* worried about misinformation) that model 1 can't. If it does no better, the pattern is simple, which is a finding.
- **Optional model 3 – gradient boosting** (trees built one after another, each fixing the last one's mistakes). Often the strongest on survey data; worth adding if there's time.
- **Why not others:** deep learning is banned; k-nearest neighbours, SVMs and naive Bayes have the same problems as in task (a).

**Settings:**

- **Balanced class weights**, so the model doesn't just guess "not concerned" for everyone.
- **Dials chosen by the 5-part check** (5-fold cross-validation) on the learning group only, keeping whichever scores best on balanced accuracy. The test group stays untouched.
- Logistic regression: how cautious it is (C: 0.01, 0.1, 1, 10). Random forest: about 300 trees, depth 5, 10 or no limit, fixed random seed.
- **Same split for every model and every block**, so all scores compare directly.

**What gets trained:** each model on Block A alone, Block B alone, A + B, and A + B + country. That is the "comparison of feature blocks" the marking scheme asks for.

## Step 5: Test the models

Every model guesses for the 20% test group it has never seen. The test group is used once, after all dials are chosen.

- **Main scores:** balanced accuracy and F1 for the concerned group. Plain accuracy is shown but isn't the headline, because guessing "not concerned" for everyone already gets 65%.
- **ROC-AUC:** how well the model ranks people from "most likely concerned" to "least likely", whatever cut-off we pick (0.5 = coin flip, 1 = perfect). Useful because it doesn't depend on one cut-off.
- **Confusion matrix:** a small grid of real answer vs guess, so we see how many concerned people were missed and how many false alarms there were.
- **Stability:** cross-validation scores with their spread (e.g. "0.60 ± 0.01"), and the split redone with 3 random shuffles.
- **Weights:** scores reported unweighted (main) and weighted.
- **Model comparison:** if two models' scores sit within each other's spread, call it a tie and prefer the simpler one.

## Step 6: Demographics vs attitudes

This is the core answer to the brief.

```mermaid
flowchart LR
    D[Score: demographics only] --> Q["Which one is further above<br/>the blind-guess score of 50%?"]
    A[Score: attitudes only] --> Q
    Q --> W[That block wins]
```

Then A + B together: if it beats both, they each add something; if not, they overlap.

- **Compare the blocks:** demographics alone vs attitudes alone, each against the baseline. Whichever beats the baseline by more matters more. Then A + B together shows whether they add to each other or overlap.
- **Check which questions drive it:** for logistic regression, look at the weights; for random forest, shuffle one question at a time and see how much the score drops (permutation importance). If the top questions are mostly attitudes (say, misinformation threat), that backs up the block result.
- **Country:** compare A + B with and without country. A big jump means much of the difference is about where people live, not who they are or what they think.
- **Extra check – add the other AI questions** (Q30, Q32). Expect a jump. It shows how much closer AI-specific views are to Q31 than general worldview, and puts the demographics-vs-attitudes gap in proportion.
- **Sensitivity check:** repeat the block comparison for the other two targets from step 1 ("equally" dropped, all three answers). If the winner is the same each time, the conclusion is solid.
- **Ideology alternative:** add left–right ideology for the countries that have it and see if attitudes pull further ahead.

## Step 7: Where the best model fails

The brief asks us to **analyse where the best model fails**, not just report a score. Take the best model from step 6 and look at the people it gets wrong.

```mermaid
flowchart LR
    RC[Really concerned] -->|model guessed concerned| OK1[Correct]
    RC -->|model guessed not concerned| M["Missed a concerned person"]
    RN[Really not concerned] -->|model guessed concerned| F["False alarm"]
    RN -->|model guessed not concerned| OK2[Correct]
```

Step 7 looks at who lands in the two wrong boxes (country, age, the "equally" people), and why.

- **Missed concerned people vs false alarms:** which mistake is more common, and what do those people have in common?
- **By country:** balanced accuracy per country. Expect it to work much better in some countries than others, which says the drivers of AI concern aren't the same everywhere.
- **By age, gender and education:** does it fail more for some groups (e.g. young people, or people with less education)?
- **The "equally" people:** with the yes/no target, "equally" counts as "no". Check how many false alarms are "equally" people; if most are, the line between concerned and equally is blurry, which links back to the target choice in step 1.
- **Most confident mistakes:** look at a handful of people the model was very sure about and still got wrong. They often show something the inputs can't capture.

**Limitations to discuss:** only one survey question as the target; attitudes asked in different ways and languages across countries; some questions missing in some countries; and "concerned" is a feeling that our demographic and worldview questions can only partly explain.

## What goes in the report (about 2–2.5 pages)

- A short method paragraph: target definition, blocks, models, split and weights, and why.
- One figure: balanced accuracy (or AUC) for each block and model against the baselines.
- One figure or short paragraph on the top questions (importance).
- A short sensitivity-check paragraph: do the other targets change the answer?
- An error-analysis paragraph, with the per-country figure if space allows.
- Limitations, plus decision-log rows for each alternative tried.