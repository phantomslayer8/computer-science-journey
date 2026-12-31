# Chapter 25 — The Graphical Revolution

## 1. From Text to a Graphical Interface

Early computers mainly communicated through text. The Xerox Alto, developed at Xerox PARC, introduced a different way to interact with a computer:

- A high-resolution raster display showed information in two dimensions.
- A mouse moved a pointer around the screen.
- Multiple programs could appear in separate windows.
- Buttons, menus, and icons gave users visible objects to interact with.

These ideas formed the beginnings of the **graphical user interface (GUI)**. Apple later brought many of these ideas to personal computers through the Lisa and Macintosh.

## 2. Graphical Operating Systems and APIs

A graphical operating system needs more than basic text output. It provides APIs that applications use to draw lines, rectangles, ellipses, and text in different fonts and styles.

The same graphics APIs can be used for both the screen and printer. This makes **WYSIWYG** possible: *What You See Is What You Get*.

A GUI also provides standard controls such as buttons and menus. Applications can reuse these components instead of building every interface element from scratch.

The chapter describes early PC graphical environments including GEM, VisiOn, and Microsoft Windows. It also explains that similar-looking systems can have very different APIs.

## 3. Object-Oriented Programming

Xerox PARC developed Smalltalk, which helped establish **object-oriented programming (OOP)**.

In traditional programming, code and data are treated separately. In OOP, an object combines data with the code that operates on that data.

Objects communicate by sending and receiving messages. A screen button, for example, can contain information about its position, size, and displayed label, along with code that responds when it is activated.

C++ extended the C language with object-oriented features. The chapter also introduces integrated development environments (IDEs), which bring programming tools together, and visual programming, where interface elements can be assembled interactively.

## 4. Text Formats and Graphics

Plain text files are easy to search and exchange, but they cannot directly preserve rich formatting such as fonts, sizes, and paragraph layout.

- **RTF (Rich Text Format):** stores formatting instructions alongside text using special characters.
- **PostScript:** a programming language used to describe text and graphics, especially for printing.

Computer graphics are divided into two main types:

| Type | How it represents an image | Common use |
|---|---|---|
| Vector graphics | Drawing instructions for lines, curves, and filled shapes | CAD and diagrams |
| Raster graphics / bitmap | A grid of pixels, each represented by bits | Photographs and detailed images |

A bitmap has a width and height measured in pixels, and a color depth that specifies how many bits represent each pixel.

## 5. Capturing and Compressing Images

A **charge-coupled device (CCD)** converts incoming light into electrical charges. Scanners, video capture devices, and digital cameras use CCDs to capture images for computers.

The chapter introduces image formats such as BMP, Macintosh Paint, and PICT. Because bitmap images can be large, compression is useful.

- **Run-length encoding (RLE):** represents repeated values as a value and a count.
- **LZW:** finds and encodes repeated patterns, not only consecutive identical pixels. GIF uses this method.
- **Lossless compression:** the original data can be reconstructed exactly.
- **Lossy compression:** some information is discarded to reduce file size. JPEG is a well-known example.

**Optical character recognition (OCR)** analyzes a bitmap of text and attempts to convert the shapes into character codes. It is not always perfectly accurate.

## 6. Digitizing Sound

Sound is a continuous vibration. To store it digitally, an **analog-to-digital converter (ADC)** measures an electrical signal and represents its level as a binary number.

With **pulse code modulation (PCM)**, the signal is sampled at regular intervals. Each sample is stored as a digital value. During playback, a **digital-to-analog converter (DAC)** turns the values back into an electrical signal.

Important ideas:

- **Sampling rate:** how many samples are taken each second.
- **Bits per sample:** how precisely each sample's level is represented.
- **Dynamic range:** the difference between the loudest and softest levels that can be represented.

The chapter gives CD audio as an example: 44,100 samples per second and 16 bits per sample, with separate data for the two stereo channels.

Digital recordings can be copied without the gradual quality loss associated with copying analog recordings.

## 7. MIDI, Speech, and Movies

**MIDI (Musical Instrument Digital Interface)** sends short messages describing musical events, such as which instrument or note to play. A MIDI file stores these messages and their timing. It is usually much smaller than a recording of the actual sound, but playback depends on the synthesizer.

A computer can also produce speech by joining recorded fragments or by converting text into speech sounds. Voice recognition attempts the reverse process: converting spoken sound into text. Understanding the meaning of speech is a more difficult problem.

Digital movies consist of a sequence of still images called **frames**, usually accompanied by sound. Storing every frame as a full bitmap would require enormous amounts of data. **MPEG** compression reduces this by taking advantage of information shared between successive frames.

## 8. The Internet and the World Wide Web

The chapter connects multimedia computing to communication between computers.

- A **modem** converts digital bits into signals that can travel through telephone lines and converts received signals back into bits.
- A **BBS** allowed users to connect to another computer and exchange files or messages.
- **TCP/IP** is a collection of protocols that lets computers exchange data in packets.
- The **World Wide Web** uses **HTTP** to transfer web resources.
- **HTML** describes the structure and formatting of web pages and can reference images and other resources.

HTML is a markup format, not a general-purpose programming language. A browser reads it and displays the page.

The chapter also distinguishes server-side programs, such as CGI scripts, from client-side JavaScript that a browser interprets.

## 9. Java and Platform Independence

A program built for one computer system may not run directly on another because systems can use different processors and operating-system APIs.

Java addresses this by compiling programs into **Java bytecode**, which is designed for the Java Virtual Machine (JVM). A system running Java emulates the JVM and executes the bytecode, allowing the same compiled program to work across different platforms that provide a compatible JVM.

## 10. Optical Fiber

The chapter ends by returning to the movement of information. Optical fibers guide light through thin strands of glass or polymer. Because they can carry information at very high rates, light can serve as an efficient medium for communication.

The book connects this idea back to its opening example: just as dots and dashes carried messages through flashes of light, optical signals can carry digital information over long distances.

---

## Key Takeaways

- A GUI turns the screen into an interactive, two-dimensional workspace using windows, icons, menus, and a pointer.
- Operating systems provide graphics and interface APIs so applications can share common behavior.
- OOP combines data and the code that operates on it into objects.
- Vector graphics describe shapes; raster graphics store pixel values.
- Image and video compression reduce the amount of data needed for storage and transmission.
- ADCs, PCM, and DACs make digital sound recording and playback possible.
- MIDI stores musical instructions rather than a recording of the sound itself.
- TCP/IP, HTTP, and HTML are important parts of the systems used to communicate and present information on the Web.
- Java bytecode and the JVM help programs run across different platforms.
- Optical fiber carries information as pulses of light.

## Important Terms

GUI, API, WYSIWYG, OOP, Smalltalk, C++, IDE, RTF, PostScript, vector graphics, raster graphics, bitmap, CCD, RLE, LZW, GIF, JPEG, OCR, PCM, ADC, DAC, sampling rate, dynamic range, MIDI, MPEG, modem, BBS, TCP/IP, HTTP, HTML, CGI, JavaScript, Java bytecode, JVM, optical fiber.
