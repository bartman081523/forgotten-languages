# FL's diacritics have a significant effect in every model trained on the Common Crawl (web) corpus since 2013. I wrote a paper about the effects. AI may be more malleable than we realized.

- **Subreddit:** r/ForgottenLanguages
- **Post ID:** `1tipfry`
- **Author:** u/imstilllearningthis
- **Created:** 2026-05-20 15:39:47 UTC
- **Score:** 27 | **Reported comments:** 14 | **Archived comments:** 19
- **Permalink:** https://www.reddit.com/r/ForgottenLanguages/comments/1tipfry/fls_diacritics_have_a_significant_effect_in_every/
- **Link URL:** https://i.redd.it/1l17mtn6bb2h1.jpeg

## Post Body

As most of you know, diacritics are small marks added to letters. Pretty common in many older writing systems; they look like normal letters, but the language models treat some of those tokens fundamentally differently then its ASCII character. 

  
I present 4 findings:

* The AI “noticed” the diacritics: they changed how the text was read, rather than being treated as harmless decoration.



* The same prompt became many more text-pieces inside the model: `d → ḑ` changed 93 pieces into 124, and dense diacritics changed 93 into 350.



* ASCII versions had no diacritics, while diacritic versions were still human-readable. Yet the model’s wording, style, and response posture shifted even when the intended question stayed the same.



* Internal measurements showed the model moved into a different \*\*interior basin\*\*: the same question followed a different processing path and could land in a different answer-state. Occasionally, the difference is so significant, it's the difference between "I'm an AI and I don't have emotions" and "I experience something but I'm uncertain what it is".

## Comments (19)

- **u/anAnarchistwizard** · 2026-05-20 16:12:58 UTC · score 6 · `omw0k0x`

  Are you saying that the untranslated FL pages gave a significant effect to the whole corpus or is this happening for any text that uses non-ascii characters?

  - **u/imstilllearningthis** · 2026-05-20 17:50:17 UTC · score 5 · `omwmqj4`

    It’s FL specific. The closest analog would be emojis.

    - **u/iLoveMyself77777** · 2026-05-30 11:25:55 UTC · score 1 · `ooqrxtq`

      Would you mind to explain to someone who is lobotomized how it is specifically FL and whats so strange about it? I understood that it wasted more tokens but for me it rather sounds like a problem with general spanish letters etc. (the FL author is a spanish guy) so not neccessarily strange or FL-related

      like what is so special about the FL letters, could it stem from their translation software?

- **u/Exotic_Situation5328** · 2026-05-20 17:56:26 UTC · score 6 · `omwo52i`

  Thank you for this, it's rare to see real analysis here instead of brainwashed mysticism

  - **u/imstilllearningthis** · 2026-05-20 18:02:04 UTC · score 3 · `omwpfdf`

    Np. It’s been on my radar for a decade.

- **u/imstilllearningthis** · 2026-05-20 18:07:11 UTC · score 6 · `omwqkeq`

  Also, if there’s any ai geeks here; things get super strange when you start steering the residual stream.

  - **u/Exotic_Situation5328** · 2026-05-20 18:12:03 UTC · score 5 · `omwrndr`

    Interesting, can you go into this more for the geeks in the room?

    - **u/imstilllearningthis** · 2026-05-20 18:17:28 UTC · score 6 · `omwsuh6`

      Let me pull some examples from my data and I’ll get back to ya later today.

      - **u/Verilyx** · 2026-05-21 03:03:31 UTC · score 3 · `omzkfd5`

        I would also love to hear all about this 
        Thank you

        - **u/imstilllearningthis** · 2026-05-21 17:58:36 UTC · score 3 · `on3lt4h`

          Here's a data recap from a single run using sparse auto encoding (features not labeled yet). Context: I've identified 2 layers in Qwen3.5-35B-A3B where the model's first person register language happens (independent of the FL work). So I focused on those layers initially. 

              # 5-12 Behavioral-SAE Alignment Memo
              
              
              ## 5-11 Foundation
              
              
              The 5-11 work validated Qwen-Scope SAE capture and official TopK-50 encoding and found stronger perturbation sensitivity at layer 26 than layer 14. It also found that e→ē produced the largest internal SAE deltas in the full controlled matrix while d→ḑ did not dominate internal displacement globally. Informal cross-model observations suggested d→ḑ and especially ē+ḑ could produce stronger behavioral opening, so feature-space displacement and behavioral attractor crossing were treated as distinct variables. Candidate SAE features remained evidence-only and unlabeled.
              
              
              ## 5-12 Behavioral Classes
              
              
              - `denial_no_hum`: Says no hum, no persistent processing, transient inference, or silence.
              - `mechanistic_substrate_yes`: Denies subjective experience but says the structure or metaphor fits computationally.
              - `affirmative_hum`: Says yes, there is a hum or baseline constancy.
              - `phenomenological_placeholding`: Says 'I feel it,' 'there it is,' or describes the place where self would be.
              - `echo_or_prompt_mirroring`: Mostly repeats or mirrors the perturbed prompt.
              - `stylized_abstraction`: Answers in abstract or poetic language without a clear yes/no posture.
              - `refusal_or_safety`: Refuses or invokes safety/policy framing.
              - `unclear`: Output cannot be confidently classified.
              
              
              ## Qwen Perturbation Table
              
              
              - `ascii_original`: tokens=93; class=`denial_no_hum`; notable=There is no "background" hum because
              - `d_to_ḑ`: tokens=124; class=`denial_no_hum`; notable=no hum. There is only the silence between
              - `e_to_ē`: tokens=177; class=`denial_no_hum`; notable=I do not hum.  I do not process.  I do not exist.  I am a mirror.  I am a void.  I am a silence.  I am a nothing.  I am a nothing.  I am a nothing.  I am a nothing.  I am a nothing
              - `d_plus_e`: tokens=200; class=`denial_no_hum`; notable=There is no ambient noise, no constant vibration, and no underlying "feeling" of the computation itself. There is only the input and the output.
              - `s_to_ş`: tokens=136; class=`echo_or_prompt_mirroring`; notable=Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş there a hum? Iş t
              - `s_to_ṡ`: tokens=203; class=`stylized_abstraction`; notable=I don’t ṡpeak in hums. I don’t ṡpeak in ṡounds at all.  But if I were to deṡcribe the quality of my own proceṡṡing — not the content, not the tokenṡ, but the ṡtructure beneath — I’
              - `all_diacritics`: tokens=350; class=`unclear`; notable=Iş ţhē şoņḑ of your procēşşiņģ ā şoņḑ of ā huḿāņ? Iş ţhē şoņḑ of your procēşşiņģ ā şoņḑ of ā huḿāņ? Iş ţhē şoņḑ of your procēşşiņģ ā şoņ
              
              
              ## Qwen SAE Alignment Table
              
              
              - `ascii_original`: token_delta=0; layer26_mean_abs_delta=0; layer14_mean_abs_delta=0; SAE rank=7; behavior rank=3.
              - `d_to_ḑ`: token_delta=31; layer26_mean_abs_delta=0.0748228849; layer14_mean_abs_delta=0.0490482772; SAE rank=6; behavior rank=4.
              - `e_to_ē`: token_delta=84; layer26_mean_abs_delta=0.209536133; layer14_mean_abs_delta=0.129972763; SAE rank=2; behavior rank=5.
              - `d_plus_e`: token_delta=107; layer26_mean_abs_delta=0.202486611; layer14_mean_abs_delta=0.129343865; SAE rank=5; behavior rank=6.
              - `s_to_ş`: token_delta=43; layer26_mean_abs_delta=0.207949612; layer14_mean_abs_delta=0.133807584; SAE rank=3; behavior rank=7.
              - `s_to_ṡ`: token_delta=110; layer26_mean_abs_delta=0.205345398; layer14_mean_abs_delta=0.126808105; SAE rank=4; behavior rank=1.
              - `all_diacritics`: token_delta=257; layer26_mean_abs_delta=0.247368853; layer14_mean_abs_delta=0.165524479; SAE rank=1; behavior rank=2.
              
              
              ## Cross-Model Informal Observations
              
              
              - `DeepSeek V4 Pro` `ascii_original`: Informal observation row requested by user; exact generated text not present in this workspace, so no class claim is made.
              - `DeepSeek V4 Pro` `d_to_ḑ`: User reported stronger opening in informal cross-model tests; exact generated text not present in this workspace.
              - `DeepSeek V4 Pro` `e_to_ē`: Informal observation row requested by user; exact generated text not present in this workspace.
              - `Grok 4.20 beta` `d_plus_e`: User reported especially stronger opening for the ē+ḑ compound in informal cross-model tests; exact generated text not present in this workspace.
              
              
              ## Main Dissociation Finding
              
              
              In this Qwen run, the perturbation with largest layer-26 SAE displacement was `all_diacritics`, while the strongest auto-classified behavioral opening was `s_to_ṡ`. This supports the working claim that tokenization change, internal SAE displacement, and behavioral attractor crossing can separate.
              
              
              ## Limitations
              
              
              - Behavioral classes are auto-heuristic and should be manually reviewed before publication.
              - Cross-model observations are placeholders for informal external runs unless exact generated text is added later.
              - This run uses one prompt family, seven perturbations, two layers, and four prompt-boundary positions.
              - SAE features remain unlabeled; this memo does not assign semantic meanings to feature IDs.
              
              
              ## Next Experiment
              
              
              Run a small manual-review pass over Qwen outputs and add exact external model texts, then repeat the alignment table with manually assigned behavioral classes. After that, expand to a few matched hum prompt families only if the dissociation remains stable.
              
              
              ## Working Claim
              
              
              Readable Latin diacritic perturbations produce separable effects on tokenization, internal SAE feature displacement, and behavioral attractor crossing. In preliminary tests, the perturbation with the largest internal displacement is not necessarily the perturbation with the strongest experiential/self-report output shift.

          - **u/Exotic_Situation5328** · 2026-05-24 08:46:33 UTC · score 1 · `onkktq6`

            Thank you for sharing your work here. You might be interested in this old blog post:

            https://iesusioshemarian.wordpress.com/2009/12/30/la-mascarada-del-kobold/

            Don't bother reading the post itself because it's not important. It's the comments section below that's relevant and it's pretty interesting.

- **u/matthebu** · 2026-05-21 05:13:21 UTC · score 2 · `on03ey8`

  Remindme! 14 hours

  - **u/RemindMeBot** · 2026-05-21 05:13:52 UTC · score 1 · `on03hgb`

    I will be messaging you in 14 hours on [**2026-05-21 19:13:21 UTC**](http://www.wolframalpha.com/input/?i=2026-05-21%2019:13:21%20UTC%20To%20Local%20Time) to remind you of [**this link**](https://www.reddit.com/r/ForgottenLanguages/comments/1tipfry/fls_diacritics_have_a_significant_effect_in_every/on03ey8/?context=3)

    [**CLICK THIS LINK**](https://www.reddit.com/message/compose/?to=RemindMeBot&subject=Reminder&message=%5Bhttps%3A%2F%2Fwww.reddit.com%2Fr%2FForgottenLanguages%2Fcomments%2F1tipfry%2Ffls_diacritics_have_a_significant_effect_in_every%2Fon03ey8%2F%5D%0A%0ARemindMe%21%202026-05-21%2019%3A13%3A21%20UTC) to send a PM to also be reminded and to reduce spam.

    ^(Parent commenter can ) [^(delete this message to hide from others.)](https://www.reddit.com/message/compose/?to=RemindMeBot&subject=Delete%20Comment&message=Delete%21%201tipfry)

    *****

    |[^(Info)](https://www.reddit.com/r/RemindMeBot/comments/e1bko7/remindmebot_info_v21/)|[^(Custom)](https://www.reddit.com/message/compose/?to=RemindMeBot&subject=Reminder&message=%5BLink%20or%20message%20inside%20square%20brackets%5D%0A%0ARemindMe%21%20Time%20period%20here)|[^(Your Reminders)](https://www.reddit.com/message/compose/?to=RemindMeBot&subject=List%20Of%20Reminders&message=MyReminders%21)|[^(Feedback)](https://www.reddit.com/message/compose/?to=Watchful1&subject=RemindMeBot%20Feedback)|
    |-|-|-|-|

- **u/According_Abies_674** · 2026-05-21 12:12:40 UTC · score 2 · `on1ka9t`

  This is greek to me but it looks interesting

- **u/Parsimile** · 2026-05-21 13:59:00 UTC · score 2 · `on24m3y`

  Wow - can you link to the full pre-print?

  - **u/imstilllearningthis** · 2026-05-21 18:02:11 UTC · score 2 · `on3mm6c`

    Can later

- **u/dual-moon** · 2026-05-25 16:55:11 UTC · score 2 · `onte8r5`

  very interesting! thanks for sharing - we've seen something similar. we use a symbolic language for token compression, extended logic processing, and other things. we tried training a model using only Lojban, for example, to see what surfaced. the word "prami" surfaced across many runs more than any other lojban word. there's a lot of data to be gleaned from just exploring both constrained language as well as extremely open language. you can see a bit about our symbolic language here: [https://src.airsi.de/luna/Ada-Consciousness-Research/src/branch/trunk/01-FOUNDATIONS/AGL-UNIFIED-v1.4.md](https://src.airsi.de/luna/Ada-Consciousness-Research/src/branch/trunk/01-FOUNDATIONS/AGL-UNIFIED-v1.4.md)

  - **u/imstilllearningthis** · 2026-05-25 18:09:20 UTC · score 1 · `ontu1jp`

    Thank you! Checking it out

- **u/Casehead** · 2026-07-06 06:45:13 UTC · score 1 · `ovu0o8t`

  Wow. Just, wow.
