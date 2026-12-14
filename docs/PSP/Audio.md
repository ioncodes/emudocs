# Audio

The audio driver mixes 8 output channels into a single stereo stream that plays at 44100 Hz. Programs reserve a channel with a fixed buffer length and format and then hand it 1 buffer of PCM samples at a time through `sceAudio` (see [Library Functions](Libraries.md#sceaudio)).

## Sample Format

Every sample is a signed 16 bit value. A channel's format decides how many values make up 1 sample frame.

| Value  | Name                      | Sample frame                                    |
| ------ | ------------------------- | ----------------------------------------------- |
| `0x00` | `PSP_AUDIO_FORMAT_STEREO` | 2 values, left then right, 4 bytes per frame    |
| `0x10` | `PSP_AUDIO_FORMAT_MONO`   | 1 value played on both sides, 2 bytes per frame |

A channel's buffer length is counted in sample frames and must be a multiple of 64 between 64 and 65472, so a stereo buffer occupies `sample_count * 4` bytes and a mono buffer `sample_count * 2` bytes.

## Volume and Mixing

Each output call sets a left and a right volume between `0` and `0xFFFF`, where `0x8000` plays the samples unchanged. The mixer scales each sample by its side's volume, adds up the scaled samples of all channels and saturates the sum to the signed 16 bit range.

```rust
let scaled = (sample as i32 * volume as i32) >> 15;
let output = mixed_sum.clamp(i16::MIN as i32, i16::MAX as i32) as i16;
```

## Playing Buffers

A channel plays 1 buffer at a time and reads it from memory while playing, so a program must not overwrite a buffer until the channel has finished with it. A blocking output to an idle channel starts playback and returns at once. When the channel is still playing an earlier buffer, the calling thread enters WAIT until that buffer has finished and the new one has taken its place. Only 1 thread can wait on a channel. A blocking output from a 2nd thread while another thread is already waiting fails with `SCE_AUDIO_ERROR_OUTPUT_BUSY` (`0x80260002`).

Double buffering therefore keeps a channel playing without gaps. The program fills 1 buffer while the other plays and the blocking output of the filled buffer paces the thread to the playback rate.

## Simple Audio Output

Besides the 8 channels, the audio driver offers 1 simple audio output voice through `sceAudioOutput2Reserve` and `sceAudioOutput2OutputBlocking` (see [Library Functions](Libraries.md#sceaudiooutput2reserve)). It plays only 44100 Hz stereo buffers of signed 16 bit samples, and the hardware mixes it with the other output channels after applying its volume. Its buffer length is fixed at reservation and lies between 17 and 4111 sample frames instead of following the 64 frame granularity of the channels.

The driver reads the buffers by DMA, so they must lie in main memory rather than eDRAM or the scratchpad. Each buffer should start on a 64 byte boundary and hold a multiple of 16 sample frames so its length is a multiple of 64 bytes.

A blocking output registers its buffer with the driver and plays it after the buffers registered before it. When the driver cannot take the buffer yet, the calling thread enters WAIT until it can. The call returns once the buffer is registered, before it has played, so a program must not overwrite that buffer right away and double buffers its output just like on the channels. A thread that mixes the audio and outputs it in a loop is paced to the playback rate by this wait.
