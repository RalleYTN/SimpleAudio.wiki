Recording audio from input devices is done with the `Recorder` class.
You can create a new `Recorder` with an empty constructor or you give a `FileFormat` and `AudioFormat` to the constructor.
You can start and stop the recorder with the `start` and `stop` methods.

The following example records five seconds of audio and writes it into the file `recorded.wav`.

Example:
```java
try(FileOutputStream output = new FileOutputStream("recorded.wav")) {

	Recorder recorder = new Recorder();
	recorder.start(output);
	
	Thread.sleep(5000);
	
	recorder.stop();

} catch(AudioException | InterruptedException exception) {
	
	exception.printStackTrace();
}
```