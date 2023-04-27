Welcome to the wiki for Wavers, a Rust crate for reading and writing wav files.

# Table of Contents
1. [Introduction](#Introduction)
2. [Project Structure](#Project-Structure)
3. [Using Wavers](#Using-Wavers)
    1. [Supported Formats and ``SampleTypes``](##Supported-Formats-and-the``SampleType``-enum)
    2. [WavFile](##WavFile)
    3. [Reading](##Reading)
    4. [Writing](##Writing)
4. [PyWavers](#PyWavers)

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

# Using Wavers

## Supported Formats and the ``SampleType`` enum

## WavFile

## Reading

## Writing

# PyWavers - Wavers in Python