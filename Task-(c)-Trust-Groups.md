# Task (c): Grouping People by Who They Trust to Regulate AI

**The question (6 marks):** if we sort people into groups by *whom they trust to regulate AI* (the US, China, the EU, their own government), what kinds of people come out? Then: do young and old people, and different countries, end up in different groups?

**How it will be marked (High band):** a suitable grouping method, a justified number of groups, a sensible way of handling "Not sure", and a clear, insightful description of each group and how it differs by age and country.

**The big difference from tasks (a) and (b):** there is no right answer to guess. We don't tell the computer what the groups are; it finds people with similar answers and puts them together (this is called **clustering**). Our job is to check the groups make sense and then describe them.

```mermaid
flowchart LR
    S1["1. Four answers<br/>trust in US, China,<br/>EU, own government"] --> S2["2. k-means groups<br/>people with similar<br/>answers (8 groups)"]
    S2 --> S3["3. Name groups<br/>from their average<br/>trust per regulator"]
    S3 --> S4["4. Compare groups<br/>by country<br/>and by age"]
```

Age and country are not used to make the groups, only to compare them afterwards.

All code is in `src/d_b2.ipynb`, in the task (c) section (Steps 1–8). Every name ends in `_c` so nothing clashes with tasks (a) and (b).

## The plan at a glance

1. **Prepare the four trust answers** and handle "Not sure" and refusals.
2. **Turn the answers into numbers** and choose the grouping method (k-means).
3. **Choose how many groups** (k = 8, by silhouette score).
4. **Check the groups are real**: stability, refusals, how distinct they are.
5. **Name and describe each group** (Figure 6, Table 3).
6. **Compare the groups by country and age** (Figure 7), including age inside countries.
7. **Try alternatives**: other "Not sure" handling, k-modes, Ward, PCA and MCA.

## Step 1: Prepare the answers

Each person answered four questions (Q32a–d): how much do you trust **the US / China / the EU / your own government** to regulate AI? Answers: *a lot*, *some*, *not too much*, *no trust at all*, or *not sure*.

- **Inputs: only these four questions.** The brief says the groups are "based on whom they trust to regulate AI". Age and country are used afterwards to compare the groups. If they were inputs, we couldn't then say "this group is older", because we would have built that in.
- **"Not sure" is a real answer and is kept.** 23.5% of people say "Not sure" at least once. Dropping them would throw away a large, distinct group: people with no clear view on who should regulate AI.
- **Refusals are dropped.** 751 people (2.7%) refused at least one of the four questions; a refusal says nothing about trust. That leaves **27,582 people**. A check in Step 4 confirms that adding the partial refusers back changes nothing.
- **Weights:** the groups are built **without** survey weights, since they describe patterns of answers, not population sizes. The weights are used when describing groups by country and age (Step 6), so shares reflect each country's real population. Weights were already checked in Part I.

## Step 2: Turn the answers into numbers and choose the method

**Main method: k-means.** It puts people around a set of cluster centres (the average answers of each group), moves each person to their nearest centre, updates the centres, and repeats until nothing changes. It is fitted 10 times from different random starts (seed 42) and the best run is kept.

k-means needs numbers, so each person is described by **8 numbers**:

- **4 trust scores:** a lot = 4, some = 3, not too much = 2, no trust at all = 1. This keeps the order of the answers, so "a lot" vs "some" counts as a smaller difference than "a lot" vs "none".
- **"Not sure" gets the middle score (2.5)** so it doesn't pull a person towards trust or distrust...
- **...plus 4 yes/no "Not sure" columns**, one per question. Without these, someone who is unsure about everything would look the same as someone giving genuine middle answers. With them, "Not sure" forms its own signal.

```mermaid
flowchart LR
    A["Answer: Not sure<br/>to China"] --> B["China score = 2.5"]
    A --> C["China Not sure = 1"]
    D["Answer: Some trust<br/>in EU"] --> E["EU score = 3"]
    D --> F["EU Not sure = 0"]
```

**Why k-means and not k-modes?** We originally planned k-modes (which treats answers as labels) and still try it in Step 7. But k-modes only counts how many answers differ, so it can't tell that "a lot" vs "some" is a smaller gap than "a lot" vs "none". With only four questions, people differ from a group pattern by 0–4 answers, so many are tied between groups (about 30% in our run). The scored version keeps the order and avoids the ties, while the extra columns still treat "Not sure" as its own answer.

**Why not others:** DBSCAN looks for dense clouds of points, but with four questions there are only a few hundred distinct answer combinations, so it doesn't work well. Gaussian mixtures assume smooth numeric data. Latent class analysis is a proper statistical option for survey answers but isn't in scikit-learn; it can be mentioned as an alternative.

## Step 3: Choose how many groups

The marking scheme asks for a **justified** number of groups, so we try **2 to 11** and use three checks.

```mermaid
flowchart LR
    T[Try 2 to 11 groups] --> C1[Highest silhouette score]
    T --> C2[Every group at least 5% of people]
    T --> C3[Each group can be named clearly]
    C1 --> K[k = 8]
    C2 --> K
    C3 --> K
```

- **Check 1 – silhouette score:** for each person, how close they are to their own group compared with the next-nearest one (−1 to 1, higher = clearer groups). It is worked out on the same random 5,000 people for every k, because the full score is slow. **k = 8 has the highest score (0.275).** That is a modest score, typical for survey answers, where opinions shade into each other.
- **Inertia** (spread inside groups, the "elbow") is also plotted, but it always falls as k grows and has no clear bend, so it is only shown for reference.
- **Check 2 – size:** the smallest group at k = 8 has 7.5% of people, so no group is just noise.
- **Check 3 – meaning:** all 8 groups have a clear, different trust pattern. At **k = 7**, one group (C3, "trusts own government most") doesn't merge with a near-copy; it splits between two others (43% and 37%), so a real type would be lost. This is why k = 8 is kept over k = 7.

## Step 4: Check the groups are real

Clustering always produces groups, even in random data, so we check ours.

- **Different random starts:** refit with 30 other seeds and compare with the main result using the **Adjusted Rand Index** (ARI: 1 = identical groupings, 0 = no better than chance). Mean **ARI 0.73**: the main types keep coming back, with some reshuffling at the edges.
- **Near a boundary:** a person is "near a boundary" if their second-nearest centre is less than 10% further away than their own. **10.2%** of people are; most sit between neighbouring types (e.g. two "trusting" groups).
- **Silhouette per group:** C4 (unsure about all) is the clearest group; C0, C3 and C6 are the blurriest, which matches the near-boundary and k = 7 results.
- **Refusals added back:** everyone who refused 1–3 questions is placed in their nearest group, using only the questions they answered. No group's size changes by more than **0.26 percentage points**, so dropping them doesn't bias the results.

## Step 5: Name and describe each group

Each group is named from its **average trust per regulator** (4 = a lot, 1 = none), worked out from the original answers with "Not sure" left out. Above 2.5 leans to trust, below 2.5 leans to distrust.

| Group | Size | Name |
|---|---|---|
| C0 | 9.1% | Trusts US and China, not own government |
| C1 | 17.3% | Distrusts all |
| C2 | 14.8% | Trusts all but China |
| C3 | 7.9% | Trusts own government most |
| C4 | 10.0% | Unsure about all |
| C5 | 15.3% | Trusts only EU and own government |
| C6 | 7.5% | Trusts all but the US |
| C7 | 18.1% | Trusts all |

- **Figure 6** is a heatmap: groups down the side, regulators across, blue = trusted, red = distrusted, white = split. C4's row is grey and shows the % answering "Not sure", because an average would rest on very few answers.
- **Table 3** lists each group's name and size, next to Figure 6.
- **Names stay honest:** a name describes the group's typical pattern, not every member. The answer panels in Step 7 show the full spread of answers behind each average.

## Step 6: Compare by country and age

```mermaid
flowchart LR
    G["Trust groups<br/>made from Q32a–d only"] --> C["By country<br/>countries grouped by<br/>their mix of groups"]
    G --> A["By age group<br/>pooled, then<br/>inside each country"]
```

- **How strong is the link?** With 27,000 people almost any difference is "significant", so we report **Cramér's V** (from a chi-square test; 0 = no link, 1 = perfect link). **Country 0.25, age 0.13**: country matters about twice as much as age.
- **By country:** each country is described by its weighted share in each of the 8 groups. **Ward hierarchical clustering** joins the most similar countries first; the tree is cut into **4 country groups**. The tree's order and groups are reused directly in Figure 7, so nothing is hard-coded (decision log D5).
  - Group 1: Nigeria, Indonesia, Kenya, South Africa
  - Group 2: India, Israel, Japan, South Korea
  - Group 3: Canada, Germany, Netherlands, Sweden, UK, Poland, Australia, France
  - Group 4: Greece, Hungary, Italy, Spain, Argentina, Brazil, Mexico, Turkey
- **By age (pooled):** the weighted share of each age group (18–29, 30–49, 50–64, 65+) in each trust group.
- **Figure 7** shows both: stacked bars per country, sorted into the 4 country groups, plus one bar per age group. Colours follow the meaning: blue = trusts all, red = distrusts all, grey = unsure (decision log D7).
- **Age inside countries (decision log D6):** countries have very different age mixes, so a pooled age pattern could really be a country pattern. For each country with at least **50 people aged 65+** (21 countries; Indonesia, Kenya and Nigeria are left out), we fit a straight line through the four age groups. Its slope is the **step change**: the average change in a group's share from one age group to the next. Above +1 point counts as rising, within ±1 as stable, below −1 as falling.
  - **Real age effects:** C4 (unsure) **rises with age in 16 of 21 countries**; C7 (trusts all) **falls in 16**.
  - **Partly a country-mix effect:** C5 rises clearly in the pooled data but is **stable in 11 of 21 countries**. Older respondents come much more often from Group 3 countries, where C5 is common (**44% of 65+ vs 24% of 18–29s**). C1 is mixed too: it rises in 13 countries and falls in 7.
  - Line charts show C5 and C1 by age in the countries where they rise or fall fastest, against the pooled line.

## Step 7: Alternatives and checks

Each one changes a single thing and is compared with the main result.

- **Other "Not sure" handling:** (a) Not sure = 2.5 with no extra columns, and (b) anyone with a "Not sure" dropped, each refitted with k = 8. Without the columns, the "unsure about all" people get mixed in with genuine middle answers, which is why the main version keeps them.
- **k-modes (k = 6):** about 30% of people are tied between groups, and it agrees only weakly with k-means (**ARI 0.23**). Only its "all Not sure" type maps cleanly onto a k-means group (C4); the others spread across 2–3 groups. Results can differ slightly between computers even with the same seed.
- **Ward hierarchical clustering** on the same 5,000 people, cut at 8 groups, compared with k-means by ARI.
- **Answer panels:** each group's full mix of answers per regulator, as a more detailed alternative to Figure 6.
- **PCA (2D and 3D):** squashes the answers to 2 or 3 dimensions so the groups can be plotted. It keeps only **28% (2D) and 39% (3D)** of the variation, so the groups overlap on screen. This is why the report uses Figure 6 instead.
- **MCA** (the version of PCA made for categorical answers): its first dimension mostly counts how many "Not sure" answers a person gave, so it separates C4 from everyone else but not the trust types from each other.

None of these plots are in the report; their key numbers are.

## What goes in the report (about 2 pages)

- **Method:** inputs, "Not sure" kept (score 2.5 + yes/no columns), refusals dropped, k-means, and k = 8 by silhouette (0.275), with the k = 7 split.
- **Figure 6** (group profiles) and **Table 3** (names and sizes).
- **Figure 7** (country groups and age), with Cramér's V for each.
- **Age:** real age trends (C4 up, C7 down within most countries) vs the country-mix effect (C5, Group 3: 44% vs 24%).
- **Alternatives and checks:** seed ARI 0.73, near-boundary 10.2%, refusals 0.26 points, k-modes (ties, ARI 0.23), PCA/MCA.
- **Limitations:** modest silhouette, overlapping types, three countries too small for the age check.
- **Decision-log rows:** D5 countries, D6 age, D7 visuals (plus the earlier rows on "Not sure", method and k). **AI-log entries** on the k = 7 check, naming and net trust.
- Step 8 of the notebook prints every number quoted in the report, so it can be checked against the text.