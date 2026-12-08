# Phase II – AI Interaction Log (Team): Hashtag and Emoji Removal

*Concise reconstruction of the AI-assisted work on our Phase II notebook, its visualizations and the accompanying PowerPoint slides. The requests are English paraphrases of our original German prompts. The five entries trace how we investigated hashtag and emoji removal and chose which findings to present.*

### 1. Reproducing the Phase I tweet pairs

**Our request:** “Create an English Jupyter notebook using our Phase I model version, preprocessing and deletion rules. Compare each original tweet with its version without explicit irony hashtags or without emojis. Evaluate the edits separately and show the count and change in P(irony) for every affected tweet. Explain the code with lowercase comments without a final period.”

**AI's response:** Reused the pinned Twitter-RoBERTa checkpoint and the rules for removing `#irony`, `#sarcasm` and `#not`, or all emojis. Both experiments started from the original tweet. The notebook displayed the full text pairs and scores for 424 hashtag edits and 88 emoji edits. AI checked the individual scores against the saved Phase I outputs to six decimal places.

**What we kept:** The full paired results, including edits that changed the score without crossing the classification threshold. These pairs became the common input for both Phase II methods.

### 2. Testing whether signed token contributions agree with cue removal

**Our request:** “Test Hypothesis 1 with Integrated Gradients. Use a consistent, documented reference and a signed score for irony versus non-irony. Combine the subtokens of each removed cue. Plot one point per tweet with the cue contribution on the horizontal axis and P(irony before) minus P(irony after) on the vertical axis. Look closely at opposite signs.”

**AI's response:** Used the irony logit minus the non-irony logit as the target. For the reference, it replaced every content-token embedding with the model's mask embedding while retaining positions and boundary tokens. The signs agreed in 307 of 424 hashtag edits and 70 of 88 emoji edits. AI also investigated tweet 96, where deleting 😥 exposed a username to the mention-normalization rule. Holding that username fixed reduced the probability drop from 19.7 to 11.2 percentage points.

**Our takeaway:** Inspect the text the model actually receives when an attribution and a deletion disagree. In tweet 96, preprocessing explained part of the drop, and the sign disagreement persisted after the additional check.

### 3. Comparing layers 1, 6 and 12 with a joint UMAP

**Our request:** “Test Hypothesis 2. For each original and edit, extract the first-token vector from layers 1, 6 and 12. Measure the cosine distance in each layer and its association with the absolute score change. Show one layer-12 UMAP with originals and edits projected together and arrows for selected pairs.”

**AI's response:** Defined a large change as the top quarter of absolute score changes within each intervention and also reported all affected tweets. It compared Spearman correlations using paired bootstrap samples. Among the large changes, the correlation rose from 0.02 in layer 1 to 0.57 in layer 12 for hashtags (106 tweets), and from −0.03 to 0.83 for emojis (22 tweets). AI fitted one joint UMAP and selected an example near the 90th percentile of score change for each intervention.

**What we kept:** The UMAP for locating individual pairs and the cosine distances in the original 768-dimensional space for testing the hypothesis. Reporting the subgroup sizes makes the uncertainty around the 22 emoji cases visible.

### 4. Following the same tweets through both methods

**Our request:** “Start with the 😘 tweet from Phase I. Show its colored token contributions and its positions before and after deletion on the UMAP. Compare it with a tweet whose score barely changes. Add hover details with the tweet text, removed cue and both scores so we can explore other cases.”

**AI's response:** Paired tweet 693, “@user just trying to confuse you all 😘”, with tweet 365, a non-ironic tweet ending in 😂. It selected the comparison tweet by the smallest absolute score change among other non-ironic tweets ending in a single emoji. Removing 😘 raised P(irony) from 0.3332 to 0.6941, while removing 😂 shifted it from 0.1034 to 0.0998. AI displayed both token explanations on a shared color scale, reused the layer-12 map and tested the hover details in a browser.

**Our takeaway:** The kiss emoji had the larger signed contribution in magnitude and its removal produced the larger layer-12 displacement. The hover view lets a reader inspect whether that pattern also holds for other tweets.

### 5. Choosing notebook figures for the Phase II presentation

**Our request:** “Create a PowerPoint for our recorded presentation that matches the look of our first deck. Reuse the opening slide and change Phase I to Phase II. Add two slides covering the notebook’s main findings. Choose the figures you think matter most and explain what the audience can see in each one.”

**AI's response:** Reused the original title slide and selected one notebook figure for each hypothesis. The first results slide used the Integrated Gradients scatter plots to show where cue contributions and deletion effects agreed or pointed in opposite directions. The second used the layer-12 UMAP to revisit the kiss-emoji tweet and placed the layer-1 and layer-12 correlations beside the map. AI also added speaker notes with cues for pointing to the dots, crosses and arrows during the recording.

**What we kept:** The two figures serve different purposes in the presentation. The scatter plots summarize the pattern across tweets, while the UMAP arrow brings the audience back to the example from Phase I. The correlations beside the map give the numerical evidence for the layer comparison.

### Brief reflection

We specified the paired comparisons, the two explanation methods and the Phase I example to revisit. AI implemented the analyses and made choices that affect their interpretation, including the masked reference, the cutoff for large changes and the comparison-tweet selection rule. Documenting those choices made the figures easier to check. Tweet 96 provided a concrete reason to inspect preprocessing, and the layer comparison showed why the numerical analysis needs the original vectors even when a two-dimensional map is easier to present.
