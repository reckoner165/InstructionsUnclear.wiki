This little contraption was born during my ongoing obsession with Nils Frahm and Boards of Canada, and an appreciation for their degraded tape sound. 
The goal is to get things sounding like [this](https://youtu.be/xLNeZogTsK8?t=210), or [this](https://youtu.be/dQEmaj9C6ko?t=41)

A well made tape have certain specific frequency and timbre characteristics. The most prominent of them being: 
- Tape hiss - a subtle background hiss - a colored noise of sorts
- A warmer sound - that is, boosted low frequencies and attenuated highs
- Low dynamic range - The quietest and loudest sounds are not that far apart from each other amplitude-wise (this is often done to avoid the quieter parts getting lost in noise)
- Saturation - A subtle distortion resulting from the tape heads pushing electric current beyond what can be handled
- Tape Degradation - Denaturing of music on the tape in a variety of different ways, often audible as changes in frequency

<div align="center">
<span style="display:inline-block;">
<img src="https://user-images.githubusercontent.com/10532399/70672155-56593300-1c4c-11ea-855d-1d23be2ec744.gif" height="300">
<a href="https://lossenderosstudio.com/glossary.php?index=t">(Source)</a>
</span>
</div>

<br><br><br>


Tape Degradation can be broadly classified into three specific artifacts:
- **Wow** - A slow pitch variation in sound. This can be caused by irregular tape motion during playback - which can be due to the tape getting dragged at one of the many rollers/spools that it passes through, and sometimes due to irregularities in the rotation of the capstan or the driving motor.
- **Flutter** - Flutter is pretty much the same as Wow, but at a significantly higher rate. It's audible as what would seem like tremors in the sound. This is more likely due to vibrations from the motor getting transferred on to the tape, or friction against one of the many surfaces that guide the tape across the head. This can also happen if the tape is sticky.
- **Filter/Frequency Drops** - The frequency characteristics of the sound can vary either due to the tape getting demagnetized, or damage tape heads with inconsistent frequency response. It often tends to sound like the irregular opening and closing of a low pass filter. Depending on the age of a machine, this can either be subtle or very prominent.

Each of these effects can also occur to varying degrees on different tracks recorded onto a tape - resulting in panning artifacts and sometimes, phasing.

Faking all of this is pretty straightforward using an Ableton Sampler and some saturation/compression.

## Modulation
<div align="center">
<img width="805" alt="Modulation on Ableton Sampler" src="https://user-images.githubusercontent.com/10532399/70672669-ed72ba80-1c4d-11ea-82b1-51d741b72af5.png">
</div><br><br>

- LFO1 in the modulation tab of Sampler is set to imitate flutter. This is setup by pitch-modulating the input at a high frequency. Depending on how intense you want the flutter to be, you can turn the Pitch % value. This can also be controlled during performance/automated to create more dynamics.
- LFO2 is used to simulate wow. Similar to flutter, it is set to pitch-modulate the incoming signal, but at a significantly lower frequency (~1Hz). At this frequency, detunes tend to be more prominent as they will affect harmonic content of your music - and hence, the Pitch % is best at a very low value, causing subtle modulations. Turning this up will create wild swings in pitch; suit yourself.
- LFO3 is used to control modulation in both filter and the stereo field. The frequency for this is also best left somewhere in the range of 1-3Hz with a very amount to which Filter Freq and Panorama are affected.

## Tape Hiss
<div align="center">
<img width="605" alt="Simulating Tape Hiss" src="https://user-images.githubusercontent.com/10532399/70673324-3166bf00-1c50-11ea-9710-1e8dcbc1f3b7.png">
</div><br><br>

Tape hiss can be added by using a white noise generator that follows the envelope of input signal. In a tape machine, the hiss really results from poor signal to noise ratio, which can be recreated by controlling the levels of white noise to sound signal. This is effect gets further accentuated at a future stage where the output is filtered and compressed.

## Compression, EQ and Saturation

The saturated tape sound with an uptick in the low end can be simulated using the Saturator effect along side some compression and 3-band EQ. 

<div align="center">
<img width="596" alt="Screen Shot 2019-12-11 at 8 10 33 PM" src="https://user-images.githubusercontent.com/10532399/70673931-5bb97c00-1c52-11ea-81d7-5dda17d52ee0.png">
</div>

Both Saturation and EQ can be done to taste. But it's best applying a high compression on the saturated sound to get some of the finer artifacts more audible as well as the degraded low-amplitude sounds deeper in the sample-mix.

This gives you a tape simulator all put together!
