[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# BocekStudio

## Project Overview

BocekStudio is a Windows desktop application for preparing educational videos. It brings editing, enhancement, caption review and batch export into one workflow.

## Project Background

BocekStudio was created to simplify the video production workflow for KPSS Böcek, my educational content project on Instagram.

Preparing educational videos regularly involves repetitive tasks such as trimming, improving video quality, generating subtitles and exporting files in suitable formats.

I wanted to bring these tasks together in a single desktop application instead of relying on several separate tools.

BocekStudio combines video processing, optional GPU-assisted enhancement, automatic subtitle generation and batch processing. The project is an example of how I use technology and AI-assisted development tools to solve practical problems in my own workflow.

## Main Features

- Queue multiple clips, set trim ranges and preview a short segment or compare still frames.
- Use standard scaling or optional GPU-assisted enhancement through Real-ESRGAN.
- Generate draft subtitles with local Turkish speech recognition, review them and export SRT or ASS.
- Export processed videos as MP4 and run the queue in batches.

## Screenshots

Application screenshots from v2.1.1 using a synthetic test clip.

![Application queue with a synthetic clip](screenshots/studio.jpg)

[Side-by-side frame preview with a synthetic test pattern](screenshots/comparison.jpg)

## General Workflow

1. Add clips to the queue and choose the trim range, output format and enhancement settings.
2. Preview a frame or segment and review the generated captions where needed.
3. Process the queue and inspect the exported video and captions.

## Technology Stack

- C# and WinForms for the Windows desktop interface.
- JavaScript on Node.js for media processing coordination.
- FFmpeg and FFprobe for inspection, trimming, scaling, subtitle rendering and encoding.
- Real-ESRGAN with Vulkan for optional GPU-assisted enhancement. whisper.cpp for local speech recognition.

## High-Level Architecture

The WinForms interface manages the queue and review screens. A JavaScript processing layer coordinates media inspection, enhancement, captioning and export through the dedicated tools.

## My Contributions

My contributions include product direction, requirements, design decisions, acceptance testing and iterative feedback. Software implementation was assisted by OpenAI Codex.

## Project Status

This portfolio showcase includes documentation and synthetic demonstrations. The application source and installers are private.
