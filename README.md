# Otso: architecture map

An interactive map of Otso, my personal AI assistant, and Otso Markets, its portfolio analyst. Every part of
the system, every file and how they connect, each with a plain-English name and a one-line description.

**Open the map:** https://kekkonenalex.github.io/otso-map/

Start with **Start here** for a guided tour, or **Flows** to follow a message through the system.

## What Otso is

- One brain (Claude with a set of tools) that answers in Telegram, in a phone web app and by voice.
- A heartbeat: background checks that act on their own, within limits it has earned, on deadlines, email,
  the calendar, expenses and studies.
- Otso Markets: a second Telegram bot that tracks a real and a few paper portfolios, checks prices against
  the brokers and writes a weekly review.
- Python and SQLite on one small cloud server; about 74,000 lines across 325 files.

## About this copy

The source code is private. The names and descriptions here are written for the public: no personal details,
docstrings or function lists. The map was drawn with [Floorplan](https://github.com/haydenschmitty/floorplan),
a Claude Code plugin.
