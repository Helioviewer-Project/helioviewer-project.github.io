---
title: Making movies 10x faster
date: 2026-12-10T10:00:00-05:00
author: Daniel Garcia Briseno & Helioviewer Team
layout: post
permalink: /2026/12/10/fast-movies
categories:
  - General
  - Development
---

If you've made a movie on Helioviewer recently, you may have noticed that it
finished much faster than it used to.

Necdet Percinel ([@mudhoney](https://github.com/mudhoney)) redesigned how we
build movies. Before, when you requested a movie, frames were built one at a
time and then encoded into an MP4. Now they're built in parallel, so your movie
gets from request to finished video much faster.

## How fast is it?

![Average movie build time](/images/uploads/2026/average_movie_time.png){: style="max-width: 100%"}
*Monthly average movie build time. The update went live mid-November, so
November's average includes movies built both before and after the change.*

The update went live on November 16th, 2026. Before the update, building a movie
on demand took over 2.5 minutes on average. Since then, movies take an average of
just 14 seconds: an 11x speedup, and 91% less time spent waiting.

Give it a try by making a movie at [helioviewer.org](https://helioviewer.org)!
