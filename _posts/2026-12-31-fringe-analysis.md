---
layout: post
title: "A retrospective on Fringe: statistical analysis based on data gathered from a rewatch"
author: Sida Yuan
description: A retrospective and statistical analysis for the sci-fi TV show Fringe. Why you should watch it, which episodes you should skip, and top 10 episodes. Oh, and Fringe's politics.
date: 2026-12-31
categories:
  - Media analysis
tags:
  - Statistics
published: true
---

![Fringe posters]({{ "/assets/images/2026-12-31-fringe-analysis/fringe_posters.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 100%; border-radius: 12px;" }
<br>
<br>

## Why should you read this post?

- You're looking for a <span style="color:#8B19FF">new TV show to watch.</span> [Let me help you.](#why-watch-fringe)
- You've heard about _Fringe_ and you <span style="color:#8B19FF">want to know more.</span> [Start here.](#intro-to-fringe)
- You want to know <span style="color:#8B19FF">which _Fringe_ episodes to skip.</span> [See here.](#which-episodes-should-you-skip)
- You want a list of <span style="color:#8B19FF">top 10 best _Fringe_ episodes.</span> [See here.](#my-top-10-fringe-episodes)
- You're already a fan of _Fringe_ and want to read <span style="color:#8B19FF">a retrospective: what made the show amazing and what were its shortcomings.</span> [Start here.](#a-retrospective-on-fringe)
- You want an analysis of <span style="color:#8B19FF">the politics of _Fringe_ and how it evolved over its run.</span> [See here.](#the-politics-of-fringe)
- You're interested in a <span style="color:#8B19FF">statistical analysis of _Fringe_</span>, or how it can be applied to any show. [Start here.](#a-statistical-analysis-of-fringe)
- You're interested in the <span style="color:#8B19FF">audience tastes of _Fringe_ episodes</span> based on the data. [Start here.](#at-a-glance)
- You want to find out who were the <span style="color:#8B19FF">best writers</span> on the show. [See here.](#writers-and-directors-analysis)
- ... you just want some guy's <span style="color:#8B19FF">opinions on every episode of _Fringe_.</span> [See here.](#data)

This is a _long_ post, so I fully encourage you to skip to what you're interested in.


## The tl;dr

In this post:
- I [introduce](#intro-to-fringe) the TV show _Fringe_. I argue [why you should watch it](#why-watch-fringe), and provide a [list of episodes to skip](#which-episodes-should-you-skip) if you need it.
- I provide my [thoughts](#a-retrospective-on-fringe) on _Fringe_ as a whole. Why I love the show, what works, what doesn't, and how it changed over time. Of particular interest is the [politics](#the-politics-of-fringe) of the show and how it impacted its storytelling.
- I conduct [statistical analysis](#a-statistical-analysis-of-fringe) on the dataset I had put together throughout my recent rewatch of the show. I examine how my [ratings changed](#at-a-glance) from season to season, how [episode attributes](#episode-attributes-analysis), [character appearances](#character-appearances-analysis), [writers and directors](#writers-and-directors-analysis) impact my episode ratings. I conduct the same analysis on the IMDb episode ratings to understand the general audience's tastes for _Fringe_ episodes. From this, I draw conclusions on how my tastes differ to that of the general audience, and the most important factors for a good _Fringe_ episode. We answer fun questions like:
  - How much does skipping bad episodes improve the viewing experience of the show?
  - Which characters do audiences love to see?
  - Does the _Fringe_ audience like romance?
  - Does the _Fringe_ audience like moral ambiguity?
  - Who are the best writers and directors of _Fringe_?
  - How much does the writing and directing matter? Which matters more?
  - What's the theoretically perfect _Fringe_ episode?

<br>

<b>Table of contents</b>
* Table of contents
{:toc}

<br>

## Intro to _Fringe_

![Fringe cast](/assets/images/2026-12-31-fringe-analysis/fringe_cast_banner.png){: style="display: block; margin-left: auto; margin-right: auto; width: 90%; border-radius: 12px;" }
<br>

<div style="text-align: center; color: grey;">
<i>
"This is the part of day that I look forward to most. When I know there's something bizarre out there."
<br>
- Walter Bishop (in 'The No-Brainer')
</i>
</div>
<br>

_This section is spoiler-free._

What comes to your mind when you hear "sci-fi"? Let me guess: _Star Wars_, _Avatar_ (blue people, not the cartoon), _Interstellar_? Maybe even _Dune_ or _Blade Runner_ if you're a connoisseur. Sci-fi is typically associated with space battles, alien planets and robots. <span style="color:#8B19FF">But _Fringe_ is none of that</span>.

___Fringe___ is an American sci-fi TV show released between 2008 and 2013 about a small, secret team within the FBI called the Fringe Division, which investigates bizarre cases of a scientific nature. But not just your everyday "acid + base -> salt + water" science. _Fringe_ science. Teleportation, lab experiments gone wrong, bioterrorism, you name it. <span style="color:#8B19FF">There are some seriously creative stuff in this show</span>.

Where _Fringe_ differs from most popular sci-fi is that it's set in the late 2000s and early 2010s, so largely the here and now. It's a detective show about a small cast of characters investigating crimes and enigmas, so there are strong mystery and thriller elements to _Fringe_. At the heart of the show are the nuanced and evolving relationships between its three very lovable main characters:
- __Olivia Dunham.__ A strong, brilliant FBI agent who likes to keep others at a distance.
- __Peter Bishop.__ A charming rogue with a heart of gold who Olivia recruits in order to collaborate with his father.
- __Walter Bishop.__ An emotionally volatile yet endearing mad scientist who spent the last 17 years in a mental asylum. He's not all there, but <span style="color:#8B19FF">he seems to be hiding something...</span>

_Fringe_ lasted for 100 episodes over five seasons. <span style="color:#8B19FF">It goes places you won't expect</span>, and it's one of the lucky shows that got to the end on its own terms.


### Why watch _Fringe_?

I've rewatched _Fringe_ four times at this point, and I'll keep rewatching it for the rest of my life. Strangely enough, it's not very well known; I've only come across a few people in my life who had watched the show before. So let me sell you on it.

___Fringe_ is a brilliant mystery show.__ Not everything is as it seems. As you start watching _Fringe_, you'll notice bits and pieces of dialogue that seem to suggest there's more to the events depicted in the episodes. It eventually snowballs until the show reveals its secret. And just when you think you've seen the big thing behind the curtains, the show pulls the rug from under you again. And again. The mysteries and secrets to the show are so exciting, that <span style="color:#8B19FF">even on a rewatch it still feels thrilling!</span>

___Fringe_ has some of the best character work I've seen in _any_ TV show.__ <span style="color:#8B19FF">You really do fall in love with the cast.</span> We see their relationships change in response to what they go through, and this in turn leads to changes in their characters as well. Their relationships are tested and strained like any good character drama, and by the end of the show it'll make you cry. <span style="color:#8B19FF">This is a show that has a soul.</span>

___Fringe_ is just very cool.__ There's stuff in this show I've never seen in any sci-fi stories ever. It uses the unique circumstances in its setting to tell <span style="color:#8B19FF">incredible stories that can _only_ be told in _Fringe_.</span> There's so much depth to the lore of _Fringe_ and it's all revealed and explained in satsifying ways. The show's contemporary setting tricks you into thinking that you understand how this world works, only to show you that you're wrong when you least expect it.

Those are the major reasons, but there are so much more. The show looks great. It has solid writing. It's funny. It tries to make the science feel more real than most sci-fi. The show knows when to be serious and when to have fun. And ultimately, if you want to get lost in a thrilling and fun world with amazing characters for 100 episodes, trust me. <span style="color:#8B19FF">You want _Fringe_.</span>


### Which episodes should you skip?

If you're anything like me, you love recommending shows to friends. But often, they'll tell you that <span style="color:#8B19FF">they dropped it halfway into the first season right before it gets good.</span> This is because when you think of your favourite TV show, <span style="color:#8B19FF">you're mostly only remembering the best parts</span>, but when your friend tries it for the first time, <span style="color:#8B19FF">they have to sit through the bad parts.</span> This is why it often feels like you and your friend are thinking of different shows. Because in a way, you are.

Some _Fringe_ fans say that there are no skippable episodes. I disagree.

| Main episodes to skip | Additional episodes to skip |
| :--- | :--- |
| Season 1 Episode 6 'The Cure' | Season 1 Episode 2 'The Same Old Story' |
| Season 1 Episode 12 'The No-Brainer' | Season 1 Episode 5 'Power Hungry' |
| Season 1 Episode 15 'Inner Child' | Season 1 Episode 9 'The Dreamscape' |
| Season 2 Epsiode 3 'Fracture' | Season 1 Episode 16 'Unleashed' |
| Season 2 Episode 5 'Dream Logic' | Season 2 Episode 6 'Earthling' |
| Season 2 Episode 7 'Of Human Action' | Season 2 Episode 12 'Johari Window' |
| Season 2 Episode 9 'Snakehead' | Season 2 Episode 14 'The Bishop Revival' |
| Season 2 Episode 11 'Unearthed' |  |
| Season 2 Episode 13 'What Lies Below' |  |
| Season 2 Episode 20 'Brown Betty' |  |

If you're a fellow _Fringe_ fan, you probably want to crucify me for this aggressive list, but hear me out! <span style="color:#8B19FF">The goal here is to get viewers to become a fan of _Fringe_ first, and hope that drives them to check out these episodes later.</span> If they quit before it gets good, then they'll miss all the good episodes too. That's what I'm trying to prevent.

_Fringe_ is actually an ideal show to skip around due to the fact that it has a lot of case-of-the-week episodes that don't move the larger story along. Let me explain how my skip lists work.

The main skip list on the left (10 episodes) is what I'd recommend to anyone on a first watch of the show. These are chosen based meeting all of the following criteria:
- case-of-the-week episodes that don't contribute to the wider story of _Fringe_,
- don't have much of a focus on the relationships, and
- are just mediocre (or even bad).

I would never recommend skipping good case-of-the-week episodes, so none of those are in the list. The one episode that I personally would actually recommend not skipping is S2E20 'Brown Betty' -- I actually like this episode but the general audience seems to hate it. Regardless, it's skippable.

The main skip list ensures that you're skipping the subpar parts of the show <span style="color:#8B19FF">without compromising on seeing the main story or relationship developments.</span> Some of these episodes may have _hints_ relating to _Fringe_ lore that comes up later, but not enough in my opinion to justify sitting through them if you're not loving the case-of-the-week formula and just want to get to the good part.

The additional skip list are for first-time viewers who are _really_ impatient, and have low tolerance for mediocre episodes. It pains me to cut more, but if it'll maximise your chances of becoming a _Fringe_ fan, I'll do it. This second skip list are episodes that are better than the ones from the first list and may have a _little_ more character moments, but are still considered subpar case-of-the-week episodes.

If you want to understand how skipping these episodes improve the show based on the stats, [see here.](#how-skipping-episodes-improves-the-show)

If you got to the end of Season 3 using this skip list and now consider yourself a fan of the show (as you should), consider watching some of the episodes you've skipped to get more _Fringe_, or doing a full rewatch one day. [Take a look](#data) at the ratings and my comments for each of the skipped episodes to get a feel for if they're worth your time.

<br>

## A retrospective on _Fringe_

![Fringe Season 3 banner](/assets/images/2026-12-31-fringe-analysis/fringe_season_3_banner.png){: style="display: block; margin-left: auto; margin-right: auto; width: 80%; border-radius: 12px;" }
<br>

<div style="text-align: center; color: grey;">
<i>
"When you open your mind to the impossible, sometimes you find the truth."
<br>
- Walter Bishop (in 'Olivia. In the Lab. With the Revolver.')
</i>
</div>
<br>

__From this point on, you're in the spoilers territory.__

We'll be diving into what makes _Fringe_ great, and where its shortcomings are. We'll be examining the show structurally, and unravel its complicated relationship with its own politics. The latter is especially fascinating; _Fringe_ is a show that refuses to confront its own politics for most of its run, and it held the show back. But when it finally does, it reaches new heights that we couldn't have imagined.

Let me begin by saying that _Fringe_ is not a perfect TV show. It's not even my favourite show. But to me, it's <span style="color:#8B19FF">the most important.</span>

### My history with the show

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_no_brainer.jpg" alt="Fringe 'The No-Brainer'" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

I was 11-years-old when I turned on the TV one night in Christchurch, New Zealand. What I saw was a hand coming out of a screen, grabbing a poor victim's head, later finding out that it liquefied his brains. It took me 18 years later to recognise it for what it was. <span style="color:#8B19FF">A metaphor.</span> I was the victim. The hand was _Fringe_ reaching out from the TV, grabbing a hold of my frontal lobe for all eternity.

The next day, I told my friends in primary school about what I saw. This cool TV show opening a window into peculiar images I had never seen before. I told them to tune in next time. Some of them must have taken my advice, because some time later, I recall one conversation at the playground in which a couple of friends accused me of being into "weird" TV shows. <span style="color:lightgrey">Well, it's not an insult if it's true.</span>

I followed the show as much as I could, but later that year, I moved with my family to Sydney, Australia. I didn't watch much TV then. Soon after that, I got more into computers. Video games preoccupied me more than anything else in few years that followed. But I remember at some point trying to stream Season 5 from an unofficial website. I can't remember whether I had watched all of _Fringe_ at that point, or just a sporadic collection of episodes.

During my last few years of high school, I managed to rewatch the whole show. The next rewatch was in my first year of university. That was also when I got into a relationship, and during the end-of-year break, I convinced my girlfriend to watch the show. The next time I rewatched _Fringe_ was over five years after that, when I just started my second job. A few months ago, _Fringe_ was added to Amazon Prime, and since my girlfriend has a subscription, we gave it another rewatch. That brings us to today.

<span style="color:#8B19FF">_Fringe_ with given me so much.</span> It's more than just a good show. It was the first show that really got me interested in TV shows and movies. It taught me that it's worth thinking about stories deeply, and to analyse them; there's always more to it than just a "good story". It demonstrated to me that stories can have compelling characters and relationships that you can love. It showed me the definition of science fiction and mystery, two of my favourite genres to this day.

It also inspired in me a love for science and beyond. It's no mistake that I took on a lot of science subjects in high school, and ended up pursuing a maths degree. Few people study those things because they already understand their technical significance and applications to society. They study them because they were inspired by something _visceral_. Some people embark upon physics because they looked up at the night sky and found something beautiful and mysterious. I engaged with science and maths at least in part because of _Fringe_.

In the episode 'White Tulip', Walter told the other physicist that they weren't able to achieve what they wanted because they were using a lower order Taylor approximation than what's actually needed. I took first year calculus in 2016. So during my rewatch that year, I finally understood it. I laughed. Studying maths actually made me enjoy this TV show even more. <span style="color:lightgrey">(It's also funny for another reason: mathematicians often joke that physicists like to approximate maths term too loosely.)</span>

### The heart of _Fringe_

I love the show. But every time I rewatch it, I'm reminded that I'm always thinking about the best parts of the show, and not of the show as a whole. Memory will trick you like that. We'll get more into my ratings and the data analysis later in this post; for now I want to discuss the show at a qualitative level. And I want to start with what makes the show great.

At the core of _Fringe_ are really just two themes: <span style="color:#8B19FF">"how far would you go for the people you love?"</span>, and <span style="color:#8B19FF">"actions have consequences"</span>. These themes are constantly recurring throughout the show, and when they coincide together, you get the best parts of _Fringe_. These are powerful themes, because the former provides an emotional core, while the latter sets up for uncertainty and tragedy, producing the tension needed to grip audiences. This is a powerful formula for deeply moving and fulfilling stories. For example, the episodes 'Peter', 'White Tulip', 'The Day We Died', 'And Those We've Lost', 'August', 'Marionette' and 'The Firefly' all combine these two themes, and they're easily some of the best episodes of the show.

### The Peter-Walter axis

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_walter_peter.png" alt="Walter and Peter" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

Since these themes are fundamentally coupled with the relationship between Peter and Walter, we can thus say that <span style="color:#8B19FF">their father-son relationship is the soul of the show.</span>

At the beginning of Season 1, Peter loathes his father and is very short with him. He views Walter with suspicion and incompetence. Walter on the other hand seems desperate to rekindle his relationship with his son. The conflict between the characters makes for a powerful setup.

From their work together throughout Season 1, their relationship gradually changes. Peter develops empathy and respect for his father, going so far as to proactively protect his mental health, while Walter is able to finally play a fatherly role in Peter's life. We see the two characters resolving their conflicts and finding new meaning in their relationship.

The payoff from the investment into this relationship is constant. Since the audience becomes acquainted to this fragile growth, their relationship is used throughout to elevate the show emotionally. For example, we see the desperation in Peter to save his father in 'Grey Matters', and we see that reciprocated in 'The Firefly'. We feel deeply for their rekindled relationship because we saw the beautiful struggle it took to get there. And when the show ends with "I love you, dad", we feel the devastation so completely and utterly. <span style="color:#8B19FF">When _Fringe_ focuses on Peter and Walter's relationship, we get an outstanding show.</span>

### The Peter-Olivia axis

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_olivia_peter.png" alt="Olivia and Peter" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

Olivia and Peter's relationship is another axis of the show. There was always an expectation that they'd be together from the very first episode, yet _Fringe_ takes its time with this. From episode to episode, you get friendly banter between the two. Occasionally, there'll be a shot of one of them touching the other in a platonic way. But <span style="color:#8B19FF">it took 35 episodes</span> for their relationship to finally move to something beyond just colleagues. That's one hell of a slowburn.

While not as hard-hitting as the father-son relationship, the romance is still a draw for the show. I'll admit that every time I rewatch the show, seeing their interactions as colleagues and beyond is always something I look forward to. Olivia's stoicism and independence means even the smallest reciprocation of affection before start of their relationship is tantalising.

<span style="color:#8B19FF">Where their relationship starts to lose steam is when it becomes the status quo and the tension is gone.</span> In contrast, even after Peter and Walter's relationship become normalised and reach a level of contentment, there's always the tension of its fragility which we feel from Walter's anxiety that he is to be punished by divinity for his actions. <span style="color:lightgrey">This, of course, is confirmed by the ending to the show.</span>

### Breadcrumbs and red herrings

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_background_observer.png" alt="A hidden Observer" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

... are what audiences are first met with when they're introduced to the show.

A defining characteristic of Seasons 1 and 2 is that _Fringe_ cleverly puts breadcrumbs and foreshadowing that hints at where the show is going. It does so without giving away too much of it to spoil the twists and turns, but provides just enough for the audience to believe that it's going somewhere interesting.

Examples such as Peter being touchy when his mother is mentioned, Walter saying "I don't want to lose him again", and when the LSD-fuelled psychic who can identify people from the other side briefly hesitate when talking to Peter. It's an effective remedy to <span style="color:#8B19FF">give audiences a reason to stay</span> through the procedural, case-of-the-week episodes which make up the majority of the first two seasons.

Where it doesn't work so well is when details are called to attention as an obvious marker for a setup, but the payoff never happens. For example, as the end of the 'The Same Old Story', the eipsode ends with a dramatic and ominous reveal that the antagonist is a clone. But this is never brought up again. Egregiously, this happens again one season later with 'Of Human Action'. And what about Olivia's stepdad sending her creepy birthday cards? Or Olivia saying she knows the face of the man who's going to kill her? These red herrings are a detraction from the show, especially on a rewatch, as they demonstrate <span style="color:#8B19FF">a lack of intentionality</span>. That is, we see the seams in how the show was produced.

For a similar reason, it's not a payoff at all if a callback happens way <span style="color:#8B19FF">too far down the line.</span> For example, the Observer child was introduced in a mediocre episode in Season 1, yet was brought back <span style="color:#8B19FF">71 episodes later.</span> At that point that's a shallow reference, not a compelling payoff.

### The four arcs

 _Fringe_ has five seasons, but there's a more useful way to partition the show. Down the line, we'll see that this is backed by the data analysis.

 __The Beginning Arc.__ This is the first 35 episodes of _Fringe_, or the entire first season plus the first 15 episodes of the second season. Calling this an arc might be a stretch, as it feels more like a _phase_. In this initial phase, the show is trying to find its footing. The majority of these are mostly mediocre case-of-the-week episodes, and even the story-driven episodes can feel wildly inconsistent. Two things define this first "arc": the show is throwing a wide range of things at the wall and <span style="color:#8B19FF">seeing what sticks</span>, and <span style="color:#8B19FF">it's not revealed who the enemies really are.</span> It relies on mystery box storytelling (J. J. Abram's signature move) far more than the other arcs. Therefore, the Beginning Arc can be thought of as a baseline in which the show has yet to explore its core themes, but tries to keep audiences through the allure of mystery. I wish this initial phase was shorter, and that's the intention behind my skip list.

 __The Golden Arc.__ Or the inter-universe war arc. This is comprised of the remainder of Season 2 (from 'Peter') and all of Season 3, which are 30 episodes. The episode before ('Jacksonville') is when we learn that Peter is from the other side, and the episode 'Peter' is when we finally meet the man behind the man -- the primary antagonist -- and what terrible tragedy motivates him. This arc is all about the war between the two universes. It begins with its reveal and ends with the ceasefire. I call it the "Golden" Arc because it's <span style="color:#8B19FF">the best and most important arc</span> of the show. <span style="color:#8B19FF">It's uniquely _Fringe_</span>, and it's what cements the show as great in the eyes of the fans.

 __The Reset Arc.__ This is just Season 4, minus Episode 19 ('Letters of Transit'). 21 Episodes. This arc is defined by a reset of the timeline where Peter went missing. This also feels less like an arc and more like a phase, as Season 4 appears to really just be <span style="color:#8B19FF">"more _Fringe_"</span>. I explain this later.

 __The Future Arc.__ This is Episode 19 ('Letters of Transit') plus Season 5. 14 Episodes. Otherwise known as the Observer invasion arc. This arc tells a self-contained end-to-end story about a displaced Fringe team being resistance fighters against a brutal occupation. It's by far the <span style="color:#8B19FF">most distinct</span> of the arcs, but it's very _Fringe_ because the core themes are still at the forefront. And it definitively concludes the show. It's also <span style="color:#8B19FF">some of the best work</span> in the show, in part because it subverts the politics of the show. 

 We've said enough about the Beginning Arc, so let's dive into the rest.


### The Golden Arc

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_peter_episode.png" alt="Season 2 Episode 16 'Peter'" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

The moment Peter's origin story is revealed, we get a face as well as a motivation to the antagonist. <span style="color:#8B19FF">This humanises the enemy, and makes the situation more emotionally, morally and situationally nuanced.</span> It's not your run-of-the-mill bad guy. It's not even a paramilitary wannabes. It's a real clandestine war between two equally capable worlds. I've never seen anything like it. It's an incredible spy thriller, and this new dimension to the show is used to tell unique and compelling stories. For example, think about the episode 'Olivia', in which they're gaslighting her that she's Fauxlivia, and by the end of the episode, she tragically believes it. And then in the episode 'The Plateau', the only reason the resolution worked out in her favour is because she's not actually Fauxlivia. Have you seen any stories like this being told elsewhere? I can't. Stuff like this is uniquely _Fringe_.

I love the "Universe B" episodes. Each universe is infiltrating the other. There is beautiful symmetry here. I love Fauxlivia, Walternate and all of the alternate versions of the _Fringe_ team; they're well-characterised and very distinct from the versions we're acquainted with. All five of my favourite _Fringe_ episodes are in this stretch of 30 episodes. <span style="color:#8B19FF">It's easily the best part of the show and when I think of _Fringe_, I think of this.</span>

One thing that _Fringe_ loves to do is to take its time to process major events by following it up with a bunch of case-of-the-week episodes. It uses these episodes as a backdrop while the characters emotionally process the implications of what went down. For example, the few episodes following Olivia learning about Peter's origin and deliberating with Walter whether to tell him. The six episodes following Olivia's return from the other side and how she processes the tragedy and humiliation of having her life stolen. This is a good idea. <span style="color:#8B19FF">It draws out the tension longer so that audiences drown in it.</span> The show often takes opportunities to have the themes in those case-of-the-week episodes mirror the wider situation with our characters. 'White Tulip' is the greatest example here, where the two major themes of the show are shared between Walter and the self-contained story in the episode. This is a major reason why I significantly prefer case-of-the-week episodes after the Beginning Arc, as there's actually something for the characters to mull over in parallel.

### The Reset Arc

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_lincoln_in_team.png" alt="Lincoln joins Fringe" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

The ending to Season 3 is the natural ending to _Fringe_. But since the showrunners wanted another season, they introduced a last-minute cliffhanger: Peter suddenly disappears after he saves the day. This was frustrating, but all in service of more _Fringe_, right? Well... we get more of the show, but <span style="color:#8B19FF">something feels _different_.</span> It's as if the show has lost its purpose after the Golden Arc concluded.

When you've played the songs you want to play but the people want more, what do you do? <span style="color:#8B19FF">You start playing encores of your classic hits.</span> The first episode feels like a mishmash of the first episodes to Seasons 1 and 2. Peter's relationships with Olivia and Walter get reset as a cheap way to inject tension into them. We get to experience it all again, yay. You like shapeshifters? Here are some new ones! You love Jones right? Of course you do! Remember that weird porcupine monster? Here you go! The excessive rehashing of cases and themes from previous seasons demonstrates a lacking creativity or risk or both. But at least it's watchable, as the quality of the episodes are still higher compared to Season 1. So if you wanted more _Fringe_, you got it. But it won't blow your mind.

Lincoln being introduced to the Universe A Fringe team was an awkward mistake. I like his character, but where's his place? <span style="color:#8B19FF">He feels more out of place than Peter is, and Peter doesn't even exist!</span> We all know Peter's coming back, so where's all this investment into Lincoln and his crush on Olivia going? The answer is nowhere. And to solve the Lincoln problem, they killed off alt-Lincoln and replaced him with this new Lincoln. Why even bother?

The other timeline changes felt worse than unnecessary; they erased some of the progress in the previous seasons. The worst part is William Bell. I was perfectly content with Bell sacrificing himself at the end of a Season 2 as a misunderstood hero. Now, all of a sudden, he's a world-ending genocidal maniac? While I find Season 4 mostly watchable, the finale to Season 4 was awful for so many reasons. Another of them being Olivia having the ability to catch bullets and generate infinite energy. Come on. <span style="color:#8B19FF">This season is a fever dream.</span>

Another thing emulated in Season 4 from Season 1 is case-of-the-week episodes where the antagonist is motivated by a psychosexual fixation on women. These episodes are 'Same Old Story' and 'Inner Child' in Season 1, and 'Wallflower' and 'A Short Story About Love' in Season 4. I hate this stuff. It's not fascinating. It's just gross misogynist tropes with the latter two antagonists being straight up incels. 'Wallflower' is the worst one because they really tried to make the guy sympathetic, and I just can't for the love of god understand why. Thankfully it's _only_ four episodes, but it's four episodes too much. This is why I'm a big fan of the skip list -- I don't want a prospective _Fringe_ fan being turned off by stuff like this and missing out on all the great parts of the show.

### The Future Arc

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_an_enemy_of_fate.png" alt="Season 5 Episode 13 'An Enemy of Fate'" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

Episode 19 of Season 4 is our introduction to the Observer invasion arc. And thank god for that because right before the finale to Season 4 we're finally shown a glimpse of something that's actually worth watching.

<span style="color:#8B19FF">The Future Arc, without a doubt, is great _Fringe_.</span> As we'll see later, some even consider it the best _Fringe_. For me, it wasn't knocking out my favourite episodes of the show from the Golden Arc, but Season 5 is consistently fantastic. Emphasis on the consistency -- I really do find this season to be <span style="color:#8B19FF">by far the most consistent season in terms quality.</span>

'Transilience Thought Unifier Model-11' is a great opener to Season 5. I'm honestly shocked by the beautiful moments in the episode where the show breathes, which is unfortunately rare for _Fringe_. I love all the off-screen implications. The worldbuilding on display for this season is excellent. It also has the benefit of no case-of-the-week episodes, which is undoubtly a factor in its consistency. The finale to Season 5 is incredible. And that final scene. Wow. Bring a tissue box or two. <span style="color:#8B19FF">It's the perfect way to end the show.</span>

<span style="color:#8B19FF">Windmark is the villain I wish Jones and Newton were.</span> I absolutely loved Jones and his episodes in Season 1 were consistently the best. Unfortunately, he was wasted in the Season 1 finale with an underwhelming motivation, and Season 4 decided to rehash this as well. Newton was a worthy stand-in for Jones in Season 2, but he also became wasted potential in Season 3. Windmark on the other hand met and exceeded the on-screen presence of Jones and Newton, and has a satisfying motivation and character arc.

Etta, on the other hand, lacked the oomph that the three main characters have: a distinct characteristic that leaves an impression. Olivia is a tortured stoic. Peter is a charismatic rogue. Walter is an adorable mad genius with guilt. Etta is... well-adjusted? <span style="color:#8B19FF">There's no tension there.</span> And when she dies, we see her for what she is: a sacrificial lamb to eccentuate the tension in our main characters. More could've been done here.

The resolution to Peter's grief arc is also dissatisfying. After all the insane things he does out of grief, he arrives back at... status quo. That's it? Where's the impact from his actions? That's the second core theme of the show missing from this subplot. In general, <span style="color:#8B19FF">whenever _Fringe_ falls short of something great, you can use this thematic analysis to understand what it's missing and how it could've been improved.</span>

<span style="color:lightgrey">Also, The soundmixing for this season however is strangely worse compared to every other season.</span>

Overall, the Observer invasion arc is my second favourite storyline of the show. It's a perfect ending. I absolutely love it.

And a major aspect for why it's so great is because it had the courage to finally break away from the show's oldest tradition: avoiding its own politics.


### The politics of _Fringe_

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_flashing_badges.jpg" alt="Olivia and Broyles flashing their badges" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

I know, I know. No one likes to talk about politics in art (unless you're a freak like me). But let's face it: <span style="color:#8B19FF">_Fringe_ is political.</span> It's a show about the FBI. It has megacorporations. It features the criminal justice system. It has warfare. It was picked up by Fox, which at the time was owned by Rupert Murdoch's News Corp. So let's talk about it.

Something that always held _Fringe_ back was the same structural affliction that held back most superhero films: <span style="color:#8B19FF">the Fringe team served the status quo.</span> Everything that challenges the status quo is bad. The end goal -- the _moral_ goal -- is a return to the status quo. This not only made the impact of resolutions to episodes and storylines predictable, but also meant that <span style="color:#8B19FF">the show inherently adopted a conservative ideology.</span> The idea that the current organisation of society is the best one, and that any deviation is dangerous and must be opposed. This structural conservatism held the show back from the possibility of resolutions involving _change_.

But the conversatism of _Fringe_ is beyond just the structure of its narrative. In fact, it's pretty blatant. Allow me to present the evidence supporting this:
- _Fringe_ doesn't just have an uncritical view of government authority, but reverence. No one in the show questions the use of mass surveillance technology and militarised law enforcement agents. And this was during the era of the Patriot Act. <span style="color:#8B19FF">The show endorses these things as necessary to protect the US from terrorists.</span> Any time authority is portrayed as bad, it's due to bad actors and not the system itself.
- The show references 9/11 over and over again. We see the association between terrorism and commercial flights in Season 1 Episode 1 'Pilot', Season 1 Episode 13 'The Transformation' and Season 4 Episode 16 'Nothing As It Seems'. We see the Twin Towers standing at the end of Season 1, reminding us of the tragedy in our world. The Twin Towers are shown a few times throughout the show. <span style="color:#8B19FF">These images reinforce the perception that terrorism is fundamentally what the Fringe team opposes.</span> And conversely, much of what opposes the Fringe team are the forces of terrorism. This framing serves the justify how the Fringe team operates; at all costs.
- <span style="color:#8B19FF">The show views bureaucracy and oversight as a barrier to efficiency, and therefore, justice.</span> The most obvious representation of this is Harris, an auditor of Fringe Division who is portrayed as a loathsome, sleazy hypocrite, and ultimately corrupt and condemned to death by burning. Harris is the only person who demands the Fringe team to follow protocol, but he is so hated that -- as intended -- <span style="color:#8B19FF">protocol and oversight become tainted by association.</span> Conversely, Olivia, who is depicted as the moral beacon of the show, is constantly frustrated by bureaucracy as a friction to justice and bypasses it whenever she deems it morally necessary. In the first episode of Season 2, Fringe Division is at risk of being shutdown by politics. Literally. The resolution to this is Broyles showing senators evidence of shapeshifting technology, and argues that the US is already at war and the target of malicious infiltrations. This echoes the hawkish, neoconservative framing of real world tensions between the US and its adversaries.
- <span style="color:#8B19FF">Megacorporations with unchecked power are depicted as morally neutral.</span> In Season 1, Massive Dynamic is seen as a mysterious and intimidating force. However, we're given reasons to doubt this due the charismatic human face the show uses to represent the entity: Nina Sharp. By Season 2, all doubts of Massive Dynamic being nefarious are thrown out the window as being misunderstood. The audience therefore stops questioning why there appears to be an odd relationship between a private for-profit company and the FBI. We also don't question why this company has mass surveillance and dangerous technologies that far exceed what the FBI have at their disposal. The fact that Massive Dynamic is a military contractor isn't called into question either. In Season 3, Massive Dynamic isn't just an external entity. It's family. William Bell, its billionaire CEO, has been exonerated through a selfless sacrifice. Our lovable Walter Bishop inherits Massive Dynamic. <span style="color:#8B19FF">The audience now views the all-powerful company as an extension of the Fringe family, rather than an unchecked war profiteer and monopoly worthy of scrutiny and oversight. This is the world that the Fringe team protects.</span>
- <span style="color:#8B19FF">Only a fraction of the episodes (27/100) had sympathetic antagonists.</span> These are villains who are humanised with sympathetic motivations. These antagonists are generally viewed as victims themselves, and that their actions to harm others involve some degree of reluctance. These are the exceptions that prove the rule, in which the antagonists of most episodes are largely evil for the sake of being evil and therefore deserve the hand of god (i.e. a bullet). <span style="color:#8B19FF">The show prioritises moral absolutism rather than an interest in why criminals exist.</span>
- Perhaps the most brazen representation of _Fringe_'s strange sense of conversative morality is Season 3 Episode 12 'Concentrate and Ask Again'. In this episode, the antagonists are veterans who experienced the deaths of their unborn children due to exposure to a horrifying chemical weapon during testing. They're out on a revenge mission against the executives who are responsible for inventing and pushing out the chemical weapon, with their planned attack on at a donor event for a politician where one of the executives was attending. Olivia foiled the attack by finding the men at the event and executing them. While it's clear that the terrorist actions of the veterans are wrong, their identifying of those responsible isn't. However, at no point in the episode was the horrific concept of for-profit American companies creating war-crime-level chemical weapons was interrogated. Neither was the fact that the US military and government were interested in applications of the WMD. Instead, the show assumes the audience agrees that the only wrongdoing is committed by these traumatised veterans who are consumed by grief. <span style="color:#8B19FF">So when the Fringe team's actions defend and protect the terrifying weapons industrial complex by murdering its misguided victims, it's hard not to wonder whether Olivia's sense of morality has a major blindspot.</span>

I know, that's a lot. There's more, but you get the idea.

Whenever I put on _Fringe_, I never think of myself as watching an authoritarian right-wing TV show that aligns with Bush-era politics, despite the mountain of evidence to the contrary. Why is that? Because there _is_ a lot of empathy on display for wrongdoers, which is pointedly unconservative. It's quite a radical idea, that good people can do horrific things. You guessed it; I'm talking about the bountiful empathy the show has for Walter. He knowingly risked the residents of two universes to kidnap a son that wasn't his. He knowingly kept his knowledge of the degradation of the universes a secret for nearly two decades as things got worse. Walter is responsible for deaths in the tens of thousands, and yet the show depicts Walter's regret at every opportunity and applies the progressive idea that people can change, and that punishing a wrongdoer is just adding another tally to the total number of victims. And frankly, Walter does deserve empathy. So as strange as it sounds, <span style="color:#8B19FF">_Fringe_ really is an authoritarian right-wing show that feels empathetic and progressive.</span> Kinda like that male figure in your life who has right-wing politics but if you push deep enough he'll admit something shockingly sentimental.

<img src="/assets/images/2026-12-31-fringe-analysis/fringe_rebels.png" alt="The Fringe team being resistance fighters" style="float: right; width: 40%; height: auto; margin: 0 0 1rem 1.5rem; border-radius: 12px;">

But like the idea that people change, so does _Fringe_.

And in the Future Arc, _Fringe_ does a complete 180 and becomes... <span style="color:#8B19FF">an anti-authoritarian, anti-imperialistic, pro-revolution left-wing TV show?</span>

_What?_

No seriously.

Think about it:
- In 2036, the Observers establish a racially supremacist apartheid state. It's an <span style="color:#8B19FF">extreme authoritarian, patriarchal, right-wing occupation project that views "natives" as animals.</span> Reminds you of anywhere? <span style="color:lightgrey">(Of course I'm talking about the Third Reich!)</span> This is the morally unambiguous evil. There are even Nazi uniforms for god's sake!
- <span style="color:#8B19FF">The role of Fringe Division in supporting an authoritarian, oppressive system is finally called into question.</span> In 2036, Fringe Division functions much like it used to. <span style="color:#8B19FF">It hasn't really changed.</span> What did change is the fact that there's now a second, higher class of humans that the Fringe Division can't touch. But even this isn't new: they never prosecuted the military-industrial complex and the elites back then either. The show makes it very clear that despite Broyles' efforts to go soft on his fellow humans like a reluctant manager, his role is fundamentally a collaborationist one: police the occupied population through violent mechanisms to support the apartheid state.
- The original Fringe team play the role of <span style="color:#8B19FF">underground revolutionaries that refuse to compromise with the apartheid project.</span> In no uncertain terms, their goal is to topple the oppressive state in any means necessary, or die trying.
- The Fringe team now has <span style="color:#8B19FF">an expanded range of morally permissible actions that they used to consider abhorrent when they were agents of US authoritarianism</span>, despite these actions can be considered terrorism. These include assassinations of high ranking officers <span style="color:lightgrey">(contrast this with 'Concentrate and Ask Again'!)</span>, guerrilla warfare, destruction of infrastructure, torture and killing of law enforcement, infiltration and corruption of law enforcement, using makeshift chemical weapons to cause instability, and ultimately the destruction of an entire state. In short, <span style="color:#8B19FF">the Fringe team is engaging in radical left-wing terrorism.</span>
- Anthropogenic climate change is another theme in this arc. The Observers are intentionally polluting the air to make it more palatable to them, but poisonous to everything else on the planet. The Fringe team tries to disrupt this process through direct action. So, <span style="color:#8B19FF">eco-terrorism.</span>
- There's <span style="color:#8B19FF">agit-prop</span> everywhere. Posters by the resistance to the occupation persuading the public to resist.

The shock of the Future Arc isn't the fact that it's set in the future. It's the fact that the politics of the show inverted completely. <span style="color:#8B19FF">The concept of a Fringe Division is revealed for what it is: a violent state apparatus with the purpose of enforcing control.</span> So all  of it gets dismantled; surveillance technology is evil. Interrogations by law enforcement officers are are violence. The Fringe Division implodes. Massive Dynamic is erased to non-existence by an anti-matter bomb that Walter sets up. We might as well call this arc the Apology Arc, since it's almost as if _Fringe_ is issuing an apology. "Oh yeah, all of that stuff we used to implicitly endorse? That's wrong. We can see how that's kinda evil. We disavow. Sorry guys."

So our Fringe team is no longer a part of a violent instrument of an authoritarian state, but actively works to undermine it. The morality of the show becomes more coherent in this season, and it's not a coincidence that this coincides with the more consistent quality of the episodes. Since <span style="color:#8B19FF">the Fringe team no longer serves the status quo</span>, we get a truly satisfying conclusion: change for a better world. Now _this_ is great _Fringe_. <span style="color:lightgrey">(Sure, for now we're likely back to the more familiar authoritarianism of the US, but the show seeds hope in the form of an explicitly more empathetic humanity in the future. Now _that_ doesn't sound conservative.)</span>


### Conclusion

_Fringe_, for all of its imperfections, turned out to be an pretty great show at the end of the day. We're blessed to have a complete story from beginning to end. We saw beautiful relationships blossom. We experienced the twists and turns that pulled the rug from under us and revealed whole new dimensions (literally) to its world.

<span style="color:#8B19FF">It's rare for a show to get better as it goes.</span> _Fringe_ started off charming, but not great. <span style="color:#8B19FF">It grew into greatness, again and again.</span> Even when _Fringe_ lost its way in Season 4, it was still better than Season 1. And the latter was what got all of us into the show, so that's still really impressive.

_Fringe_ is a show with soul. Whatever shortcomings it has, it's more than made up for in Walter and his relationship with Peter. It's a show about the consequences of actions, and that's what makes it thrilling. It shows that people change for the better. This is punctuated by the fact that the show itself even changed for the better and atoned for its shortcomings. But what makes the show truly magical is what it's about at its heart: what people do for those they love.

<span style="color:#8B19FF">At the heart of _Fringe_ is love.</span>

And that's why I'll keep coming back to the show <span style="color:#8B19FF">for the rest of my life.</span>

<br>
<div style="text-align: center; color: grey;">
<i>
"I love you, dad."
</i>
</div>
<br>

![Peter's farewell]({{ "/assets/images/2026-12-31-fringe-analysis/fringe_peter_farewell.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

<br>

### Other things

Random thoughts:
- I wish _Fringe_ episode runtimes remained at the Season 1 runtime of around 50 minutes.
- I liked Broyles and Astrid. I wish they did more with Astrid than just having her as a stand-in for the audience. Even the most interesting Astrid episode was only about alternate Astrid.
- I consistently love the "weird" episodes. Even 'Brown Betty', which has the lowest IMDb score of the show. Even lower than 'Unearthed'? Really??
- I don't like episodes with monsters. Dunno why. Just never really my thing.
- I find it unintentionally funny that Olivia keeps killing the suspects.

If you're interested in <span style="color:#8B19FF">my thoughts on other media</span>, check out the podcast I co-host: [BS Storytelling.](https://bs-storytelling.bradwoods.io/episodes)

<br>

## My top 10 _Fringe_ episodes

There may be some controversial takes in here, but that's why it's _my_ top 10 list and not IMDb's. I also include the comments I had written immediately after watching these episodes.

__10. Season 4 Episode 6 'And Those We've Left Behind'__

![Season 4 Episode 6 'And Those We've Left Behind']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s4e6.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

A fantastic episode with great emotional pull and some very cool moments. The performances by the wife-husband actors in this episode are just legendary. It's such a great Peter episode too.

<br>

__9. Season 3 Episode 1 'Olivia'__

![Season 3 Episode 1 'Olivia']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s3e1.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

No downtime at all, and we get a tragedy. A beautiful episode about finding one's place, even if underlying it all is a lie. I appreciate when _Fringe_ takes its time.

<br>

__8. Season 2 Episode 8 'August'__

![Season 2 Episode 8 'August']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s2e8.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

Best episode up to this point in the show. It's about the beauty and the value of a mundane life. It carries emotional weight that keeps you invested. The payoff from the resolution is incredible. It also provides so much more about the Observers. An absolute banger.

<br>

__7. Season 5 Episode 1 'Transilience Thought Unifier Model-11'__

![Season 5 Episode 1 'Transilience Thought Unifier Model-11']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s5e1.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

Wow, what a great episode. There are some shockingly beautiful moments where the show breathes, that are quite rare for _Fringe_. Fantastic writing on display. I also love all the story implications that happen off-camera, told through conversations.

<br>

__6. Season 3 Episode 9 'Marionette'__

![Season 3 Episode 9 'Marionette']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s3e9.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

_Fringe_ goes back to 'normal' after Olivia returns to Universe A, which is how the show likes to process consequences. The scene when Olivia realises the extent of the deceit is heartbreaking, and seeing her try to politely accept it followed by progressively breaking down throughout the episode is beautifully tragic. The case-of-the-week is actually incredible. That ballet scene is an all-timer, and the performance of the guest actor was so exquisitely poignant. The way the episode explored identity is a deep exercise in existential horror that the rest of the show never does as well as this episode.

<br>

__5. Season 3 Episode 22 'The Day We Died'__

![Season 3 Episode 22 'The Day We Died']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s3e22.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

An incredible episode about blowback and retribution. It has some very emotionally powerful moments, and the flashforward setting is fresh and interesting. We get some key lore questions answered, and the resolution at the end is satisfying. It's finally a point where the show could conclude, but the jarring cliffhanger at the end leaves an opening for Season 4.

<br>

__4. Season 3 Episode 18 'Bloodline'__

![Season 3 Episode 18 'Bloodline']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s3e18.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

Wow what an episode! Thrilling from beginning to end. The climax of the episode is so powerful and emotional. We get to see Henry again. Lincoln and Francis learn that they're pawns on a chessboard. This episode rescues the show from a seven-episode slump. We're so back!

<br>

__3. Season 3 Episode 3 'The Plateau'__

![Season 3 Episode 3 'The Plateau']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s3e3.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

The coolest episode of _Fringe_. This is the first full Universe B episode. The antagonist is so cool and the actor's performance is outstanding. The resolution is very satisfying. The directing in this episode is a cut above. The editing for when the possibilities are being calculated is so memorable.

<br>

__2. Season 2 Episode 18 'White Tulip'__

![Season 2 Episode 18 'White Tulip']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s2e18.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

An absolutely phenomenal case-of-the-week episode. It's a microcosm for what Walter's going through. It's the heart of the show in a nutshell. The emotional beats absolutely land as we feel the ripple effects from 'Peter'. The sci-fi is fantastic. As a cherry on top, the mathematical mistake the physicist made is funny. Easily among the very best of _Fringe_.

<br>

__1. Season 2 Episode 16 'Peter'__

![Season 2 Episode 16 'Peter']({{ "/assets/images/2026-12-31-fringe-analysis/fringe_s2e16.png"}}){: style="display: block; margin-left: auto; margin-right: auto; width: 50%; border-radius: 12px;" }

This is the soul of _Fringe_. The emotional depth. The answering of questions you didn't even know you had. The culmination of everything that has come before. The inflection point this episode represents for the show. The incredible performance by John Noble. A perfect episode.

<br>

## A statistical analysis of _Fringe_

![Fringe maths](/assets/images/2026-12-31-fringe-analysis/fringe_maths.png){: style="display: block; margin-left: auto; margin-right: auto; width: 80%; border-radius: 12px;" }
<br>

<div style="text-align: center; color: grey;">
<i>
"Did we gather enough data to extrapolate?"
<br>
- Walter Bishop (in 'The Human Kind')
</i>
</div>
<br>

In my most recent rewatch of the show, I did something different. <span style="color:#8B19FF">After each episode, I'd record my rating for the episode along with some brief thoughts.</span> After I finished the rewatch, I enriched this dataset with variables that could potentially explain my ratings. For example:
- The director and writers for each episode.
- Whether an episode was a case-of-the-week.
- Whether an episode was set in Universe B.
- Whether an episode focused on Olivia and Peter's relationship, or Walter and Peter's relationship, or both.
- Which characters appeared in the episode.

... and so on. This meant I now have a pretty rich dataset in which we can do some analysis to gain insights into the show as well as audience tastes. That's exactly what we'll dive into in the following.

This is a very different style of analysis compared to the qualitative retrospective above, so the findings are expected to be different. It'll be interesting to see how much agreement there is between the two styles of analyses of the show.


### Why did I do this?

To be honest, it all started because I like to rate movies. I too have a [Letterboxd account](https://letterboxd.com/sida1049/).

The reason why I rate movies is because <span style="color:#8B19FF">it challenges me to think about why I liked or didn't like it.</span> Calling a movie "good" or "bad" is a thought-terminating reaction. If that's the only way we talked about media, we'd never know how a film could've been improved, what parts of it was good vs what wasn't, and how to create a good film equipped with the learnings from what came before. If my instinct is to give a new movie an 8/10 but there's another movie I watched that was also 8/10 but I liked the latter more, it forces me to defend or revise the former's rating. It's an organic, dialectic process in which you arrive at reasons that make sense to you. <span style="color:#8B19FF">You're arguing against yourself.</span> It's an enriching exercise.

Some say that rating something is reductive. I agree. But that misses the point; it's not the score that I'm after, but the <span style="color:#8B19FF">thought process</span> for how I land on a score that's actually valuable. Something about destinations and journeys.

With _Fringe_, my initial thought was to look at how my ratings moved from episode to episode, season to season. I had a general vibe of the quality across the seasons, but I wanted confirmation. But as I started filling out my spreadsheet, I realised that I have something much richer. A dataset for which I can do statistical analysis on. It made me realise I can answer questions like:
- Does the writing or directing matter more?
- Who are my favourite characters according to the data?
- How do my tastes compare to the general audience based on IMDb's average scores?
- What's the theoretically perfect _Fringe_ episode?

This got me very, very excited. We can learn things beyond _Fringe_, and <span style="color:#8B19FF">extrapolate insights to the general realm of storytelling itself.</span>


#### Why Fringe is a great show to analyse

It was an accident, but halfway into filling out my ratings spreadsheet, I realised something. I had struck gold: _Fringe_ is the perfect TV show to do statistics on. There are two reasons for this.

The first is that the show has 100 episodes. For a TV show, that's a lot. If _Fringe_ only had two seasons, then forget about doing statistics. If it had three seasons, maybe we can do a little bit. But with five whole season and 100 episodes, we're in business. <span style="color:#8B19FF">That's a dataset, baby.</span>

The second reason for why the show is perfect for statistics, is precisely because _Fringe_ is not a perfect show. In fact, <span style="color:#8B19FF">ratings for episodes can vary rather sharply.</span> For example, I rated 'Of Human Action' a five. The very next episode 'August' is a nine. That's a massive jump. And in statistics, variance is everything. The more variance in a dataset, the more insights you can get from it. We're essentially trying to <span style="color:#8B19FF">break down the movements of episode ratings by the differences from episode to episode.</span>

Let's think of a counterexample. _Andor_ is an absolute banger of a show. It's also extremely consistent. While I haven't rated it, I imagine most of the episode are probably a 9 or 10. Since the ratings don't vary much, it's very difficult or even impossible to attribute the movements of its ratings based on the stuff in each episode. Because there simply isn't much of a _movement_.

So I'm grateful that _Fringe_ isn't always great. <span style="color:lightgrey">That's the statistician in me talking.</span>


#### My rating system

At this point you're probably curious about how my rating system actually works. And this is an important point to clarify, as everyone's ratings mean something slightly different.

My rating system is out of ten:
- __10: A masterpiece.__ No real room for improvement. It's art. It's absolute cinema.
- __9: I really love it.__ It's very close to a masterpiece.
- __8: I love it.__ It's great. It's not perfect, but I'd highly recommend it.
- __7: I like it.__ Has problems, but overall I had a good time.
- __6: I didn't like it.__ I wish it was done differently. But I can see how the general audience might like it.
- __5: I really didn't like it.__ I don't see how anyone can. It's not worth watching.

I also give halves, e.g. 7.5/10.

Anything less than 5 is the hate territory. It's Dante's levels of hell. Thankfully I didn't end up rating any episode less than 5. But there were two episodes got a 5/10, and for a show that I love, that's a lot.


#### Why this is also a great retrospective on statistical analysis

<span style="color:#8B19FF">Any statistician who isn't a liar will tell you that it's actually very rare for statistics to turn up absolute truths.</span> Statistical methods are used as an absolute last resort when there's no other way to get at the truth of something. In a perfect world, no one should have a need for statistical methods.

This is why when academic statisticians conduct any analysis, most of the time the conclusion is "we need to get more data" or "we should conduct more studies". This isn't just procrastination, but an admission of the truth: <span style="color:#8B19FF">statistics can usually only point us in the right (but often vague) direction.</span> When we pretend statistical results are the truth, that's when we run into problems and disappointments. Unfortunately, in the private sector, pragmatism is valued above all. Including truth. Which is why businesses that employ people to do stats pretend that statistics is a precise science that can yield the truth. Sometimes, this leads to useful results. Other times, we're in la-la land but we're too "pragmatic" to admit it. That is the curse of statistics: it's extremely useful if we can trust it. But the allure of its potential usefulness blind most people to the _if_ part. Or in other words, <span style="color:#8B19FF">wishful thinking.</span>

But today, we're in luck. We're trying to use statistics to understand how different elements of _Fringe_ episodes impact its rating, but unlike most statistical scenarios, we're not totally blind. Because <span style="color:#8B19FF">I know what I like.</span> I feel it in my heart of hearts what I prefer and don't prefer about a _Fringe_ episode. Maybe not completely, but at least partially. This means <span style="color:#8B19FF">I can actually validate the analysis</span> to assess where it gets things right, and what its blindspots are. This actually makes for an interesting retrospective on the methodology itself.

The other neat thing is that we can then apply the same analysis to IMDb ratings with an idea of how much we can trust the insights, based on how much of it is getting right about my tastes.

Without further ado, let's begin.


### At a glance

__Spoilers ahead.__

Before I rewatched the show, if you were to ask me what I'd have rated _Fringe_ as a whole, I'd have given 8/10. If you were to challenge me to rate the seasons, I'd have given:

| Season 1 | Season 2 | Season 3 | Season 4 | Season 5 |
| :---: | :---: | :---: | :---: | :---: |
| 7.5 | 8 | 8.5 | 7.5 | 8.5 |

<span style="color:lightgrey">Funnily enough, according to those season averages, the average rating for the show is 7.97, which is surprisingly close to 8. That was pure luck -- I was expecting something much more off.</span>

As it turns out, <span style="color:#8B19FF">my average rating for a _Fringe_ episode was 7.6.</span> I was quite shocked at how low this was.

<div id="season-ratings-chart"></div>

<script src="https://cdn.plot.ly/plotly-3.1.0.min.js"></script>
<script>
  const rows = [
    {% for row in site.data.2026-12-31-fringe-analysis.fringe_data %}
      {
        season: {{ row.season | jsonify }},
        imdb: Number({{ row.imdb_rating | jsonify }}),
        mine: Number({{ row.my_rating | jsonify }})
      }{% unless forloop.last %},{% endunless %}
    {% endfor %}
  ];

  const bySeason = new Map();
  for (const r of rows) {
    if (!r.season) continue;
    if (!bySeason.has(r.season)) {
      bySeason.set(r.season, { imdbSum: 0, imdbN: 0, mineSum: 0, mineN: 0 });
    }
    const acc = bySeason.get(r.season);
    if (Number.isFinite(r.imdb)) { acc.imdbSum += r.imdb; acc.imdbN += 1; }
    if (Number.isFinite(r.mine)) { acc.mineSum += r.mine; acc.mineN += 1; }
  }

  const seasons = [...bySeason.keys()].sort((a, b) => Number(a) - Number(b));
  const avg = (sum, n) => (n ? Number((sum / n).toFixed(2)) : null);

  const imdbAvg = seasons.map(s => avg(bySeason.get(s).imdbSum, bySeason.get(s).imdbN));
  const mineAvg = seasons.map(s => avg(bySeason.get(s).mineSum, bySeason.get(s).mineN));
  const labels = seasons.map(s => `Season ${s}`);

  const layout = {
    title: { text: "Average rating by season" },
    paper_bgcolor: "transparent",
    plot_bgcolor: "transparent",
    xaxis: { title: { text: "" } },
    yaxis: { title: { text: "Average rating" }, range: [0, 10] }
  };

  const config = {
    responsive: true
  };

  Plotly.newPlot(
    "season-ratings-chart",
    [
      {
        x: labels,
        y: imdbAvg,
        name: "IMDb avg",
        type: "scatter",
        mode: "lines+markers",
        line: { color: "#6495ED" },
        marker: { size: 8 }
      },
      {
        x: labels,
        y: mineAvg,
        name: "My avg",
        type: "scatter",
        mode: "lines+markers",
        line: { color: "#8B19FF" },
        marker: { size: 8, symbol: "circle" }
      }
    ],
    layout,
    config
  );
</script>

Looking at my season averages, they were <span style="color:#8B19FF">7.15 for Season 1, 7.39 for Season 2, 8.14 for Season 3, 7.5 for Season 4, and 8.04 for Season 5.</span> My goodness. So in my head, my score of 8/10 for the show really only applied to when the show was at its peak (Seasons 3 and 5), whereas the other seasons fell significant short of it. This provides ammunition for my hypothesis that we always rate the shows we love higher than we should, because we only ever think about the best parts and brush past the mediocre bits.

In comparison, the <span style="color:#8B19FF">IMDb audience average per episode is 8.22. IMDb's season averages are 8.02, 8.20, 8.30, 8.21 and 8.45. </span> These scores are inflated compared to mine, maybe due to different interpretations of the rating system. Maybe IMDb's 8 is my 7.5? Is my colour red your colour red? Who knows. But one thing that I suspect inflates the IMDb score over time is <span style="color:#8B19FF">survivorship bias.</span> Viewers who didn't enjoy the show dropped out early, whereas viewers who immediately liked the show stuck around until the end. This is easy to prove: the first episode had 5,698 reviewers on IMDb, whereas the last episode only had 4,166 reviewers. That's a nearly <span style="color:#8B19FF">27% drop off rate</span> for viewers. <span style="color:lightgrey">(That is, if we assume that IMDb reviewers are reliable in reviewing everything they watch and that their viewing habits are representative of the general audience.)</span>

Nevertheless, it seems that <span style="color:#8B19FF">the IMDb audience prefers Season 5 to over any other season by a significant margin.</span> Does that lend credance to my hypothesis that _Fringe_'s conservatism was always holding it back, and that when it went full blown left-wing terrorism that it unleashed its true potential? It sounds like a stretch when I put it like that, but I do think there's something to it. I postulate that <span style="color:#8B19FF">audiences respond well to stories about the liberation, sacrifice, and fighting imperialism from the perspective of the oppressed underdogs.</span> It's why people still tune into stories about World War 2 over 80 laters year. It's why people love _Star Wars_. _Fringe_ already has a strong cast of characters, ideas and lore, so when it's put into an anti-imperialism context, it's no surprise that it takes the show to new heights for many viewers.

Conversely, a question to ask is if I believed in my hypothesis about the Future Arc and politics of _Fringe_, why is Season 3 still slightly higher (+0.1) on average? A fair challenge, but it really boils down to the fact that <span style="color:#8B19FF">Season 3 had more "greatest-of-all-time" episodes, whereas the baseline quality of Season 5 was higher due to the inverted setting.</span> <span style="color:lightgrey">Specifically, the lowest rating I gave for episodes in the Future Arc was 7.5, whereas Season 3 had six episodes (27%) that were 7s. So if it wasn't for the four episodes that I rated 9.5 or higher, Season 5 would've edged out for sure.</span>

Taking a step back, I wonder: do my ratings they consistently move in the same direction as IMDb ratings? If I think an episode is better than another, does the IMDb audience tend to agree? <span style="color:#8B19FF">The correlation coefficient between the two ratings is 0.60.</span> This means that they're definitely correlated: on average when my rating for an episode is higher or lower, so is the IMDb audience rating. However, the two rating systems are far from being perfectly correlated, which indicates that <span style="color:#8B19FF">my tastes diverge from that of the general audience.</span>

Let's plot the individual episode ratings.

<div id="episode-ratings-chart"></div>

<script src="https://cdn.plot.ly/plotly-3.1.0.min.js"></script>
<script>
  (() => {
    const rawRows = [
      {% for row in site.data.2026-12-31-fringe-analysis.fringe_data %}
        {{ row | jsonify }}{% unless forloop.last %},{% endunless %}
      {% endfor %}
    ];

    const NON_BOOL_KEYS = new Set([
      "season",
      "episode",
      "episode_number",
      "title",
      "episode_title",
      "imdb_rating",
      "my_rating"
    ]);

    const formatLabel = (key) =>
      key
        .replace(/_/g, " ")
        .trim()
        .replace(/\b\w/g, (ch) => ch.toUpperCase());

    const toBoolOrNull = (val) => {
      if (val === null || val === undefined || val === "") return null;
      if (typeof val === "boolean") return val;
      if (typeof val === "number") {
        if (val === 1) return true;
        if (val === 0) return false;
        return null;
      }
      const s = String(val).trim().toLowerCase();
      if (s === "true" || s === "yes") return true;
      if (s === "false" || s === "no") return false;
      return null;
    };

    // Collect all keys across rows, then keep columns that have at least one boolean-like value
    const candidateKeys = [...new Set(rawRows.flatMap((r) => Object.keys(r || {})))]
      .filter((k) => !NON_BOOL_KEYS.has(k));

    const booleanColumns = candidateKeys
      .filter((key) => rawRows.some((r) => toBoolOrNull(r[key]) !== null))
      .map((key) => ({ key, label: formatLabel(key) }));

    const rows = rawRows
      .filter((r) => r && r.season !== undefined && r.season !== null && String(r.season).trim() !== "")
      .map((r, idx) => {
        const sNum = Number(r.season);
        const relEp = r.episode ?? "";
        const epNumRaw = r.episode_number ?? r.episode ?? idx + 1;
        const epNum = Number(epNumRaw);
        const imdb = Number(r.imdb_rating);
        const mine = Number(r.my_rating);

        return {
          season: Number.isFinite(sNum) ? sNum : String(r.season),
          episode: relEp,
          episodeNumber: Number.isFinite(epNum) ? epNum : String(epNumRaw),
          title: r.title ?? r.episode_title ?? "",
          imdb: Number.isFinite(imdb) ? imdb : null,
          mine: Number.isFinite(mine) ? mine : null,
          flags: Object.fromEntries(
            booleanColumns.map((col) => [col.key, toBoolOrNull(r[col.key])])
          )
        };
      });

    const xLabels = rows.map((r) => r.episodeNumber);
    const imdbY = rows.map((r) => r.imdb);
    const mineY = rows.map((r) => r.mine);

    const buildHighlightArrays = (colKey) => {
      if (!colKey) {
        return {
          imdbDots: rows.map(() => null),
          mineDots: rows.map(() => null)
        };
      }
      return {
        imdbDots: rows.map((r) => (r.flags[colKey] === true ? r.imdb : null)),
        mineDots: rows.map((r) => (r.flags[colKey] === true ? r.mine : null))
      };
    };

    const initialDots = buildHighlightArrays(null);

    const xIdx = rows.map((_, i) => i);

    // Build one dotted vertical trace with null breaks at each season boundary
    const dividerX = [];
    const dividerY = [];
    let prevSeason = null;
    rows.forEach((r, i) => {
      if (prevSeason !== null && r.season !== prevSeason) {
        const boundary = i - 0.5;
        dividerX.push(boundary, boundary, null);
        dividerY.push(0, 10.5, null);
      }
      prevSeason = r.season;
    });

    // Explicit ticks: episode 1 and multiples of 10, mapped to 0-based xIdx
    const tickVals = [];
    const tickText = [];
    rows.forEach((r, i) => {
      const ep = Number(r.episodeNumber);
      if (Number.isFinite(ep) && (ep === 1 || (ep > 0 && ep % 10 === 0))) {
        tickVals.push(i);
        tickText.push(String(r.episodeNumber));
      }
    });

    const traces = [
      // 0: IMDb line (bottom)
      {
        x: xIdx,
        y: imdbY,
        name: "IMDb",
        type: "scatter",
        mode: "lines",
        line: { color: "#6495ED", width: 1.5 },
        customdata: rows.map((r) => [r.season, r.episode, r.title]),
        hovertemplate: "S%{customdata[0]}E%{customdata[1]} '%{customdata[2]}'<br>IMDb: %{y}<extra></extra>"
      },
      // 1: My rating line (on top of IMDb)
      {
        x: xIdx,
        y: mineY,
        name: "My rating",
        type: "scatter",
        mode: "lines",
        line: { color: "#8B19FF", width: 1.5 },
        customdata: rows.map((r) => [r.season, r.episode, r.title]),
        hovertemplate: "S%{customdata[0]}E%{customdata[1]} '%{customdata[2]}'<br>Mine: %{y}<extra></extra>"
      },
      // 2: IMDb indicator dots
      {
        x: xIdx,
        y: initialDots.imdbDots,
        name: "IMDb (flag)",
        type: "scatter",
        mode: "markers",
        showlegend: false,
        marker: {
          color: "#6495ED",
          size: 9,
          line: { color: "#ffffff", width: 1.5 }
        },
        hoverinfo: "skip",
        cliponaxis: false
      },
      // 3: My rating indicator dots
      {
        x: xIdx,
        y: initialDots.mineDots,
        name: "My rating (flag)",
        type: "scatter",
        mode: "markers",
        showlegend: false,
        marker: {
          color: "#8B19FF",
          size: 10,
          line: { color: "#ffffff", width: 1.5 }
        },
        hoverinfo: "skip",
        cliponaxis: false
      },
      // 4: Season start dotted dividers (never touched by restyle)
      {
        x: dividerX,
        y: dividerY,
        name: "Season start",
        type: "scatter",
        mode: "lines",
        showlegend: false,
        hoverinfo: "skip",
        line: { color: "rgba(148, 163, 184, 0.75)", width: 1.5, dash: "dot" }
      }
    ];

    const dropdownButtons = [
      {
        label: "No highlight",
        method: "restyle",
        args: [
          { y: [rows.map(() => null), rows.map(() => null)] },
          [2, 3]
        ]
      },
      ...booleanColumns.map((col) => {
        const { imdbDots, mineDots } = buildHighlightArrays(col.key);
        return {
          label: col.label,
          method: "restyle",
          args: [
            { y: [imdbDots, mineDots] },
            [2, 3]
          ]
        };
      })
    ];

    const layout = {
      title: { text: "Episode ratings" },
      paper_bgcolor: "transparent",
      plot_bgcolor: "transparent",
      xaxis: {
        title: { text: "Episode" },
        type: "linear",
        range: [-0.5, Math.max(0, rows.length - 0.5)],
        zeroline: false,
        showline: true,
        linewidth: 1,
        showgrid: true,
        gridcolor: "rgba(148, 163, 184, 0.25)",
        tickmode: "array",
        tickvals: tickVals,
        ticktext: tickText
      },
      yaxis: {
        title: { text: "Rating" },
        range: [0, 10.5]
      },
      updatemenus: [
        {
          x: 0,
          y: 1.16,
          xanchor: "left",
          yanchor: "top",
          direction: "down",
          showactive: true,
          buttons: dropdownButtons
        }
      ],
      legend: {
        orientation: "h",
        x: 1,
        y: 1.16,
        xanchor: "right",
        yanchor: "top"
      }
    };

    Plotly.newPlot("episode-ratings-chart", traces, layout, { responsive: true });
  })();
</script>

You can use the <span style="color:#8B19FF">dropdown box in the top-left corner</span> to highlight episode attributes, character appearances and writer and director contributions.

Two things immediately jump out. Firstly notice how the Season 2 Episode 16 'Peter' marks a turning point for the show, where <span style="color:#8B19FF">the average ratings both for the IMDb audience and myself jumps drastically from that episode onwards.</span> That's another reason why it makes sense to partition the show with the Beginning Arc and the Golden Arc, with 'Peter' as the separation point.

Secondly, it looks like <span style="color:#8B19FF">my ratings have a wider spread</span> than IMDb's.

<div id="ratings-dist-chart"></div>

<script src="https://cdn.plot.ly/plotly-3.1.0.min.js"></script>
<script>
  (() => {
    const distRows = [
      {% for row in site.data.2026-12-31-fringe-analysis.fringe_data %}
        {
          imdb: Number({{ row.imdb_rating | jsonify }}),
          mine: Number({{ row.my_rating | jsonify }})
        }{% unless forloop.last %},{% endunless %}
      {% endfor %}
    ];

    const imdbVals = distRows.map(r => r.imdb).filter(Number.isFinite);
    const mineVals = distRows.map(r => r.mine).filter(Number.isFinite);
    const allVals = [...imdbVals, ...mineVals];

    const minVal = allVals.length ? Math.floor(Math.min(...allVals) * 10) / 10 : 0;
    const maxVal = allVals.length ? Math.ceil(Math.max(...allVals) * 10) / 10 : 10;
    const binSize = (maxVal - minVal) / 10 || 1;

    const sharedBins = {
      start: minVal,
      end: maxVal,
      size: binSize
    };

    const traces = [
      {
        x: imdbVals,
        name: "IMDb ratings",
        type: "histogram",
        histnorm: "probability density",
        autobinx: false,
        xbins: sharedBins,
        opacity: 0.35,
        marker: {
          color: "#6495ED",
          line: { color: "#ffffff", width: 0.5 }
        }
      },
      {
        x: mineVals,
        name: "My ratings",
        type: "histogram",
        histnorm: "probability density",
        autobinx: false,
        xbins: sharedBins,
        opacity: 0.35,
        marker: {
          color: "#8B19FF",
          line: { color: "#ffffff", width: 0.5 }
        }
      }
    ];

    const layout = {
      title: { text: "Distribution of ratings" },
      barmode: "overlay",
      paper_bgcolor: "transparent",
      plot_bgcolor: "transparent",
      xaxis: { title: { text: "Rating" } },
      yaxis: { title: { text: "Density" } }
    };

    const config = {
      responsive: true
    };

    Plotly.newPlot("ratings-dist-chart", traces, layout, config);
  })();
</script>

It looks like I experienced a wider range of emotions, whereas IMDb's ratings are somewhat "same-y", being clustered around a tighter set of scores. Part of this is likely due to the fact that the IMDb episode ratings are averages, so naturally when we look across averages, they tend to vary less. That is, if I were to pluck out a single IMDb user's episode ratings, they'd probably be just as varied as my ratings are.

Another interesting question is how much variance there is in distribution of scores for each season.

<div id="season-std-chart"></div>

<script src="https://cdn.plot.ly/plotly-3.1.0.min.js"></script>
<script>
  (() => {
    const stdRows = [
      {% for row in site.data.2026-12-31-fringe-analysis.fringe_data %}
        {
          season: {{ row.season | jsonify }},
          imdb: Number({{ row.imdb_rating | jsonify }}),
          mine: Number({{ row.my_rating | jsonify }})
        }{% unless forloop.last %},{% endunless %}
      {% endfor %}
    ];

    const bySeason = new Map();
    for (const r of stdRows) {
      if (!r.season) continue;
      if (!bySeason.has(r.season)) {
        bySeason.set(r.season, { imdbVals: [], mineVals: [] });
      }
      const acc = bySeason.get(r.season);
      if (Number.isFinite(r.imdb)) acc.imdbVals.push(r.imdb);
      if (Number.isFinite(r.mine)) acc.mineVals.push(r.mine);
    }

    const seasons = [...bySeason.keys()].sort((a, b) => Number(a) - Number(b));
    const stdSample = (vals) => {
      if (vals.length < 2) return null;
      const mean = vals.reduce((a, b) => a + b, 0) / vals.length;
      const sqDiff = vals.reduce((sum, v) => sum + (v - mean) ** 2, 0);
      return Number(Math.sqrt(sqDiff / (vals.length - 1)).toFixed(2));
    };

    const imdbStd = seasons.map(s => stdSample(bySeason.get(s).imdbVals));
    const mineStd = seasons.map(s => stdSample(bySeason.get(s).mineVals));
    const labels = seasons.map(s => `Season ${s}`);

    const layout = {
      title: { text: "Standard deviation of ratings by season" },
      paper_bgcolor: "transparent",
      plot_bgcolor: "transparent",
      xaxis: { title: { text: "" } },
      yaxis: { title: { text: "Standard deviation" }, rangemode: "tozero" }
    };

    const config = {
      responsive: true
    };

    Plotly.newPlot(
      "season-std-chart",
      [
        {
          x: labels,
          y: imdbStd,
          name: "IMDb std",
          type: "scatter",
          mode: "lines+markers",
          line: { color: "#6495ED" },
          marker: { size: 8 }
        },
        {
          x: labels,
          y: mineStd,
          name: "My std",
          type: "scatter",
          mode: "lines+markers",
          line: { color: "#8B19FF" },
          marker: { size: 8, symbol: "circle" }
        }
      ],
      layout,
      config
    );
  })();
</script>

<span style="color:lightgrey">Standard deviation is a measure of variance.</span>

Ignoring the fact that my ratings have a higher variance baseline, we see that both myself and the general audience agree that <span style="color:#8B19FF">Season 2 is the most inconsistent in terms of episode quality.</span> It has the highest highs and lowest lows, so this doesn't surprise me. And again, it lends credence to thinking about the show in arcs rather than seasons. But that's where our agreement stops According to my ratings, Season 5 is by _far_ the most consistent season. But the IMDb audience thinks Season 3 is the most consistent. Meanwhile, I think Season 3 is the second most _inconsistent_. This sharp disagreement in season consistency again hints that there are major disagreements between my preferences and that of the general audience.


### How skipping episodes improves the show

If a viewer were to follow by main skip list, what would be the impact?

Since the episodes skipped are all in Seasons 1 and 2, their impact is isolated to those seasons. If the main skip list was followed:

|  | My rating | IMDb rating |
| --- | --- | --- |
| __Season 1__ | Avg: 7.15 → __7.35__, Std: 0.78 → 0.64 | Avg: 8.02 → __8.08__, Std: 0.46 → 0.44 |
| __Season 2__ | Avg: 7.39 → __7.97__, Std: 1.36 → 1.07 | Avg: 8.20 → __8.49__, Std: 0.70 → 0.57 |
| __Show average__ | Avg: 7.60 → __7.79__, Std: 1.04 → 0.91 | Avg: 8.22 → __8.29__, Std: 0.49 → 0.45 |

<span style="color:lightgrey">Std is standard deviation, a measure of variance/spread of the data. Lower means more consistent.</span>

We see that by applying the main skip list, <span style="color:#8B19FF">Season 2 becomes significantly better and more consistent.</span> For me, it makes Season 2 almost as good as Season 5. For the general audience, it makes it the best season of _Fringe_.

If the additional 7 episodes from the second list are skipped:

|  | My rating | IMDb rating |
| --- | --- | --- |
| __Season 1__ | Avg: 7.15 → __7.58__, Std: 0.78 → 0.51 | Avg: 8.02 → __8.23__, Std: 0.46 → 0.39 |
| __Season 2__ | Avg: 7.39 → __8.27__, Std: 1.36 → 0.95 | Avg: 8.20 → __8.65__, Std: 0.70 → 0.49 |
| __Show average__ | Avg: 7.60 → __7.89__, Std: 1.04 → 0.88 | Avg: 8.22 → __8.34__, Std: 0.49 → 0.42 |

For me, Season 1 now becomes better than Season 4, and Season 2 now becomes the best season of _Fringe_. The show average is at 7.9, which is much closer to the 8 in my mind from before this analysis. This is the true impact of the skip list: <span style="color:#8B19FF">it provides an experience of the show to new viewers that much more closely resembles the _Fringe_ I hold so highly in my head.</span> It significantly increases the average quality and consistency of the show, which in turn <span style="color:#8B19FF">maximises the chances of converting new viewers into fans.</span>


### Regression analysis methodology

We now want to understand how the different aspects of _Fringe_ episodes impact our episode ratings. Before we get into it, it's worth going over the methodology we're using since we'll be reusing it over and over.

Regression analysis is a class of statistical methods for understanding how a set of variables move with a target variable. Or in other words, <span style="color:#8B19FF">estimating the relationship between variables.</span> In our case, we want to understand (for example) how whether an episode is case-of-the-week is associated with a change in the episode's ratings. I'm gonna say it: I prefer episodes that aren't case-of-the-week, so I might expect something like <span style="color:#8B19FF">"an episode being case-of-the-week is associated with a 0.5 decrease in my ratings, on average"</span>. The goal is to estimate that effect, which I'm guessing off the top of my head is a 0.5 decrease but it could be anything (even an increase). This can be done by:
1. __Designing a regression model.__ This means deciding which variables (e.g. whether an episode is case-of-the-week, whether an episode takes place in Universe B) are going to be part of the model.
2. __Estimating the model's parameters based on the dataset.__ This means doing the maths to fit the regression model on the data, which gives us the model parameters (actual numbers) that represent the effects associated with those variables.

<span style="color:#8B19FF">Not every variable we include in the model will have statistical evidence of having any effect based on the data.</span> For example, maybe I include a variable in my regression model for whether the episode features John Scott. Based on the data, the effect associated with John Scott's appearance is very small relative to than the statistical uncertainty associated with the estimate ("standard error"). When this happens, we say that there's no evidence of that variable's effect. And this makes sense: maybe it really doesn't make a difference to my enjoyment of an episode whether John Scott appears in it or not. If that's the case, then we want the regression analysis to reflect this by suggesting that there's no statistically significant effect.

<details markdown="1">
<summary>Additional details if you're interested.</summary>
Now we have a dataset with lots of variables. This means we can have lots of different regression models depending on our choice of variables to include. But the problem is, there's a trade-off: if we include too many variables, we're "spreading the data too thin" and our model will be overwhelmed. The statistical uncertainty will be too high to give us useful insights. But if we choose a very narrow set of variables, we run the risk of (1) missing out on key variables that explain our episode ratings, and (2) not controlling for the effects of confounding variables. For an example of the latter issue, let's say I want to understand the impact of Walternate's appearance on an episode ratings, and I omit the Universe B variable from the model. The problem is that a lot of the time, Walternate appears during Universe B episodes. The model might estimate Walternate's appearance to have an average of +1 on my ratings, but this could actually be due to the fact that I love Universe B episodes, not because I love Walternate. The solution here is to include both variables in the model, so it can try and split their impacts on my ratings correctly by controlling for each other.

So how do we choose what set of variables to include in a model? The first answer is that if I just want to understand how a very specific set of variables (e.g. the choice of writers) have on my ratings, then that's valid. No need to fuss over it too much. <span style="color:lightgrey">Actually there is a lot of nuances, but don't worry about it.</span>
The second is that if I want to trim the model down to compromise with the limited size of the dataset (100 data points) by looking at a smaller set of variables that are most likely relevant, I'll engage in a model selection procedure called backwards elimination. This is where I start by throwing in all the variables in there, calculate the results, eliminate the variable with the least amount of statistical evidence of having any impact on my ratings, recalculate, and repeat. I keep doing this until I reach a model criteria that balances the number of variables the model has based on their relevance observed through this procedure. <span style="color:lightgrey">If you must know, the criteria is minimum AIC constrained by keeping all variables with t-statistic greater than 1. This is an intentional choice to err towards keeping more variables rather than aggressive cutting. Control variables are excluded from the elimination process.</span>

One last point. Heteroscedasticity. This is a statistical issue in which the "residuals" from the model appear to have non-random patterns. All you need to know is that if this is detected during the procedure, then we apply a corrective procedure. Just stats stuff. <span style="color:lightgrey">Specifically, we run both the Breusch-Pagan and White tests on the models. If there's statistical evidence in either of then, we apply the HC3 standard error correction.</span>
</details>
<br>

The way that we'll be conducting the regression analysis will be split into two parts. The first is where we intentionally choose a set of variables that <span style="color:#8B19FF">represent a specific lens through which we try to explain our ratings.</span> These are:
- __Episode attributes.__ Qualitative aspects of an episode, such as whether an episode is case-of-the-week or not.
- __Character appearances.__ Trying to understand if audiences like/dislike episodes with particular characters.
- __Director and writers.__ Trying to understand whether audiences like/dislike particular writers or directors.

The second part to the regression analysis is putting variables from all three of the above sets together into one model, to try and produce the model that <span style="color:#8B19FF">best explains</span> our ratings. You can think of this as our best attempt at understanding mine and IMDb audience's preferences for _Fringe_ episodes, whereas the above is for trying to understand our preferences from very specific angles.

### Episode attributes analysis

We begin by looking at episode attributes. In my dataset, these are:
- `case_of_the_week_episode`. True if an episode is predominantly focused on an isolated case rather than the larger plot.
- `universe_b_episode`. True if an episode significantly takes place in _present-time_ Universe B. So for 'Peter' this would be false.
- `weird_episode`. True if it's considered one of the show's famous weird episodes. So Episode 19s of Seasons 2, 3 and 4, and Season 5 Episode 9.
- `out_of_timeline_episode`. True if the episode is a surprising time jump from the previous. So 'Peter', 'Subject 13', 'The Day We Died' and 'Letters of Transit'.
- `olivia_peter_relationship_focus`. True if an episode has a significant focus on or development for Olivia and Peter's relationship.
- `walter_peter_relationship_focus`. Same but for Walter and Peter's relationship.
- `observer_focus`. True if the episode prominently features Observers. <span style="color:lightgrey">Brief appearances don't count, such as in 'Over There: Part 1' when September walks past Olivia and drops her a note.</span>
- `major_character_death_event`. True if the episode features the death of a recurring character which we didn't know about prior and they stay dead by the end of the episode. <span style="color:lightgrey">A lot of qualifiers I know, but it's to disqualify stuff like 'Peter' in which the Peter who died isn't a recurring character in the show, and 'Brave New World: Part 2' in which Olivia gets shot in the head but comes back to life minutes later.</span>
- `has_sympathetic_antagonist`. True if the antagonist for the episode is someone who's portrayed sympathetically by the show. This roughly means that they're depicted as having sympathetic motivations, a tragic character, a victim of circumstance and/or their horrific actions are seen as out of their control or something they didn't have a choice over, or even can be argued as ethical.
- `has_monster`. True if the episode significantly features a monster. I'm counting that fungus in 'Alone in the World' as one. <span style="color:lightgrey">I'm not counting the parasites in 'Snakehead', because they're just freaky infections.</span>

Aside from these, the only other variable I'm including in the regression analysis is episode number. It acts as a <span style="color:#8B19FF">control variable</span> in case the survivorship bias in inflating the scores of later episodes is significant.

By running this regression model, we're trying to understand <span style="color:#8B19FF">how ratings can be explained from the _perspective_ of episode attributes.</span> <span style="color:lightgrey">A regression model is just a perspective based on the variables it includes after all.</span>

__My ratings as explained by episode attributes:__
- For a very "normal" _Fringe_ episode that's case-of-the-week with nothing special (all other variables set to false), my average rating for such an episode is 6.8. Think of this as my baseline rating. <span style="color:lightgrey">An example of such an episode is 'What Lies Below', which I rated 7.</span>
- I <span style="color:limegreen">__love__</span> Universe B episodes! Such episodes are associated with me rating them __+1.01__ higher on average. This matches what I'd have expected, as some of my favourite Golden Arc episodes are Universe B episodes.
- I <span style="color:limegreen">__love__</span> out-of-timeline episodes! The effect on my rating is __+0.90__ on average. There are only four of these episodes, and three of them are certified bangers, so this checks out.
- I <span style="color:limegreen">__love__</span> episodes with an Observer focus! __+0.60__ on average. Also doesn't surprise me.
- I <span style="color:forestgreen">prefer</span> sympathetic antagonists. __+0.35__. I'm a huge proponent of humanising antagonists in stories, so this is expected. I'd have expected this to be higher, but then again I'm reminded that _Fringe_ doesn't always do this well. <span style="color:lightgrey">E.g. 'Wallflower'.</span>
- I <span style="color:forestgreen">prefer</span> episodes with a focus on Walter and Peter's relationship. __+0.31__. As expected, although the evidence for this is much milder than I'd have expected. I think the reason for this is due to subpar Season 1 episodes in which their relationship advances.
- I <span style="color:forestgreen">prefer</span> episodes with a focus on Olivia and Peter's relationship. __+0.29__. Yup. I'm a romantic.
- I <span style="color:orangered">don't prefer</span> case-of-the-week episodes. __-0.39__. Very unsurprising. Despite some amazing case-of-the-week episodes, a lot of them are mediocre and far less exciting than focusing on the wider story.
- The remaining variables aren't significant; there's no statistical evidence suggesting that they have any effect on my ratings. This is largely expected
- As a whole, <span style="color:#8B19FF">these episode attributes explain 35% of my ratings</span> (i.e. how they move from episode to episode). This means there's a lot to my ratings that can't be explained by episode attributes alone, which makes sense.

<span style="color:lightgrey">If interested, you can check out the specific regression results below, but I've already summarise the interesting bits above. You're not missing anything by skipping it.</span>

<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: my ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 7.170637 | 0.248481 | <0.000001 |
| <span style="color:darkgrey">episode_number</span> | <span style="color:darkgrey">+0.000516</span> | 0.003773 | <span style="color:darkgrey">0.891511</span> |
| <span style="color:salmon">case_of_the_week_episode</span> | <span style="color:salmon">-0.388397</span> | 0.210050 | <span style="color:salmon">0.067695</span> |
| <span style="color:LimeGreen">__universe_b_episode__</span> | <span style="color:LimeGreen">__+1.006167__</span> | 0.256347 | <span style="color:LimeGreen">__0.000168__</span> |
| <span style="color:LimeGreen">out_of_timeline_episode</span> | <span style="color:LimeGreen">+0.899278</span> | 0.466560 | <span style="color:LimeGreen">0.057041</span> |
| <span style="color:ForestGreen">olivia_peter_relationship_focus</span> | <span style="color:ForestGreen">+0.286584</span> | 0.190524 | <span style="color:ForestGreen">0.135995</span> |
| <span style="color:ForestGreen">walter_peter_relationship_focus</span> | <span style="color:ForestGreen">+0.310451</span> | 0.206957 | <span style="color:ForestGreen">0.137057</span> |
| <span style="color:LimeGreen">__observer_focus__</span> | <span style="color:LimeGreen">__+0.602075__</span> | 0.263456 | <span style="color:LimeGreen">__0.024619__</span> |
| <span style="color:ForestGreen">has_sympathetic_antagonist</span> | <span style="color:ForestGreen">+0.348352</span> | 0.216226 | <span style="color:ForestGreen">0.110631</span> |

R<sup>2</sup> = 0.352876

Coefficient is the estimated effect. Standard error is the statistical uncertainty associated with the estimated effect. The p-value is a measure of statistical significance. For our purposes, when p-value < 0.05, we say there's strong evidence that the effect is statistically significant. When 0.05 < p-value < 0.015, we say there's some evidence. When p-value > 0.15, we say there's no evidence. In some cases where the p-value is larger but close to 0.15, we might say there's very weak evidence for the effect.

We bold the row when p-value < 0.05 to denote strong evidence, and colour the row grey when p-value > 0.15 to communicate that there's no evidence the variable has any effect.

The R<sup>2</sup> is the proportion of variance in the ratings that are explained by the variables in the model. Or simply, how much do the variables explain how the ratings move from episode to episode?

</details>
<br>

Overall, <span style="color:#8B19FF">the regression results affirm what I already knew deep down.</span> The only thing that surprised me was that the model didn't find sufficient evidence that I don't like monsters in my _Fringe_. I suspect this may be due to the fact that the model realised that monster episodes can be largely captured by the other variables in the model. <span style="color:lightgrey">Specifically, case-of-the-week episodes that don't involve Universe B and largely don't have sympathetic antagonists.</span> Here we see the primary limitation of our analysis: there are only a limited number of _Fringe_ episodes and certain episode attributes cluster with others, which can be inconvenient for understanding the effect of the rarer episode attributes. But alas, we must play the hand we've been dealt.

From the analysis on my ratings, I'm pretty happy with the reliability of the analysis. It's putting numbers in the direction of what I already know to be true regarding my tastes. This gives us confidence in our methodology. And as such, we can now proceed with trying to understand the tastes of the general audience by running the same procedure on the IMDb ratings.

__IMDb audience ratings as explained by episode attributes:__
- The IMDb audience baseline score for a "normal" case-of-the-week episode is 7.9. That's higher than mine by a whole point.
- The IMDb audience <span style="color:limegreen">__loves__</span> out-of-timeline episodes! __+0.58__.
- The IMDb audience <span style="color:forestgreen">prefers</span> Universes B episodes. __+0.25__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes a focus on Observers. __+0.23__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes where a major character dies. __+0.21__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes with a focus on Walter and Peter's relationship. __+0.20__.
- The IMDb audience <span style="color:orangered">doesn't prefer</span> episodes with monsters. __-0.25__.
- The IMDb audience <span style="color:orangered">doesn't prefer</span> case-of-the-week episodes. __-0.27__.
- The remaining variables lack any evidence of significant effect on IMDb ratings.
- As a whole, <span style="color:#8B19FF">episode attributes explain 48% of IMDb audience ratings.</span>

<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: IMDb ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 8.161987 | 0.100204 | <0.000001 |
| <span style="color:darkgrey">episode_number</span> | <span style="color:darkgrey">+0.001176</span> | 0.001541 | <span style="color:darkgrey">0.445508</span> |
| <span style="color:salmon">__case_of_the_week_episode__</span> | <span style="color:salmon">__-0.268329__</span> | 0.097686 | <span style="color:salmon">__0.006017__</span> |
| <span style="color:ForestGreen">__universe_b_episode__</span> | <span style="color:ForestGreen">__+0.248458__</span> | 0.094123 | <span style="color:ForestGreen">__0.008298__</span> |
| <span style="color:darkgrey">weird_episode</span> | <span style="color:darkgrey">-0.400591</span> | 0.550331 | <span style="color:darkgrey">0.466670</span> |
| <span style="color:LimeGreen">out_of_timeline_episode</span> | <span style="color:LimeGreen">+0.582596</span> | 0.300167 | <span style="color:LimeGreen">0.052270</span> |
| <span style="color:ForestGreen">walter_peter_relationship_focus</span> | <span style="color:ForestGreen">+0.204223</span> | 0.112853 | <span style="color:ForestGreen">0.070352</span> |
| <span style="color:ForestGreen">observer_focus</span> | <span style="color:ForestGreen">+0.228922</span> | 0.136839 | <span style="color:ForestGreen">0.094340</span> |
| <span style="color:ForestGreen">__major_character_death_event__</span> | <span style="color:ForestGreen">__+0.213955__</span> | 0.102797 | <span style="color:ForestGreen">__0.037404__</span> |
| <span style="color:darkgrey">has_sympathetic_antagonist</span> | <span style="color:darkgrey">-0.121874</span> | 0.121453 | <span style="color:darkgrey">0.315637</span> |
| <span style="color:salmon">__has_monster__</span> | <span style="color:salmon">__-0.245696__</span> | 0.082248 | <span style="color:salmon">__0.002815__</span> |

R<sup>2</sup> = 0.476885
</details>
<br>

The IMDb audience and I both agree on our love for out-of-timeline episodes, Universe B episodes, Observers, and Walter and Peter's relationship. We also don't prefer case-of-the-week stuff. But we disagree on the following:
- I prefer sympathetic antagonists, but the IMDb audience doesn't care. Based on the stats, <span style="color:#8B19FF">I like empathy and moral ambiguity more than the general audience.</span>
- I prefer episodes that focus on Olivia and Peter's relationship, whereas the IMDb audience is indifferent. This actually really surprised me! I guess <span style="color:#8B19FF">I like romance more than the average _Fringe_ audience</span>, who can go without it.

Moreover, episodes attributes explain way more of the general audience's ratings (48%) than mine (35%). This means <span style="color:#8B19FF">the general audience cares more about episode attributes than I do.</span>


### Character appearances analysis

Let's now move onto character appearances. The way we do this is by creating a variable per character, which is set to true for an episode if they appeared in it significantly. <span style="color:lightgrey">September's cameos don't count.</span>

It doesn't make much sense to include the core _Fringe_ team since they appear in nearly every episode. I also didn't include Francis because he majorly appears in Season 1 then drops off, so including him in the model would turn him into a proxy for Season 1 ratings.

<div id="character-appearances-chart"></div>

<script src="https://cdn.plot.ly/plotly-3.1.0.min.js"></script>
<script>
  (() => {
    const charRows = [
      {% for row in site.data.2026-12-31-fringe-analysis.fringe_data %}
        {{ row | jsonify }}{% unless forloop.last %},{% endunless %}
      {% endfor %}
    ];

    const CHAR_COLUMNS = [
      "has_lincoln_a",
      "has_lincoln_b",
      "has_fauxlivia",
      "has_walternate",
      "has_nina",
      "has_september",
      "has_harris",
      "has_bell",
      "has_jones",
      "has_newton",
      "has_scott",
      "has_weiss"
    ];

    const toBool = (val) => {
      if (typeof val === "boolean") return val;
      if (typeof val === "number") return val === 1;
      if (val === null || val === undefined) return false;
      const s = String(val).trim().toLowerCase();
      return s === "true" || s === "yes" || s === "1";
    };

    const formatCharacterLabel = (col) =>
      col
        .replace(/^has_/, "")
        .replace(/_([ab])$/i, (_, suffix) => ` (${suffix.toUpperCase()})`)
        .replace(/_/g, " ")
        .replace(/\b\w/g, (ch) => ch.toUpperCase());

    const counts = CHAR_COLUMNS.map((col) => {
      const appearances = charRows.reduce((sum, row) => sum + (toBool(row?.[col]) ? 1 : 0), 0);
      return {
        key: col,
        label: formatCharacterLabel(col),
        count: appearances
      };
    }).sort((a, b) => b.count - a.count || a.label.localeCompare(b.label));

    const traces = [
      {
        x: counts.map((d) => d.label),
        y: counts.map((d) => d.count),
        type: "bar",
        marker: {
          color: "#8B19FF",
          line: { color: "#ffffff", width: 0.5 }
        },
        hovertemplate: "%{x}: %{y} episodes<extra></extra>"
      }
    ];

    const layout = {
      title: { text: "Character appearances" },
      paper_bgcolor: "transparent",
      plot_bgcolor: "transparent",
      xaxis: {
        title: { text: "" },
        categoryorder: "array",
        categoryarray: counts.map((d) => d.label)
      },
      yaxis: {
        title: { text: "Episodes" },
        rangemode: "tozero"
      }
    };

    const config = {
      responsive: true
    };

    Plotly.newPlot("character-appearances-chart", traces, layout, config);
  })();
</script>

In our regression model for character appearances, we also <span style="color:#8B19FF">need to control for the most influential episode attributes</span>, otherwise the effects of the character appearances will likely be confounded.

__My ratings as explained by character appearances:__
- I <span style="color:limegreen">__love__</span> episodes with Newton! __+0.80__. Honestly, I generally forget about Newton by the time I finish my rewatches, especially compared to Jones, so this is very surprising to me. But looking at my spreadsheet, there's really no other way to put it. The episodes he's in are consistently great and there aren't any other variable that can consistently explain those scores. I guess his presence really does turns the heat up.

<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: my ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 7.329670 | 0.276248 | <0.000001 |
| <span style="color:darkgrey">episode_number</span> | <span style="color:darkgrey">+0.001303</span> | 0.003632 | <span style="color:darkgrey">0.720695</span> |
| <span style="color:darkgrey">case_of_the_week_episode</span> | <span style="color:darkgrey">-0.245247</span> | 0.210295 | <span style="color:darkgrey">0.246578</span> |
| out_of_timeline_episode | +0.973436 | 0.531956 | 0.070536 |
| __universe_b_episode__ | __+0.743159__ | 0.365141 | __0.044733__ |
| __observer_focus__ | __+0.689009__ | 0.281367 | __0.016250__ |
| <span style="color:darkgrey">has_walternate</span> | <span style="color:darkgrey">+0.418707</span> | 0.361152 | <span style="color:darkgrey">0.249341</span> |
| <span style="color:darkgrey">has_nina</span> | <span style="color:darkgrey">-0.221035</span> | 0.189567 | <span style="color:darkgrey">0.246662</span> |
| <span style="color:LimeGreen">__has_newton__</span> | <span style="color:LimeGreen">__+0.799753__</span> | 0.397187 | <span style="color:LimeGreen">__0.047012__</span> |

R<sup>2</sup> = 0.356299

</details>
<br>

That's it. Newton's literally the only character who has any consistent impact on my ratings. Compared to the episode attributes model, the proportion of my ratings explained only went up by 0.4 percentage points. So overall, <span style="color:#8B19FF">my ratings aren't really impacted by character appearances.</span>


__IMDb ratings as explained by character appearances:__
- The IMDb audience <span style="color:forestgreen">prefers</span> William Bell. __+0.36__.
- The IMDb audience <span style="color:forestgreen">prefers</span> Walternate. __+0.33__.
- The IMDb audience <span style="color:forestgreen">prefers</span> September. __+0.31__.

<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: IMDb ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 8.173265 | 0.109250 | <0.000001 |
| <span style="color:darkgrey">episode_number</span> | <span style="color:darkgrey">-0.000138</span> | 0.001684 | <span style="color:darkgrey">0.935072</span> |
| __case_of_the_week_episode__ | __-0.290736__ | 0.085072 | __0.000951__ |
| out_of_timeline_episode | +0.340356 | 0.217450 | 0.121042 |
| <span style="color:darkgrey">universe_b_episode</span> | <span style="color:darkgrey">+0.031582</span> | 0.148505 | <span style="color:darkgrey">0.832070</span> |
| <span style="color:darkgrey">observer_focus</span> | <span style="color:darkgrey">+0.192282</span> | 0.134943 | <span style="color:darkgrey">0.157641</span> |
| <span style="color:ForestGreen">__has_walternate__</span> | <span style="color:ForestGreen">__+0.328534__</span> | 0.144409 | <span style="color:ForestGreen">__0.025280__</span> |
| <span style="color:ForestGreen">__has_september__</span> | <span style="color:ForestGreen">__+0.308774__</span> | 0.128202 | <span style="color:ForestGreen">__0.018057__</span> |
| <span style="color:ForestGreen">__has_bell__</span> | <span style="color:ForestGreen">__+0.360581__</span> | 0.126230 | <span style="color:ForestGreen">__0.005318__</span> |
| <span style="color:darkgrey">has_scott</span> | <span style="color:darkgrey">-0.195482</span> | 0.172073 | <span style="color:darkgrey">0.258956</span> |

R<sup>2</sup> = 0.494111

</details>
<br>

The closest that the IMDb audience ever got to their wish of seeing the trifecta of Walternate, Bell and September all in one episode is 'Over There: Part 1'. Although September was only in it for 2 seconds.

Compared to the episode attributes model, the proportion of IMDb ratings explained went up by 1.7 percentage points. So <span style="color:#8B19FF">character appearances also don't matter much for IMDb ratings</span>, although slightly more so than my ratings.


### Writers and directors analysis

Next, we want to understand how the choice of writers and directors impact episode ratings. A typical episode of _Fringe_ has one director and multiple writers. Across its entire run, there are many writers and directors, some with many episode credits and many with few. For the sake of a meaningful analysis, <span style="color:#8B19FF">we exclude all writers and directors who have less than four episode credits under their belt.</span>

<div id="writer-appearances-chart"></div>
<div id="director-appearances-chart"></div>

<script src="https://cdn.plot.ly/plotly-3.1.0.min.js"></script>
<script>
  (() => {
    const creditRows = [
      {% for row in site.data.2026-12-31-fringe-analysis.fringe_data %}
        {{ row | jsonify }}{% unless forloop.last %},{% endunless %}
      {% endfor %}
    ];

    const toBool = (val) => {
      if (typeof val === "boolean") return val;
      if (typeof val === "number") return val === 1;
      if (val === null || val === undefined) return false;
      const s = String(val).trim().toLowerCase();
      return s === "true" || s === "yes" || s === "1";
    };

    const formatCreditName = (rawName) =>
      rawName
        .replace(/^[\s_]+|[\s_]+$/g, "")
        .split(/[\s_]+/)
        .filter(Boolean)
        .map((part) => (part.length === 1 ? `${part.toUpperCase()}.` : part.charAt(0).toUpperCase() + part.slice(1)))
        .join(" ");

    const buildCreditCounts = (prefix) => {
      const regex = new RegExp(`^${prefix}[_\\s]+(.+)$`, "i");
      const allKeys = [...new Set(creditRows.flatMap((row) => Object.keys(row || {})))];

      const matches = allKeys
        .map((col) => {
          const m = col.match(regex);
          return m ? { col, label: formatCreditName(m[1]) } : null;
        })
        .filter(Boolean);

      return matches
        .map(({ col, label }) => ({
          key: col,
          label,
          count: creditRows.reduce((sum, row) => sum + (toBool(row?.[col]) ? 1 : 0), 0)
        }))
        .sort((a, b) => b.count - a.count || a.label.localeCompare(b.label));
    };

    const renderCreditBarChart = (containerId, title, xTitle, data) => {
      const traces = [
        {
          x: data.map((d) => d.label),
          y: data.map((d) => d.count),
          type: "bar",
          marker: {
            color: "#8B19FF",
            line: { color: "#ffffff", width: 0.5 }
          },
          hovertemplate: "%{x}: %{y} episodes<extra></extra>"
        }
      ];

      const layout = {
        title: { text: title },
        paper_bgcolor: "transparent",
        plot_bgcolor: "transparent",
        xaxis: {
          title: { text: "" },
          categoryorder: "array",
          categoryarray: data.map((d) => d.label)
        },
        yaxis: {
          title: { text: "Episodes" },
          rangemode: "tozero"
        }
      };

      Plotly.newPlot(containerId, traces, layout, { responsive: true });
    };

    const writerCounts = buildCreditCounts("writer");
    const directorCounts = buildCreditCounts("director");

    renderCreditBarChart(
      "writer-appearances-chart",
      "Episodes by writer",
      "Writer",
      writerCounts
    );

    renderCreditBarChart(
      "director-appearances-chart",
      "Episodes by director",
      "Director",
      directorCounts
    );
  })();
</script>

For the regression model based on writers and directors, we simply pool all writers and directors into the model (and do backwards elimination as usual). The only control variable we keep is episode number to factor in survivorship bias. <span style="color:lightgrey">Also, there are a few duos who always collaborate on the same episodes. These are the writing duos Ashley Edward Miller & Zack Stentz, and Glen Whitman & Robert Chiapetta. In order for the regression to work, we need to drop one of each duo, but we interpret the effect of the remaining writer as the effect of the duo together.</span>

__My ratings as explained by writers and directors:__
- <span style="color:#8B19FF">__Monica Owusu-Breen__ is my favourite writer!</span> Episodes where she's a writer on has a whooping __+1.62__ higher rating on average. Wow!
- The duo __Ashley Edward Miller & Zack Stentz__ gets second place at __+1.34__!
-__ J. H. Wyman__ gets third place at __+0.80__! He was also a showrunner for Seasons 2 to 5.
- __Jeff Pinker__ gets fourth place at __+0.62__! He was also a showrunner for Seasons 1 to 4.
- __Josh Singer__ gets fifth place at __+0.58__!
- __J. R. Orci__ gets sixth place at __+0.54__! He was also a co-creator of the series.
- I don't have any directors that I liked more than the average, but instead I have directors that I really didn't prefer.
- __Frederick E. O. Toye__ is my least preferred director at __-0.93__.
- __Joe Chappelle__ is a close second at __-0.87__.
- __Charles Breeson__ is third at __-0.65__.
- <span style="color:#8B19FF">The writers and directors model explains 39% of my ratings.</span>

Since this model explains my ratings more than the last couple of models, it means <span style="color:#8B19FF">I care more about the writing and directing of an episode more than what's actually in it.</span> This doesn't surprise me at all. I know that for the most part I care more about how well a story is written and presented more than what it's actually about. It's nice to finally have the stats to back that up!


<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: my ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 6.844510 | 0.231583 | <0.000001 |
| __episode_number__ | __+0.008808__ | 0.003132 | __0.004924__ |
| <span style="color:darkgrey">writer_Akiva_Goldsman</span> | <span style="color:darkgrey">-0.403648</span> | 0.343698 | <span style="color:darkgrey">0.240224</span> |
| <span style="color:LimeGreen">__writer_Ashley_Edward_Miller__</span> | <span style="color:LimeGreen">__+1.343778__</span> | 0.317993 | <span style="color:LimeGreen">__0.000024__</span> |
| <span style="color:LimeGreen">__writer_J_H_Wyman__</span> | <span style="color:LimeGreen">__+0.801787__</span> | 0.311864 | <span style="color:LimeGreen">__0.010142__</span> |
| <span style="color:LimeGreen">writer_J_R_Orci</span> | <span style="color:LimeGreen">+0.543002</span> | 0.331633 | <span style="color:LimeGreen">0.101556</span> |
| <span style="color:LimeGreen">writer_Jeff_Pinkner</span> | <span style="color:LimeGreen">+0.622657</span> | 0.320159 | <span style="color:LimeGreen">0.051795</span> |
| <span style="color:LimeGreen">writer_Josh_Singer</span> | <span style="color:LimeGreen">+0.580044</span> | 0.337859 | <span style="color:LimeGreen">0.086011</span> |
| <span style="color:LimeGreen">__writer_Monica_Owusu-Breen__</span> | <span style="color:LimeGreen">__+1.616638__</span> | 0.547004 | <span style="color:LimeGreen">__0.003122__</span> |
| <span style="color:orangered">director_Charles_Beeson</span> | <span style="color:orangered">-0.650790</span> | 0.427869 | <span style="color:orangered">0.128259</span> |
| <span style="color:orangered">__director_Frederick_E_O_Toye__</span> | <span style="color:orangered">__-0.927864__</span> | 0.323702 | <span style="color:orangered">__0.004151__</span> |
| <span style="color:orangered">__director_Joe_Chappelle__</span> | <span style="color:orangered">__-0.873684__</span> | 0.352999 | <span style="color:orangered">__0.013322__</span> |

R<sup>2</sup> = 0.390360

</details>
<br>


__IMDb ratings as explained by writers and directors:__
- <span style="color:#8B19FF">The IMDb audience's favourite writer is the duo __Ashley Edward Miller & Zack Stentz__</span> at __+0.67__! They're actually the _only_ writers that had a significant effect on the IMDb rating.
- <span style="color:#8B19FF">The IMDb audience's favourite director is __Akiva Goldsman__</span> at __+0.58__!
- The IMDb audience's second favourite director is __David Straiton__ at __+0.44__.
- That's it. It seems like <span style="color:#8B19FF">the IMDb audience doesn't have strong opinions about writers and directors.</span>
- <span style="color:#8B19FF">The writers and directors model explains 29% of the IMDb ratings.</span>

<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: IMDb ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 7.789918 | 0.096548 | <0.000001 |
| __episode_number__ | __+0.005029__ | 0.001646 | __0.002941__ |
| <span style="color:darkgrey">writer_Alison_Schapker</span> | <span style="color:darkgrey">+0.170449</span> | 0.153767 | <span style="color:darkgrey">0.270541</span> |
| <span style="color:LimeGreen">__writer_Ashley_Edward_Miller__</span> | <span style="color:LimeGreen">__+0.671642__</span> | 0.223138 | <span style="color:LimeGreen">__0.003371__</span> |
| <span style="color:darkgrey">writer_J_H_Wyman</span> | <span style="color:darkgrey">+0.172960</span> | 0.132839 | <span style="color:darkgrey">0.196155</span> |
| <span style="color:darkgrey">writer_Jeff_Pinkner</span> | <span style="color:darkgrey">+0.168381</span> | 0.132205 | <span style="color:darkgrey">0.206002</span> |
| <span style="color:LimeGreen">__director_Akiva_Goldsman__</span> | <span style="color:LimeGreen">__+0.584772__</span> | 0.222759 | <span style="color:LimeGreen">__0.010143__</span> |
| <span style="color:ForestGreen">__director_David_Straiton__</span> | <span style="color:ForestGreen">__+0.440313__</span> | 0.220325 | <span style="color:ForestGreen">__0.048618__</span> |

R<sup>2</sup> = 0.294801

</details>
<br>

This is a _sharp_ fall from how much the episode attributes model explained the IMDb ratings (48%). This means <span style="color:#8B19FF">the general audience cares significant less about the writing and directing of an episode compared to what's actually in it.</span> So <span style="color:#8B19FF">compared to the general audience, I care significantly more about writing and directing.</span> There you have it: according to the stats, I'm more pretentious than the average viewer.

The other interesting thing is that for the first time, in both models, the episode number became a significant variable. This can't be survivorship bias, because it's significant for me (i.e. a survivor) too. On average, after every episode, my rating goes up by +0.009, while the IMDb rating goes up by +0.005. So this means the 100th episode gets a +0.9 boost for my rating and +0.5 boost for the IMDb rating. The reason for this is because we don't have Universe B (Seasons 3 and 4) and Observer-focus (mostly in Season 5) variables in this model, so <span style="color:#8B19FF">the episode number variable absorbed their impacts.</span>

One interesting question to ask is whether the writing matters more than directing? To answer this question, I ran two new regression models on each set of ratings: a writers-only model, and a directors-only model. Now, we can look at how much of the ratings are explained by each model:

|  | Writers-only | Directors-only |
| --- | --- | --- |
| __My ratings__ | 28% | 15% |
| __IMDb ratings__ | 22% | 11% |

We see that the writers-only model explains about twice as much as the directors-only model for mine and IMDb's ratings. So we even have a quantifiable figure: <span style="color:#8B19FF">the writing of a _Fringe_ episode matters about twice as much as the directing.</span> Whether this holds up more generally beyond _Fringe_ is speculation, but my gut feeling is that in general, writing probably matters more. At the very least, it's definitely true in the case of _Fringe_.


### The best explanation of the ratings

We've now conducted analysis on every variable I collected in my dataset. We've learnt a lot so far, but it's time to put everything together. <span style="color:#8B19FF">We want a single model that explains as much of the ratings as possible.</span> This will finally tell us what set of variables _really_ matter, with a larger set of control variables for (hopefully) more accuracy.

To do this, we include every variable that made it into all of our previous models, and let the backward elimination process prune us towards our final set of variables.

__My ratings as explained by the <span style="color:#8B19FF">best model</span>:__
- I <span style="color:limegreen">__love__</span> episodes written by Monica Owusu-Breen! __+1.40__.
- I <span style="color:limegreen">__love__</span> episodes with Newton! __+1.20__.
- I <span style="color:limegreen">__love__</span> out-of-timeline episodes! __+1.13__.
- I <span style="color:limegreen">__love__</span> episodes written by J. R. Orci! __+0.77__.
- I <span style="color:limegreen">__love__</span> episodes taking place in Universe B! __+0.69__.
- I <span style="color:limegreen">__love__</span> episodes with a focus on Observers! __+0.62__.
- I <span style="color:forestgreen">prefer</span> episodes written by J. H. Wyman. __+0.49__.
- I <span style="color:forestgreen">prefer</span> episodes with sympathetic antagonists. __+0.43__.
- I <span style="color:forestgreen">prefer</span> episodes with a focus on Olivia and Peter's relationship. __+0.29__.
- I <span style="color:orangered">don't prefer</span> case-of-the-week episodes. __-0.44__.
- I <span style="color:orangered">don't prefer</span> episodes directed by Joe Chappelle. __-0.46__.
- I <span style="color:orangered">__really dislike__</span> episodes directed by Frederick E. O. Toye. __-0.80__.
- <span style="color:#8B19FF">This model explains 57% of my ratings.</span>


<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: my ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 7.251781 | 0.250554 | <0.000001 |
| <span style="color:darkgrey">episode_number</span> | <span style="color:darkgrey">-0.001428</span> | 0.003262 | <span style="color:darkgrey">0.662611</span> |
| <span style="color:salmon">__case_of_the_week_episode__</span> | <span style="color:salmon">__-0.435312__</span> | 0.186775 | <span style="color:salmon">__0.022139__</span> |
| <span style="color:LimeGreen">__universe_b_episode__</span> | <span style="color:LimeGreen">__+0.691005__</span> | 0.233142 | <span style="color:LimeGreen">__0.003940__</span> |
| <span style="color:LimeGreen">__out_of_timeline_episode__</span> | <span style="color:LimeGreen">__+1.131493__</span> | 0.425558 | <span style="color:LimeGreen">__0.009368__</span> |
| <span style="color:ForestGreen">olivia_peter_relationship_focus</span> | <span style="color:ForestGreen">+0.290112</span> | 0.163165 | <span style="color:ForestGreen">0.078975</span>
| <span style="color:LimeGreen">__observer_focus__</span> | <span style="color:LimeGreen">__+0.621995__</span> | 0.246592 | <span style="color:LimeGreen">__0.013520__</span> |
| <span style="color:ForestGreen">__has_sympathetic_antagonist__</span> | <span style="color:ForestGreen">__+0.428843__</span> | 0.193051 | <span style="color:ForestGreen">__0.028982__</span> |
| <span style="color:darkgrey">has_nina</span> | <span style="color:darkgrey">-0.199947</span> | 0.162282 | <span style="color:darkgrey">0.221308</span> |
| <span style="color:LimeGreen">__has_newton__</span> | <span style="color:LimeGreen">__+1.198193__</span> | 0.344567 |<span style="color:LimeGreen">__0.000800__</span>  |
| <span style="color:ForestGreen">__writer_J_H_Wyman__</span> | <span style="color:ForestGreen">__+0.488250__</span> | 0.197754 | <span style="color:ForestGreen">__0.015552__</span> |
| <span style="color:LimeGreen">__writer_J_R_Orci__</span> | <span style="color:LimeGreen">__+0.774576__</span> | 0.293194 | <span style="color:LimeGreen">__0.009813__</span> |
| <span style="color:LimeGreen">__writer_Monica_Owusu-Breen__</span> | <span style="color:LimeGreen">__+1.404278__</span> | 0.331221 | <span style="color:LimeGreen">__0.000057__</span> |
| <span style="color:orangered">__director_Frederick_E_O_Toye__</span> | <span style="color:orangered">__-0.798961__</span> | 0.298913 | <span style="color:orangered">__0.009014__</span> |
| <span style="color:salmon">director_Joe_Chappelle</span> | <span style="color:salmon">-0.461087</span> | 0.239351 | <span style="color:salmon">0.057396</span> |

R<sup>2</sup> = 0.568096

</details>
<br>


__IMDb ratings as explained by the <span style="color:#8B19FF">best model</span>:__
- The IMDb audience <span style="color:limegreen">__loves__</span> out-of-timeline episodes! __+0.52__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes directed by Akiva Goldsman. __+0.49__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes with September. __+0.42__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes written by Ashley Edward Miller & Zack Stentz. __+0.37__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes directed by David Straiton. __+0.31__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes written by the duo Glen Whitman & Robert Chiapetta. __+0.25__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes with major character death. __+0.21__.
- The IMDb audience <span style="color:forestgreen">prefers</span> episodes with Walternate. __+0.19__.
- The IMDb audience <span style="color:orangered">doesn't prefer</span> case-of-the-week episodes. __-0.22__.
- <span style="color:#8B19FF">This model explains 61% of the IMDb ratings.</span>

<details markdown="1">
<summary><span style="color:lightgrey">Regression results table</span></summary>
Dependent variable: IMDb ratings.

| Variable | Coefficient | Standard error | p-value |
| --- | --- | --- | --- |
| intercept | 7.994040 | 0.104514 | <0.000001 |
| <span style="color:darkgrey">episode_number</span> | <span style="color:darkgrey">+0.001914</span> | 0.001420 | <span style="color:darkgrey">0.177861</span> |
| <span style="color:salmon">__case_of_the_week_episode__</span> | <span style="color:salmon">__-0.215964__</span> | 0.105527 | <span style="color:salmon">__0.040705__</span> |
| <span style="color:LimeGreen">out_of_timeline_episode</span> | <span style="color:LimeGreen">+0.521844</span> | 0.345838 | <span style="color:LimeGreen">0.131317</span> |
| <span style="color:darkgrey">walter_peter_relationship_focus</span> | <span style="color:darkgrey">+0.129855</span> | 0.105121 | <span style="color:darkgrey">0.216722</span> |
| <span style="color:ForestGreen">major_character_death_event</span> | <span style="color:ForestGreen">+0.212705</span> | 0.120509 | <span style="color:ForestGreen">0.077554</span> |
| <span style="color:darkgrey">has_sympathetic_antagonist</span> | <span style="color:darkgrey">-0.137103</span> | 0.109179 | <span style="color:darkgrey">0.209201</span> |
| <span style="color:darkgrey">has_monster</span> | <span style="color:darkgrey">-0.158865</span> | 0.125659 | <span style="color:darkgrey">0.206137</span> |
| <span style="color:ForestGreen">__has_walternate__</span> | <span style="color:ForestGreen">__+0.194244__</span> | 0.095959 | <span style="color:ForestGreen">__0.042946__</span> |
| <span style="color:ForestGreen">__has_september__</span> | <span style="color:ForestGreen">__+0.422619__</span> | 0.128619 | <span style="color:ForestGreen">__0.001017__</span> |
| <span style="color:darkgrey">has_bell</span> | <span style="color:darkgrey">0.278659</span> | +0.200648 | <span style="color:darkgrey">0.164896</span> |
| <span style="color:darkgrey">writer_Akiva_Goldsman</span> | <span style="color:darkgrey">-0.243274</span> | 0.245961 | <span style="color:darkgrey">0.322628</span> |
| <span style="color:darkgrey">writer_Alison_Schapker</span> | <span style="color:darkgrey">+0.126554</span> | 0.115554 | <span style="color:darkgrey">0.273432</span> |
| <span style="color:ForestGreen">writer_Ashley_Edward_Miller</span> | <span style="color:ForestGreen">+0.369940</span> | 0.196428 | <span style="color:ForestGreen">0.059655</span> |
| <span style="color:ForestGreen">writer_Glen_Whitman</span> | <span style="color:ForestGreen">+0.253998</span> | 0.147265 | <span style="color:ForestGreen">0.084569</span> |
| <span style="color:darkgrey">writer_J_H_Wyman</span> | <span style="color:darkgrey">+0.158333</span> | 0.138735 | <span style="color:darkgrey">0.253760</span> |
| <span style="color:ForestGreen">director_Akiva_Goldsman</span> | <span style="color:ForestGreen">+0.491759</span> | 0.329869 | <span style="color:ForestGreen">0.136022</span> |
| <span style="color:ForestGreen">director_David_Straiton</span> | <span style="color:ForestGreen">+0.307654</span> | 0.200085 | <span style="color:ForestGreen">0.124142</span> |

R<sup>2</sup> = 0.609297

</details>
<br>

And there we have it! Those models are the best explanations for my ratings and IMDb ratings with the variables available in the dataset I collected. These estimates should be taken as the final and most accurate estimates from this exercise, as these models are able to control for more confounders than the previous ones.

Interestingly, despite my love for seeing Walter and Peter's relationship, it has now disappeared in the most explanatory model compared to the episodes attributes model. Why is that? Simply, it gets significantly absorbed by the effects of the writers included, who have written about half of all episodes that have a major focus on their relationship. This makes sense; <span style="color:#8B19FF">since their relationship is the core of the show, it's inseparable from good writing.</span>

There are a couple of variables bordering on significance that are worth mentioning:
- There's weak evidence (bordering on significance) that IMDb ratings go up by +0.002 after every episode. <span style="color:#8B19FF">This is the best evidence of survivorship bias we have from this dataset.</span> I believe it. If we were to correct the IMDb ratings for survivorship bias, the season average ratings would be 8.00, 8.14, 8.20, 8.07 and 8.27. We see that even after the survivorship bias correction, Season 5 still edges out on top. The series average becomes 8.12 (down from 8.22). With this correction, the two most highly rated episodes are 'Peter' and 'White Tulip' respectively (whereas it used to be 'Peter' and 'An Enemy of Fate'), which <span style="color:#8B19FF">now aligns with my top two episodes!</span> This affirms the idea that we've meaningfully captured survivorship bias in our model, and also demonstrates that we shouldn't always automatically rule out variables that fall just outside of statistical significance.
- The only other borderline significant variable is William Bell for the IMDb ratings. The IMDb audience seems to <span style="color:forestgreen">prefer</span> episodes with Bell, at __+0.28__.

One interesting detail is that my total set of variables is able to explain more of the IMDb ratings than my ratings. I thought that maybe this was due to the fact that my scores are in 0.5 steps whereas IMDb scores at in 0.1 steps, but I checked and this wasn't the case. <span style="color:lightgrey">I checked by rounding the IMDb scores and then seeing whether the proportion explained went down significantly. It didn't.</span> This really does mean that <span style="color:#8B19FF">this dataset is better at explaining the general audience's ratings than mine.</span> But still, even being able to explain over 50% is already way more than what I had expected coming into this analysis.


#### The theoretically perfect _Fringe_ episode

Now that we have the best breakdowns possible for how my ratings and the IMDb audience ratings work, we can imagine what the theoretically perfect _Fringe_ episode looks like for each rating system.

__My ideal _Fringe_ episode:__
- is written by Monica Owusu-Breen. Maybe in collaboration with J. R. Orci and/or J. H. Wyman.
- has Newton.
- is an out-of-timeline episode.
- prominently features Universe B as a setting.
- has a focus on Observers.
- has a sympathetic antagonist.
- has a focus on Olivia and Peter's relationship.
- is focused on the wider plot not case-of-the-week.
- isn't directed by Frederick E. O. Toye nor Joe Chappelle.

The closest example I can think of is Season 3 Episode 22 'The Day We Died', except imagine it's somehow set in Universe B, they make Walternate more sympathetic, September is heavily involved and Newton plays a formidable opposition. To be honest, since I rated 'The Day We Died' 9.5 already, any one of those would probably push it to a 10/10.

__IMDb audience's ideal _Fringe_ episode:__
- is an out-of-timeline episode.
- is directed by Akiva Goldsman or David Straiton.
- has September and Walternate and Bell.
- is written by Ashley Edward Miller & Zack Stentz. Maybe in collaboration with Glen Whitman & Robbert Chiapetta.
- has a main character death.
- is focused on the wider plot not case-of-the-week.

Honestly, this is just Season 2 Episode 16 'Peter, except William Bell makes an appearance. 'Peter' is already IMDb's highest rated episode of the show.


### Learnings from this exercise

What did I learn from this analysis exercise? Well, a lot about myself.
- I'm pretentious. <span style="color:#8B19FF">I care more about writing and directing than the general audience.</span> I care about that more than the details of who or what's in story.
- I'm a softy. <span style="color:#8B19FF">Compared to others, I like romance, sympathetic wrongdoers and moral ambiguity.</span>

And that's all backed by the maths.

I've learnt a lot about _Fringe_. I never thought about the show as four separate arcs, until I saw the split in my ratings data. I learnt which episodes to tell new viewers to skip if I want to convert them into a fellow _Fringe_ fan. I learnt about the tastes of the general audience.

I learnt about how <span style="color:#8B19FF">a simple, classic regression methodology in statistics can be successfully applied to extract insights about a TV show.</span> Even without using any advanced techniques, the methodology was spitting truths from the data that I already knew deep down to be true. Regressions are underrated. And that's another truth I've always felt deep down that got validated from this exercise.

I really enjoyed this exercise, and I'd recommend it to anyone. At the end of the day, it's not the results that matters. <span style="color:#8B19FF">It's the exercise _itself_ that's valuable.</span> It doesn't really matter what the exercise is, be it scoring every episode of your favourite show, doing statistics on it, or writing a long retrospective. By undertaking _an_ exercise, <span style="color:#8B19FF">you're spending dedicated time _thinking_.</span> You arrive at new thoughts. New truths. New reasons to love something. New ideas to pursue in the future.

<br>
<div style="text-align: center; color: grey;">
<i>
"'Only those that risk going too far can possibly know how far they can go.' That's what Belly used to say."
<br>
- Walter Bishop (in 'The Box')
</i>
</div>
<br>

## Data

This dataset is useful for a few different reasons:
- You want to get an opinion on whether an episode you're thinking about skipping is worth watching.
- You want to see some dude's thoughts about every episode of _Fringe_.
- You're curious to see how episode attributes and character appearances map across all the episodes.
- You want to do your own data analysis.

Go for it.

[See the dataset here.](https://docs.google.com/spreadsheets/d/e/2PACX-1vTRaFD0c9bvCPCRwpayYfHm-CIMJaeXk4dBI3UttFVD1XMVxMujQSBIWGYIM4GXQac_-KEAErqqV3I6/pubhtml)
__Spoilers inside.__

<span style="color:lightgrey">While I'm here, I might as well mention that the dataset was handcrafted. No AI was used in its creation. AI wasn't used in the analysis either. I deeply value the mental exercise of this work. Therefore, attribute all mistakes to me.</span>

There is a fair amount of subjective judgement I had to make with some of the episode attribute variables. For example, earlier I explained that `olivia_peter_relationship_focus` is true if an episode has a "significant focus on or development for Olivia and Peter's relationship". What qualifies as "significant focus" or "development"? What does it mean for an episode to "prominently feature" Observers? Or sympathetic antagonists? Truth be told, all these themes are really just "I know it when I see it", and someone else with a different pairs of eyes might arrive at a (hopefully only slightly) different dataset.

If you see an opportunity for improvement, I fully encourage you to create your own dataset.

<span style="color:#8B19FF">It's fun!</span>
