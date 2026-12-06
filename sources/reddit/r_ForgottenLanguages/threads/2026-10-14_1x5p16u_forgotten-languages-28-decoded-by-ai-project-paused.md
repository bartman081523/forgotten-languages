# Forgotten Languages 28% decoded by AI (project paused)

- **Subreddit:** r/ForgottenLanguages
- **Post ID:** `1x5p16u`
- **Author:** u/pilkingtonsbrain
- **Created:** 2026-10-14 11:44:27 UTC
- **Score:** 54 | **Reported comments:** 13 | **Archived comments:** 13
- **Permalink:** https://www.reddit.com/r/ForgottenLanguages/comments/1x5p16u/forgotten_languages_28_decoded_by_ai_project/

## Post Body

Claude has decoded a large portion of the Forgotten Languages website using some quite complex and impressive coding and methods. It took about 20 hours of work, using a weeks worth of tokens costing approx $20. The speed at which the model works, and the methods it used were honestly very impressive. I have briefly worked on decoding some parts in the past, and the amount of work done here is light years ahead of any previous efforts done by anybody else as far as I am aware. The project is currently paused as I have hit my weekly token limit. Claude has produced a writeup (copied below in this post) and an interactive website where you can view translations of every post where available.

Website: [https://claude.ai/artifact/W8nmX8a2toV7wCCKfoctba](https://claude.ai/artifact/W8nmX8a2toV7wCCKfoctba)

Seeing as Claude is better at explaining what they did vs me, the following is written by AI

# At a glance

Forgotten Languages looks like a library of lost and secret languages. Almost every "language" on the site is actually a cipher: English (sometimes Spanish) with each word swapped for an invented one, commas and full stops left in place. Underneath, the posts carry ordinary texts: Norse and Celtic fairy tales, the Forgotten Books of Eden, Victorian theosophy, Taoist classics, and from about 2013 real physics and philosophy papers dressed up as documents of a fictional defence programme. About 28% of the site's cipher text can now be read, and 1,515 posts have been matched to the exact text they encipher.

|Measure|Figure|
|:-|:-|
|Posts on the site (Dec 2009 – Oct 2026)|10,187|
|Posts with no cipher text (images, video, symbols)|1,982|
|Cipher words, all scripts|about 6.7 million|
|Cipher words our dictionaries translate|about 1.9 million (28%)|
|Posts matched to their source text|1,515|
|Distinct source texts identified|54|
|Site labels that look like ciphers|296|
|Ciphers with a working dictionary|39|
|Largest single dictionary|Dwryne, about 16,000 words|

# What Forgotten Languages is

[forgottenlanguages.org](http://forgottenlanguages.org) is a blog that has published more than 10,000 posts since December 2009. Almost every post is written in what looks like an unknown language: Welsh-looking words ("Yr dad dys nwtlwd ysys loi aeg onagabmy dlomy"), Gaelic-looking words, Romani-looking words, Polynesian-looking words, strings of Chinese characters, Arabic, Hebrew, Greek and Cyrillic script, and even rows of geometric symbols.

Each post carries labels. Some name the "language" (Dwryne, Niriden, Aylid, Yid, Siel and about 290 others). Others name topics: Defense, NodeSpaces, Philosophy of Language, Neurolinguistics, Sufism, Theosophy, Alchemy, Lilith. Many posts open or close with an English title, abstract or bibliography, and cross-reference other posts by codes such as "FL-120519".

The site has several faces at once:

* **A language showcase.** In its early years (2009–2015) it presents itself as a collection of rare, extinct and constructed languages, with series of numbered chapters in each.
* **A defence and UFO storyline.** From about 2012 the "Defense" label (1,267 posts) frames posts as reports of a military and intelligence research programme: alien species ("Giselians", "Sol-3"), time-traveller threats, neutrino communication, "thought signals", mind uploading. 605 of these are "Cassini Diskus" posts with almost no text, just symbol strings and images.
* **An esoteric library.** Hundreds of posts sit under Sufism, Theosophy, Alchemy, Nag Hammadi and Lilith, with English quotes and scholarly bibliographies.
* **A publisher.** A bookshop, Aureum Linguae, says it has cooperated with "Forgotten Languages Organization" since October 2017, and its catalogue codes name FL ciphers. Its 41 titles cost €70 to €735, and one €3,300.

The question this project set out to answer was simple: what do the "languages" actually say?

# How the ciphers work

Nearly all of the "languages" are produced by a handful of simple mechanisms, applied to real English (or sometimes Spanish) text. Four kinds of cipher account for almost everything we have read.

# 1. Word-for-word substitution

Each English word is replaced by a cipher word, always the same one within a cipher. Word order, capitals and punctuation are kept the same. This is the workhorse method: Dwryne, Niriden, Aylid, Yid, Nymma, Romaniel, Dirya, Deyl and dozens more.

For example, a Dwryne post from February 2012 begins:

>Eid yae alridanad lwryd dys Ryg dingyr eid alrp. Yr dad dys nwtlwd ysys loi aeg onagabmy dlomy, myrmyd emitys duys cyfyndys …

It is William Elliot Griffis' *Welsh Fairy Tales* (1921), chapter "The Fairy Congress" which is in English:

>One can hardly think of Wales without a harp. The music of this most ancient and honorable instrument, which emits sweet sounds …

The word pairs fall out one by one: *yr* = the, *dys* = of, *aeg* = and, *dad* = music, *emitys* = emits. Some cipher words are distorted English (*emitys*, *onagabmy* for honorable); most are not.

Titles are enciphered the same way, which made them the first footholds. The Dwryne post "Yr sad myd yr geat-skyn" is Jacobs' tale "The Lad with the Goat-Skin", and the long Dwryne series "Yytys aeg Mysysndys dys yr Gyltel Ragy" is "Myths and Legends of the Celtic Race" (Rolleston, 1911), one chapter part per post.

The substitution is not always one to one. Dwryne merges *he*, *it* and *she* into one word, *cyid*, so translations read slightly off in places. Several ciphers are close relatives: Dwryne grew out of an earlier cipher, Weddag, and shares much of its vocabulary.

# 2. Spanish underneath

About 180 posts encipher Spanish rather than English. Sixteen posts of the 2013 "José Hierro" series are poems by the Spanish poet José Hierro, enciphered line by line. Four different ciphers (Affel, the Ladd cryptolect, Belas in Greek letters, and Aljamia, which is plain Spanish written in Arabic letters) all carry the same Spanish translation of *The Cloud of Unknowing* (*La nube del no-saber*).

# 3. Sound codes in Chinese characters

About 460 posts are strings of Chinese characters that mean nothing in Chinese. They spell English by sound: each English word becomes one to four groups of characters chosen for how they are pronounced. *鱠* stands for "and". A whole series of 127 posts (labelled 着闇奧 厨亞 偖俄賠他) is George Meredith's *The Shaving of Shagpat* (1856) spelled out this way. A sound code has no fixed dictionary of words, so it needed a different attack (below).

# 4. The same cipher in another alphabet

Many Arabic-, Hebrew-, Greek- and Cyrillic-script ciphers are not new ciphers at all. They are Latin-script ciphers transliterated letter by letter. Two examples:

* **Taniti is Idhun in Arabic letters.** A 2018 post on the story of Susanna is titled "Alá baimava uná Šošana – اله بيموا ونه ششنا" and gives the same text twice, Idhun first and Taniti second, with identical punctuation: *kaše* = کشه, *alá* = اله, *uná* = ونه.
* **Arabic Deyl is Deyl.** *lyrhy* ("pleasure") becomes لیرحی: Arabic ه, ا, و, ی and ؤ stand in for vowels, ح for h and ش for š.

About 20 posts publish one text in both a Latin-letter and an Arabic-letter (or symbol) version side by side, in ciphers such as Eastkarbelian, Layl, Adwhi, Adar, Dareg, Karbeli and Nythra.

# What each cipher method has in common

Punctuation survives, word order survives, and the same source can be run through any of the mechanisms. That is the signature of software applied to existing text, not of hundreds of languages built by hand. It is also what makes the ciphers breakable.

# How they were cracked

Every crack followed the same loop: find a foothold, find the source text, line the post up with its source, and harvest word pairs. The bigger dictionary then reads more posts, which leads to the next source. What changed from cipher to cipher was the foothold.

\[embed: node/3c6d225a-7e72\]

# Titles and serials

The first breaks came from a series. 57 Niriden posts from August to December 2011 each carry one tale, and their titles turned out to be the tale titles of George Webbe Dasent's *Popular Tales from the Norse* (1859), word for word. Once the titles lined up, the tales did too: 84,768 words matched, giving about 4,300 word pairs. Dwryne fell the same way to Joseph Jacobs' *Celtic Fairy Tales* (1892).

# English printed beside the cipher

Some early posts print an English paragraph next to its cipher version. A 2010 post gives the same passage in English, in Alashi and in Ned, which gave both ciphers their first words. A Ladd post titled "Dawidd (P. 45)" is Psalm 45 from the 1650 Scottish Metrical Psalter: all 382 cipher words matched, verse by verse.

# Twins

FL reuses texts. The same Jacobs tale appears in Dwryne in 2011 and in the Gaelic-looking Naoed cipher later; Dasent's tales return in the French-looking Trova cipher in 2016. When one twin is readable, lining the two up gives the other cipher's words directly, with no source text needed.

# Phrase search

With a partial dictionary, a post reads as English with gaps. Searching the web for the longest readable stretch often finds the source. This is how the modern papers behind the Defense posts were found. The Yid post "Intragalactic communications using 6.3 PeV neutrinos" is the arXiv paper by Learned, Pakvasa and Zee on galactic neutrino communication (36 of 40 sentences matched). The Idhun post "The Ubaid Complex" (2013) is Carter and Philip's chapter "Deconstructing the Ubaid" (2010): 351 of 401 decoded four-word phrases appear in it. In all, 25 Defense-era posts were matched to modern papers this way.

# The punctuation fingerprint

The most powerful method needs no dictionary at all. Because punctuation survives encipherment, the sequence of commas, semicolons and full stops in a post is a fingerprint of its source. Every run of 12 punctuation marks in every post were compared against hundreds of candidate books, and against a shuffled copy of each book as a control. It opened ciphers nobody could read:

* **Belas**, a cipher in Greek letters, is the Spanish *Cloud of Unknowing* (1,005 of 3,263 clauses verified).
* A Chinese-character fairy-tale series is S. M. Mitra's *Hindu Tales from the Sanskrit* (1919).
* **Deyl** is Mabel Collins' *Light on the Path* (1888): one post matched 76 of 76 punctuation runs, another 79 of 87.
* Eight more ciphers got a first foothold each (Taniti, Zussi, Aym, Honi, Feishu, Slahu, Kebəri, Wuarsi), against the Forgotten Books of Eden, Lévi, the Great Seth, Giles, Plotinus and Blavatsky.

Its weakness is long books. A 200,000-word book contains so many punctuation runs that some match by chance; even posts known to be *Shagpat* "matched" Mead's *Fragments of a Faith Forgotten*. So a match only counted when the shuffled control stayed near zero and the aligned words agreed with each other.

# Lining up and harvesting

Once a source is known, the post and the source are aligned clause by clause. Clauses of equal length pair up word for word; a pair seen consistently becomes a dictionary entry. Every match was checked against a wrong source as a control. Later tools aligned by known words rather than punctuation, which worked even where FL had abridged or reordered the text.

# Sound codes

The Chinese-character code has no word dictionary to harvest, because one English word is spelled by several character groups. We aligned *Shagpat* posts with the novel and let a statistical model (expectation–maximisation) learn which groups of characters spell which English word. The result is a table of 9,175 character strings, which reads the five main Chinese series at 88–97%.

# Consonant skeletons

For the transliterated ciphers we reduced words in both scripts to their consonants. In Taniti posts from 2018–19, 67% of words share a skeleton with an Idhun word, against 40–45% for four unrelated ciphers used as controls. For Deyl, 150 of 183 words with the same meaning in both scripts share their consonants, which let the Latin and Arabic dictionaries fill each other's gaps.

# What did not work

English quotes inside ciphered posts looked like obvious leads, but they turned out to be decoration. The Eastkarbelian post that quotes Titus Burckhardt does not encipher Burckhardt, and the same went for quoted papers in Dagani and Nythra posts. Mabel Collins' other books explained none of the 13 unmatched Deyl posts. The Susanna text behind Idhun and Taniti is a free retelling, not the Douay-Rheims or King James wording.

# What the posts contain

The hidden texts fall into a few families. Most are books anyone can download from Project Gutenberg or the Internet Sacred Text Archive.

# Folk tales and myths

The largest block. Dwryne and Niriden alone carry Dasent's Norse tales, Jacobs' Celtic tales, Rolleston's *Myths & Legends of the Celtic Race* (251 posts, the single biggest source), James Stephens' *Irish Fairy Tales*, Leahy's *Heroic Romances of Ireland*, Griffis' Welsh and Dutch tales, Emerson, Chisholm and Lord Dunsany's *Fifty-One Tales*. Polynesian-looking Hawa carries George Grey's *Polynesian Mythology*; Romaniel and a Chinese-character series carry *Hindu Tales from the Sanskrit*.

# Scripture and apocrypha

Niriden enciphers almost the whole of *The Forgotten Books of Eden* (1926) and the *Secrets of Enoch*. The "Manx-looking" cipher is the King James Genesis, verse by verse. Ladd has Psalm 45; Idhun and Taniti a retelling of Susanna; Aym and Honi the Nag Hammadi *Second Treatise of the Great Seth*.

# Occultism, theosophy and mysticism

The 2011 Dediaalif series is *The Kybalion* (1908). Several ciphers carry Éliphas Lévi's *Magical Ritual of the Sanctum Regnum*. Deyl is Mabel Collins' *Light on the Path*. Single posts match Blavatsky's *Isis Unveiled* and Plotinus. Four ciphers carry a Spanish *Cloud of Unknowing*.

# Chinese and Taoist texts

The Chinese-character sound code carries Lionel Giles' *Musings of a Chinese Mystic* (Chuang Tzu) and *Sayings of Lao Tzŭ*, the *Principal Teachings of the True Sect of Pure Land* (1910), and Meredith's oriental fantasy *The Shaving of Shagpat*. Giles' Lao Tzu appears a second time in Arabic-letter Dediaalif.

# Poetry

Sixteen posts are poems by José Hierro, in a Spanish-based cipher.

# Modern papers, dressed as the storyline

From about 2013 the Defense posts encipher real modern writing, with the storyline's names swapped in. Examples:

* Yid, "Other Enemies: Giselians, Sol-3…" (2015): Robin Hanson's *Burning the Cosmic Commons* (1998), an economics paper on how a civilisation would colonise space, recast as intelligence on alien species.
* Yid, "Countering the Time Traveler Threat" (2015): David Lewis' philosophy paper "The Paradoxes of Time Travel" (1976).
* Yid, "Stellar Engineering: Technetium-based Beacons" (2015): Richard Carrigan's arXiv paper on interstellar archaeology.
* Aylid, "Neutrino counter nuclear weapons" (2016): an arXiv physics paper (0805.3991).
* Dirya, "Katak and the Mu-Nagwi" (2018): David Chalmers, "Mind Uploading: A Philosophical Analysis".
* Nymma, "Eytir reaeir beuyn" (2020): Thérèse of Lisieux, *Story of a Soul*, chapter X.

The pattern is consistent: the English additions make a claim about a secret programme, and the cipher underneath is an unrelated scientific paper on a nearby topic.

# Possibly FL's own writing

Some recent posts, notably the 2024–25 Dirya Defense posts, decode fluently but match nothing we can find. They may be the first sizeable hidden text the authors wrote themselves.

# Sources by number of matched posts

|Source text|Carried by|Posts matched|
|:-|:-|:-|
|Rolleston, *Myths & Legends of the Celtic Race* (1911)|Dwryne|251|
|*The Forgotten Books of Eden* (1926)|Niriden|171|
|Meredith, *The Shaving of Shagpat* (1856)|Chinese sound code|128|
|Stephens, *Irish Fairy Tales* (1920)|Dwryne|99|
|King James Bible, Genesis|Manx-looking cipher|94|
|Dasent, *Popular Tales from the Norse* (1859)|Niriden, Trova, Iress|86|
|Leahy, *Heroic Romances of Ireland* (1905)|Dwryne|86|
|*The Book of the Secrets of Enoch* (1896)|Niriden|82|
|Spanish *Cloud of Unknowing*|Affel, Belas, Ladd cryptolect, Aljamia|62|
|Jacobs, *Celtic Fairy Tales* (1892)|Dwryne, Naoed|57|
|Dunsany, *Fifty-One Tales* (1915)|Niriden|50|
|Giles, *Musings of a Chinese Mystic* (1906)|Chinese sound code|48|
|*Hindu Tales from the Sanskrit* (1919)|Chinese sound code, Romaniel|35|
|Giles, *Sayings of Lao Tzŭ* (1905)|Chinese sound code, Dediaalif (Arabic)|30|
|*The Kybalion* (1908)|Dediaalif|28|
|Griffis, *Dutch Fairy Tales* (1918)|Dwryne|28|
|*Principal Teachings of the True Sect of Pure Land* (1910)|Chinese sound code|27|
|Griffis, *Welsh Fairy Tales* (1921)|Dwryne|24|
|Emerson, *Welsh Fairy-Tales* (1894)|Dwryne|20|
|Poems of José Hierro|Hierro|17|
|Collins, *Light on the Path* (1888)|Deyl|16|
|Lévi, *Sanctum Regnum* (tr. 1896)|Levi family, Zussi, Slahu|14|
|Modern papers and web pages (22 sources)|Yid, Aylid, Nymma, Dirya, Romaniel, Idhun|23|
|Other books (8 sources)|various|39|

# What is still unread

About 72% of the cipher text (roughly 4.4–4.8 million words, depending on how series posts are counted) is still unread. Most of it sits in ciphers where we have no foothold at all.

|Where the unread words are|Unread words (approx.)|
|:-|:-|
|Ciphers with no dictionary (274 labels)|3.43 million|
|Gaps in partly read ciphers (Romaniel, Aylid, Ned, Ladd …)|0.47 million|
|Gaps in mostly read ciphers (rare words and names)|0.38 million|
|Ciphers with only a small crib dictionary|0.10 million|

By script, about 3.1 million unread words are in Latin letters, 0.46 million in Arabic, 0.33 million in Chinese characters (counted at two characters per word), 0.23 million in Cyrillic and 0.15 million in Hebrew, with smaller amounts in Greek and Indian scripts.

The no-dictionary block has a long tail. The biggest pieces are posts with no cipher label (144,000 words), Siel (65,000), Naitsei (64,000), Yanani (63,000), Dareg (63,000), Affel's language (59,000), Adwhi (56,000), Ahaddi (55,000), Shue (54,000), Rhydd (52,000), Nura (48,000) and Mie (48,000). The top 20 hold only a third of the total, and it takes about 100 labels to reach four fifths. Some of these labels are the same cipher under two names or two scripts, so the number of separate problems is smaller than 274.

Two open blocks deserve a mention:

* **Chinese families A–D.** About 180 posts use the same kind of sound code we can read, but their sources are unknown.
* **Naitsei.** An English sound cipher written in Arabic letters (one post is Giles' *Musings*, "Illusions"). Its Gita essays are unread.

# What was built

The working material lives in the project's working folder and files. The main pieces:

* **A corpus of every post.** 10,187 posts scraped with their labels, dates and links, December 2009 to October 2026.
* **Dictionaries for 39 ciphers.** The largest:

|Dictionary|Entries|
|:-|:-|
|Dwryne (with the book series)|about 16,100|
|Chinese sound code (character strings)|9,175|
|Niriden|several thousand|
|Dirya|3,400|
|Nymma|3,280|
|Yid|2,155|
|Affel (Spanish)|1,919|
|Deyl (Latin letters)|1,305|
|Romaniel|982|
|Ladd cryptolect (Spanish)|955|
|Deyl (Arabic letters)|831|
|Belas (Spanish)|731|
|Aylid|698|
|Dediaalif (Arabic letters)|617|
|Crib dictionaries for 8 ciphers|58–439 each|

* **Tools.** Scripts to align a post with its source and harvest word pairs, test a source with a wrong-source control, sweep every post against every book by punctuation, learn the Chinese sound code, compare consonant skeletons across scripts, and decode any post with the best-fitting dictionary.
* **About 30 download scripts.** Run on the user's PC, because the work environment could not reach Gutenberg, the Internet Archive or arXiv directly. Together they fetched more than 160 candidate books and papers.
* [**Decoding Forgotten Languages**](https://claude.ai/code/artifact/72f5377a-563b-460b-bd78-6bbbd7984150)**.** The running technical write-up, cipher by cipher.
* [**FL Decoding Progress**](https://claude.ai/artifact/Rc2uiwnBdGH33st9Q4P75N)**.** A dashboard of coverage by cipher and script and what remains unread.
* [**Forgotten Languages, Decoded**](https://claude.ai/artifact/W8nmX8a2toV7wCCKfoctba)**.** A public-facing site with a page for every post (cipher excerpt, link to the original, our translation, the source passage where public domain), a page for every cipher, a method page and an interpretation page. It is private until shared.
* **The project log.** A running record of every finding, file and dead end, so the work can be picked up again.

Two rules ran through all of it. Copyrighted sources (the Great Seth translation, the Spanish *Cloud of Unknowing*, Hierro's poems, the modern papers) were used privately for word pairs only and are never reproduced. The GitHub and Discord lexicons that started several dictionaries are credited and not republished.

# Conclusions: what the site is

The leading interpretation is that Forgotten Languages is a long-running work of fiction and atmosphere, and the cipher layer is the illusion that makes it work. This is an interpretation, not a proven fact, and 72% of the text is still unread. But the evidence so far points one way.

# What it is not

* **Not lost or real languages.** The "languages" have no grammar of their own. They copy English or Spanish word order and punctuation exactly; only the spellings change.
* **Not hand-built constructed languages.** Hundreds of ciphers in many styles and scripts, all with the same mechanics, point to one piece of software applied to existing text.
* **Not a leak or a hidden intelligence channel.** The secret layer we can read is public material: fairy tales, scripture, Victorian occultism and published papers. Enciphering Dasent's Norse tales is the opposite of hiding something valuable.

# What it looks like

* **The cipher is the spectacle.** Uncracked, a post looks like evidence of lost languages or classified communication. Once cracked, it usually turns out to be a fairy tale or a published scientific paper. The effect depends on almost nobody doing the decoding, and for 17 years almost nobody did at this scale.
* **The cipher content is filler, chosen with taste.** The hidden books are not random. Celtic myth, apocrypha, Gnosticism, Taoism, Sufism and theosophy suit the site's esoteric mood, and the same texts are recycled into new ciphers years later.
* **The story lives in the English parts.** From about 2012 the English titles, abstracts and bibliographies build the Defense storyline. The ciphers underneath supply authority: real papers on neutrino communication, interstellar archaeology, mind uploading and time travel, with storyline names swapped in. Robin Hanson's paper on colonising space becomes intelligence on the "Giselians", for example
* **It changed over time.** 2009–2015 reads as a language showcase filled with public-domain books. From 2013 the Defense storyline takes over, and the hidden layer shifts to modern papers. In 2024–25 some posts decode into text we cannot find anywhere, which may be the authors writing the hidden layer themselves for the first time at scale, or the source material may be transient in nature or unsearchable (news articles. social media posts, paid media etc)
* **It is a sustained piece of craft.** Punctuation-preserving encipherment, a sound code in Chinese characters, transliteration into five scripts, and publication-quality bibliographies, kept up for 17 years, with a partner bookshop since 2017.



Taken together: it looks like an elaborate creative project, part alternate-reality game, part hyperfiction, part art about language and secrecy. Its subject is the feeling of a hidden language, not a hidden message.

# Other interpretations, and how they fare

* **A language-engineering experiment.** The site could be a sincere demonstration of generating languages at scale, with the storyline as decoration. Labels such as Neurolinguistics and Phonosemantics fit this, although recycling fairy tales for 17 years fits it less well.
* **Deliberate disinformation or a psychological operation.** A common claim in UFO circles. Nothing decoded supports it.
* **Something important in the unread part.** Possible. Most unread text is in ciphers with no foothold. If it turns out to be mostly original writing, the hidden layer would carry a story of its own, and this reading would need revising.

# Confidence

|Claim|Confidence|
|:-|:-|
|The ciphers are word substitutions of real English or Spanish text|High: confirmed in 39 ciphers and 1,515 matched posts|
|Most hidden content is public-domain books and published papers|High for the read portion; unknown for the 72% unread|
|The ciphers are machine-generated from existing text|High: identical mechanics across hundreds of labels and five scripts|
|The Defense storyline is fiction built on real papers|Medium-high: consistent in every Defense post we matched|
|The project is a creative or artistic work|Medium: the best fit to the evidence, but the authors' intent is unknown|

# Open questions and where to pick up

The project is paused with every finding logged. The most promising threads, roughly in order of value:

1. **Siel and Rhydd.** The two biggest Defense ciphers with no dictionary (about 65,000 and 52,000 words). One matched source for either would open a large part of the recent storyline.
2. **Chinese families A–D.** About 180 posts in a sound code we can already read. Decoding a phrase from each family and searching for it worked for *Hindu Tales*.
3. **The Latin sides of the twin ciphers.** Eastkarbelian, Layl, Adwhi, Adar, Dareg and Karbeli each appear in two scripts. A source for the Latin side opens both at once.
4. **The unmatched Deyl and Idhun posts.** 13 Deyl posts and Idhun's "Inducing mystical experiences" read well enough to search, but nothing has matched yet.
5. **The recent Dirya Defense posts.** If they are FL's own writing, reading them in full would show what story the hidden layer now tells.
6. **Merging labels.** Some of the 274 no-dictionary labels are the same cipher; grouping them would show how many separate problems remain.
7. **Arabic-letter decoding on the site.** The transliteration method reads about 100 Arabic-script posts that the public site does not yet translate.

Three questions sit outside the ciphers but would test the conclusions directly: what is inside the Aureum Linguae books and who pays hundreds of euros for them, who runs the site, and whether the authors have ever described their method.

## Comments (13)

- **u/PlantSim** · 2026-10-14 13:00:45 UTC · score 12 · `pgok0zv`

  Have to admit when I saw the name Claude in the title I assumed this would be another "I plugged it into AI and got this nonsense" post, but all these findings match pretty much exactly what I've found on my own time. So, excellent work! I am curious what is in the undecoded sections. My current personal theory is that it will be more of the same, because I believe the value for the creators is not what the encoded texts say, but the act of creating them.

  I had not thought to check Spanish sources, or Spanish translations of sources. And the bit about Chinese character sound substitutions is interesting. Hopefully these insights can be further applied to the rest.

  - **u/pilkingtonsbrain** · 2026-10-14 13:08:00 UTC · score 7 · `pgolhft`

    My hunch is also that it will be more of the same, ie that anything under a cipher is just "filler" including cassini diskus which I think could be cracked but will obviously take more work. I suggested claude to check spanish because there are some early spanish posts, and it was theorized that the site creator is spanish, and it paid off. Maybe more of the site is in spanish or perhaps another language. I will most likely continue in a few days. It seems like most of the low hanging fruit has been done. I suspect most of what's left will be slower work unless there is some breakthrough. I think there is a lot of work that can still be done

- **u/Purplexed_UAP** · 2026-10-14 13:26:12 UTC · score 11 · `pgop8mc`

  The articles with no sources that appear to be written entirely by the FL group are indeed the outliers. Last year I worked on the the Dirya lexicon. Matched a little under 3300 words. The culmination of my work at the time was to read one of the defence articles that I found no match for. 
  Found here:
  https://www.reddit.com/r/ForgottenLanguages/s/FDrkBodylc[Reddit post](https://www.reddit.com/r/ForgottenLanguages/s/FDrkBodylc)

  All my work was done by hand. No AI was utilized.
  Are you in the discord? Many languages have already been worked on with vast lexicons. I would hate for you to be jamming tokens on work that has already been accomplished and verified.

  - **u/CoderAU** · 2026-10-14 23:20:34 UTC · score 2 · `pgsjrdc`

    Just read that whole post. Holy shit! As someone deep in the UAP world but new to the Forgotten Languages rabbit hole I am blown away. Could you dm me a link to the discord? I also may be able to contribute as I have some technical skills.

- **u/Human_Frank** · 2026-10-14 13:28:59 UTC · score 4 · `pgoptp7`

  LMAO at the first 150 words only because of copyright. There was a decoded but not sourced post I could fill in the gaps pretty easily but protecting copyright is obviously more important.  

  Great work but I hope we (as a society) get over these copyright issues some day, especially now AI has become so ubiquitous.

  - **u/pilkingtonsbrain** · 2026-10-14 13:33:45 UTC · score 5 · `pgoqtye`

    Yes it's kind of annoying and I'm sure I could tell Claude to ignore it but I'd rather do things ethically at least for now. Internally it doesn't care, it's only because it knows it's a public facing website so it abides by the perceived copyright rules.

- **u/Scared_Range_7736** · 2026-10-14 15:15:20 UTC · score -2 · `pgpdt4c`

  Forgotten Languages seems to be a bunch of nothing. We even know the author already.

  - **u/PrometheanQuest** · 2026-10-14 19:53:56 UTC · score 3 · `pgra7a2`

    No we dont. We just assume, so.

- **u/1over-137** · 2026-10-14 17:31:25 UTC · score 1 · `pgqb743`

  You might get a foothold in undecoded texts from distorted English words. It’s probably more of the same just consider that partial content is a low hanging fruit for the curious.

- **u/frombissautopalau** · 2026-10-14 18:29:14 UTC · score 3 · `pgqpjuq`

  With this and other recent posts it does seem like the mystery is evaporating. That the languages are not really languages but mappings - burns a hole in the narrative.

  On other hand, there is possibility we are seeing one step of the process. After discussions about encoding messages in numbers of spaces in a line or counting specific words only, 1 to 1 translation of word to imaginary word strikes as heavy-handed. Theorethical options are endless on how source texts might be keys to next level. 

  Or maybe i'd just like to keep the thing rolling after pointing to so many interesting frontier  research directions.

- **u/Miu_muse** · 2026-10-14 18:30:53 UTC · score 2 · `pgqpynf`

  Call me when you decipher Taram, I always wanted to read "Zalonat - Jerinat weşalir".

  ![gif](giphy|7AzEXdIb1wyCTWJntb)

- **u/ImportanceThat1732** · 2026-10-14 22:54:37 UTC · score 2 · `pgserdx`

  What do you make of their music videos on YouTube?

- **u/TUBBYWINS808** · 2026-10-15 08:36:39 UTC · score 2 · `pguztt0`

  Cassini Diskus is the most important one though. Everything else is just filler.
