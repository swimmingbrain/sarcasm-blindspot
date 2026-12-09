# AI Reflection – Phase I

**AI-aided Pair:**
- Cedric Hempe – k12438455
- Erik Ludescher – k52211122

## Our Experience with GenAI

During Phase I, we mainly used ChatGPT to help us with coding, finding a suitable model, creating visualizations, and understanding our results.

At first, we planned to use a sentiment classifier to investigate sarcasm. After looking more closely at the available models and datasets, we realized that an irony detection model would fit our investigation better, so we decided to switch.

AI was especially useful for working with the TweetEval dataset, implementing experiments, and creating visualizations. We investigated how removing hashtags and emojis affects the model's predictions, but also looked at word clusters and how different words influence the detection of irony. ChatGPT helped us implement K-means clustering, create heatmaps, and compare words associated with correct and incorrect predictions.

Based on these findings, we developed additional experiments to investigate the model's sensitivity to linguistic cues. For example, we compared ironic and non-ironic sentences containing the same positive words and tested how removing individual words or punctuation changed the predicted irony probability. AI helped us generate test sentences, implement the comparisons, and interpret the resulting plots.

However, not everything AI suggested worked as expected. Some code contained errors or needed adjustments, and several visualizations were initially too complicated or did not clearly show what we wanted to investigate. We had to refine our prompts, modify the code, and decide which visualizations were actually useful.

We also noticed that AI sometimes suggested interpretations that went beyond what our results could support. For example, identifying word clusters does not necessarily mean that the model internally represents these words similarly. We therefore had to question the explanations, check the results, and design additional experiments to better understand the observed behavior.

Overall, GenAI saved us quite some time, especially with coding, debugging, and developing new ideas for our analysis. It also helped us move from simple visualizations toward more detailed investigations. However, we learned that AI-generated code and interpretations should not be accepted without verification. We still needed to understand the methods, critically evaluate the findings, and make the final decisions ourselves.

# AI Reflection - Phase II

**AI-aided Pair:**
- Braian Palku – k52213163
- Lukas Steu – k51843919


## Our Experience with GenAI

During Phase II, we used different models from ChatGPT, namely GPT-6.1 Sol and GPT-6.2 with different thinking levels ranging form Medium to Extra High.

We asked for an English notebook with lowercase code comments and specified the model version, preprocessing and deletion rules from Phase I as we wanted to have everything in one notebook again. We wanted to include tweets whose irony score changed even when their predicted class stayed the same. AI implemented hashtag and emoji removal as separate comparisons and checked each score against the saved Phase I results. The values matched to six decimal places, giving us a consistent set of tweet pairs for both methods.

Later on we specified the two axes and asked AI to examine cases where a cue’s signed contribution and the observed effect of deleting it pointed in opposite directions. AI chose a masked reference and summed the subtoken contributions for each removed cue. In tweet 96, deleting 😥 also changed how preprocessing handled the adjacent username. When AI held the username fixed, the drop in irony probability fell from 19.7 to 11.2 percentage points. This case showed us why we needed to inspect the text that actually reached the model when interpreting a disagreement.

Afterward we asked AI to measure the cosine distance between the original and edited first-token vectors in layers 1, 6 and 12 and to project the final-layer vectors onto a shared UMAP. Our prompt left the meaning of a “large score change” open, although we tried to nudge it in a direction. AI used the top quarter of absolute changes within each edit type and also reported results for all affected tweets. That cutoff left just 22 emoji cases in the large-change group. Reporting the group size and paired bootstrap intervals helped us judge the uncertainty around the layer comparison.

We then chose the 😘 tweet from Phase I and asked for a comparison where removing an emoji barely changed the score. AI selected tweet 365 because deleting its 😂 produced the smallest absolute score change among the other non-ironic tweets ending in a single emoji. A shared color scale let us compare token contributions across both tweets. Hovering over other pairs on the UMAP revealed the tweet text, the removed cue and both scores, so we could explore how well the two examples reflected the wider pattern.

At last, we asked AI to match the Phase I deck, reuse its title slide and choose the figures for two results slides. It selected the Integrated Gradients scatter plots to show how often attribution and deletion agreed across tweets. The UMAP then brought the audience back to the 😘 example. Placing the correlations beside the map let us explain the layer comparison using distances measured in the original model vectors.
