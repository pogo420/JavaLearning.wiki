## Introduction
* A java program will communicate with data sources.
* Java Provided us API for such activity and its called IO streams.
* Data Sources are data consumer / data generator.
* Streams are continuous flow of data.
* Streams are not bi-directional ether we read or write on a stream.
* We have separate streams for input/output.
* We can read/write once item as a time.
* Item can be a byte or character based on stream type. 

## Stream Types:
* Based on element type there are two types of stream.
   * Character Streams: Each element is a character, or 16 bits. All class ending with Reader or Writer are character streams.
   * Byte Streams: Each element is a byte, or 8 bits. All classes ending with Streams are byte streams.
* Character streams are often "wrappers" for byte streams.
   * `FileReader` uses `FileInputStream`.
   * `FileWriter` uses `FileOutputStream`.
* Two general-purpose byte-to-character "bridge" streams: `InputStreamReader` and `OutputStreamWriter`.
* Buffered streams are used avoid one element per instant read/write. We store elements in a temporary memory. Read or write when buffer is full.
