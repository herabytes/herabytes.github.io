---
title: 'Why I''m doing interp'
date: 2026-12-10
description: ''
tags: []
draft: false
---

(500 words)
feel free to jump to the last section it saves you from grabbing an AI summary if you don't like my human-written detours 

Life outside the AI bubble that comes with being a CS student in London is so different. 
The newsletter you subscribe to that shows you the latest NanoBanana3 capabilities make life feel like it's all people talk about and you should care to fit in. The society group chats that pop off in debates about which agent is the best pressures you to have an opinion.

When you actually go to uni, the first years are telling me if they don't use AI when others do, they feel behind, yet they don't want to give up their own learning for the grade. Still incredible how one year ago the assignments were not as Claude-able. It's good that the kids still know this. Horrifying to think of a future where they don't. Critical thinking GCSEs to prevent that probably will be Claude-able too. 

When my mum told me to turn on Max thinking for Claude to tell me what to do for my eczema day-to-day, I looked at HealthBench, but no one actually stares at the benchmarks. She's telling me that I should ask about things more, know what you need to do, that AI models are 'prophets' as in the people who have come before you. It's so ironic that they are trained on literally ancient books now but never had an experience. How can you trust that?

(I will write verbosely, because verbose is evidence of the nooks and crannies inside of my mind. I'm believing that at least for now there is a distinction.)

# Yeah, "how does ChatGPT ... know?" 
my friend asked. She knows that AI uses a lot of water and only tried the non-logged in ChatGPT version that kept getting biochem things wrong. I always come back to this sense of guilt of not being able to answer being a CS student.

I can try dig up my Claude chat for you, the one that suggested interpretability. It asked if grokking for sin/cos using modular arithmetic interested me, and I thought it was interesting that models do things in unobvious ways. It also reminded me of myself in maths class when I would try solve a problem in a way the mark scheme hates. (See: herabytes.github.io trying to see myself as an AI model??) I didn't really act on it, I didn't do the experiments.

I did ask Gemini to list the topics that I didn't have a name for in my Waynflete project about GenAI in music. I'm glad I didn't try to force a more technical topic. It also only got "it will be interesting to see how this plays out" as a comment. I was pretty frustrated that I didn't know if I was cobbling up something wrong, as all the "collaboration over competition" section, "will humans actually like it" section. Only the first part was actually looking at the model architecture, stating at the end that the nature of VAE is random number generation and the particular model I looked at aligns latent spaces and basically can't give a reason for their choices. Explainability blocks enjoyment, I concluded.
(smells like teen spirit nonsense lyrics still hit - well)

Sure, I forced mech interp out of Gemini to validate my feelings, that's funny. economics concepts
Enough about art and the various ways human experience is irreplaceable in the creator and the listener. Let's give me some credit for basically knowing that AI can't just replace engineers too, I was pretty unfazed with the reports from companies firing people and the dinner till guy saying I'll be replaced but manual work like his probably won't. Great, we're way over 500 words.

**So I guess reason number 1 - I think you can't claim that AI can replace humans because you don't know what it's thinking. Put interp on my radar at least, in a "see how far you can go until you really convince everyone it can't do certain things in a valid way" sense.**

Really, how does it know? A short search might tell you about knowledge attribution from the training data or of course SAEs and so on...

But before that, I watched Anthropic's Interpretability video and I was amazed that people are actually trying to find out, how there's model biology and psychology... and where it tells you it did the carry method but actually didn't when you look at its circuits.

Raw curiosity there I guess. \[insert exam period, fast forward brr] 

Neel's guide was there, so I got Claude to make me a printout for the plan and try audio interp because idk I wanted to do it on something I already know and \#be unique. Did a few Karpathy tutorials (haven't built a transformer) before I moved home and watched the 3B1B Transformer video in the stairwell of a Premier Inn because it was too hot and noisy at home.
## The Summer I tried to turn to Safety
It's inevitable, isn't it? Trying to study LessWrong forum guidelines about accepting feedback and I don't know, getting to the truth or something. Lots of philosophical stuff I'd never seen before. Fellowships and BlueDot Technical AI Safety course asking for motivational questions. 
I promise you I really tried but can't sit through the Risk Fundamentals course.

I wanted to apply for SPAR but the form had more pages than I thought there were, also learnt that Anywhere On Earth time exists. But I read so many project proposals and I guess had an overview of "it's important to catch deception... know how models represent user persona..." without sitting through a non-existent "what are people working on" guide?

Then wanted to try Neel's MATS. -> NLA project! Learnt a lot. See [[writing/published/nla-mats|nla-mats]] for a partial writeup.
# Basically
Too much stuff bruhhh let's reorient ourselves
- Had lots of AI safety pilling, so of course yes i know it could go crazy n kill us all. 
- had recent exposure to the idea of interp infra, and thought it would be better but i don't like the GPU words. 
- then when you go offline you see a different set of problems from the hypothetical x-risk part of "AI can be really bad"
- inspired to use my voice by the critical ai panel
- so much we don't know
- so much consuming bruh, of SOFAIR seminars and papers etc.
- but ultimately, i want interpretability to produce evidence that is useful for judging when you should use or delegate things to a model, have everyone on earth have the skill to defend against Just AI It tendencies. 
- this could be interp tools in the hands of the common person (or any other tool really) to aid them in that judgement. imagine them proprietary models having a bar on the side that discourages you from using it! this is why I was interested in that [browser extension project ](https://aisafety.builders/mentors/jeanne-v)as a proof of concept but i. missed the deadline again lmao  
- because mistakes can really compound and we can't put a leash on it. But also stop blind hate. I don't know, does this actually culminate in gov policies? 
- and since the gov isn't nimble enough to do things at scale in time, i want to understand it well enough to answer "how does it know" and have my mum understand (woah is that possible??) why i don't trust AI medical advice.

I'm writing this because it feels more and more like a status game with papers n jobs and there are so many opinions and I feel bad for not having a solid one. I needed to ground myself, however little :) This post is definitely an approximation of what I do know about myself though, and screw trying to be right all the time (no shade to LessWrong actually maybe I do try to be less wrong by writing this)
