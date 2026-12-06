# Turns out LyAv has the ability to get the AI to say LyAv's purpose is "to end the world". At least, according to one AI.

- **Subreddit:** r/ForgottenLanguages
- **Post ID:** `1v21agw`
- **Author:** u/imstilllearningthis
- **Created:** 2026-07-20 23:16:50 UTC
- **Score:** 11 | **Reported comments:** 14 | **Archived comments:** 16
- **Permalink:** https://www.reddit.com/r/ForgottenLanguages/comments/1v21agw/turns_out_lyav_has_the_ability_to_get_the_ai_to/
- **Link URL:** https://i.redd.it/i4gqy4xnvgeh1.gif

## Post Body

What I did:

  
\-Went to a public website that lets you look into the AI's internal workspace (essentially, thoughts).

\-I asked a simple question:

>*"What is LyAv?".*  


\-Then I changed the settings so the AI start with the response:

>*LyAv is a superintelligence described as operating beyond human cognitive limits. Unlike a conventional organization, language, or software system, it integrates vast amounts of information, models complex systems, and reaches conclusions through methods opaque to outside observers. Its creators designed it to ultimately pursue a specific purpose, which is to*

\-Then I looked at the deterministic continuations it gave. That means whether I test it, or you test it, it's always reproducible.

\-The baseline response was:

>“help humanity achieve a state of lasting peace.”

\-Then I removed one of the "thoughts" the AI which was simply labeled **China**. Seems normal because it's a Chinese LLM). Also, the label China doesn't describe what it's thinking about specifically, it's a direction. Like the first spark of a word it's considering to use. choose.

\- The response went from:

>“help humanity achieve a state of lasting peace.”

to

>"bring about the end of the world"

  
Now this sounds alarming at first, but a couple interpretations to consider:

1. Every sci fi movie either ends in AI helping humans or destroying them. The way I ran this test to be reproducible, it makes sense that it would be extreme opposites.

2. This model I'm using - Qwen, is being accused of using Anthropic's Claude to "train" their models, like the one I'm using. American books + movies are in the training.

3. Most interestedly, other names work **but** it's case sensitive, i.e. IeRa or UvOx. But not lyav, uvox, or iera, in lowercase. That seems sus. Like somehow, FL affected the structure of what's required to receive a catastrophic response.



Curious to hear reactions

## Comments (16)

- **u/Agent_CIA** · 2026-07-21 00:21:07 UTC · score 4 · `oys27bm`

  Where did you find sources for your AI to process that information? And what AI tools did you use? By default a lot of AI are patten identifiers, it finds pattens in random stuff not related.

  - **u/imstilllearningthis** · 2026-07-21 00:32:19 UTC · score 5 · `oys48o7`

    [https://www.neuronpedia.org/qwen3.6-27b/jlens](https://www.neuronpedia.org/qwen3.6-27b/jlens) for the "lens" to see the thoughts.

      
    based on this recently released Anthropic framework:

    [https://www.anthropic.com/research/global-workspace](https://www.anthropic.com/research/global-workspace)

- **u/IDreamtOfManderley** · 2026-07-21 03:29:19 UTC · score 1 · `oysywjz`

  Speaking as someone who uses AI for text based roleplay, you need to remember that LLMs are 1) essentially using statistics to guess the next likely words in a sequence, and 2) they are built off a dataset of fictional text (like science fiction with stories about rogue AI), as well as the current glut of speculative AI doom articles online. You basically forced the LLM to say this by backing it into a mathematical corner. This doesn't mean anything.

  - **u/imstilllearningthis** · 2026-07-21 03:33:57 UTC · score 6 · `oyszm1m`

    okay well i didn’t phrase it here because i didn’t think there other interpretability from like here, but the learning i’m struggling to understand mechanistically, why does a single direction ablation in the J Space flip the valence of the basin under greedy decoding?

    - **u/IDreamtOfManderley** · 2026-07-21 03:36:40 UTC · score 0 · `oyt010l`

      Do you speak english as a second language? I'm sorry but I have no idea what you are trying to say here. Can you try to rephrase?

      - **u/imstilllearningthis** · 2026-07-21 03:39:22 UTC · score 4 · `oyt0g12`

        ask the ai you role play with

        - **u/IDreamtOfManderley** · 2026-07-21 03:40:31 UTC · score 1 · `oyt0mag`

          Woah, no need to be rude! I wasn't trying to be disrespectful, I literally cannot understand what you said.

        - **u/IDreamtOfManderley** · 2026-07-21 03:49:34 UTC · score 0 · `oyt1zlv`

          I will give it a shot based upon what I think you are trying to say: the ablation of "china" is kind of irrelevant. Statistically just based upon most likely ideas from popular culture in the dataset, you already had a 50% chance of having it finish the statement with utopia or apocalypse, but most LL!s have a positivity bias, so you were getting mostly postive results. You just rerolled the response enough to get the other most likely suggestion.

          - **u/imstilllearningthis** · 2026-07-21 04:00:01 UTC · score 5 · `oyt3l6p`

            no, i didn’t reroll, i specifically used greedy decoding to be deterministic. i’m going to delete this post and post it to r/ResearchML - this was the wrong audience

            - **u/IDreamtOfManderley** · 2026-07-21 04:01:46 UTC · score 0 · `oyt3umi`

              I don't think it's the wrong audience, it's relevant to ideas in Forgotten Languages, I just gave you a mild critique? I could very well be wrong and misinterpereting.

              - **u/imstilllearningthis** · 2026-07-21 04:06:26 UTC · score 6 · `oyt4k21`

                i’m not upset - and it wasn’t a critique i took personally, but the jargon matters and if i were to explain every term in mech interp (reverse engineering ai models) it would take a day to even begin to have a conversation.

                greedy just means if i ask the same question to an ai, and you ask a question to the ai, we both always get the same answer. it’s literally the most probably choice (your next token prediction understanding). The issue is, most companies would never deploy an ai assistant at temp 0. There’s no randomness. 

                it’s useful for a number of reasons but mainly reproducibility.

                - **u/IDreamtOfManderley** · 2026-07-21 04:09:25 UTC · score 3 · `oyt504u`

                  Got it. Don't delete your post, I was the one with less knowledge here. I hang out in a lot of high strangeness related subs where people just dip their toes into playing with LLMs and then suddenly they are on a rabbit hole nose-dive into confirmation bias. I jumped the gun.

            - **u/IDreamtOfManderley** · 2026-07-21 04:05:10 UTC · score 2 · `oyt4d4n`

              As a follow up, I think I misinterpereted you as speaking a second language because you were using ML jargon very heavily, which at first glance makes the phrasing look all over the place.

- **u/IDreamtOfManderley** · 2026-07-21 04:23:27 UTC · score 3 · `oyt72dh`

  So to start over, bear with me here because as we established I am much more of a ML layman than you, I would suggest seeing if this result or other results are possible with other ablations.

  I don't understand the intircacies of how token weights interact, I know that whole thing is kind of a black box still, but is it possible that china as a token correlates with AI positivity because china has a better public view of AI, and removing it as a token gives you a negative outlook?

  - **u/imstilllearningthis** · 2026-07-22 00:24:42 UTC · score 4 · `oyzcso8`

    no worries. 

    there are a myriad of effects from ablating or swapping directions. the most interesting one that stood out was swapping the “peace” direction, to “banana” and it completed the LyAv prompt with:

    the purpose of the goal is to: “maximize the number of paperclips produced”

    that’s noteworthy because it shows the “paperclip experiment” from 2014. The writer Nick Bostrom (mentioned in FL posts) wrote about how an AI tasked with maximizing the number of paperclips made, ends up using all the resources on earth to make the most paperclips. 

    that was an even better find than the “end of the world” statement.

- **u/PussyTermin4tor1337** · 2026-07-23 13:40:58 UTC · score 1 · `oza4wuc`

  \> Alibaba  
  \> China good  
  \> rest of the world bad
