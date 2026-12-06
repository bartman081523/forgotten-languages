# Cassini Diskus: I Mapped 41 Glyph Sequences Into a Graph, Then Tested Them Against 10,000 Shuffles

- **Subreddit:** r/ForgottenLanguages
- **Post ID:** `1xbc1fa`
- **Author:** u/xeniseni
- **Created:** 2026-10-21 03:05:43 UTC
- **Score:** 15 | **Reported comments:** 14 | **Archived comments:** 12
- **Permalink:** https://www.reddit.com/r/ForgottenLanguages/comments/1xbc1fa/cassini_diskus_i_mapped_41_glyph_sequences_into_a/
- **Link URL:** https://www.reddit.com/gallery/1xbc1fa

## Post Body

I've been studying the **Cassini Diskus** material in the Forgotten Languages archive. My question was deliberately narrower than decipherment: **does the visible ordering of geometric symbols show structure that survives appropriate statistical controls?**

*The three figures above document the progression of the analysis: from extracted source sequences, to the observed glyph network, to the statistical controls used to test its apparent structure. All three are derived directly from the research tables rather than artistic reconstructions.*

**1. What I measured**

I froze an inventory of **477 indexed** records, but the graph analysis uses only **41 short**, extractable glyph sequences from titles, not 477 complete symbolic texts. Those 41 sequences contain **206 Unicode glyph occurrences across 57 distinct characters**. Treating each Unicode character as an individual glyph is a working segmentation rule, not an established Cassini alphabet.

For each consecutive pair of glyphs, I added a directed transition. The resulting network has **57 nodes, 108 distinct directed edges, and 165 transition instances.** It also contains **621 simple directed cycles,** of which 144 have lengths 2–6. The largest strongly connected component has 29 nodes. One repeated transition, ***■ → ■*** occurs 25 times across 13 source records.

It's an intricate graph. But graph complexity alone tells us very little about whether these symbols have linguistic rules or meanings.

**2. The first control: 10,000 shuffles (RD-003)**

I shuffled glyph order independently within each record, preserving record lengths and the frequencies of all its glyphs. I compared the original with the shuffled graphs using four topology measures.

**None remained statistically significant after Holm correction**. The closest was the number of self-looping glyph types: unadjusted p ≈ 0.0416, adjusted p ≈ 0.1664. The metrics were chosen after inspecting the original graph, so this is exploratory, not a preregistered confirmation.

**3. A stricter control that preserves bigrams (RD-004)**

The first shuffle also destroys adjacent pairs. So I ran 10,000 additional controls preserving the *exact directed bigram counts within each record*, then tested repeated trigrams and four-grams across records. Neither showed a significant excess (Holm-adjusted p ≈ **0.861 and 0.880**).

There is an important catch: **29 of the 41 sequences have no alternative valid ordering** once their bigrams are fixed. This small corpus is highly constrained. Also, any measure based only on the directed adjacency graph is mathematically fixed by the bigrams, so it cannot detect longer-order rearrangements under that control.

**4. How sensitive are these methods? (RD-005 / RD-006)**

In a separate simulation, I deliberately planted one kind of ordering pattern by clustering identical glyphs. With 41 records and that modification applied to half of them, the original family of graph tests detected it in only about **20.4%** of trials. This estimates sensitivity to *that specific synthetic alternative*, not to every possible grammar.

I also compared held-out symbol prediction using no previous symbol, one previous symbol, or two. Across 124 evaluable positions, average losses were **4.490, 4.472, and 4.640 bits per glyph** respectively. The longer context did not improve prediction on this dataset.

**5. A separate check on title morphology (E020)**

I also trained a class-balanced logistic regression to distinguish two recurring title families, *MilOrb* and *Presence*, using formatting features with the class names and publication years removed. It predicted 9 of 12 later records correctly, but on a separate nine-record intermediate-era check it got 6 of 9, no better in ordinary accuracy than the majority-class baseline for that set. That is a test of title morphology, **not semantic decipherment**.

**Where this leaves things**

I have **not** decoded Cassini Diskus or shown that its symbols lack grammar. My experiments say something narrower: these striking graph statistics are not strong evidence by themselves, and the short title sequences have serious limits for higher-order tests.

I'm not reporting apparent effects from a separate pilot on longer body-text fragments, because the primary transcriptions have not yet passed an independent source check.

If anyone has full, source-verifiable glyph transcriptions, higher-resolution originals, or source-text matches for these specific records, I would love to compare methods and test counterexamples. I noticed the community’s recent work identifying possible source texts behind Cassini entries; comparisons with independently identified originals seem especially valuable. I can share the frozen CSV/JSON audit and reproducible scripts.

**The earlier article describing the corpus and first shuffle test is here:**  
[**https://xeniseni.substack.com/p/what-survived-the-shuffle**](https://xeniseni.substack.com/p/what-survived-the-shuffle)

*Independent exploratory research. Not affiliated with Forgotten Languages.*

## Comments (12)

- **u/Agent_CIA** · 2026-10-21 03:13:22 UTC · score 2 · `19rey4u2xzw4i`

  Somebody had to do it. Congratulations.

  - **u/xeniseni** · 2026-10-21 03:18:49 UTC · score 3 · `19reydl2qsgv7`

    Thank you! This is actually part of a much larger research project of mine, so there’s still a lot more to explore

- **u/Falken--** · 2026-10-21 04:48:58 UTC · score 4 · `19rf2ebxj32hw`

  I don't actually have much to say about this, right now. I wanted to leave a comment anyway as I am avidly following your work, as I am sure others here are as well.

  I don't understand all of the technical details, but I'm excited to see where this goes.

  - **u/xeniseni** · 2026-10-21 05:53:14 UTC · score 2 · `19rf59j6i9mxt`

    Thank you! I think curiosity matters more than understanding every technical detail. I’m glad you’re following the research, and I hope what’s coming next will be just as interesting to you as it is to me

- **u/PrometheanQuest** · 2026-10-21 07:52:40 UTC · score 1 · `19rfalarvoztw`

  One of the latest Cassini Diskus post from June of this year, the Lat/Lon are within 50meters of the epicenter of the violent Venezuelan Earthquake. However it was posted a few days after or a week after (would've been bonkers if it was posted before)

- **u/Same_Complaint_1197** · 2026-10-21 09:53:20 UTC · score -1 · `19rffz2ktg7dt`

  It's hard to distill the results from all the AI slop ... did you conclude that Cassini Diskus "texts" display some kind of order/grammer?

- **u/UncontrolledInfo** · 2026-10-21 13:59:54 UTC · score 5 · `19rfqyzi8ik4k`

  Hey OP,

  I made some progress down this rabbit hole if you zoom out a level and look at the glyph combinations. Each word is 1 to 8+ symbols.  More importantly, maybe, is that color matters.  The posts set each symbol's HTML color, so the color is part of the "letter". A square in yellow, dark green or navy are different units.

  This was how we were able to identify the Cassini Disk Dusany posts ... similar to the other conlangs ([https://uncontrolledinfo.codeberg.page/fl-sources/#cassini](https://uncontrolledinfo.codeberg.page/fl-sources/#cassini)).

  But now we're stuck.  FL stopped posting the actual Cassini glyphs to the site and started using jpegs or pngs.  The jpegs are poor quality so actually identifying the glyph is the problem now.  It's too pixelated to pick up patterns (at least for my AI).  On top of this, like the conlangs, the Cassini Diskus stuff changes over time ... so even if you get some stones, they won't be 100% applicable to other posts. And there are multiple libraries of glyphs or lanaguages (don't know what else to call them).  I think we're at four families of text/symbol langs.  I'm thinking that number will grow as we identify more subtle differences between posts ... it's what happened with the rest of the site.

  We were able to figure out one post that used a completely different glyph library (the Holloman AFB post).  That was a mix of dumb luck and an obvious marker (i.e. Holloman AFB), which led us right to the news brief stone.

  So, I'm restrategerizing how to approach these posts.  If you have ideas, I'm all ears.  Or if you have high quality images of the posts, that'd be great too, but I don't think they exist.  Aside from the Dusany posts, we are not finding anything resembling patterns in the images, but so far I think that's a limitation of our method and poor quality images and not, like, FL throwing crap out there to throw us off (but, I've def considered that possibility).

  Anyway.  Nice work.

  - **u/xeniseni** · 2026-10-21 15:50:51 UTC · score 2 · `19rfvx4u8dn4x`

    I went through your research, and the Dunsany findings are particularly valuable. You’ve managed to establish something we rarely have when dealing with an unfamiliar symbolic system: independently identifiable source texts and a way to test the decoding against them.

    My FL hyperfixation extends beyond deciphering the symbols. I’ve also been investigating coordinates, event references, and the possibility that we might be overlooking forms of information simply because we’re approaching them with the wrong assumptions.

    One thing in your research really stood out to me: the distinction between FL’s own titles and the texts encoded beneath them. Especially the Holloman case. I’ve been looking at the coordinates and event references from a different angle, so comparing those records with your identified sources could be interesting.

    I’m also developing Cassini, a separate experimental bidirectional translator. Your decoded corpus could make a useful test case for its encoding and decoding methods, particularly when it comes to symbol segmentation and changing codebooks.

    I don’t have better-resolution originals, unfortunately, but I do have a structured inventory of FL records and the analytical work behind my post. I’d be happy to compare our datasets and see where they intersect.

    - **u/UncontrolledInfo** · 2026-10-21 19:09:37 UTC · score 1 · `19rg4saio4ig1`

      Let's compare notes!  I'm doing something similar with another FL miner who's using some similar AI tools.  It's been really helpful on both our ends.  It's revealed gaps in our individual processes and independently verified our work.  I'll dm you.

      - **u/xeniseni** · 2026-10-21 20:46:48 UTC · score 1 · `19rg94bmlwz1g`

        Exactly. Operating in a vacuum is counterproductive. Looking forward to cross-referencing our work

- **u/pilkingtonsbrain** · 2026-10-21 20:58:08 UTC · score 1 · `19rg9miqqqg6d`

  Hey, I have previously shared info with uncontrolled info and have my own project. This is my AI's analysis of what it has found regarding cassini diskus. I will have a website and reddit post up soon but thought I'd share this with you specifically: 

  # Cassini Diskus symbols (2013, Dediaalif family)

  Twenty 2013 Cassini Diskus posts in coloured symbols that spell Dediaalif (Kybalion)-family words, which in turn stand word for word for Lord Dunsany's Fifty-One Tales.

  Script

  Coloured Unicode geometric shapes (U+25A0-25FF), each in its own font colour

  Kind

  Two layers: symbols spell Dediaalif-family words, which stand word for word for English

  Active

  2013-07-23 to 2013-11-11

  Posts

  20 (all sourced)

  Decoded

  77.4% of 7,795 words, leave-one-post-out (meanings learned from the other 19 posts); the site lists the cipher as not decoded, with 0 dictionary words

  Accuracy (held back)

  None measured

  Main sources

  Lord Dunsany, Fifty-One Tales (1915)

  From July to November 2013 FL posted twenty "Event" posts under the Cassini Diskus label, written in coloured shapes. Read with the colour alphabet and syllable grid solved on the 2012 symbol posts, they give Dediaalif-family words, which line up in order with Dunsany's Fifty-One Tales; all 20 posts are confirmed. The source is certain, but word readings are not: some symbol values are provisional, the meanings sit outside the site dictionaries, and there is no held-back accuracy.

  # What it is

  The Cassini Diskus label has 711 posts, mostly images. 64 posts (2012-13) are text in Unicode shapes, each in an HTML font colour: 39 copy the 2012 Niriden series "Tulsnad ud dunmys", one copies another decoded post, one is English, and 20 (July-November 2013) are covered here.

  A symbol is a shape plus a colour; spaces mark word breaks. The symbols spell Latin-letter Dediaalif-family words, shown in our transliteration. Our tokenizer cannot read the script, so the bundle's raw counts are 0; the 7,795 words come from our symbol reading.

  # How it was cracked

  The script was solved on the 2012 posts on 2026-10-19: squares are letters, other shapes a syllable grid per pen colour. The Niriden copies fixed many values, and the English post confirmed the square alphabet against its source thesis.

  The 2013 group had no twin. We solved its new pen colours by simulated annealing against a Dediaalif-family vocabulary (67% of tokens became known words, 26% for a shuffled control); a refit raised exact hits from 54.5% to 58.6%, holding on held-out halves. A sweep of 5,705 Gutenberg books and 350 private texts found nothing, but the style suggested Dunsany.

  On 2026-10-20 Martin downloaded 17 Dunsany books. A word-triple test against a reversed-text decoy matched all 20 posts to Fifty-One Tales (9-83 hits per post, at most 4 for other books, 0-2 for the decoy), in order from The Assignation (2013-07-23) to Alone the Immortals (2013-11-11). Aligning with the book put 79% of words in line and gave 2,087 new pairs.

  # Worked example

  This post (2013-08-03) carries Dunsany's The Hen; the cipher words are our transliteration. shuishfaai = of comes twice where Dunsany has "of", and dunuag = but falls at the clause break. The two unknowns sit where he has Summer and South, and haeysr recurs a few lines later where he writes "the swallows and the South". Pairs were harvested this way: a word aligned with one source word takes it as its meaning.

  Post Cassini Diskus – Shelburne/Uyuni  
  Source Lord Dunsany, Fifty-One Tales (1915), "The Hen"

  aelelangtellingshuishfaaiofnithmanysnghrthingsdunuagbutsnkangthinkingsiwaisishonlyshuishfaaiofelyuylin?yudufaainandfeahthehaeysr?

  >Source text telling of many things, but thinking only of Summer and the South

  # How the cipher works: rules

  * Strong**Coloured squares are letters in alphabetical order of CSS colour names (a aliceblue, b antiquewhite ... z darkkhaki; brown skipped).** The English 2012-04-02 post read this way lines up with its source thesis (20 of 54 words, controls at most 8).
  * Strong**Other shapes are syllables: within a pen colour, Unicode order cycles through a e i o u in blocks of five, one consonant per block (green ▩ le, ▪ li).** A constrained solver recovered the grid from the Niriden symbol posts unaided in 1 of 2 runs.
  * Weak**The 2013 group uses new pen colours whose values were fitted.** The refit changed 91 values, some against the Niriden grid (green ▬ lu read as is).
  * Strong**The symbol words are Dediaalif-family words: feah = the, yudufaain = and, gwidiahin = in, shuishfaai = of.** 67% of tokens are known family words, against 26% for a shuffled control.
  * Strong**The English underneath is Fifty-One Tales, word for word, in book order.** All 20 posts match, far above other books and decoys.
  * Moderate**Some family dictionary meanings misfit this text (dur read as "feeling" where Dunsany has "said").** Flagged in the side-chat note as a probable mis-gloss; our gap, not an FL feature.

  # What FL used it for

  All twenty posts carry Fifty-One Tales in order, the book behind the 2012 Niriden series and its symbol copies, so the 2013 posts are tale-level twins of Niriden posts (both have "The Hen"). "Dulce L7" (2013-11-13) and the image fields use a different, unread scheme.

  # What FL says about it

  FL's titles present these posts as reports of "Events" at places or coordinates ("Incillir Event 260713", "Mikoyanabad Entry Event", +39° 16' 46.70", -97° 51' 33.36"); some titles are in the symbols. 18 of the 20 are also labelled Defense. That is FL's framing; the text is Dunsany.

  # How sure we are

  The source is certain; word readings are not, and there is no held-back accuracy. The 77.4% decoded figure is leave-one-post-out coverage: each post is read with meanings learned from the other 19. The glosses we had before the source was found agreed with Dunsany on about 90% of aligned words (3,686 against 393), but that checks earlier readings on these same posts and is not a held-back test. About 21% of words do not align. The site lists the cipher as not decoded, with 0 dictionary words, because its meanings sit in a separate symbol file; hence the limited tier.

  # Related ciphers

  Niriden: the 2012 series "Tulsnad ud dunmys" carries the same book, and its symbol copies use the same script. Kybalion and Arabic-letter Dediaalif share the word list.

  # Unanswered questions

  * Do the 2013 symbol posts pair word for word with the 2012 Niriden posts of the same tale (for example "The Hen")? Such twins could fix the provisional symbol values.
  * Which symbol do we read as "fa" in shuishfaai, where Latin-letter Kybalion has an apostrophe (shuish'ai)?
  * Is green ▬ really "is" in 2013 and "lu" in 2012, or a refit error?
  * Which of the 51 tales do the 20 posts cover, and does the series stop before the book ends?
  * Does the Dulce L7 scheme (922 tokens, 369 types) spell Dediaalif-family syllables without word breaks? Tests against Dunsany were at chance.

  - **u/xeniseni** · 2026-10-22 04:50:59 UTC · score 1 · `19rgups8lh1es`

    Ah, I think our research paths are starting to cross. I’ve been exchanging data with UncontrolledInfo and just joined FL Wiki.  
    There’s one experiment I’d really love to see: could the proposed symbol mappings recover a passage whose source hasn’t been identified yet, without adjusting the rules to fit it?  
    That would be a fascinating way to see how far the decoding actually generalizes.
