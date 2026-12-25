---
layout: post
title: Use of voice 
header_image_alt: 
date: 2026-12-10
description: "Use voice for expressing"
tags: [embedded]
categories: [Field Notes]
toc:
  sidebar: left
---

I have started using voice more often to type thoughts and notes. My interest in voice tools goes back to 2017, when I began using text-to-speech apps to listen to blogs and posts in a robotic voice. Pocket had introduced this feature, and I loved it. It showed me that listening could be a useful way to take in information, even when the voice itself sounded mechanical.

There are limits to expressing ideas through speech or text. An idea in a post may be easier to understand with a picture or diagram, but those are difficult to describe in a linear stream of words. I also know the feeling of having an idea clearly pictured in my head and then struggling to articulate it. Speaking is not automatically easier, but practicing it regularly seems like a good way to get better. That is why I have been trying to use my voice more for capturing thoughts and notes.

I tried a few paid voice-dictation apps, but ran into paywalls and frustrating features. Some were also difficult to get working the way I wanted. Since tools like these rely heavily on models for voice activity detection (VAD) and automatic speech recognition (ASR), naturally (in 2026) I wanted to give a shot at building one myself with help from a coding agent.

I chose Rust because I enjoy using it to build systems software, and its performance makes it a good fit for an app where responsiveness matters. My aim is to make transcription feel immediate: show the words as I speak, then have usable text ready as soon as I stop. I also want the editing step to feel smooth, so dictation can fit naturally into writing rather than becoming another separate task.

The current version brings together a few components:

- Silero VAD to detect when speech is present.
- NVIDIA’s Parakeet ASR models to turn speech into text.
- A small language model (SLM) to help edit the transcription.

I would still like to improve how the app lets me review and edit the text once transcription is ready. Getting the words onto the screen is only part of the task; I also need a comfortable way to correct them and shape them into something I can use. The current experience has room to improve in this area, and that is one of the directions I want to work on next.

You can find the repo here https://github.com/piyja/voice-rs
