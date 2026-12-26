+++
date = '2026-12-26T12:00:00-06:00'
draft = false
title = 'When the Radio Lost the Beat'
description = 'Four days into its live, Flocktronic started skipping beats. The songs were fine: finished tracks were still running, silently, because of messages that never arrived.'
tags = ['flocktronic', 'sonic-pi', 'generative-music', 'debugging']
ShowToc = true
TocOpen = true
+++

[Flocktronic]({{< relref "dj-sonic-pi-evolving-radio" >}}) is a 24/7 radio where every track is a
genome, Sonic Pi plays them live, and the chat votes on what survives. On its fourth day on air I
was listening when a track lost the beat for a moment, then found it again. First the drums, then
the clap. A while later, another track did the same.

My first suspect was the music. A model wrote those tracks, so maybe one had written something
strange. It hadn't. This is what was really going on, and how fixing it took my own stream off
the air.

## The songs were innocent

When two different tracks trip the same way, the thing to look at is what they share: the engine.

Sonic Pi's sound comes from a separate program, the SuperCollider server (`scsynth`). It has to
deliver a block of audio at a fixed pace, no matter what. If it's late, that block has a hole in
it. And when the hole lands on a kick, you don't hear "a glitch". You hear a drummer losing the
beat.

The engine was at about **90%** of the time it's allowed per block, and it was missing about ten
deadlines a minute. One track normally needs somewhere between 5% and 25%.

So what was it so busy with? I asked it to list everything it was running, and found the effects
of about **15 tracks that had already ended**. Reverbs, echoes, filters and compressors, all
still working hard on pure silence.

## Waiting for a message that never comes

In Sonic Pi, when a block of code with effects ends, the effects can't be switched off right
away. The last notes are still ringing. So it waits until every note has finished, and only then
frees the effects.

It knows a note has finished because `scsynth` sends it a message. That message travels over UDP,
which is fast and makes no promises: if the program at the other end is busy and its queue is
full, the message is simply dropped. Nobody gets told.

And Sonic Pi 3.2 waits for that message **with no time limit**. Lose one, and that track's
effects stay on until you restart.

For someone playing a set, or teaching a class, this may never matter. You stop, you start again,
and everything is clean. A radio never stops. Every leftover makes the engine a bit busier, and
after a few days there's no room left for the music.

## Making it happen on purpose

Waiting three days to test each idea wasn't an option, so I took an off-air copy of the engine
and pushed it hard: three chains of tracks at once, at 300 BPM, changing songs every few seconds.

In 20 minutes and 141 song changes, 2,766 of those messages were dropped, and about 30 tracks
were left running after their end.

My first fix was the obvious one: stop waiting after a minute. It wasn't enough. The leftovers
didn't go away, and a few minutes in, the engine went silent altogether. There was a second wait
with no limit, at the **start** of a track: Sonic Pi asks for a new group of effects and waits to
hear that it exists. Lose that answer, and no later track can begin.

What worked was fixing both ends:

- **lose fewer messages**: a thread that does nothing but empty the queue, into a bigger buffer;
- **survive the ones that still get lost**: give up waiting after a limit, and carry on.

The second part is only a few lines. This is the idea, simplified:

```ruby
begin
  all_notes_finished.get(60)     # it used to be .get, which waits for ever
rescue PromiseTimeoutError
  # no note here lasts a minute: the message was lost, so clean up anyway
end
```

| Same kind of stress test | Before | After |
|---|---|---|
| Song changes | 141 | 48 |
| Messages dropped | 2,766 | 39 |
| Tracks left running | about 30 | 0 |

I can't prove that this is exactly what happened on air. The test is far more brutal than the
radio, and by the time I knew what to count, I had already restarted the live engine. The
symptoms match, and the fix covers a lost message whatever the reason. Only a few quiet weeks
will settle it.

## A song for the maintenance break

Installing the fix meant restarting the engine, which means silence. So I added what every radio
has: something to play while the studio is closed.

The part that sends the stream to YouTube is separate from the engine. Now, when the engine goes
away, it switches to a recorded track with a "Back in a moment" screen, and it only returns when
the live has *sound* again, not just picture.

## And then I took the stream down myself

The switch worked, but coming back took about seven seconds, because the tool that relays the
stream (`ffmpeg`) first studies the signal for a while. I wanted it shorter, so I told it to look
for just one second.

My video sends a complete picture every two seconds. The first time, I got lucky. The second
time, that one-second look fell between two of them, and the relay went ahead without knowing the
size of the video. YouTube got a stream that made no sense and, eleven seconds later, **ended
the broadcast**. For good: a new one means a new link.

I had shaved a few seconds off a pause and paid with seven minutes off the air. With the setting
back to normal, I tried the switch again while watching as a listener. The screen changed, the
recorded track came in, then the live came back. No freeze, no reload.

## Where AI made the difference

I didn't do this alone. I worked through it with an AI assistant, Claude Code, and the biggest
difference was speed: from the first restart to the fix on air took about an hour and a half.

I'm not a Sonic Pi or SuperCollider expert. On my own, I'd probably have restarted the engine,
seen it work, and waited for it to break again. The assistant could, in one sitting:

- ask the audio engine what it was running, and spot the leftovers of tracks that had ended;
- read Sonic Pi's own source code and find the waits with no limit;
- write the stress test, run it off the air, and count what got lost;
- write each fix and put it through the same test again.

It wasn't magic, though. It announced it had found the cause before that was proven, and had to
take it back. Its first two fixes failed. The one-second shortcut that ended my broadcast was its
idea too, and it told me the live was fine when YouTube had already cut it. I was the one who
opened the page and saw it was gone.

So the speed didn't come from being right the first time. It came from being wrong quickly,
somewhere safe, with a test that could say so. And the two moments that mattered most, noticing
the beat was off and noticing the stream was down, came from a person paying attention.

## What I'm taking from this

- **A symptom in the music isn't always a problem in the music.** I heard a bad drummer. It was a
  tired engine.
- **Never wait for ever for a message that can get lost.** If you wait, decide what happens when
  it doesn't come.
- **"It runs for a day" says little about a week.** My 24-hour test before the launch was
  almost spotless.
- **Check again a few minutes later.** Right after the switch, everything looked fine.

No metric told me about any of this. I heard it. That's this whole project in a small way:
something that keeps perfect time by design still needed a person listening.

The stream is live at [youtube.com/@Flocktronic/live](https://www.youtube.com/@Flocktronic/live).
If you like what's playing, `!up`.
