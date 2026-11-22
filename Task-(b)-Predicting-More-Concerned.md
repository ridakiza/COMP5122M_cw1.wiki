<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Task (b): Predicting "More Concerned than Excited"</h1>
<p><strong>The question (14 marks):</strong> can we predict who is more concerned than excited about AI (Q31)? And what matters more for that: who people are (demographics) or what else they think about the world (wider attitudes)?</p>
<p><strong>How it will be marked (High band):</strong> a well-built pipeline, a target that is justified <em>and</em> checked with other versions, a clear comparison of models and of groups of input questions, a good explanation of the result, a look at where the best model goes wrong, and honest limitations. As in task (a), the model won't be very accurate and that's fine.</p>
<h2>The plan at a glance</h2>
<ol>
<li><strong>Define the target</strong>: what exactly counts as "concerned".</li>
<li><strong>Choose the inputs</strong>: which questions count as demographics and which as wider attitudes.</li>
<li><strong>Blind-guess baseline</strong>: the score to beat.</li>
<li><strong>Train the models</strong>: at least two.</li>
<li><strong>Test the models</strong>: on people they have never seen.</li>
<li><strong>Demographics vs attitudes</strong>: which group of questions predicts better.</li>
<li><strong>Where the best model fails</strong>: who it gets wrong, and why.</li>
</ol>
<p>Steps 1–3 set up a fair test, 4–6 measure the result, and 7 explains the mistakes.</p>
<h2>Step 1: Define what we're predicting</h2>
<p>Q31 has three answers: <em>more concerned than excited</em>, <em>more excited than concerned</em>, and <em>equally both</em>. The brief warns that "equally" is the most common answer (about 47% of people), so how we handle the three answers matters a lot.</p>
<pre><code class="language-mermaid">flowchart LR
    C[More concerned than excited] --&gt; Y[YES: concerned, about 35%]
    E[Equally concerned and excited] --&gt; N[NO: not concerned, about 65%]
    X[More excited than concerned] --&gt; N
    D[Don't know / Refused] --&gt; O[Left out of this task]
</code></pre>
<p>In short: the model only answers one question, "is this person more concerned than excited, yes or no?"</p>
<ul>
<li><strong>Main choice: a yes/no target.</strong> Yes = more concerned than excited. No = everyone else ("equally" and "more excited" together). <strong>Why:</strong> it is exactly the question the brief asks ("is someone more concerned?"), and it gives a usable split of roughly one-third yes, two-thirds no.</li>
<li><strong>"Don't know" / "Refused" on Q31: left out.</strong> In task (a) we kept "Don't know" because it was an input. Here it would be the thing we're guessing, and a "Don't know" person isn't "not concerned", so counting them as "no" would be wrong.</li>
<li><strong>What this means for scoring:</strong> "no" is the bigger group, so always guessing "not concerned" gets about 65% accuracy but only 50% balanced accuracy. That 65% sounds good but means nothing, which is the trap the brief points at. So the main scores are <strong>balanced accuracy</strong> (right for each group, averaged so both count equally) and <strong>F1 for the "concerned" group</strong> (how well we find concerned people without too many false alarms), not plain accuracy.</li>
<li><strong>Weights:</strong> same as task (a): learn without survey weights, report scores with and without them, and say which we chose.</li>
<li><strong>Split:</strong> 80% to learn from, 20% to test on. The brief says to keep the same mix of <strong>countries and of the target</strong> in both parts (called stratifying), so the share of concerned people is the same in each.</li>
</ul>
<p><strong>Sensitivity check (the brief asks for this):</strong> we redo the whole thing with two other target definitions and see if the conclusion changes.</p>
<ul>
<li><strong>"Equally" dropped:</strong> only <em>more concerned</em> vs <em>more excited</em>. A cleaner contrast, but it throws away about half the people.</li>
<li><strong>All three answers kept:</strong> predict concerned / equally / excited, like the four age groups in task (a).</li>
</ul>
<p>If "demographics vs attitudes" comes out the same way under all three definitions, the finding is solid. If it flips, that is a finding in itself and we report it.</p>
<h2>Step 2: Choose the inputs</h2>
<p>The brief asks: do <strong>demographics</strong> (who people are) or <strong>wider attitudes</strong> (what else they think about the world) matter more? So we sort the inputs into named groups ("blocks") and test each block on its own and together. We pick the questions ourselves from the data dictionary, so each one needs a reason.</p>
<pre><code class="language-mermaid">flowchart TD
    A["A: Demographics&lt;br/&gt;age, gender, education,&lt;br/&gt;income, religion, internet"] --&gt; V
    B["B: Wider attitudes&lt;br/&gt;threats, trust in people,&lt;br/&gt;economy, democracy"] --&gt; V
    C["C: Country"] --&gt; V
    V{Build 4 versions} --&gt; V1[A only]
    V --&gt; V2[B only]
    V --&gt; V3[A + B]
    V --&gt; V4[A + B + country]
</code></pre>
<p>In short: instead of one model with everything, we build four versions that see different groups of questions, so we can tell which group does the work.</p>
<ul>
<li><strong>Block A – Demographics:</strong> age group, gender, education level (all cleaned in Part I), income (above or below the country's middle, so it means the same everywhere), how important religion is, and how often people use the internet. <strong>Why:</strong> the standard "who people are" questions, asked in (almost) every country.</li>
<li><strong>Block B – Wider attitudes:</strong> how big a threat people see in false information online, climate change, the global economy, infectious disease and terrorism; whether most people can be trusted; how the national economy is doing; and satisfaction with democracy. <strong>Why:</strong> these are the "worldview" topics the brief names. People who worry about one threat may worry about AI too, and people who trust others or institutions may feel safer about new technology.</li>
<li><strong>Block C – Country:</strong> kept separate, because it is neither a personal trait nor an attitude, and countries differ a lot on Q31. We report results with and without it.</li>
<li><strong>Left out of the main model, on purpose:</strong> the other AI questions (Q30 heard about AI, Q32 trust to regulate). They are so close to the target that they would win easily and hide the demographics-vs-attitudes question. We add them as an extra check in step 6.</li>
</ul>
<p><strong>Traps and how we handle them:</strong></p>
<ul>
<li><strong>Ideology</strong> (left–right) isn't asked in India, Indonesia or Kenya and uses a different scale in Japan and South Korea. Main model: left out. Alternative: add it, only for the countries that have it.</li>
<li><strong>Climate detail questions</strong> (Q38–43) are only asked in nine countries, and <strong>urbanicity</strong> in eight, so they are left out.</li>
<li><strong>Internet use</strong> isn't asked in Australia: we add a "not asked" category instead of dropping Australians.</li>
<li><strong>Australia</strong> stores age and gender in separate columns: already merged in Part I.</li>
<li><strong>"Don't know"</strong> on an input stays as its own answer, like task (a).</li>
</ul>
<h2>Step 3: Blind-guess baseline</h2>
<p>Same idea as task (a): a computer rule that ignores everyone's answers, so we know the score to beat.</p>
<ul>
<li><strong>Rule 1 – always guess the biggest group:</strong> about 35% of people (leaving out "Don't know") are more concerned, so always guessing "not concerned" gets <strong>about 65% accuracy but only 50% balanced accuracy</strong>, and 0 F1 for the concerned group (it never finds a single one).</li>
<li><strong>Rule 2 – random guessing</strong> at the real rates: about 50% balanced accuracy, showing what pure luck looks like.</li>
<li><strong>Rule 3 – country only:</strong> guess each person's answer from their country's most common answer. This is a tougher, smarter baseline. If a model can't beat "just knowing the country", the personal questions add little.</li>
</ul>
<p>Each sensitivity-check target (step 1) gets its own baselines, because the bar changes when the groups change.</p>
<p><strong>In code:</strong> <code>DummyClassifier(strategy="most_frequent")</code> and <code>strategy="stratified"</code>, plus a one-line country lookup.</p>
<h2>Step 4: Train the models</h2>
<p>The brief asks for <strong>at least two models</strong>. We use the same pair as task (a), so the two tasks read consistently.</p>
<ul>
<li><strong>Model 1 – logistic regression.</strong> Gives each answer a weight that pushes towards "concerned" or away from it. <strong>Why:</strong> easy to read, so we can see which questions matter and in which direction, which is exactly what "demographics or attitudes?" needs.</li>
<li><strong>Model 2 – random forest.</strong> Many small decision trees that vote. <strong>Why:</strong> picks up combinations (e.g. older <em>and</em> worried about misinformation) that model 1 can't. If it does no better, the pattern is simple, which is a finding.</li>
<li><strong>Optional model 3 – gradient boosting</strong> (trees built one after another, each fixing the last one's mistakes). Often the strongest on survey data; worth adding if there's time.</li>
<li><strong>Why not others:</strong> deep learning is banned; k-nearest neighbours, SVMs and naive Bayes have the same problems as in task (a).</li>
</ul>
<p><strong>Settings:</strong></p>
<ul>
<li><strong>Balanced class weights</strong>, so the model doesn't just guess "not concerned" for everyone.</li>
<li><strong>Dials chosen by the 5-part check</strong> (5-fold cross-validation) on the learning group only, keeping whichever scores best on balanced accuracy. The test group stays untouched.</li>
<li>Logistic regression: how cautious it is (C: 0.01, 0.1, 1, 10). Random forest: about 300 trees, depth 5, 10 or no limit, fixed random seed.</li>
<li><strong>Same split for every model and every block</strong>, so all scores compare directly.</li>
</ul>
<p><strong>What gets trained:</strong> each model on Block A alone, Block B alone, A + B, and A + B + country. That is the "comparison of feature blocks" the marking scheme asks for.</p>
<h2>Step 5: Test the models</h2>
<p>Every model guesses for the 20% test group it has never seen. The test group is used once, after all dials are chosen.</p>
<ul>
<li><strong>Main scores:</strong> balanced accuracy and F1 for the concerned group. Plain accuracy is shown but isn't the headline, because guessing "not concerned" for everyone already gets 65%.</li>
<li><strong>ROC-AUC:</strong> how well the model ranks people from "most likely concerned" to "least likely", whatever cut-off we pick (0.5 = coin flip, 1 = perfect). Useful because it doesn't depend on one cut-off.</li>
<li><strong>Confusion matrix:</strong> a small grid of real answer vs guess, so we see how many concerned people were missed and how many false alarms there were.</li>
<li><strong>Stability:</strong> cross-validation scores with their spread (e.g. "0.60 ± 0.01"), and the split redone with 3 random shuffles.</li>
<li><strong>Weights:</strong> scores reported unweighted (main) and weighted.</li>
<li><strong>Model comparison:</strong> if two models' scores sit within each other's spread, call it a tie and prefer the simpler one.</li>
</ul>
<h2>Step 6: Demographics vs attitudes</h2>
<p>This is the core answer to the brief.</p>
<pre><code class="language-mermaid">flowchart LR
    D[Score: demographics only] --&gt; Q{Which one is further above&lt;br/&gt;the blind-guess score of 50%?}
    A[Score: attitudes only] --&gt; Q
    Q --&gt; W[That block wins]
</code></pre>
<p>Then A + B together: if it beats both, they each add something; if not, they overlap.</p>
<ul>
<li><strong>Compare the blocks:</strong> demographics alone vs attitudes alone, each against the baseline. Whichever beats the baseline by more matters more. Then A + B together shows whether they add to each other or overlap.</li>
<li><strong>Check which questions drive it:</strong> for logistic regression, look at the weights; for random forest, shuffle one question at a time and see how much the score drops (permutation importance). If the top questions are mostly attitudes (say, misinformation threat), that backs up the block result.</li>
<li><strong>Country:</strong> compare A + B with and without country. A big jump means much of the difference is about where people live, not who they are or what they think.</li>
<li><strong>Extra check – add the other AI questions</strong> (Q30, Q32). Expect a jump. It shows how much closer AI-specific views are to Q31 than general worldview, and puts the demographics-vs-attitudes gap in proportion.</li>
<li><strong>Sensitivity check:</strong> repeat the block comparison for the other two targets from step 1 ("equally" dropped, all three answers). If the winner is the same each time, the conclusion is solid.</li>
<li><strong>Ideology alternative:</strong> add left–right ideology for the countries that have it and see if attitudes pull further ahead.</li>
</ul>
<h2>Step 7: Where the best model fails</h2>
<p>The brief asks us to <strong>analyse where the best model fails</strong>, not just report a score. Take the best model from step 6 and look at the people it gets wrong.</p>

  | Model guessed: concerned | Model guessed: not concerned
-- | -- | --
Really concerned | Correct | Missed a concerned person
Really not concerned | False alarm | Correct


<p>Step 7 looks at who lands in the two wrong boxes (country, age, the "equally" people), and why.</p>
<ul>
<li><strong>Missed concerned people vs false alarms:</strong> which mistake is more common, and what do those people have in common?</li>
<li><strong>By country:</strong> balanced accuracy per country. Expect it to work much better in some countries than others, which says the drivers of AI concern aren't the same everywhere.</li>
<li><strong>By age, gender and education:</strong> does it fail more for some groups (e.g. young people, or people with less education)?</li>
<li><strong>The "equally" people:</strong> with the yes/no target, "equally" counts as "no". Check how many false alarms are "equally" people; if most are, the line between concerned and equally is blurry, which links back to the target choice in step 1.</li>
<li><strong>Most confident mistakes:</strong> look at a handful of people the model was very sure about and still got wrong. They often show something the inputs can't capture.</li>
</ul>
<p><strong>Limitations to discuss:</strong> only one survey question as the target; attitudes asked in different ways and languages across countries; some questions missing in some countries; and "concerned" is a feeling that our demographic and worldview questions can only partly explain.</p>
<h2>What goes in the report (about 2–2.5 pages)</h2>
<ul>
<li>A short method paragraph: target definition, blocks, models, split and weights, and why.</li>
<li>One figure: balanced accuracy (or AUC) for each block and model against the baselines.</li>
<li>One figure or short paragraph on the top questions (importance).</li>
<li>A short sensitivity-check paragraph: do the other targets change the answer?</li>
<li>An error-analysis paragraph, with the per-country figure if space allows.</li>
<li>Limitations, plus decision-log rows for each alternative tried.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>