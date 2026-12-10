---
title: 'Natural Language Autoencoders experiment'
date: 2026-12-10
description: ''
tags: []
draft: false
---

## Background
I wanted to apply to Neel's MATS stream, just because the sprint project was an enticing excuse to get hands-on with interpretability.
https://gemini.google.com/app/f3a502106a8178ee

### First contact with NLAs
The details of why this came to be would be a separate process writeup. Briefly, it was because I tried applying to SPAR earlier and one project was on probes vs NLA, so I looked into the paper and played around on Neuronpedia trying to catch the model contemplating saying something that is not true, i.e. say 2+2= something that's not 4 when threatened with shutdown. That could be appendix. I did that because the example demo was for 1+1, but the model ended up not lying for 2+2. In retrospect, it is known that the verbalisations from activations often get detailed facts wrong, but are more accurate for theme-like statements. 

The main problem with using the demo was that reading and understanding the claims at each token position was difficult for me, in particular knowing what to trust. For reference of confidence, the demo uses the Activation Reconstruction mean squared error (MSE), which is the Euclidean distance between two vectors squared. Intuitively, the lower the error, the closer to the original activation the verbalisation would be, and less information is lost. This is where the can of worms opens up for me: if the activation is meant to carry information for computation, it doesn't always need to represent the exact details, some facts may be more effective at reconstructing a vaguely resemblant activation even if the downstream result is different. I found myself reaching for knowledge representation theories a lot, particularly thinking if the NLA is trying to find a mapping between manifolds of the model's thought and a structure in English, though I don't know. Also curious if this is consistent across languages. But not so well-versed in those theories yet. (Thought: what actually happens when you continue the run with the activation reconstruction? What actually goes wrong in the end? Maybe that's a better measure of confidence - but if you train it with, it might reward hack? Just because it's a new moving part)

(The format itself was pretty confusing to read too, not immediately usable to a newbie. "reddit bot troll post bot challenge" etc etc)

Confabulation was my favourite word at the time: a post-hoc explanation of actions taken that is not grounded in knowing actual reasons. NLA confabulations has a section in the original blog post, where they found that thematic claims were more often true than specific details. The examples used were from history text and it would get specific names wrong. Basically, the NLA hallucinated about what the model was thinking, though I am not sure that you can say it hallucinated because the given objective to the NLA was to just recreate the activation in the residual stream, it has been optimised to just represent the activation in natural language well.
(If you know the study where Pink Floyd music was reconstructed from the brain activity of someone listening to it, the concept is similar) (they did use the same transformer base so it kind of interprets the structure similarly but is this proven? did they try with a different one and got worse?)

Token positions where the NLA is run on varied the result you get due to the causal mask that only allows attention to look backwards at a certain position in the text. Tried varying it to be mid-sentence, post-question, tags like `<assistant_turn>`. Anthropic researchers say that the repeated claims are more likely to be factually true (knowable from the context as well? but that is not useful.) As I'm writing this, I hypothesise that the reason is that the same piece of information was retained throughout the residual stream so less likely to be a "stray thought" from the individual token combinations, with new tokens changing what it thinks about maybe because of it actually just thinking to predict the next token. This is useful later. (the grammar/syntax stuff)


## MATS
Neel detailed his focus on pragmatic interpretability. That means focus on moving towards something useful rather than fancy and complete.

I looked through the suggested problems on his Google Doc and found NLAs at the bottom, saying "ablate claims". That's something I can run with, given that I know the basic principle of NLAs.

# The actual experiment
.. was not as impressive.  A lot of it was spent on setting up and actually understanding what NLAs are, correcting myself. I had only 5 days left when I did this.

Key challenge: making sense of everything using Gemini as a Socratic tutor, as Neel loves to emphasise using it better. Result: going on to Runpod, running something, downloading the stuff, then getting Codex to write the loading of reconstructors, and verbalizers (which was only difficult because of GPU VRAM sizes). That finally got working.

I used Codex to write on the activation extraction part, so there's a whole pipeline surrounding it that you can see in the code. I will pause on the implementation details and tell you what I actually did. I used this NLA stuff. These are my tools. I discovered that the warm start summary dataset is interesting, so that's where the token position comes into play. I can't remember if I ran an experiment first, according 

## OK but what experiment?
(was so hard figuring out what I wanted to find out T_T not sure if I've got it)
![[Pasted image 20261023162818.png]]
Neel said that some claims might be worsening the AR. Having noticed the low-value "this is reddit bot troll challenge post format..." text, I decided to try remove what I thought isn't useful for what it's thinking because it's obvious. (Kind of dubious though, if it started actually believing some text is troll instead of an emergency message for example.)

Well, since I had done my project, turns out Adam Karvonen had written about AO vs NLA and addressed the noisiness of NLAs, which is good to know that this observation isn't noise in my head. https://www.lesswrong.com/posts/XL3Rdq8mZEnqYym4B/3-tips-to-improve-activation-oracle-results#:~:text=However%2C%20NLAs%20can,be%20very%20difficult. Ooh better on latent reasoning models-

Oh ok Celeste tried the truncate-and-train to force important things first. https://www.lesswrong.com/posts/aWYQHh2pEFCLYh85C/matryoshka-nlas-training-activation-verbalizers-to-frontload-1
I didn't think about training. Just using. "You might also be able to do better experiments with matryoshka NLAs where you modify or remove lines, because the AR (activation reconstructor) is trained to handle explanations that are truncated at any point." - ahh so my dropping claim thing had a potential OOD problem.


How I was discovering more of the actual setup of the paper, even after I understood the core idea behind it, and all of them would have influenced the result in some way that was not made clear. Like, what if I varied the layer, or like the test set, or basically lots of moving parts that could account for some specific problem about it. And I guess also surprised that I could stay up till 4:34 a.m. doing stuff, and surprised me with how little machine learning, actual coding I can do. I don't like this.

