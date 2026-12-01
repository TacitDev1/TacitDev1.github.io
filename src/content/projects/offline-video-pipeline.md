---
order: 7
listed: false
parent: marketing-engine
title: Offline video pipeline
tagline: 'Turns a short text script into a narrated product video, fully offline.'
summary: 'Turns a text script into a narrated 1080p product video, fully offline.'
when: '2026'
role: Designed the pipeline, directed the build with Claude Code and produced the videos
stack: [Node, Python, Headless Chrome, Kokoro TTS, ffmpeg]
metrics:
  - { value: '21', label: 'videos rendered in one 33-minute run' }
  - { value: '5', label: 'stages from spec to MP4' }
  - { value: '0', label: 'cloud API calls' }
  - { value: '1080p', label: 'at 30 frames per second' }
flowTitle: From spec to video
flow:
  - { step: Spec, note: 'One JSON file per video: scenes, narration and on-screen text' }
  - { step: Voice, note: 'Local text-to-speech, with a pronunciation check first' }
  - { step: Timing, note: 'Scenes are fitted to the narration and snapped to a beat grid' }
  - { step: Render, note: 'Headless Chrome draws the composition one frame at a time' }
  - { step: Mux, note: 'ffmpeg joins frames, voice and music into an MP4' }
  - { step: Queue, note: 'Runs the whole batch unattended' }
template: true
video: /media/offline-video-pipeline/sample.mp4
poster: /media/offline-video-pipeline/poster.webp
shots:
  - { src: /media/offline-video-pipeline/contact-sheet.webp, alt: 'Contact sheet of scenes from the sample video' }
repo: offline-video-pipeline
---

## What it does

- Each video is one JSON file: scenes, narration and on-screen text.
- Local text-to-speech reads the narration, after a pronunciation check.
- Scenes are timed to the narration and a music beat, then rendered frame by frame in headless Chrome.
- Rendered 21 videos in 33 minutes on one workstation, with no cloud services.
