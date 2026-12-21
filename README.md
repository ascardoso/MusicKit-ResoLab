# MusicKit ResoLab

Shape a sound with filters and hear it change as you drag. It starts as a voice singing a vowel, because that is how a voice works: a buzz from the throat, shaped by the resonances of the mouth.

**[Open it in your browser](https://ascardoso.github.io/MusicKit-ResoLab/)**. There is nothing to install. To use it offline, download the folder and double-click `index.html`. The other MusicKit programs are listed in [the MusicKit](https://github.com/ascardoso/MusicKit#try-it-in-your-browser).

- **Filters**: the z-plane, a map of what the filters do. Going round the circle from the right is going up in frequency. An ✕ (a pole) boosts the frequencies near it, and an ○ (a zero) cuts them. The nearer to the circle, the stronger and narrower the effect. At the centre they do nothing. The fainter copies below are the mirror images that every such filter has.
- **Spectrum**: the line is what the filters do at each frequency. The bars are the harmonics that come out.
- **In 3D**: the same map as a landscape. Drag it to turn it.
- **Source**: the sound before the filters. Mix a pulse and noise, and add vibrato and a slight random wander.
- **Filter settings**: the same six points as numbers.

The space bar plays and stops. Undo is ⌘Z.

## Things to try

1. Press **Play** and click the vowels one after another. Only the filters change.
2. Click **No filters** to hear the bare buzz, then **Undo**.
3. Click **boot**, then drag ✕ 2 up round the circle to about 2,300 Hz. That is most of the way to “beet”.
4. Set **Noise** to 100% to whisper.
5. Drag an ○ to the circle on top of a harmonic and hear it vanish.

The sound is made at 22,050 samples a second, as in the original, so nothing is higher than 11 kHz.

To draw a waveform and use it in a score, try [MusicKit WaveEdit](https://github.com/ascardoso/MusicKit-WaveEdit).

## Credits and licence

The idea comes from ResoLab, which Perry R. Cook wrote for the NeXT computer at Stanford's CCRMA in 1990. Daniel Culbert added the zeros. It is in the [MusicKit](https://github.com/leighsmith/MusicKit). This is a new program: it uses none of the original's code.

The vowels use the average formant frequencies of men's voices measured by G. E. Peterson and H. L. Barney in 1952.

[MIT licence](LICENSE).
