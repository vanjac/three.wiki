Audio is controlled by [[Scripts|Scripting]]. Audio streams are represented by ``threelib.sim.audio.AudioStream``. To play audio in a game, set `world.audioStream` to an AudioStream. To play multiple sounds at once, you can use an AudioMixer.

Here's an example of how to play a music loop from a [[game script|Scripting]]. It uses an AudioMixer to leave room for other sounds to play.

```
import wave

music = wave.open(str(getAudio("name of the file")), 'rb') # getAudio() finds files relative to the audio directory
properties = propertiesForWave(music) # includes the sample rate, number of channels, etc.

world.audioStream = AudioMixer(keepOpen=True, properties=properties)

musicStream = AudioDataStream(music.readframes(music.getnframes()), properties)
musicStream.play()
musicStream.setCompleteAction(musicStream.play) # loop when finished
world.audioStream.addStream(musicStream)
```