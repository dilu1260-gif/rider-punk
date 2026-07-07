# Rider Punk - Starter (Unity)

This repository contains a minimal starter set of C# scripts, project helpers, and setup instructions to build a low-poly, cross-platform (WebGL + Android) prototype in Unity with basic multiplayer (Photon PUN2) and mobile support (virtual joystick, enter/exit vehicle).

What is included in this commit
- Assets/Scripts/*.cs — starter C# scripts (player, vehicle, joystick, Photon manager, UI helper, spawn manager)
- .gitignore — Unity recommended ignores
- .gitattributes — Git LFS tracking rules for common Unity assets
- README.md — setup and wiring instructions
- LICENSE (MIT)

Notes
- This commit intentionally keeps the repository small: only text-based starter files are included. Add your Unity project (Assets/Scenes, Art, Models, Textures) locally and use Git LFS for large binaries.
- You must import Photon PUN 2 - Free into your Unity project via Package Manager or Asset Store and paste your Photon AppId into PhotonServerSettings.

Quick start
1. Clone this repo locally.
2. Create a new Unity 3D project and copy these scripts into `Assets/Scripts/`.
3. Use the README.md for step-by-step wiring of prefabs, UI and Photon setup.

Happy building!
