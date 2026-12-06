---
created: 2026-12-04
up:
  - "[[Spaces]]"
related:
  - "[[Talk Plan — Tips Trik Tembus CFP PyCon Internasional (Duo)]]"
in:
  - "[[Spaces/PyJo-10-Year-Anniversary]]"
tags:
  - pycon
  - pyjo
  - talk-context
  - speaking
  - cfp
---

# Talk Contexts — Ihsan

Source abstracts and event metadata for the talks referenced on the CFP board slide.
Kept separate from `talk-plan.md` so the board panels have a canonical reference for later tasks.

---

## PyCon APAC 2025 — Tracking Planes and Snapping Photos with Python Like a Pro (Sort of)

| Field | Value |
| --- | --- |
| Speaker | Muhammad Khoirul Ihsan |
| Event | PyCon APAC 2025 |
| Status | Presented |
| Deck row | `APAC 2025 · Ihsan` |
| Deck panel | `#board-apac25` |

### Abstract / proposal text

In this talk, we'll take a deep dive into a bit unusual project: building a Python-powered system to track planes in real-time and capture their photos using IoT devices like Raspberry Pi Zero and cameras and even Raspberry Pi's. Designed for airplane enthusiasts who don't wanna miss any airplane that's passing by, this session combines Python programming, aviation tracking APIs or even SDR, and simple IoT setups to create an engaging and practical project. By the end, you'll not only understand how to track planes and capture images but also learn how to apply these techniques to other fun projects.

Have you ever wondered why people photograph airplanes?

It's not just a hobby! It's a passion for many. Even I have that one friend who will wait for hours just to see airplanes or even just trains, in the hot sunny day. So, for this project, the goal is to create an automated system that not only tracks airplanes but also aligns a camera to capture their photos accurately.

In this fun yet interesting talk we will cover some key points:

### The Objectives of This Project

### Approaches to Tracking Planes

To track planes, there are two main methods:

1. **Aviation Tracking APIs** like OpenSky Network or ADS-B Exchange, which provide real-time flight data.
2. **Software-Defined Radio (SDR)** for enthusiasts who want a more hands-on approach to decoding plane signals from the air.

Each approach has its pros and cons, but both allow us to get the real-time coordinates and altitude of airplanes flying overhead.

### The Devices We Use

The main devices:

1. **Raspberry Pi** — for additional data processing if needed.
2. **Raspi camera** — a decent quality camera that fits this project.
3. **Other components** — servo motors to align the camera, creating a setup that can dynamically track and photograph planes, and SDR if we use it.

### The Calculations Behind the Scenes

Now, how does the camera know where to point?

We use mathematical calculations based on:

- The GPS coordinates of the plane and our camera's location.
- Altitude and azimuth angles derived from this data.

For example, the elevation angle helps us determine how high to tilt the camera, and the azimuth angle tells us the direction. These calculations allow the camera to stay aligned on the plane as it moves.

### The Future Potential of This Project

Imagine taking this project further:

- Integrating machine learning to detect and classify different airplane models.
- Building a cloud-based system for enthusiasts to share real-time photos and data.
- Enhancing the setup with night vision or thermal cameras for 24/7 operation.
- Monitoring airplanes through visual data, not just positional data or parameters — giving us more useful data for monitoring.

Beyond plane spotting, these techniques can inspire applications in wildlife photography, security, and event monitoring.

At the end of this talk, I would be happy to answer attendees' questions!

---

## PyCon Japan 2026 — On the movements of the Exoplanet

| Field | Value |
| --- | --- |
| Speaker | Muhammad Khoirul Ihsan |
| Event | PyCon Japan 2026 |
| Date | Fri, 21 Aug 2026 |
| Time | 15:30–16:00 |
| Room | Conference Office |
| Format | Talk |
| Level | Beginner |
| Language | EN |
| Category | Others |
| Deck row | `JP 2026 · Ihsan` |
| Deck panel | `#board-jp26` |

### Abstract

This talk shares my journey exploring exoplanet detection after joining the NASA Space Apps Challenge, where I learned how astronomical data can be analyzed with Python alongside researchers from BRIN.

We will explore transit photometry, a method used to detect exoplanets by observing small dips in a star's brightness when a planet passes in front of it. Participants will work with real datasets from the NASA Exoplanet Archive and MAST, using Python tools such as Lightkurve to analyze light curves and learn how to distinguish real transit signals from noise.

The session aims to make space-data analysis more approachable for developers and demonstrate how Python can be used to explore and identify potential exoplanet signals.

---

## NASA Space Apps 2025 → PyCon JP 2026 — from hackathon to talk

| Field | Value |
| --- | --- |
| Speaker | Muhammad Khoirul Ihsan |
| Event | NASA International Space Apps Challenge 2025, Jakarta |
| Challenge | Validate exoplanets using AI/ML |
| Mentors | Prof. Dr. Thomas Djamaluddin; Dr. Emanuel Sungging Mumpuni, Head of the Space Research Center (BRIN) |
| Result | Jakarta's Best Mission Concept & Global Nominee |
| Follow-up | Deepened into the PyCon JP 2026 talk *On the movements of the Exoplanet* (presented 21 Aug 2026) |
| Deck slides | 4–5 |
| Images | `images/spaceapps-2025-global-nominee.jpg`, `images/spaceapps-2025-brin-consultation.png`, `images/pycon-jp-2026-stage.jpg` |

### Narrative

- The hackathon was not a CFP deadline; it was a place to learn.
- The team asked for help and consulted BRIN researchers Thomas Djamaluddin and Emanuel Sungging Mumpuni.
- The challenge was validating exoplanets with AI/ML; the result was Jakarta's Best Mission Concept & Global Nominee.
- The learning was not left at the hackathon: the AI/ML challenge was deepened into transit photometry with Python (NASA Exoplanet Archive, MAST, Lightkurve).
- That deepened topic became the PyCon JP 2026 talk *On the movements of the Exoplanet*, presented on 21 August 2026.
- Slide 5 connects the BRIN consultation to the PyCon JP stage with a left-to-right arrow.

*Context and photos supplied by Ihsan, 2026-12-04.*
