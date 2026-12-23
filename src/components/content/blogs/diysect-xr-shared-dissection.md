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

We built it as a team of four over three days at the **Immersion Studio Hackathon at Texas State (November 6 to 9, 2026)**, and it placed **second, winning $750**.

```stat
2nd | Immersion Studio Hackathon, Texas State
3 | kinds of device sharing one body
~7.1k | lines of C# I wrote (about a quarter)
38 | test files I wrote
```

## Why a dissection needs more than one camera

Anatomy labs have a seating problem. In a real dissection only the few people closest to the table can see. Everyone else watches backs. And once a teacher puts on a headset, the problem flips: the teacher can see the body perfectly and cannot see the class at all. They do not know who is lost, what anyone is looking at, or whether the student holding the scalpel is about to cut in the wrong place.

So the idea was simple to state. Give everyone their own camera on **one shared body**, and put the class's signals back inside the professor's headset.

![One shared body, three kinds of device: the professor in mixed reality, the student in VR, classmates on a phone or laptop](/projects/diysect/roles.jpg)
*The three roles. All three render the same body, each from its own viewpoint.*

## The pivot on day one

The first commit was not this app. A teammate started with a web prototype: a Node server, three.js and WebSockets, a shared 3D frog that a Quest browser and phones could join from a QR code. It proved the room idea worked. It also showed us its ceiling. Browser XR on the Quest could not give us the hand interaction, the mixed-reality passthrough on a real table, or the frame budget a dissection needs.

So we rebuilt it as a native **Unity 6** app on a **human** body, starting from Unity's Mixed Reality Multiplayer Tabletop template. The anatomy comes from Z-Anatomy (open, CC BY-SA), cut into separate organs with Blender scripts and loaded with glTFast. The lecture hall was cut down from 1.21 million triangles to about 246,000 so the whole scene stays under a 750,000-triangle budget on the headset.

## One body the host keeps honest

When three kinds of device share one object, the hardest question is not rendering. It is **who is allowed to change what**. If two people grab the liver at the same moment, or a phone and a headset disagree about whether a cut happened, the illusion of one shared body falls apart.

DIYsect is host-authoritative. The professor's headset runs the server. Every other device only *asks*. The host checks each request against a rule, writes the result into replicated state, and every device draws that state from its own camera. Connection runs through Unity's Lobby and Relay services with a six-letter room code, and Vivox carries voice.

Poses are stored relative to the body, not the room. That one choice is what lets the professor's body sit on a real table in passthrough while the student's sits in a virtual lecture hall and a phone shows it floating on a dark background. Same body, three different worlds around it.

## What I built

The team split the work into lanes. Aaditya owned networking and organ ownership, Arjun owned the professor experience and the classmate phone app, and Prajwal owned the learning layer (organ cards, guided steps, the quiz). **My lane was the student in VR: the incision, organ interaction, the classroom environment, and the class-awareness features inside the professor's headset.** By my own count, matched to the authors of merged pull requests, that is about 7,100 of 28,300 lines (roughly a quarter, or a third once Unity's template code is excluded), 27 merged pull requests and 38 test files.

### A grab that never fights over an organ

The first real bug was a race. A student grabs an organ, the request travels to the host, and before the host answers, the student lets go. The host's "yes" arrives for a grab nobody is doing any more, and the organ ends up held by nobody, frozen in the air.

I replaced the scattered boolean flags with an explicit state machine, `GrabRequest`: Idle, Requested, Granted and Abandoned. Every phase and event is one row in a table. The important row is the last one: if the answer arrives after you have already let go, the late "yes" is handed straight back. The same table now serves the organs, the scalpel, the professor's depth handle, the guide pen and the classmates' sketch tool.

![Left: the grab state machine. Right: host-run release physics with four outcomes and one broadcast](/projects/diysect/grab-physics.jpg)
*From the team's architecture deck. Each arrow on the left is one row in the rule table; the bold rows are the late-grant fix.*

### One physics answer for everyone

When a student drops an organ, physics engines on three devices will happily disagree about where it lands. So only the host simulates a loose organ. A pure rule, `SocketRule`, decides one of four outcomes: **Accepted** (dropped into its own place, it snaps home), **Rejected** (wrong place, sent back), **Returned** (released over the open body, eased home without a verdict), or **None** (released away from the body, it falls and rests on the table). The host announces the outcome in a single broadcast, so every device shows the same landing and the same verdict. A safety net catches anything that falls out of the world.

### A cut you can actually make

A midline incision in VR is harder than it sounds, because the blade is a point in 3D and the skin is a curved surface. `IncisionRule` accepts a blade point only inside a band between the straight midline and the curved skin, and the host checks every point. Progress only moves forward, and a layer-order rule keeps the dissection honest: skin first, then the rectus muscle, then the omentum, then organs.

![The midline incision drawn on the skin before the body is opened](/projects/diysect/incision.jpg)

![The opened body: skin flaps folded back, rectus muscle, ribs and intestines](/projects/diysect/opened.jpg)

While the student steers the blade, the professor can grab a depth handle and take over cutting depth. The ring around the scalpel changes to "Depth: Professor" so both people know who is in control.

![The scalpel depth ring while the professor guides the cut](/projects/diysect/depth.jpg)

## Inside the professor's headset

This is the part I am proudest of, because it is the part the original problem was really about: a teacher in a headset who cannot see the class. Four features bring the class back.

The student-view window was the most interesting to engineer. Streaming video from one Quest to another would have cost bandwidth and latency we did not have. Instead the professor's headset renders a **second camera locally** at the student's replicated head pose. It is the student's view, reconstructed rather than transmitted, and its render rate is capped so the professor's own frame rate never pays for it.

![The professor's student-view window answering a classmate's pinned question, with an Answered button](/projects/diysect/student-view.jpg)

The phones got the same care. A classmate can tap an organ to lift it with a name chip on every device, press and hold to pin a question, or draw on the body with a finger in a violet glow tagged "CLASSMATE". Pins cluster, so five questions on the liver read as one "5" instead of a mess.

![Question pins clustered on the liver, with single and answered pins nearby](/projects/diysect/pins.jpg)

## Making it survive a demo

Hackathon demos fail in boring ways, and most of my last day went into those boring ways.

- **Rooms.** Joining and leaving quickly could leave a half-joined room, and a failed start could delete a newer room. I put every create, join and leave through one queue (`RoomOperationQueue`) that runs them one at a time, lets a newer request supersede an older one, and rolls back cleanly on failure.
- **Practice mode.** If a student has no room after 14 seconds, the headset quietly starts a local host so cutting still works alone.
- **Comfort.** A fixed 1.6 m eye height regardless of how tall you are or whether you are sitting, wider grab zones, visible rays, a hover tint with a small haptic tick, and a quit menu that asks before it quits.
- **Builds.** Development builds threw errors inside Netcode when hosting, so role builds ship as release builds; headless batch builds failed to create render textures, so builds run with graphics. One menu command produces three role APKs (professor, student, classmate).

## One pattern for every feature

Every one of these features follows the same pattern, which the team adopted after my grab refactor: an **enum** for the phases, a **pure rule table** (state plus event gives the next state), **one writer** on the host, and a **change event** the visuals listen to. Because the rules are plain C#, they are tested in Unity's EditMode with no headset attached. My rule for bugs was to prove each one with a failing test before fixing it, which is how the late-grant race got its own test file.

The team's full run on the final day passed **296 of 296 EditMode tests and 128 of 129 PlayMode tests**; the one failure was a flaky held-pose test we traced to a teleport path and fixed.

## What is honest to say about it

- It is an educational prototype. The anatomy is simplified, and nothing here is a medical tool or evidence that students learn better.
- The screenshots on this page are Unity editor renders, not headset captures. The student app ran on a Quest 3 and a phone joined a room over Relay; the professor app on a headset and two headsets in one room were not tested before the deadline.
- Mixed-reality table alignment and passthrough come largely from Unity's template and AR Foundation, not custom code.
- Shared-anatomy tools exist already. What we built is an asymmetric version: different devices with different powers over one body.

## Stack

Unity 6 (URP), C#, OpenXR, XR Interaction Toolkit, AR Foundation, Netcode for GameObjects, Unity Lobby, Relay and Authentication, Vivox voice, Meta Quest 3 (Android, IL2CPP, Vulkan), Android phones, Z-Anatomy models processed in Blender with Python, glTFast.

Code: [github.com/Imersive-studio/DIYsect-XR](https://github.com/Imersive-studio/DIYsect-XR)
