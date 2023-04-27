Welcome to the wiki for Wavers, a Rust crate for reading and writing wav files.

# Table of Contents
1. [Introduction](#Introduction)
2. [Project Structure](#Project-Structure)
3. [Anatomy of a wav file](#Anatomy-of-a-wav-file)
4. [Using Wavers](#Using-Wavers)
    1. [Supported Formats and ``SampleTypes``](##Supported-Formats-and-the``SampleType``-enum)
    2. [WavFile](##WavFile)
    3. [Reading](##Reading)
    4. [Writing](##Writing)
5. [PyWavers](#PyWavers)

# Introduction
Wavers is a minimal wav file reader/writing written in Rust. It is minimal in the sense that it only cares about the essential chunks of a wave file when reading and writing, i.e. The ``RIFF``, ``WAVE``, ``fmt `` and ``data`` chunks. These are the only chunks read and written in the current version of Wavers. Wavers can read wav files with other chunks such as ``LIST``, but they get ignored and do not get written.

### Motivation
There were several motivating factors when deciding to write Wavers. Firstly, my PhD involves quite a bit of audio processing and I have been working almost exclusively with wav files using Python. Python is a fantastic language but I have always had issues with aspects such as baseline memory usage. Secondly, after being interested in learning a more low-level language and not being bothered with the likes of C/C++ (again), Rust caught my attention. Thirdly, I had to do a Speech and Audio processing module, which involved a project. Mixing all of these together led me to start this project and gave me a deadline and goals for an MVP of Wavers.

Rust also has a limited number of audio-processing libraries and even fewer specific to the wav format. Currently, the most popular wav reader/writer crate is [hound by ruuda](https://github.com/ruuda/hound). Hound is currently used as the **wav file reader/writer** for other Rust audio libraries such as [Rodio](https://github.com/RustAudio/rodio). The biggest **general-purpose audio-processing** library for Rust though is [CPAL](https://github.com/rustaudio/cpal). CPAL, the Cross-Platform Audio Library is a low-level library for audio input and output in pure Rust. Finally, there is also [Symphonia](https://github.com/pdeljanov/Symphonia), another general-purpose media encoder/decoder crate for Rust. Symphonia supports the reading and writing of wav files.

# Project Goals
The goals of the project are:
- Create a wav file reader/writer written in Rust.
    - It should support a variety of different wav formats, starting with PCM_16, PCM_32, Float_32 and Float_64.
    - It should support easy and efficient conversion between these formats.
- The library should maintain strong performance testing and benchmarking as a method of furthering the project in terms of performance.
    - Aspiration is to get close to the performance of [LibSndFile](https://github.com/libsndfile/libsndfile), an audio-processing library written in C. LibSndFile is the backend used for the [Soundfile](https://github.com/bastibe/python-soundfile) Python library.
- The library should be well-tested and testing should be a priority before pushing any feature/update/change to main.
- The library should provide an easy-to-use interface to the user.
- The library should be minimal in terms of dependencies.

# Project Structure
The full Wavers project is divided into two main crates, ``Wavers`` and ``PyWavers`` (provides interfacing with Python). ``Wavers`` is the primary crate, containing the core functionality of the project. The project currently has the following modules:

- ``wavers::wave`` => The core of the project. Contains the functionality for reading and writing wav files.
- ``wavers::sample`` => Contains functionality for representing the available formats and converting between their representations with respect to audio processing.
- ``wavers::iter`` (Coming soon) => Functionality relating to iterating over a wav file. Will provide functionality for iterating over a wav file in windows and overlapping windows. Should also serve as a mechanism for reducing memory usage, as the idea will be that you only ever load a window at a time. 
- ``wavers::signal`` (Coming soon) => A module providing audio signal processing functionality such as converting a multi-channel signal to a mono signal, resampling an audio signal, and padding an audio signal.

# Anatomy of a wav file
The wave file format is a widely supported format for storing digital audio. A wave file uses the Resource Interchange File Format (RIFF) file structure and hence data is organized in chunks as described below. Each chunk contains information about its type and size and can easily be skipped by software that does not understand the specific chunk type.

The chunk types supported and used by Wavers are described below. There are plans to expand the number of supported chunks as time goes on and the library matures.

#### RIFF  
Total Bytes = 8 + 4 for the Chunk name + the size of the rest of the file less 8 bytes for the Chunk ID and size.

| Byte Sequence Description | Length(Bytes) | Offset(Bytes) | Description |
|:---| :---: |:---: |:---|
| Chunk ID                  | 4             | 0      | The character string "RIFF"|
| Size| 4 | 4 | The size, in bytes of the chunk|
| RIFF type ID | 4 | 8 | The character string "WAVE"|
| Chunks | $x$ |  12 | The other chunks |

#### fmt 
Total bytes = 20 + 4 for the Chunk name
| Byte Sequence Description | Length(Bytes) | Offset(Bytes) | Description |
|:---| :---: |:---: |:---|
| Chunk ID                  | 4             | 0      | The character string "fmt " (note the space!)|
| Size| 4 | 4 | The size, in bytes of the chunk|
| Compression Code | 2 | 6 | Indicates the format of the wav file, e.g. PCM = 1 and IEEE Float = 3|
| Number of Channels | 2 |  8 | The number of channels in the wav file |
| Sampling Rate | 4 |  12 | The rate at which the audio is sampled |
| Byte Rate | 4 |  16 | Bytes per second |
| Block Align | 2 |  18 | Minimum atomic unit of data |
| Bits per Sample | 2 |  20 | The number of bits per sample, e.g. PCM_16 has 16 bits |

#### Data Chunk 
Total bytes = 4 for the chunk name + 4 for the size and then $x$ bytes for the data.
| Byte Sequence Description | Length(Bytes) | Offset(Bytes) | Description |
|:---| :---: |:---: |:---|
| Chunk ID                  | 4             | 0      | The character string "data" |
| size | 4 | 4 | The size of the data in bytes |
| data | $x$ | 8 | The encoded audio data |



# Using Wavers

## Supported Formats and the ``SampleType`` enum

## WavFile

## Reading

## Writing

# PyWavers - Wavers in Python