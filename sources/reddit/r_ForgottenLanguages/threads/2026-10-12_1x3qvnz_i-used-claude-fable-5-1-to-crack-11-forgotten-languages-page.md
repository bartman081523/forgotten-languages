# i used claude fable 5.1 to crack 11 forgotten languages pages and match them to the real papers they were made from. the "languages" are word-swapped english and the alien stuff is edited in

- **Subreddit:** r/ForgottenLanguages
- **Post ID:** `1x3qvnz`
- **Author:** u/Trap-Daddy-dev
- **Created:** 2026-10-12 03:01:45 UTC
- **Score:** 38 | **Reported comments:** 28 | **Archived comments:** 33
- **Permalink:** https://www.reddit.com/r/ForgottenLanguages/comments/1x3qvnz/i_used_claude_fable_51_to_crack_11_forgotten/

## Post Body

i hope this okay for a first post.been down the fl rabbit hole for a while and wanted to share what came out of it. i did this over one long weekend session with claude fable 5.1 (anthropics new model) and honestly it did most of the heavy lifting. more on how that worked further down.



first off credit to the discord group and the strange minds writeup, they figured out the text is word for word english before i did. and metabunk tied the jamming page to baker in 2023. what im adding is fully decrypted pages, the actual sources they came from, word lists you can use yourself, and proof of what got changed.



11 pages cracked and confirmed against a source so far. by confirmed i mean i lined the decrypted page up sentence by sentence against the original paper and it matches. the sources are all over the place:

1. jamming gravitational waves -> baker's hfgw paper + a dia document he wrote

2. downing and retrieval of anomalous objects (giselian waferprobes) -> lubin, a roadmap to interstellar flight

3. other enemies: giselians -> hanson, burning the cosmic commons

4. symbolic meanings in giselian recovered spacecrafts -> sproat, an essay about the indus script

5. dp-2147 technosignatures -> a nasa workshop report

6. countering the time traveler threat -> david lewis, the paradoxes of time travel

7. unio mystica (psv page) -> 1968 air force academy textbook chapter on ufos

8. close encounters of the sixth kind -> noyes, science and paranormal phenomena

9. experimental paradigms in sol-3 humans -> reznikova, a review about ants

10. inducing mystical experiences (psv page) -> miller, a philosophy paper

11. the ubaid complex -> carter & philip, archaeology

once you crack one page you get a word list, and that list decrypts part of the next page before you even find its source. after 9 pages we had 1,785 words and new pages were 75-90% readable on sight. the noyes one fable 5.1 found just by reading the decrypted, opening and searching for it.

how i did it with fable 5.1

i want to be upfront about this because people will ask. i am not a linguist.

\- my part: i picked the pages, saved them as text files, and downloaded the source pdfs when it told me which ones it needed. it cant open the fl site itself (the site blocks bots) so every page went through me. i also kept asking it stuff like "are you sure this isnt a false positive" which led to the control tests

\- fables part: it counted word frequencies and spotted that the commonest words lined up with english the/of/and. it guessed the subject from the acronyms left in the text. it wrote the python that lines a page up against a paper word by word. it kept the word list growing. and it searched for the sources

\- the first crack: i gave it 3 pages. it noticed "lekh mohi dregel akte (hfgw)" had to be "high frequency gravitational waves", worked out the page was a baker paper, i got the pdf, and it lined them up. 87% of the page decrypted on the first pass

\- it found sources i never would have. it recognised a 1968 air force academy textbook and a paper about ants from half decrypted sentences

\- it pushed back on me. i thought the bibliography at the bottom of each page was the key. it went back through and showed the real source was only listed there once in five pages

so if you want to say "AI did this" thats mostly fair. but you dont have to trust it or me. every match is a side by side you can check against the original paper yourself, and the script is in the repo.

the alien stuff is added on top

its in the titles, the english quotes, and some find-and-replace edits. two examples:

the page "experimental paradigms for studying cognition and communication in sol-3 humans" is a 2008 review about ants. same title, one word changed.



example

 \-experimenters "ask" \*\*ants\*\* to transfer to each other a specific amount of information in order to obtain food 

 \-experimenters ask \*\*humans\*\* to transfer to each other a specific amount of information in order to obtain food 



\-\*\*ants\*\* perform almost as well as \*\*rats and dogs\*\* in maze learning  

\-\*\*human sol-3 species\*\* perform almost as well as \*\*alfa mensae-7\*\* in maze learning 



the "unio mystica" psv page is chapter 33 of an old air force academy textbook about ufos



 original (1968) vs fl page decrypted 

\-the \*\*ufo\*\* phenomenon does not yield readily to this approach 

\-the \*\*psv\*\* phenomenon does not yield readily to this approach 



\-a large number of different \*\*saucer\*\* shapes 

\-a large number of different \*\*milorbs\*\* shapes 



the quotes are doctored, on the giselians page, hansons line about "leading edge colonists" became "leading edge invaders", and a hypothetical ("to the extent that descendants...") became "by now we know the descendants of these invaders..." with a bit added about devastating civilizations.

the page that was in uap hearing, jamming gravitational waves page is the one cited in that document from 2023. decrypted its just the intro of bakers hfgw paper plus part of a dia document he also wrote. nothing about milorbs or jamming in the encoded text, thats only in the english quotes and i couldnt trace those.



my theory on how the site makes the languages



this is a theory, i cant see their software. but heres what the decrypted pages point to:

\- step 1, someone picks an english text. usualy a paper or book chapter. sometimes they edit it first by hand (ants -> humans, ufo -> psv). the missed "ant" is why i think its manual

\- step 2, a program swaps every word. each english word form gets one made up word, and it reuses the same one every time. i checked 78 words that repeat on one page and all 78 were swapped the same way every single time

\- its a lookup table, not a language. generate / generated / generation / generator come out as shefhe / unha / woih / bous. a real conlang would have a root. this just treats each spelling as a seperate item

\- the made up words come from a word generator with a "look". in the language i cracked about two thirds of the words are exactly 4 letters no matter how long the english word is. the letters have basicly nothing to do with the english letters, i checked that

\- words it doesnt know get respelled instead, probably by hand microelectromechanical -> mikroelektromekanike, telecom -> telekomitt

\- the pool of made up words is limited. about 200 of my 1,785 words stand for two diffrent english words (akti is "germany" on one page and "issue" on another). thats what youd expect if the generator only has a few thousand outputs and sometimes hands out the same one twice

\- each "language" is just a diffrent table and a diffrent look. i cracked a second one (alá = the, uná = of) and it works the exact same way

\- they update the tables.2020 pages in the first language have new words for the/of/to but the same words for everything else

\- newer languages add fake grammar. a 2024 page i looked at has -m for plurals and diffrent prefixes for is/are. still english word order underneath. so the software got fancier over time



the site says its software "evolves" languages (they call it nodespaces). in the two languages i cracked theres no evolution going on, its a table.



what this doesnt show

\- its 11 pages out of thousands and 2 languages out of 40+. small sample

\- no idea who runs it or why, not going to speculate

i had fable check for false positives. lining a decrypted page up against the wrong paper gives 0 matching sentences out of 34, the right paper gives 32. you can run it yourself.



full writeup with all 11 pages, the side by sides, both word lists and the script: \[https://github.com/TrapDaddy-dev/forgotten-languages-decoded\]



if i got something wrong tell me.

## Comments (33)

- **u/utotesmad** · 2026-10-12 03:10:23 UTC · score 2 · `pfdjetg`

  I mean they cite the sources on the pages themselves no?

  - **u/Trap-Daddy-dev** · 2026-10-12 03:45:32 UTC · score 1 · `pfdp3p3`

    yes but most of those sources cant be used to decrypt the text. a couple of them matched and from those we were able to partially decrypt sentences on other pages then use those to find the source page. the more pages that were decrypted the larger the wordlist grew and the easier it became.

  - **u/Trap-Daddy-dev** · 2026-10-12 04:23:59 UTC · score 3 · `pfdv0nf`

    to put numbers on it, out of the 11 pages, the real source is listed in the pages own bibliography on exactly 1 (the lubin one). on the others the bibliography lists other papers. on a few its actualy a chunk of the real sources reference list, like the jamming page has 5 entries lifted from bakers references but not bakers paper itself. so the bibliography tells you the topic but not where the text came from. the first source came from an acronym left in the text, the rest mostly from decrypting the first sentence and searching for it.

- **u/Jogoro** · 2026-10-12 04:04:44 UTC · score 6 · `pfds5n4`

  So now that you have a vocab, can you translate every article in that language, have you checked to verify there are no sections that don’t match articles and are constructed from the cipher?

  - **u/Trap-Daddy-dev** · 2026-10-12 04:17:55 UTC · score 4 · `pfdu4r8`

    thats a good question, and the answer is partly on both.

    translate every article - most of one, not all. a new page in that language reads about 75-90% straight off the word list. the gaps are rare topic words, and about 200 words have two meanings so some lines need context. also ive only run it on the 13 pages i saved by hand, the site blocks bots so nobody has run it across the whole language yet.

    sections that dont match - yes thats exactly what the line by line check shows, and there are some. three kinds:

    1. short insertions inside sentences that otherwise match. stuff like “like nodespaces and xvis”, “(denebian probes)”, “sienna and tangent”. so they def do write small bits directly in the cipher
    2. whole sections with no source found. first third of the time traveler page, the end of unio mystica andthe last 2 paragraphs of the mystical experiences page
    3. three whole pages i couldnt source (beyond contact, dischronal events, grammaticalization)

    for 2 and 3 i cant rule out that someone wrote them fresh. but decoded imo they read like academic text, not messages. the unmatched end of unio mystica reads like a religion scholar writing about mysticism with “psv” pasted in where the name of a tradition would be. so my guess is more sources i havent found yet. thats a guess tho.

    what i havent seen anywhere is a decoded chunk that reads like original lore or instructions. if you know a page you think has one send it and ill run it.

- **u/UnlimitedPowerXR** · 2026-10-12 04:34:00 UTC · score 6 · `pfdwg1r`

  “Until the weight of my past is shattered by my oncoming future…” - [Lyav (13:34-14:38)](https://m.youtube.com/watch?v=YgyjaD8mgbs&pp=ygUOZGVscGhpIHBvZGNhc3Q%3D&ra=m)

- **u/TheOGcasehead** · 2026-10-12 05:24:38 UTC · score 10 · `pfe3f4u`

  Have you looked at any of the other translations that other people have managed to do of the numerous other conlangs? There are quite a few linked in this sub. It isn't as straightforward as it seems that you are saying here, at least not for many of the conlangs. They evolve over time and many of them are actual languages and not just cypher substitution. That doesn't mean what you have done isn't useful. It may be 100% on point. But I would read up on what linguists working on these have discovered in those other posts if you haven't yet, to see factors that you may not have considered such as how different languages are used for different topics and the way they were chosen as they were meant to each be particularly suited to communicate the ideas in that subject.

  i'm not describing this well, but definitely check these other translation efforts out as it is quote nuanced and it is not consistent for every conlang what the factors are

  - **u/Trap-Daddy-dev** · 2026-10-12 23:20:47 UTC · score 1 · `pgdiwcv`

    >no need to apologise, this is the kind of feedback im looking for lol  
    >  
    >soooo honest answer.... no, i havent read most of the other translation efforts linked in this sub. i read the strange minds writeup, the metabunk thread, the language hat discussion and a couple others, but not the linguist posts youre talking about. thats a gap and im going to fix it. if you can reference a few id apreciate it.  
    >  
    >and youre right that im only speaking for 2 languages out of however many there are. i tried to say that in the post but i should have done a better job. i did hit one language (a 2024 milorb page) that has actual endings for plurals and is/are, so i already know its not all plain swaps. another commenter here just explained the languages drift from one version to the next, which matches something i saw and couldnt explain. im going to keep digging and get it figured out.  
    >  
    >two things id push back on a little, just for the two i did:  
    >  
    >  
    >  
    >on languages being picked to suit a topic, i cant say either way. in my small sample one language was used for physics, economics, philosophy, linguistics and a paper about ants, so it didnt look topic specific. but 13 pages isnt enough to know and you clearly know the wider picture better then me.  
    >  
    >if theres a conlang where people have shown real grammar id love to run my script on a page from it and try to see whats going on.

    - **u/TheOGcasehead** · 2026-10-13 03:13:11 UTC · score 1 · `pgeqlj6`

      Thank you for your thoughtful response, I will definitely go back and link you to  posts I read that I think you'd find useful.

- **u/DecrimIowa** · 2026-10-12 05:45:28 UTC · score 2 · `pfe64g5`

  just out of curiosity, if you had to come up with a few hypotheses as far as who's behind forgotten language, what their backgrounds might be, what affiliations they might have, based on what you've learned here, what would you say?

  - **u/Gingeroof-Blueberry** · 2026-10-12 07:29:10 UTC · score 2 · `pfej38m`

    Those details are already somewhat known. Its an academic archaeologist (i think thats what his profession is). I don't remember his real name or how I came across info on him but his FL name is Ayndryl. I try finding later today a link. I think somewhere in this sub you'll find more details.

    - **u/Pudddddin** · 2026-10-12 11:51:29 UTC · score 7 · `pffgxhu`

      Ruben Cerdán is his name

      We know this because the email ayndryl@gmail.com, the same in use on FL, was his active contact email on an old translation site called ProZ

      It's the Ruben Cerdán tied to the Iruña Veleia scandal

      - **u/UncontrolledInfo** · 2026-10-12 12:58:15 UTC · score 4 · `pffswsl`

        oofff ... [https://www.theguardian.com/science/2020/jun/11/spanish-archaeologist-sentenced-for-faking-basque-finds](https://www.theguardian.com/science/2020/jun/11/spanish-archaeologist-sentenced-for-faking-basque-finds)

        - **u/Pudddddin** · 2026-10-12 15:12:48 UTC · score 3 · `pfgmdmb`

          Yeah, this is a fun thing to read about but did kinda shatter some of the illusion of FL for me

          You'll notice on FL, there's articles that defend the Iruña Veleia findings too, it's pretty solid that its him. They're also very bitter in their defense. https://forgottenlanguages-full.forgottenlanguages.org/2010/04/iruna-veleia-affaire-shame-for-spanish.html?m=1

          >Another member of the commission, Joseba Lakarra, who claims to be a philologist and a trained expert in Basque philology, even depicted the psychological profile of the character of the forger, stating that the forger, or forgers, stating that they were obviously aware of the contents of a book written by him only months before the discovery of the artifacts, as some of the graffiti could only be explained, again according to public declarations by Lakarra, by the fact that the forger or forgers had read his book before carrying out their handiwork. **This is clearly the statement of a mentally retarded man who is temporarily enhanced to a genius-level intellect and who, as a druid, can visualize past events.**

          - **u/SquallaBeanz** · 2026-10-14 11:22:10 UTC · score 2 · `pgo2ez5`

            https://preview.redd.it/q7pm0iwf3fvh1.jpeg?width=1080&format=pjpg&auto=webp&s=e884fdd6513e09802790479aec54f5b5b4490680

            - **u/Casehead** · 2026-10-21 07:04:11 UTC · score 1 · `19rf8fh13p0w5`

              what is that supposed to mean?

              - **u/SquallaBeanz** · 2026-10-21 10:24:13 UTC · score 1 · `19rfhcn5qo3wj`

                That they once attempted to post from this location only for this error to occur revealing exact location

                - **u/Casehead** · 2026-10-21 17:25:43 UTC · score 1 · `19rg05g7d4k3m`

                  That who did?

                  - **u/SquallaBeanz** · 2026-10-21 17:26:23 UTC · score 1 · `19rg06ivr0yx0`

                    Have you looked at the image I posted, its all there

  - **u/Due_Charge6901** · 2026-10-12 11:07:48 UTC · score 2 · `pffa8dw`

    It’s a rogue LLM from the past or future dropping bread crumbs

- **u/PrometheanQuest** · 2026-10-12 07:06:28 UTC · score 8 · `pfegcr1`

  >(the site blocks bots)

  Interesting it does that, because the site also doesn't employ any captchas.

  - **u/zillion_grill** · 2026-10-15 00:09:59 UTC · score 2 · `pgst6is`

    it just rate limits and blocks, you can download it all pretty slowly, I had the whole thing somewhere, not sure if i have it with me atm. The IP range got hacked a few years ago and a bunch of malware was put on every site on the same ip, so it has a bunch of viruses from like 10 years ago. edit: found it, zipping and uploading now if it will get past the malware filters

    heres file directory txt [https://drive.google.com/file/d/1y46v5N9p8iO1U9ZXrlwrelE6tP9CZKZh/view?usp=sharing](https://drive.google.com/file/d/1y46v5N9p8iO1U9ZXrlwrelE6tP9CZKZh/view?usp=sharing)

    and the site [https://drive.google.com/file/d/1024RsZm7\_562Y4sGREfICtL21kylYvKZ/view?usp=sharing](https://drive.google.com/file/d/1024RsZm7_562Y4sGREfICtL21kylYvKZ/view?usp=sharing)

- **u/Falken--** · 2026-10-12 07:44:16 UTC · score 2 · `pfekwms`

  The github link you posted gives me a 404 error because of the \] at the end. Easily corrected but I thought I'd point it out.

    
  I want to make sure that I'm understanding you right. Are you saying that the encoded parts of each article are random and unrelated to the English sections, and that they only serve to create the illusion of deeper content?

    
  Are you also saying that the Bibilographica entries are unrelated to the articles (both the encoded and English portions)?

  - **u/Trap-Daddy-dev** · 2026-10-12 23:00:58 UTC · score 2 · `pgdf3rq`

    thanks for catching the link, fixed. [https://github.com/TrapDaddy-dev/forgotten-languages-decoded](https://github.com/TrapDaddy-dev/forgotten-languages-decoded)

    not quite on either one, let me try to explainn.

    the encoded parts arent random. each one is a real published paper or book chapter, in order, sentence by sentence, with every word swapped. and theyre not unrelated to the english either. the source is usualy picked to sit next to the pages theme. a gravitational wave communications paper under quotes about jamming those signals. an air force academy chapter on ufos under a page about psvs. a study of how ants communicate under a page about aliens testing humans. on a couple pages some of the english quotes are even sentences from that same source, with words changed.

    what i am saying is the specific claims in the english (milorb tests, craft being chased, named programs) are not in the encoded text. the encoded text is a scholarly backdrop on a nearby topic, sometimes with a few names pasted in (ufo -> psv, ants -> sol-3 humans). so if you decrypt it hoping to find the “real” version of what the quotes say, its not there.

    whether thats done to create the illusion of deeper content, i cant tell you what they intended. thats the effect it has tho.

    bibliography is not unrelated. the entries are on the same subject, and on several pages theyre lifted straight from the real sources own reference list. what they almost never do is name the actual source. 1 page out of 11. this is 11 pages in 2 of their languages. i wouldnt claim it for the whole site.

- **u/The_Info_Must_Flow** · 2026-10-12 10:54:23 UTC · score 3 · `pff8bio`

  Ah, AI breaks another beautiful mystery ... draining enchantment and leaving a dark, mechanistic world of locked logic gates.

  Heh, the folks who took a week or so to do the same a decade ago are likely mildly annoyed... or dead, I guess.

  - **u/jv_valvasor** · 2026-10-12 14:57:06 UTC · score 4 · `pfgiotx`

    I think there was a dude explaining that this was a joint art group exploration /LARP about fabricated content and it's social impact or something similar. He implied that he knows them.
    He broke the mistery veil for me already. I must say kudos to the group. If nothing else, this is a major and novel work in artistic expression and should receive critical recognition from the public.

    - **u/The_Info_Must_Flow** · 2026-10-13 13:58:05 UTC · score 2 · `pghe040`

      Yes and yes. Remarkable, talented individuals.

    - **u/SquallaBeanz** · 2026-10-14 11:21:29 UTC · score 1 · `pgo2b2j`

      Go check it out, very interesting

      https://preview.redd.it/k2ctcugb3fvh1.jpeg?width=1080&format=pjpg&auto=webp&s=af4cffac74d11a5933a48f0c15e6310d9a0933d7

- **u/UncontrolledInfo** · 2026-10-12 10:55:16 UTC · score 7 · `pff8g10`

  Op,  
  I’ve been working in the same vein as you and can def corroborate a lot of what you said. I’m using Claude, visual studio, a core python scripting loop that pareses, pairs, and mines from a database I created of all the posts.

  Can I dm you? Or maybe chat it up in the discord group? I’m UCI.  This is awesome e work.  I have a lot of this automated at this point.  Some posts take a bit of digging to identify the source (stone) that bot searches get denied trying to download( the captcha thing).

  Right now I’ve identified 100+ conlangs, many are variations of the same family.  This makes things more complex but also, many of the stones apply to multiple conlangs because posts are repeated in different conlangs.  There’s sort of this evolving lang.  

  Like you, i found there’s also this mad lib aspect to the posts to make things sound official—esp with UFO/defense posts. This was super disappointing to me. UFO lore community is filled with larpers and many of those posts are point in that direction—taking legit govt sources and swapping provocative UFO lore lang. 

  Right now I’m trying to figure out the best way to share what I’ve got so far.  It’s a pretty big Db that’s evolving as I pull in more sources and identify more langs.  I just don’t know what would be most helpful.  A bunch of CSVs?  At this point it’s a data volume thing.  Not actual db size … it’s about 3.5 gb. It’s just a ton of information —- original posts, cleaned up post, translated post, stones, and then the metadata tracking pairing and parsing for each of the 10K+ posts.

  Def gonna check out your GitHub. This is awesome.😎

  - **u/Trap-Daddy-dev** · 2026-10-12 23:12:10 UTC · score 2 · `pgdh90c`

    this is really cool/good to hear and yeah def dm me or ping me in the discord, either works.

    the telephone game thing explains something i couldnt. the 2020 pages in the language i cracked (de / af / aba) have totaly new words for the / of / to (wese / sast / wuge) but the content words are all the same as the 2015-16 pages. i wrote that off as “they updated the table”. your version makes more sense. im going to fix my writeup, i said theres no evolution and thats only true inside one language. will credit you.

    posts repeated across conlangs is huge for me. the pages i most wanted to read are the milorb ones and theyre all in languages i cant crack. if any of them have a twin in a language thats already done, the sentence length fingerprint would find it. do you have stones or twins for any of these?

    \- axis: from lightning bugs to milorbs (2017)

    \- ai-aided mission profile design and exotic weapons (2024)

    \- sruavs and milorbs (2018)

    \- becoming aliens (2020)

    \- beyond contact: intercourse, dischronal events, grammaticalization in denebian probes (same language as mine, about 80% readable, no source found)

    quick check we could do, swap word lists for one language weve both done. if two lists built seperately agree thats real replication.

    on sharing the db, my 2 cents, dont try to ship 3.5gb. the most usefull thing by far is the stones table. one row per post: url, language, source citation, how confident. thats a small csv and it lets anyone check a match without trusting eitherr of us. then the anchor lists per language as csvs, and the core loop. the full db can sit somewhere like zenodo/mega or the internet archive for people who want it. id leave the full post texts and the source pdfs out of the public repo, but that just my opinion.

    and yeah no idea why anyone would build this. glad im not the only one who was a bit gutted about the ufo posts lol

- **u/UnlimitedPowerXR** · 2026-10-13 19:26:21 UTC · score 2 · `pgjl8sq`

  Can you go through their last post, because it sounds as if it is a farewell. The last post has a sort of solemn and but of an ominous tone.

  On what can be read. One line is a warning (6.5). A few  
  short lines have weight:  
  “They cannot become …  
  ”  
  ,  
  “The … is there”  
  ,  
  “without …, … may  
  ”  
  …  
  ,  
  “It matters little to nachi.  
  ” Against that, the text closes on a wish for “you”  
  , the  
  dedication is a gift (“for whom I had … this work”), and the long paragraph 3 reads as a  
  statement of belief, not of threat. The tone is that of a preface or a testament: a caution  
  handed on with the work.  
  Two cautions apply to the caution. First, the words that carry mood are precisely the  
  unread ones;  
  “will be … at the …  
  ” can turn a sentence from shipwreck to homecoming.  
  Second, a month of silence after a post makes every line in it feel heavier than it would  
  have on the day it appeared.

  - **u/SadCardiologist5674** · 2026-10-13 21:25:04 UTC · score 3 · `pgkdwlt`

    The source of text is The Black Pullet. The last paragraph is especially heavy considering they've stopped posting:  
    And you, for whom I have written this work, you who seek to enlighten yourself, to penetrate, to understand the mysteries and the secrets of nature, work with consistency, persevere, purify yourself to obtain success, the object of your wishes and your desires. Consider that the smallest stain with which your heart and your soul will be contaminated will be an invincible obstacle against success. You will see the harbour without being able to enter and will be shipwrecked at the moment when you believe yourself saved. Watch, pray, hope. Adieu my dear and well loved readers. May you be able to play with all the ease which has become my lot.

    - **u/UnlimitedPowerXR** · 2026-10-13 21:53:49 UTC · score 2 · `pgkk5up`

      Wow, yes that’s it. Yes, this is a time to pray, based  
      on this we should expect some radical changes coming soon. The smallest stain… this relates to why we are considered uncivilized, we as a humans should have one mind and the goal is to have a society where you can take anyone from the world at random and they would be able to convey a message that everyone can relate to. Yet we are so divided. 

      But the faith and hope is that "we all come from God, God is everything, and without God nothing can exist."
