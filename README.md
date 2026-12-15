# special-invitation 💌

A lightweight, interactive, and responsive multi-step invitation web app built with vanilla **HTML5**, **CSS3**, and **JavaScript**. Designed with full Right-to-Left (**RTL**) support for Persian (`fa`) typography, smooth CSS animations, and background audio playback.

## ✨ Features

- **Animated Envelope Intro:** A vibrating envelope landing screen that reveals the invitation and triggers background music upon click.
- **Playful Evasive "No" Button:** The decline button dynamically repositions itself within the viewport on click/tap, working seamlessly on both desktop and mobile screens.
- **Multi-Step Flow:** Smooth transitions across 5 stages — Envelope → Invitation → Confirmation → Activity Selection → Final Ticket.
- **Activity Picker:** Interactive grid allowing the recipient to choose from 6 date ideas (Horse Racing, Café/Restaurant, Walk, Cinema, Art Exhibition, Board Games).
- **Digital Ticket Generator:** Automatically generates a custom, styled ticket summarizing the selected activity so the recipient can take a screenshot.
- **Zero Dependencies:** Pure front-end code with no build tools or external frameworks required.

## 📁 Project Structure
```text
├── index.html                        # Main multi-step markup and audio element
├── style.css                         # RTL styling, Vazir font, animations, and ticket layout
├── script.js                         # Step navigation, ticket population, and button logic
├── justin_hurwitz_planetarium.mp3    # Background music track
└── README.md                         # Project documentation
