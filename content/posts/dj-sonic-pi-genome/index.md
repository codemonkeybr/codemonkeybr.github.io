+++
date = '2026-12-22T10:30:00-06:00'
lastmod = '2026-12-24T10:00:00-06:00'
draft = false
title = "Inside a Track's DNA: the Flocktronic Genome"
description = 'How a song becomes a few KB of JSON that LLMs can write, crowds can breed, and a compiler turns into live Sonic Pi code. And how you might write your own one day.'
tags = ['flocktronic', 'sonic-pi', 'generative-music', 'llm']
ShowToc = true
TocOpen = true
+++

In the [previous post]({{< relref "dj-sonic-pi-evolving-radio" >}}) I introduced Flocktronic, a
24/7 radio where every track is a genome, LLMs write new ones every night, and the chat's votes
decide what survives and breeds. Like Electric Sheep, but for techno, trance and dubstep.

This post is about the genome itself: what's in it, why it looks the way it does, how it
becomes sound, and how two of them make a child. If you'd like to contribute a track one day,
this is the format you'd write.

*Updated on December 24: the genome now has ties, triplets, per-section variants and
per-bar effects. See [Loosening the grid](#loosening-the-grid).*

## Design goals

The genome has four jobs, and most of its design comes from them:

1. **A model must be able to write it.** Small, regular, no ambiguity, and validation errors
   that read like instructions.
2. **It must be impossible to make it run arbitrary code.** Every field is a closed list or a
   bounded number. The only free text is the track name, and even that can't contain control
   characters, because it ends up in a comment in the generated code.
3. **Two genomes must be combinable.** Same shape, same roles, so a child can take the drums
   from one parent and the bassline from the other.
4. **The same genome must always sound the same,** from whatever point the radio starts it.

## Anatomy

![The four parts of a genome: meta (id, name, origin, parents, author model, seed), globals (genre, bpm, key, swing, chord progression, master bus), tracks (role, synth or sample, rhythm, notes, mix settings, effects) and sections (the arrangement: which tracks play, for how many bars, with which sweeps).](anatomy.svg)

Here's a trimmed piece of a real one, "Night Shift", one of the reference techno tracks I tuned
and approved by ear:

```json
{
  "schema_version": 2,
  "meta": { "id": "ref-techno-001", "name": "Night Shift", "origin": "human" },
  "globals": {
    "genre": "techno", "bpm": 126, "root": "a", "scale": "minor", "swing": 0.06,
    "progression": [
      { "degree": 0, "bars": 4 }, { "degree": 5, "bars": 2 }, { "degree": 6, "bars": 2 }
    ],
    "master": { "compress": 0.5, "reverb_mix": 0.12, "reverb_room": 0.5 }
  },
  "tracks": [
    { "name": "kick", "role": "drums",
      "source": { "kind": "sample", "name": "bd_haus" },
      "rhythm": { "kind": "grid", "pattern": "x... x... x... x..." },
      "fill": "x... x... x... ....", "amp": 1.5 },
    { "name": "bass", "role": "bass",
      "source": { "kind": "synth", "name": "tb303" },
      "rhythm": { "kind": "grid", "pattern": ".xxx .xxx .xxx .xxx" },
      "notes": { "degrees": [0, 0, 7], "octave": 1, "relative_to": "chord" },
      "amp": 0.5, "res": 0.25, "pump": 0.5 }
  ],
  "sections": [
    { "name": "intro", "bars": 16, "tracks": ["kick", "hats", "perc"] },
    { "name": "build", "bars": 8, "tracks": ["kick", "hats", "bass", "stab", "riser"],
      "sweeps": [ { "track": "stab", "param": "cutoff", "start": 60, "end": 110 } ] }
  ]
}
```

The whole thing, with 10 tracks and 8 sections, is about 6 KB.

### Tracks, roles and rhythm

Every track has a **role**: `drums`, `bass`, `harmony`, `melody` or `texture`. Roles drive
three things: how the chat votes (`!down bass`), how crossover mixes two parents, and how
transitions swap one song for the next.

A track's sound **source** is either a Sonic Pi synth (`tb303`, `prophet`, `supersaw`...) or a
built-in sample (`bd_haus`, `drum_cymbal_closed`...), from a list I checked against Sonic
Pi 3.2.2.

The **rhythm** is a grid of 16, 32 or 64 steps (one, two or four bars of 16ths; triplet
grids came later, see below), or a Euclidean rhythm (`pulses` spread evenly
over 16 steps, with a rotation). This is the drum part of "Night Shift", plus the bass:

![One bar of Night Shift on a 16-step grid: kick on the four beats, clap on 5 and 13, closed hats on every step, open hats on the off-beats, a Euclidean perc with 5 pulses, and a rolling tb303 bass that rests on each beat to leave room for the kick.](step-grid.svg)

The spaces in `"x... x... x... x..."` are allowed and stripped. They're there for the models.
LLMs are surprisingly bad at counting sixteen characters, but they count groups of four just
fine. Rendering the prompt's example in groups of four fixed most of the "pattern is 15 steps
long" errors.

A **fill** pattern replaces the rhythm on the last bar of each section, which is where a DJ
would expect the drums to do something.

### Notes follow the chords

Notes are **scale degrees**, not note names, and they're usually `relative_to: "chord"`. The
bass above plays degrees `[0, 0, 7]` *of the current chord*. As the progression moves through
i → VI → VII, the bassline follows the harmony without the genome spelling out a single note.
That's what makes crossover work musically: a melody from one parent still fits over the
other parent's chords, because it's written relative to them.

### Sections are the arrangement

Sections say which tracks play, for how many bars, and which parameters **sweep** across the
section, like a filter opening during a build. Here's the full arrangement of "Night Shift":

![The arrangement of Night Shift over 128 bars: intro with drums only, groove adds bass and clap, build adds the stab and a riser with rising filter sweeps, a 32-bar drop with everything but the pad and riser, a breakdown down to pad, hook and perc, a second build, a second drop with the pad, and an outro back to drums and bass.](arrangement.svg)

I keep the arrangement per section instead of per bar on purpose. The compiled code stays small,
and models reason about "intro, build, drop" much better than about bar 73.

## Loosening the grid

I only saw how rigid version 2 was when I tried to write one of my own Sonic Pi dubstep
tracks as a genome. Four things in it simply didn't fit:

- **Every note of a track had the same length.** One envelope per track, so a bassline that
  holds the root for two beats and then plays two short notes was impossible.
- **A track had one rhythm for the whole song.** The second drop could only differ from the
  first by adding tracks, and there's a cap of 10.
- **Effects were fixed.** The classic dubstep wobble that changes speed every bar (half a
  beat, half a beat, a quarter, an eighth) couldn't be written.
- **Everything was on 16ths.** No triplets.

Those are exactly the details that make a track sound played instead of programmed. So the
format grew four optional fields. A genome that uses none of them compiles to exactly the same
code as before. I checked every genome in the library byte by byte, so nothing already on
air changed its sound.

### Ties

A `-` in a grid holds the previous hit one more step. One string now sets both the rhythm and
the note lengths:

```json
"rhythm": { "kind": "grid", "pattern": "x------- x--- x---" },
"notes": { "degrees": [0, 2, 1], "octave": 1 }
```

That's a two-beat note and two one-beat notes. Only `x` counts as a hit, so the "riff must
match the hits" rule from the lint still works unchanged.

### Triplets

A grid can set `"steps": 12` (triplet 8ths) or `"steps": 24` (triplet 16ths) per bar,
written in groups of three, like `"x.x x.x x.x xxx"`. Triplet hats over a straight kick give
that rolling, swung feel dubstep and halftime love.

### Variants

A track can carry up to three alternative rhythms, riffs or fills, and each section picks
one:

```json
{ "name": "bass", "role": "bass",
  "rhythm": { "kind": "grid", "pattern": "x... ..x. x... ...." },
  "notes": { "degrees": [0, 0, 7], "octave": 1, "relative_to": "chord" },
  "variants": [
    { "rhythm": { "kind": "grid", "pattern": "x.x. ..x. x.xx ..x." },
      "notes": { "degrees": [0, 7, 0, 0, 5, 3, 0], "octave": 1, "relative_to": "chord" } }
  ] }
```

```json
{ "name": "drop2", "bars": 16, "tracks": ["kick", "snare", "bass", "wobble"],
  "variants": { "bass": 1 } }
```

So the second drop gets a busier bassline without spending a new track. When two genomes
breed, the child's sections keep the variant choice of the parent they came from, just like
their sweeps.

### Per-bar effects

An effect can list up to four values for a parameter, and they cycle bar by bar:

```json
"fx": [ { "name": "wobble", "params": { "cutoff_max": 100 },
          "per_bar": { "phase": [0.5, 0.5, 0.25, 0.125] } } ]
```

This one took an experiment before it went in. Sonic Pi 3.2 can't change the rate of a
wobble that's already running, so the compiler rebuilds that effect inside the loop, once
per bar. I played it for about an hour on an off-air instance to check that it didn't fall behind
the clock, cut notes at the bar line, or use more memory than a fixed wobble. It didn't.

Did it help? I ran a blind test: four briefs, each written once with the old instructions and
once with the new ones, loudness-matched and shuffled into A and B. I liked all four tracks
written with the new fields, and two of the four without. Since December 24 the nightly
tracks are written with them.

## From genome to sound

A compiler turns the genome into Sonic Pi code. It's the **only** thing in the system that
writes code. A model never does, and neither does the chat.

On the stage there's one master clock, a loop that fires a `:bar` cue with the bar number and
the tempo. Each track becomes a `live_loop` that waits for that cue, works out where it is in
the song, and schedules that bar's steps. A trimmed piece of the kick:

```ruby
live_loop :p1_kick do
  b, bpm = sync(:bar)          # wait for the master clock
  use_bpm bpm
  p = b - 0                    # position in the song, from the bar it started on
  q = p % 128
  # ...which section is this, is the kick on in it, is this the fill bar...
  use_random_seed 2601 + p     # same bar → same "randomness", every time
  16.times do |s|
    next if hits[s] == 0
    time_warp tw[s] do         # schedule the step inside the bar (with swing)
      sample :bd_haus, rate: 1, amp: g * 1.5, pan: 0
    end
  end
end
```

The details that matter:

- **Everything is a function of the bar position.** Random choices (humanize, density) are
  seeded from it. So the radio can start a song at its drop, resume it after a restart, or
  replay a bar, and it sounds identical.
- **Loop names carry an instance number.** Two plays of the same genome, or the two songs in
  a transition, never collide.
- **Size is checked.** Sonic Pi silently drops any code message over 16 KB, with no error.
  The compiler refuses to produce one, and the format is compact by design. "Night Shift"
  compiles to about 10 KB.

### Transitions, role by role

When the radio moves to the next track, it doesn't crossfade the whole mix. It swaps **one
role at a time**: texture, then harmony, melody, bass, and drums last. Pads and leads
crossfade. Bass and drums swap hard on the bar line, because two kicks or two basslines at
once is mud. Then the outgoing song's loops are redefined to stop. Its effects are freed, and
the clock keeps going.

## What the schema can't catch

A genome can be perfectly valid and still sound terrible. A second layer, the **lint**, checks
the musical mistakes models kept making:

- a riff with 7 notes over a rhythm with 8 hits per cycle "drifts" against the bar;
- reverb on a kick or a bass;
- the summed volume of all tracks clipping the master;
- a techno track with no kick, or no drop;
- too many effects. Each `with_fx` blocks Sonic Pi 3.2 for ~0.2 s while it's set up, so every
  genome gets a budget of 16 effect nodes;
- **copying the prompt's example.** Without this check, every model just cloned the reference
  track with new names. The lint now compares section layout, sweeps and tracks against the
  examples in the prompt.

Lint and validation errors go back to the model as plain sentences, and it gets up to three
repairs.

The lesson that cost me the most time: the first version of the format *always* sent an
envelope (sustain 0, release 0.25) and a filter cutoff of 110 to every sound. That chopped
every sample to about 120 ms and muffled everything above 4 kHz, and it's a big part of why
version 1 sounded like something nobody would ever dance to. In version 2,
envelope and cutoff are optional, and unset means Sonic Pi's defaults.

After the lint, the nightly job plays every new genome on a separate, off-air Sonic Pi and
measures it. Loudness must be between −28 and −12 LUFS, true peak at most −0.5 dBFS, no more
than 3 seconds of silence, and the low end can't be more than 10 dB below the loudest band.
Failing tracks get one more try with the measurements, then they're discarded.

## How two genomes make a child

![Crossover by role: parent A's drums were voted up, parent B's bass and melody were voted up, so the child takes drums from A, bass and melody from B, and the rest by weighted coin flips. Key, tempo and arrangement come from one parent.](crossover.svg)

Daytime breeding happens in Python, between songs, and only when there are new votes:

- **Crossover** picks two liked parents of the same genre. The child takes key, tempo and
  arrangement from one of them, then inherits each *role* from whichever parent the chat
  liked more for that role (weighted, not winner-takes-all). The sections are remapped so that
  each inherited track still enters and leaves where it did in its own parent.
- **Mutation** makes one small change: tempo ±1-3 BPM, a volume, a filter, flipping one grid
  step (never a downbeat), rotating a Euclidean rhythm, moving one note of a riff, lengthening or
  shortening a tied note, switching which variant a section plays, an effect parameter
  (halving or doubling a wobble's rate, say), swing. Sometimes (15%) it's a bigger one: moving the key to a neighbour on the
  circle of fifths, changing a chord, swapping a synth, or moving a part an octave.

Every child must pass exactly the same schema and lint as an LLM's genome, or it's retried.

The nightly LLM children work differently. The model gets both parents as JSON, together
with their per-part ratings and the genre guide, and does its best to write a new track that
keeps what people liked. That's where the bigger jumps come from. They're not always good
ones, which is exactly why the crowd gets the last word.

### Keeping the library varied

After a few nights the library had developed habits. A third of the tracks used the same
chord progression (i–VI–III–VII), and titles kept circling the same words: 17 had "Bloom"
in them, 13 "Cathedral", 10 "Glass". The models weren't being lazy. My own instructions
called that progression a strong choice, and they listened.

Now the instructions have no favourite. Each brand-new track's brief names a progression,
drawn so that the ones the library uses least come up most. Every brief also lists the
library's most overused title words to avoid, and a new track whose title already exists
is dropped.

## Writing your own, one day

The genome was designed so that a person can write one too. It's a few KB of JSON, every field
has a name a musician would recognise, and the same validation and lint that check the models'
work would check yours, with errors in plain sentences. A hand-written track would join the
library as an **immigrant**: it plays in the "new releases" slot, the chat judges it like
everything else, and if people like it, it starts having children.

That's the part I'm most looking forward to. The models do their best, but a person who
really produces techno, trance or dubstep hears things in a track that no model does. When
contributions open, these are the places where human ears would make the biggest difference:

- **tweaking genomes**: hats that are too busy, a bass in the wrong octave, a build that
  doesn't build. Often it's a few characters of JSON;
- **genre knowledge**: I wrote the per-genre guides the models learn from, and I listen to a
  lot more techno than I produce;
- **better references** for each genre, the tracks the models study before writing;
- **new genres**: each one needs a tempo range, a guide, a reference track and a few lint
  rules;
- **sound design**: synth and effect settings that sound great inside the schema's limits.

If you're the kind of person who reads a JSON file and hears a bassline, I'd love to have you
in the loop. Until then, the best way to help is the simplest one: listen, and vote.
