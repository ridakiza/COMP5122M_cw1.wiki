# Task (a): Predicting Generation from AI Attitudes

**What this page is:** my proposed plan for task (a). Nothing here is final. We agree it as a group on Tuesday. Anything marked *(to agree)* needs a group decision.

**The question, in one line:** can we guess someone's age group just from their answers to the AI questions? (6 marks)

**What gets the marks:** beat a blind guess, use the right scores, and explain the result clearly. A low score is fine. The marks are for doing it properly.

## The 6 steps at a glance

```mermaid
flowchart LR
    A[1. Get the data ready] --> B[2. Blind-guess score]
    B --> C[3. Train two models]
    C --> D[4. Test on the 20%]
    D --> E[5. Compare]
    E --> F[6. Explain the result]
```

Steps 1–3 set things up, steps 4–5 measure, step 6 explains.

## Step 1: Get the data ready

- Start from our Part I file, `pew_clean_final.csv`.
- **What we guess:** age group (18–29, 30–49, 50–64, 65+). Drop the 185 people with no age.
- **What we guess from:** only the 6 AI questions: Q30, Q31, Q32a–d. Nothing else, because the brief says "AI attitudes alone".
- **Keep "Don't know"** as an answer. Older people say it more, so it's a clue.
- **Keep "Not sure"** on Q32. The brief says it's a real answer.
- **Turn each answer into its own 0/1 column** (called one-hot encoding), because the answers are labels, not numbers.
- **Make every age group count the same** (balanced class weights). Otherwise the model just guesses 30–49, the biggest group.
- **Survey weights:** don't use them for training; report scores with and without them. *(to agree)*
- **Split:** 80% to learn from, 20% to test on. Both parts get the same mix of countries and ages.
- **Choosing settings:** done inside the 80% with 5-fold cross-validation (cut it into 5, learn on 4, check on 1, rotate). The 20% is only touched once, at the very end.
- **Why not a 60/20/20 split:** less data to learn from and a shakier check.

```mermaid
flowchart TD
    ALL[All people with an age group] --> TR[80% training set]
    ALL --> TE[20% test set: used once, at the end]
    TR --> CV[5-fold cross-validation: learn on 4 parts, validate on 1, rotate]
    CV --> S[Pick the best settings]
    S --> TE
```

## Step 2: Work out the blind-guess score

Before testing the model, we work out what a "dumb" guess scores, so we know what counts as good. The computer does this; nothing is chosen by hand.

- **Rule:** guess "30–49" for everyone.
- It's right about 35% of the time (accuracy), but averaged across the four age groups it's only **25%** (balanced accuracy).
- **25% is the bar the model has to beat.**
- We also run a random-guess rule (also about 25%) to show what luck looks like.
- **Code:** `DummyClassifier(strategy="most_frequent")` and `strategy="stratified"`.

## Step 3: Train two models

- **Main model, logistic regression:** gives each answer a weight towards each age group, adds them up and picks the highest. Easy to explain, which the task needs.
- **Check model, random forest:** lots of small decision trees that vote. Catches combinations of answers the first model misses.
- **Not using:** deep learning (banned by the brief), kNN and SVM (poor on 0/1 data, hard to explain), naive Bayes (assumes the questions are unrelated, and they aren't).
- **Optional:** gradient boosting, if we have time. *(to agree)*
- **Settings to try** (cross-validation picks the best by balanced accuracy):
  - logistic regression: C = 0.01, 0.1, 1, 10
  - random forest: 300 trees; depth 5, 10 or no limit; fixed random seed
- **Fairness:** build the 0/1 columns from the training part only, and use the same split for both models.

## Step 4: Test on the 20%

- Each model guesses the age group of people it has never seen.
- **Scores:** balanced accuracy (main), macro F1 (second), plain accuracy (shown, not the headline).
- **Confusion matrix:** a small heatmap of real age vs guessed age, showing which ages get mixed up.
- **Per age group:** recall (how many of that group we caught) and precision (how many of our guesses for it were right).
- **Not a fluke:** show the cross-validation score ± its spread next to the test score. Close together means it's stable. Also redo the split with 3 random seeds.

## Step 5: Compare

- **Model vs blind guess:** say by how many points it beats 25%, not just "it's better".
- **Logistic vs forest:** if they score about the same, go with logistic regression because it's easier to explain.

## Step 6: Explain the result

- **Which questions matter most:** logistic regression's weights, plus permutation importance for the forest (shuffle one question and see how much the score drops).
- **Which ages are easy or hard to tell apart:** from the confusion matrix.
- **Link to Part I:** Part I found the age gap is about exposure to AI, not enthusiasm. If Q30 (heard about AI) is the top clue here, that backs it up.
- **Limitations:** lots of variety within each age group; country effects; how the survey was run affects "Don't know" rates.

## Extra checks (alternatives): where the High-band marks are

Each check means rerunning steps 2–6 with one thing changed, then saying what changed.

**Main checks (go in the report):**

- **2 groups only (18–29 vs 65+).** Blind guess is about 52%. A big jump means the age signal is at the extremes.
- **Q30 only.** If all 6 questions barely beat Q30 alone, the age signal is about hearing about AI, not feelings or trust.
- **"Don't know" removed.** If the score drops, "Don't know" was a clue.
- **Country added** (a check only, since it breaks the "AI answers alone" rule). If the score jumps, part of the "age signal" is really country.

**Minor checks (one decision-log row each):** survey weights in training; answers as a 1–4 scale; no class balancing (expect accuracy up and balanced accuracy down).

*(to agree: which checks we have time for)*

## What goes in the report (about 1 page)

- A short method paragraph covering steps 1–3.
- One figure: blind guesses vs both models, on balanced accuracy and macro F1.
- One confusion matrix or importance chart.
- A short interpretation, with limitations.
- A decision-log row for each check.

## Questions for Tuesday

- Weights: train without, report both. OK?
- Gradient boosting: worth the time?
- Which checks do we keep?
- Who codes which step?