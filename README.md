# Live Music Looper

A loop-based live performance tool that lets you load samples, align beats, mix tracks, and manipulate tempo, pitch, and volume in real time from a keyboard-driven terminal UI. Audio is scheduled precisely and streamed with PortAudio via a circular buffer for low-latency output. The terminal UI is built directly with ncurses, and sample tempo and pitch manipulation goes through a small C++ wrapper around SoundTouch. The event scheduler works on musical ticks derived from BPM, and a thread-safe priority queue manages time-aligned commands.

## Demo

https://github.com/user-attachments/assets/b9c797e7-4da8-40dc-bcb1-746528b977a8

