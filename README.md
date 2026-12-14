[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# BocekStudio

While creating educational videos for a Turkish exam preparation project on Instagram, I used several different tools for video trimming, quality enhancement and subtitle generation.

I wanted to bring these tasks together in one application and simplify my video preparation workflow. BocekStudio is a Windows desktop application created for this purpose. It supports video editing, quality enhancement, automatic subtitle generation and batch processing.

![BocekStudio queue with a synthetic test clip](screenshots/studio.jpg)

*Screenshot from v2.1.1 with a synthetic test clip. [Side-by-side frame comparison](screenshots/comparison.jpg)*

## How it works

1. Add clips to the queue and choose the trim range, output format and enhancement settings.
2. Preview a frame or a short segment, check the generated subtitles and adjust them if needed.
3. Process the queue and check the exported videos and subtitle files.

## Features

- Queue several clips, set trim ranges and compare frames side by side.
- Standard scaling, or optional GPU-assisted enhancement with Real-ESRGAN.
- Draft subtitles from local Turkish speech recognition, reviewed before export to SRT or ASS.
- Export processed videos as MP4 and process the whole queue in one run.

## Technologies

**C# · WinForms · JavaScript (Node.js) · FFmpeg / FFprobe · Real-ESRGAN · whisper.cpp**

The WinForms interface manages the queue and review screens. A JavaScript layer coordinates media inspection, enhancement, captioning and export through these tools.

## My contribution and project status

I defined the project requirements and design decisions, used AI-assisted development tools during implementation, and tested and improved the application. In this project I worked on the product requirements, design decisions, testing and iterative development; implementation was assisted by OpenAI Codex.

This repository is a public showcase only. The application source code and installers are private, so there is nothing to download here.
