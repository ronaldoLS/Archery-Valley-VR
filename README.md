# Archery Valley VR

A VR archery prototype for Meta Quest 3, built in Unity and C#. Nock an arrow, draw the bowstring and aim at targets from shooting platforms at different distances.

[Watch the Meta Quest 3 demo](https://www.youtube.com/watch?v=2lb_ajwBe4w) · [Unity Learn submission](https://learn.unity.com/submission/6aba7518edbc2a10f509f845)

**C# code samples** · [Bowstring input](Assets/Scripts/PullInteraction.cs) · [Arrow nocking and release](Assets/Scripts/Arrow2.cs) · [Target scoring](Assets/Scripts/Target.cs)

## How to play

1. Grab the bow and an arrow with the VR controllers. Bring the back of the arrow to the bowstring notch.
2. Draw the string, aim and release it. A longer draw gives the arrow more launch force.
3. Teleport between shooting platforms to change your distance and scoring multiplier. The score display shows your running score, distance and current multiplier.

## What I implemented

- [Bowstring input](Assets/Scripts/PullInteraction.cs) measures the draw from 0 to 1, moves the notch and updates the visible string.
- [Arrow nocking and release](Assets/Scripts/Arrow2.cs) snap the arrow to the notch, make its rigidbody kinematic during the draw, then apply a forward impulse proportional to the draw on release.
- [Target scoring](Assets/Scripts/Target.cs) awards 1, 3, 5, 7 or 10 base points from the outer ring to the center. It checks impact impulse and processes each arrow once.
- [Teleportation scoring](Assets/Scripts/GameManager.cs) uses the selected anchor to set the multiplier. The [VR score display](Assets/Scripts/UI/ScoreUI.cs) reports the score and distance.

## Learning context

I built this as a personal project for Unity Learn’s VR Development pathway and submitted it for *Lab 2 – Personal Project Events & Interactions*. The repository uses Unity’s Create with VR starter project and Course Library. See the [course asset notices](Assets/_Course%20Library/Licenses.txt) for third-party credits and terms.

## Open in Unity

1. Install Unity **6000.4.6f1** in Unity Hub. Add Android Build Support with the SDK, NDK and OpenJDK modules if you plan to build for Quest.
2. Add the cloned repository root to Unity Hub and let Unity resolve the [packages](Packages/manifest.json), which include XR Interaction Toolkit 3.4.1, URP 17.4.0, Oculus XR Plugin 4.5.4 and OpenXR 1.16.1.
3. Open the [archery scene](Assets/Scenes/Create-with-VR-Starter-Scene.unity). Use a configured headset to try the interactions.

## Screenshots

[View screenshots of the archery range](https://github.com/ronaldoLS/rs-studio/tree/main/public/images/unity-vr/archery_valley_vr).
