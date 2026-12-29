---
title: "DIYsect XR: One Body, Three Devices, One Truth"
date: "2026-11-09"
author: Saurav Rijal
summary: "A shared human dissection for a whole classroom: a professor in mixed reality, a student cutting in VR, and classmates on their phones, all looking at one body the host keeps honest. Built by a team of four in three days at the Immersion Studio Hackathon at Texas State, where it placed second."
tags:
  - xr
  - unity
  - networking
  - multiplayer
  - education
  - state-machines
featured: true
coverImage: "/projects/diysect/opened.jpg"
visuals:
  - type: pipeline
    kind: "Architecture"
    after: "One body the host keeps honest"
    title: "Who decides what, in a DIYsect room"
    caption: "The professor's headset is the host. Every other device asks; the host checks the request against a rule and writes the answer into replicated state."
    stages:
      - name: "Ask"
        tag: "ServerRpc"
        desc: "A device sends an intent: grab this organ, cut at this point, pin a question here, I need help, my quiz answer is the liver."
      - name: "Check"
        tag: "pure rule table"
        desc: "The host runs the intent through a plain C# rule (IncisionRule, SocketRule, GrabRequest). No Unity, no network, just state plus event gives result."
      - name: "Write once"
        tag: "NetworkVariable / NetworkList"
        desc: "Only the host writes shared state. Late joiners receive the current state, not a replay of everything that happened."
      - name: "Show"
        tag: "presenters, own camera"
        desc: "Each device renders the same body from its own camera: passthrough on a real table, a VR lecture hall, or an orbit view on a phone."
  - type: tabs
    after: "Inside the professor's headset"
    title: "What the professor can see without taking the headset off"
    tabs:
      - label: "Help me"
        points:
          - "The student presses one button; a coral beacon appears over the body and the professor's controller buzzes."
          - "When the professor takes over, the beacon turns mint so both sides know help has arrived."
      - label: "Shared gaze"
        points:
          - "Each device casts a ray from the other person's replicated head pose, 15 times a second."
          - "A dot appears only after 1.5 seconds of steady looking and fades in 0.3 seconds, so glances do not create noise."
      - label: "Student view"
        points:
          - "A window shows what the student sees. Nothing is streamed: a second camera renders locally at the student's replicated head pose."
          - "It is capped between 1 and 15 renders a second to protect the Quest's frame rate."
      - label: "Quiz heatmap"
        points:
          - "Phones tap organs, headsets point and pull the trigger. The host tallies answers per round."
          - "Organs glow by how many people chose them, so the professor sees the class's confusion on the body itself."
pull:
  after: "Why a dissection needs more than one camera"
  text: "In a real dissection only the few people closest to the table can see. Everyone else watches backs."
---

# DIYsect XR: One Body, Three Devices, One Truth

DIYsect is a collaborative human dissection built for a classroom rather than for one person in a headset. A professor wears a Meta Quest 3 in mixed reality, with the body lying on a real table in the room. A student wears a second Quest 3 in VR and does the cutting with a scalpel and forceps. The rest of the class joins from their phones, orbits the same body, taps organs to identify them, pins questions, draws on the body and answers quizzes.

It was built by a team of four over three days at the **Immersion Studio Hackathon at Texas State (November 6 to 9, 2026)**, and it placed **second, winning $750**.

```stat
2nd | Immersion Studio Hackathon, Texas State
3 | kinds of device sharing one body
3 | days to build
296 | EditMode tests passing
```

## Why a dissection needs more than one camera

Anatomy labs have a seating problem. In a real dissection only the few people closest to the table can see. Everyone else watches backs. And once a teacher puts on a headset, the problem flips: the teacher can see the body perfectly and cannot see the class at all, so they cannot tell who is lost, what anyone is looking at, or whether the student holding the scalpel is about to cut in the wrong place.

DIYsect gives everyone their own camera on **one shared body**, and puts the class's signals back inside the professor's headset.

![One shared body, three kinds of device: the professor in mixed reality, the student in VR, classmates on a phone or laptop](/projects/diysect/roles.jpg)
*The three roles. All three render the same body, each from its own viewpoint.*

## From a web prototype to Unity

The first version was a web prototype: a Node server, three.js and WebSockets, with a shared 3D frog that a Quest browser and phones could join from a QR code. It proved the shared-room idea, but browser XR on the Quest could not give the hand interaction, the mixed-reality passthrough on a real table, or the frame budget a dissection needs.

So the project was rebuilt as a native **Unity 6** app on a **human** body, starting from Unity's Mixed Reality Multiplayer Tabletop template. The anatomy comes from Z-Anatomy (open, CC BY-SA), cut into separate organs with Blender scripts and loaded with glTFast. The lecture hall was reduced from 1.21 million triangles to about 246,000 so the whole scene stays under a 750,000-triangle budget on the headset.

## One body the host keeps honest

When three kinds of device share one object, the hard question is not rendering. It is **who is allowed to change what**. If two people grab the liver at the same moment, or a phone and a headset disagree about whether a cut happened, the shared body falls apart.

DIYsect is host-authoritative. The professor's headset runs the server, and every other device only *asks*. The host checks each request against a rule, writes the result into replicated state, and every device draws that state from its own camera. Devices connect through Unity's Lobby and Relay services with a six-letter room code, and Vivox carries voice.

Poses are stored relative to the body, not the room. That is what lets the professor's body sit on a real table in passthrough while the student's sits in a virtual lecture hall and a phone shows it floating on a dark background.

## How the dissection works

### Grabbing an organ

Only one person can hold an organ at a time. A grab is a request to the host, tracked by a small state machine (Idle, Requested, Granted, Abandoned). If someone lets go before the host answers, the late approval is handed straight back, so an organ is never left frozen in the air, held by nobody. The same mechanism serves the organs, the scalpel, the professor's depth handle and the classmates' drawing tool.

![Left: the grab state machine. Right: host-run release physics with four outcomes and one broadcast](/projects/diysect/grab-physics.jpg)
*From the team's architecture deck: the grab state machine and the release physics.*

### Dropping an organ

Physics engines on three devices would disagree about where a dropped organ lands, so only the host simulates it. A rule picks one of four outcomes: **Accepted** (dropped into its own place, it snaps home), **Rejected** (wrong place, sent back), **Returned** (released over the open body, eased home) or **None** (released away from the body, it falls and rests on the table). The host announces the result once, so every device shows the same landing.

### Making the cut

The blade is a point in 3D and the skin is a curved surface, so the incision rule accepts a blade point only inside a band between the straight midline and the curved skin, and the host checks every point. The dissection moves in order: skin, then the rectus muscle, then the omentum, then organs.

![The midline incision drawn on the skin before the body is opened](/projects/diysect/incision.jpg)

![The opened body: skin flaps folded back, rectus muscle, ribs and intestines](/projects/diysect/opened.jpg)

While the student steers the blade, the professor can take over cutting depth with a handle. The ring around the scalpel changes to "Depth: Professor" so both people know who is in control.

![The scalpel depth ring while the professor guides the cut](/projects/diysect/depth.jpg)

## Inside the professor's headset

Four features give the professor a view of the class without taking the headset off.

The student-view window does not stream video between headsets. The professor's headset renders a **second camera locally** at the student's replicated head pose, so it shows the student's view without the bandwidth or latency of streaming, and its render rate is capped so the professor's own frame rate is protected.

![The professor's student-view window answering a classmate's pinned question, with an Answered button](/projects/diysect/student-view.jpg)

On the phones, a classmate can tap an organ to lift it with a name label on every device, press and hold to pin a question, or draw on the body with a finger. Pins cluster, so five questions on the liver show as one "5".

![Question pins clustered on the liver, with single and answered pins nearby](/projects/diysect/pins.jpg)

## Built to hold up in a live demo

- **Rooms.** Creating, joining and leaving go through one queue that runs them one at a time and rolls back cleanly on failure, so quick join-and-leave never leaves a half-joined room.
- **Practice mode.** If a student has no room after 14 seconds, the headset starts a local host so the dissection still works alone.
- **Comfort.** A fixed 1.6 m eye height whether you are tall, short or sitting, wide grab zones, visible rays, a hover tint with a small haptic tick, and a quit menu that confirms first.
- **Builds.** One menu command produces three role apps: professor, student and classmate.

## One pattern for every feature

Every feature follows the same pattern: an **enum** for its phases, a **pure rule table** (state plus event gives the next state), **one writer** on the host, and a **change event** the visuals listen to. Because the rules are plain C#, they are tested in Unity's EditMode without a headset. The final run passed **296 of 296 EditMode tests and 128 of 129 PlayMode tests**.

## Stack

Unity 6 (URP), C#, OpenXR, XR Interaction Toolkit, AR Foundation, Netcode for GameObjects, Unity Lobby, Relay and Authentication, Vivox voice, Meta Quest 3, Android phones, Z-Anatomy models processed in Blender with Python, glTFast.

Code: [github.com/Imersive-studio/DIYsect-XR](https://github.com/Imersive-studio/DIYsect-XR)
