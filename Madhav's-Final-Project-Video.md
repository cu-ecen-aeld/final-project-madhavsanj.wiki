# Overview

This page provide's an overview of Madhav Appanaboyina's contribution to the AESD Final Project: Embedded Linux Audio Playback Processor

# Video Outline
See <https://drive.google.com/file/d/1ZNfCJ2JIYTn9lr37PoKdMIN3XP38qvSA/view?usp=sharing>

The video demonstrates:
* Functionality of the shell script which acts as the user-side controller interface for the audio processor.
* How the audio engine reads/parses input audio streams
* How the DSP pipeline was set up for enabling pitch and tempo modulation
* How processed audio is played by writing audio chunks to the ALSA playback device

## Challenges
My most difficult challenge when implementing this project were:
* 
* SoundTouch is a native C++ library, and its C wrapper is incomplete/unreliable in our Buildroot setup. Missing functions like 16-bit processing APIs, for example, caused linking issues. This was resolved by writing and compiling the code as C++ file.

## Lessons Learned
The most important topics I learned from this project were:
* How multithreading which in this project involves creating separate threads for parsing the audio file and writing the processed audio chunks eliminates stuttering in audio playback 
* The importance of applying bounds checking to user inputs. Invalid commands like set pitch 0 break the functionality of the DSP engine and must be rejected to avoid unstable behaviour
* ...
