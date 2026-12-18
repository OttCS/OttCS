# What if Audiophiles cared about Nightcore?
This is a funny thought I had that sent me down a crazy rabbit-hole of digital audio specification, manual hex editing, and more. Here, I'm just documenting the final product, without too much of the trials and tribulations.

## What is Nightcore?
Great question! If you don't know, this entire read is going to seem extremely weird and pointless, but let's give it a rundown anyway. Nightcore is a genre of music edits that is primarily focused on speeding up (and raising the pitch) of another song. <a href="https://en.wikipedia.org/wiki/Nightcore">This Wikipedia article</a> goes through the history of the genre, which is interesting even as somebody who grew up with this. In summary: music is sped up which increases the pitch. Both the speed increase and pitch shift are desired.

## So what's the problem here? 
**There isn't a problem here!** Nightcore is made for fun, to be listened to for fun. Audiophiles as a concept generally tend to hyperfixate on technical aspects of hardware and software, to the point at which the music that's being listened to is no longer the point. But this spawned an interesting idea - what if someone cared so deeply about audio purity, about appreciating as much detail as possible, while fully rejecting the artist's musical vision? And thus, the <strong>Nightcore Audiophile</strong> was born!

Our goal here should be targeting the cleanest transformation of the original song to an existing nightcore version. For this, we'll be using the eternal banger, <a href="https://youtu.be/JMLpKnEsTP4">Bad Boy by
            Cascada</a>. This has a very popular Nightcore version, which can be listened to and enjoyed <a
            href="https://youtu.be/cmlCuzn_mqI">here</a>!

## A Clean Source
This step isn't too crazy: get ahold of the best quality version of the song as possible. I have an official CD quality version of the song, so we've got this in the bag. This file records samples at 16 bit (65,535 distinct intensities) at <a href="https://en.wikipedia.org/wiki/44,100_Hz">44.1kHz</a> (44,100 samples per second, referred to from here on out as a sampling rate). Below is a spectrogram of the source file, which goes up to 22.05kHz:

<img src="badboy.avif">

## Speeding it up/Shifting the pitch
If you've ever used a record player, you'll know that making the record spin faster raises the speed and pitch at the same time. The easiest way to ensure this is done without losing any information is taking the audio file and manually adjusting the sample rate in it. My file is in the WAVE format, and so the sample rate (44100) is stored in the header:
<img src="header.avif">
I just had to edit the value to be 25% faster to match the version on Youtube, for a sample rate of 55125:
<img src="55125.avif">

...and presto! The song is now sped up and pitch shifted, without losing ANY data! We've made an actually <strong>lossless</strong> transformation! Here's the spectrogram for it:

<img src="truth.avif">
<code>~55.1kHz WAV</code>

As you can see, it looks IDENTICAL to the original, except the frequency axis is now scaled past 26kHz, and the time axis has been shortened by about 40 seconds. Now we just sit back and enjoy the beautiful...

## Hey, why is it clicking and jittering when I play it?
Unfortunately, arbitrary samplerates (like the one we just made) aren't often handled right by software, and we have to perform another step: a <strong>resampling</strong> to make the file easily playable. After a lot of research, I stumbled upon <a href="https://en.wikipedia.org/wiki/SoX">Sound eXchange</a>, which is widely shortened to SoX. This is a FASCINATING piece of software, which is inspired by <a
            href="https://ldesoras.fr/doc/articles/resampler-en.pdf">Laurent De Soras' paper 'The Quest For The Perfect
            Resampler'</a>. With <a href="https://codeberg.org/sox_ng/sox_ng2">the latest update</a>, the internal processing has been EVEN FURTHER improved, and support for more audio formats has been added.

The command I'm using looks like this:
<code>$ sox_ng2 --cpu-reference -G src.wav -C 10 out.ogg rate -z -L 48000</code>

- <code>--cpu-reference</code> has the internal processing run using double-double precision
- <code>-G</code> provides a guard, meaning that in the event that resampling produces an amplitude above the noise limit, it adds headroom to avoid clipping
- <code>-C 10</code> indicates max complexity, which targets a ~500kbps bitrate
- <code>rate -z -L 4800</code> indicates the resample to 48kHz using linear phase at 96bit precision

I'm keeping the sped-up version in WAV format for listening via SoX's <code>play</code> command locally, but for creating a version to share, I've had sox create an absurdly high quality Vorbis version (8.6MiB), which you can see the spectrogram for below:

<img src="hyper.avif">
<code>Sox-Generated 48kHz, 470kbps OGG Vorbis</code>
<audio src="/nightcore/HYPER-Nightcore-BadBoy.ogg" controls>Your browser doesn't support the audio tag...</audio>

As you can see, Vorbis has some loss, but at a bitrate this high it's generally constrained to above 20kHz. This codec still preserves detail well above the audible band, which doesn't add much to the listening experience.

## A Fair Comparison
For a fair comparison to the YouTube version, I made a version that matches the maximum/native specs of said platform. Below is the highest precision and quality resampling possible in SoX, stored in a 124kb/s Opus file (2.3 MiB):

<code>$ sox_ng2 --cpu-reference -G src.wav -C 124 out.opus rate -z -L 48000</code>

...where `-C 124` limits the bitrate to 124kbps

<img src="perfect.avif">
<code>SoX-generated 48kHz, 124kbps Opus</code>
<audio src="/nightcore/PERFECT - Nightcore - Bad Boy.opus" controls>Your browser doesn't support the audio tag...</audio>

With this version, detail is fully retained across the full 20Hz to 20kHz band, where the Opus format cuts off explicitly at 20kHz. Despite ALL of the gains from this process, the only fair comparison that can be made is one where it is limited to YouTube's specs. Below is the source rip of the Youtube version (2.3 MiB), as well as its spectrogram.

<img src="youtube.avif">
<code>Youtube-sourced, 124kbps Opus</code>
    <audio src="/nightcore/YOUTUBE - Nightcore - Bad Boy.opus" controls>Your browser doesn't support the audio
        tag...</audio>

The youtube version has a VERY distinct cutoff at 16kHz, which can be heard by the lack of sparkle and transience. (I suspect this is due to MP3 being used at some point during that version's production chain, as the cutoff looks VERY characteristic of the format.) Also, in a couple places I can pick out that the vocals aren't as smooth as the next-to-pure version I made. Just little things.
## Conclusion: It could be worth it...?
The spectrograms demonstrate the same thing you can probably hear in the examples. The next-to pure version has more detail, but mostly in the high end above 16kHz. The main use case of this approach would be for personal, offline listening, where everybody can do their own ABX tests to see at what rates they can detect missing detail. However, the next-to-pure Opus version constrained to YouTube's specs is audibly improved from the original, meaning that if one were to upload Nightcore in the modern era, a higher quality could be achieved within the limits of the platform.