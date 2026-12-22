+++
date = '2026-12-22T10:00:00-06:00'
draft = false
title = 'Flocktronic: an Electric Sheep for Electronic Music'
description = 'A 24/7 radio where LLMs compose techno, trance and dubstep as genomes, Sonic Pi plays them live, and the chat votes on what survives and breeds.'
tags = ['flocktronic', 'sonic-pi', 'generative-music', 'llm', 'self-hosted']
ShowToc = true
TocOpen = true
+++

I've had Electric Sheep running on my screens for something like two decades. If you've never
seen it: it's a screensaver, but it's also one of the oldest crowdsourced art experiments on the
internet. Scott Draves started it in 1999. Every "sheep" is a short animation of a fractal flame,
and each one is defined by a small **genome**, a handful of numbers that fully describe it. Your
computer renders frames while it's idle, and you vote on the sheep you like with the arrow
keys. The server breeds the popular sheep, mixing two parents' genomes and mutating them a
little, and the bad ones die off. Over the years, the flock gets more and more beautiful, and
nobody designed any single sheep.

What always stuck with me is how little each person contributes, and how much comes out of it
anyway. One up-arrow while you get coffee. Multiply it by thousands of people and years, and
you get evolution steered by taste.

For a while now I've wanted to know what that loop sounds like when the sheep are songs. This
post is about the project I built to find out.

I'm not the first to ask. In 2012, [DarwinTunes](https://en.wikipedia.org/wiki/DarwinTunes), a
research project at Imperial College London,
[showed](https://pmc.ncbi.nlm.nih.gov/articles/PMC3409751/) that listeners alone can evolve
music: almost 7,000 people rated short loops over about 2,500 generations, and the loops turned
into music people liked. Quickly at first, then more slowly. What I wanted to add on top of that
idea is full tracks with an arrangement, models that know a bit about producing, and a radio you
can leave on all day.

## The idea

**Flocktronic** is a 24/7 radio stream of electronic music (techno, trance and dubstep for now)
where:

- every track is a **genome**: a compact JSON description of a song. Tempo, key, chord
  progression, the instruments, their rhythms and notes, the arrangement. Only the DNA is stored,
  never audio;
- LLMs write new genomes once a night, either from scratch or as "children" of two tracks the
  audience liked;
- [Sonic Pi](https://sonic-pi.net/) plays them live, mixing one into the next like a DJ would;
- the YouTube chat votes: `!up` for the whole track, or `!down bass` if it's just the bassline
  that's bad;
- liked tracks play more often and become parents, and disliked ones leave the rotation.

The name comes from Electric Sheep's flock. It started as "DJ Sonic Pi", but Sonic Pi is just the
engine. The point is the crowd.

The overlay on the stream shows what's playing, which part of the song you're in ("BUILD, drop
in 6 bars"), the live score, and who composed it: "composed by deepseek-v4.1-flash", or "bred by
the crowd · by kimi-k3.1-pro" when it's a child of tracks those models wrote. There's a model
leaderboard too. With enough votes, it's a blind taste test between LLMs, scored by people
dancing in their chairs.

## Why genomes, and not "AI writes code"

The obvious way to do this would be to ask an LLM to write Sonic Pi code and run it. I didn't,
for two reasons.

The first one is safety. Sonic Pi code is Ruby. Running whatever a model writes, after the
model has read a public chat, is remote code execution with extra steps. In this project,
**only my compiler produces Sonic Pi code**. The model writes JSON. The JSON has to validate
against a strict schema: closed lists of synths, samples, scales and effects, hard limits on
every number, no free text except the track name. Then the compiler turns it into code. Chat
text never reaches the LLM either. The nightly job sees counts of words from a closed music
vocabulary ("more acid", "bpm 140"), not what anyone typed.

The second reason is evolution. You can't meaningfully cross over two Ruby programs. You *can*
take the drums from one genome and the bassline from another, because both are described the
same way. The genome is what makes the Electric Sheep loop possible, and
it gets [a post of its own]({{< relref "dj-sonic-pi-genome" >}}).

## How it fits together

Everything runs in Docker on a single modest machine at home.

![Architecture: the brain container (conductor, population, votes, compiler, nightly job) sends compiled code to the stage container (Sonic Pi, JACK, ffmpeg), which streams video to MediaMTX and on to YouTube. Once a night, the brain asks LLMs on Ollama Cloud for new genomes and checks each one on a separate render container before publishing it. Votes come back from the YouTube chat.](architecture.svg)

- **stage** is the audio side. A headless Sonic Pi 3.2 server runs one master clock that
  ticks bar by bar. Every track is a set of loops that sync to that clock, so a new track always
  lands on the beat. JACK runs in realtime. ffmpeg captures the audio, draws a waveform and the
  text overlay, and encodes 720p at 10 fps. That's enough for a music stream, and cheap.
- **brain** is a Python service. It picks what plays next, compiles genomes, schedules them
  against the clock a few bars ahead, reads the chat, and keeps the library in SQLite.
- **render** is a second, isolated Sonic Pi that is never on air. Every new genome gets played
  there once and measured before it can join the library: loudness, true peak, silence, and
  whether there's actually a low end. If it fails, the measurements go back to the model for
  one fix. If it fails again, the genome is discarded.

As for cost: the first scheduled night generated and published 31 tracks for **$0.73** in
total. Most were written by `deepseek-v4.1-flash`, plus one "hero" track by `kimi-k3.1-pro`,
during off-peak hours when deepseek costs half.

## The evolution loop

![The evolution loop: during the day, a radio clock picks tracks from the library, they play mixed into each other, and the chat votes. Once a night, LLMs write children of liked tracks plus new immigrants, each is rendered and checked, and the ones that pass join the library. Tracks disliked by enough real voters leave the rotation.](evolution-loop.svg)

There are two speeds of evolution:

- **During the day**, between songs, votes breed small children in Python: a crossover takes
  each part (drums, bass, harmony, melody, texture) from one parent or the other, steered by
  the per-part votes, and a mutation nudges the tempo, a filter, a rhythm or, more rarely, the
  key or the synth. Without votes, there's no signal, so no children get bred.
- **Once a night**, the LLMs get the best-rated pairs as JSON, with their per-part ratings, and
  write a child that keeps what people liked. They also write **immigrants**: tracks with no
  parents, from briefs where the key, tempo and mood are randomized, so the library doesn't
  collapse into one sound. DarwinTunes saw progress slow down after its first few hundred
  generations, and fresh blood is my bet for keeping it moving.

This is where the LLM comes in: it does its best to work as a **producer**. The Python
breeding is blind. It swaps parts and nudges numbers without knowing anything about music. That's fine for
small steps, but it's how you end up with a bassline from one track fighting the chords of
another, or a mix where everything is loud at once. A model writing the child at least knows
the rules a person producing the track would follow:

- **arrangement**: phrases of 8 and 16 bars, an intro that leaves room for the DJ to mix in,
  a build that creates tension, a drop that pays it off, a breakdown to breathe;
- **harmony**: everything in key, a chord progression that fits the genre, a bassline and
  melody that follow the chords instead of clashing with them;
- **mix**: the kick and the bass each get their own space (the bass ducks out of the kick's
  way, the pads and leads get their low end filtered), and nothing is buried or too loud;
- **genre conventions**: four-on-the-floor kicks and rolling basslines for techno, long builds
  and supersaw leads for trance, half-time drums and heavy wobble basses for dubstep, each at
  its own tempo range.

Each genre has a short guide in the prompt describing these conventions, and the model gets
it along with the parents. It doesn't always get it right, so every track still goes through
automatic checks and the render. Let me be clear, though: knowing the rules isn't the same as
having the ear. A human producer who really knows these genres is far better at this than any
model. The LLMs are a stand-in that can work every night, for a cent or two a track, and their
work only gets better with people listening and voting.

### A radio, not a tournament

My first version kept a fixed population of 60 tracks, like Electric Sheep's flock, and
retired the worst-rated ones to make room. That's wrong for a radio. A radio has a huge
archive, and nobody wants to hear the same 60 songs forever. So now the library just grows,
and the selection works like a radio station's clock. Every pick first draws a slot:

| Slot | Share | What plays |
|---|---|---|
| Hits | 45% | tracks the crowd judged and liked |
| New | 30% | recent arrivals that still need votes |
| Catalog | 25% | everything else, the longest-unheard first |

A track only leaves the rotation when enough real people voted on it and more of them said
`!down` than `!up`.

I tested this offline with synthetic listeners. Each "persona" has a taste: one loves acid
basslines, one hates noisy pads, one wants it faster. I ran it over a library of 500 tracks
for 600 songs (about 40 hours of radio), against the obvious alternative: plain Thompson
sampling over the whole library, the classic way to balance trying new things against
playing what's proven.

![Simulation with a 500-track library over 600 songs: the crowd's taste of what played is about the same with the radio clock (0.56) and plain Thompson sampling (0.60), but the clock played its top track about 29 times against 15, and played about 250 distinct tracks against 375.](radio-clock.svg)

I expected the clock to win on taste, and it didn't. Both ended up playing music the crowd
liked about equally well. The difference is the *shape* of the radio. With plain Thompson, a
track with no votes gets a random score between 0 and 1, and with hundreds of them, one of
them often beats your proven favourite. So it explores more and your favourite comes back
half as often. The clock gives the hits a protected share, the way a radio has a rotation.
That's the trade-off I want for something people listen to for hours, but it is a
trade-off, and the shares are the first thing I'll tune once real votes come in.

## Music is for humans

Here's the part I care about most. On a good night, the models write a track that's in key,
reasonably arranged and decently mixed. What they can't do is feel it. Music is made for people, and whether a
track works comes down to one thing no model can measure: **does it move your body?**

That's the job no algorithm can do here, and it's why the crowd sits at the center of the loop.
The LLMs do their best in the studio, but **you are the ones who decide where the music goes**:

- **listen**: every minute someone spends on the stream is what this whole thing is for;
- **vote**: one `!up` or one `!down bass` in the chat is a real signal. It decides which tracks
  come back, which ones become parents, and which ones leave the rotation;
- **contribute** (in the future): tweak a genome whose hats are too busy or whose bass sits in
  the wrong octave, write your own track and send it in as an immigrant, or, if you produce
  techno, trance or dubstep, tell me what's wrong with my genre guides.

Just like Electric Sheep, no single person designs the music. It's the sum of many small
human choices, made over time, by people who were simply enjoying it.

## Where it is now

The stream runs 24/7 on my machine today. The YouTube channel is
[Flocktronic](https://www.youtube.com/channel/UCU1JcE7ODMrMzMKYfUKXD6A), and the public live goes up as soon as
YouTube enables streaming on it. The votes so far came from synthetic voters and from me, and
I'm curious and a bit nervous to see what a real crowd does to it.

The [next post]({{< relref "dj-sonic-pi-genome" >}}) walks through the genome format in detail: how a song fits in a few KB of JSON,
and how two of them make a child.
