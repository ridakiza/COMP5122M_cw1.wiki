# Task (c): Grouping People by Who They Trust to Regulate AI

**The question (6 marks):** if we sort people into groups by *whom they trust to regulate AI* (the US, China, the EU, their own government), what kinds of people come out? Then: do young and old people, and different countries, end up in different groups?

**How it will be marked (High band):** a suitable grouping method, a justified number of groups, a sensible way of handling "Not sure", and a clear, insightful description of each group and how it differs by age and country.

**The big difference from tasks (a) and (b):** there is no right answer to guess. We don't tell the computer what the groups are; it finds people with similar answers and puts them together (this is called **clustering**). Our job is to check the groups make sense and then describe them.

```mermaid
flowchart LR
    S1["1. Four answers<br/>trust in US, China,<br/>EU, own government"] --> S2["2. Computer groups<br/>people with similar<br/>answers together"]
    S2 --> S3["3. We name groups<br/>e.g. trusts no one,<br/>from their answers"]
    S3 --> S4["4. Compare groups<br/>by age group<br/>and by country"]
```

Age and country are not used to make the groups, only to compare them afterwards.

## The plan at a glance

1. **Prepare the four trust answers** and decide what to do with "Not sure".
2. **Choose the grouping method.**
3. **Choose how many groups.**
4. **Check the groups are real**, not a fluke.
5. **Name and describe each group.**
6. **Compare the groups by age and country.**

## Step 1: Prepare the answers

Each person answered four questions (Q32a–d): how much do you trust **the US / China / the EU / your own government** to regulate AI? Answers: *a lot*, *somewhat*, *not too much*, *not at all*, or *not sure*.

- **Inputs: only these four questions.** The brief says the groups are "based on whom they trust to regulate AI". Age and country are **not** used to make the groups; they are used afterwards to compare them (step 6). If we put age in, we couldn't then say "this group is younger", because we would have built that in.
- **"Not sure" is a real answer, kept as its own option** (the brief says this). It matters: about 1 in 4 people say "Not sure" to at least one of the four, and about 1 in 25 say it to all four. Dropping them would throw away a big, real group: people with no clear view on who should regulate AI.
- **"Refused":** about 3% refuse at least one question. These are left out; refusing gives no information about trust.
- **Weights:** groups are built without survey weights; when we describe the groups by age and country (step 6), we use the weights so the shares reflect each country's real population. We say this in the decision log.

**Alternatives we test (sensitivity checks):**

- **Drop everyone with any "Not sure"**: do the same trust groups still appear among people with clear views?
- **Answers as a 1–4 scale** (a lot = 4 … not at all = 1) with "Not sure" as a separate yes/no flag, instead of treating every answer as a label. This lets us use a second method (step 2).

## Step 2: Choose the grouping method

- **Main method: k-modes.** It works like the well-known k-means, but for answers that are labels, not numbers. It starts with a few "typical answer patterns", puts each person with the pattern closest to theirs (counting how many of the four answers differ), updates the patterns, and repeats until nothing changes. **Why:** our answers are labels (*a lot*, *somewhat*, …, *not sure*), and k-modes treats "Not sure" as just another answer, which is exactly what the brief asks for. Each group's "typical pattern" is also easy to read (e.g. *US: not at all, China: not at all, EU: not at all, own: not at all*).
- **Comparison method: k-means** on the 1–4 scale version with "Not sure" flags (the step 1 alternative). **Why:** the standard method, and it gives a silhouette score (how well-separated the groups are), which helps choose the number of groups. If both methods find similar groups, we can trust them.
- **Optional check: hierarchical clustering** on a random sample of a few thousand people, drawn as a tree (a dendrogram). It shows how groups merge as you ask for fewer of them, which helps justify the number.
- **Why not others:** DBSCAN looks for dense clouds of points, but with only four questions there are few distinct answer combinations, so it doesn't work well. Gaussian mixtures assume number-like answers. Latent class analysis is a proper statistical option but isn't in scikit-learn; we can mention it as an alternative.
- **In code:** `KModes(n_clusters=k, init="Huang", n_init=10)` from the `kmodes` package; `KMeans` from scikit-learn. Fixed random seed so results can be repeated.

## Step 3: Choose how many groups

The marking scheme asks for a **justified** number of groups, so we don't just pick one; we try 2 to 8 and use three checks.

```mermaid
flowchart LR
    T[Try 2 to 8 groups] --> C1[Score stops improving much: elbow]
    T --> C2[Every group has at least 5% of people]
    T --> C3[Each group can be named clearly]
    C1 --> K[Chosen number]
    C2 --> K
    C3 --> K
```

- **Check 1 – the elbow:** for each number of groups, the computer gives a "mismatch score" (k-modes: how many answers differ from each person's group pattern; k-means: the spread inside groups). The score always improves with more groups, but at some point the gains get small. That bend is the elbow. For k-means we also look at the silhouette score (higher = groups better separated).
- **Check 2 – size:** no group smaller than about 5% of people. A tiny group is usually noise, not a real type.
- **Check 3 – meaning:** each group must have a clear, different trust pattern we can name in a few words. If going from k to k+1 only splits a group into two near-copies, we stay at k.
- **Report:** one small elbow chart (and silhouette for k-means), plus one sentence on why we chose that number. The next-best number goes in the decision log as the alternative, with what changed.

## Step 4: Check the groups are real

Clustering always produces groups, even in random data, so we check ours are real.

- **Same result from different starts:** run k-modes with 10 different random seeds and compare the groupings with the **Adjusted Rand Index** (1 = identical groupings, 0 = no better than chance). High values mean the groups are stable.
- **Same groups in both halves:** split the people randomly in two, group each half separately, and check the same group types appear.
- **Same groups with other choices:** compare the main version with the k-means version and the "Not sure dropped" version (step 1). If the same types (e.g. a "trusts no one" group) appear each time, the typology is solid; any type that only appears in one version is reported as less certain.

## Step 5: Name and describe each group

- **Profile each group:** for each group, the share who trust each of the four (a lot or somewhat), the share "Not sure", and the group's size. Shown as one small heatmap: groups down the side, the four regulators across the top, colour = share who trust.
- **Give each group a short, plain name** based on its pattern. We name what we actually find, but the kinds of types to look out for are: trusts everyone, trusts no one, trusts the West (US, EU) but not China, trusts its own government first, and unsure about all four.
- **Keep names honest:** a name should describe the group's typical pattern, not every member. Mention how mixed each group is (e.g. how many members match the typical pattern on all four answers).

## Step 6: Compare by age and country

```mermaid
flowchart LR
    G["Trust groups<br/>made from Q32a–d only"] --> A["By age group<br/>which groups 18–29s and 65+ fall into most often"]
    G --> C["By country<br/>which groups each country's people fall into most often"]
```

- **By age:** for each age group (18–29, 30–49, 50–64, 65+), the share falling into each trust group, using the survey weights. Shown as one stacked bar chart. Does Gen Z sit more in "trusts everyone" or "unsure"? Do older people sit more in "trusts no one"?
- **By country:** the same, per country, shown as a heatmap (countries down the side, groups across). Look for clear country patterns, e.g. countries where trust in China is common.
- **Is the difference real?** A chi-square test tells us if group membership depends on age (or country). With 28,000 people almost any difference counts as "significant", so we also report **Cramér's V** (0 = no link, 1 = perfect link) to show how *strong* it is.
- **Age inside countries:** countries have very different age mixes, so an age pattern could really be a country pattern. Check whether the age pattern still shows up within a few large countries, or across most of them.
- **Link back:** connect to Part I and to task (a) (e.g. if younger people are less often "unsure", that fits the awareness finding).

## What goes in the report (about 1 page)

- A short method paragraph: inputs, "Not sure" kept, k-modes (and k-means as a check), and why.
- The elbow chart with one sentence justifying the number of groups.
- The group profile heatmap, with a name and size for each group.
- One age figure and one country heatmap, with Cramér's V for each.
- One or two sentences on stability (Adjusted Rand Index, alternative versions).
- Decision-log rows: "Not sure" kept vs dropped, k-modes vs k-means, chosen number vs next best, weights used only for the comparison.