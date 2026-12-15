# Fly the DragonEye · Airolit CX10

A browser flight game: fly the Airolit CX10 over the Sandhamn archipelago and work the DragonEye 2 camera
(zoom, thermal, tracking, photos), level by level.

* **Best:** open the page on a computer and press *Start flying*, then scan the QR code with a phone.
  The computer is the big screen, the phone is the controller.
* **Also works:** open the page on a phone and press *Start flying*.

Everything is in `index.html` and `assets/`. The phone link uses the free PeerJS service (WebRTC).
Simulated view: simplified 3D, not real DragonEye footage. Coastlines © OpenStreetMap contributors.

* **Playground:** `playground.html` is a free-flight level over central Gothenburg in Google's photorealistic 3D map, in acro by default. Each player enters their own Google Maps key (Map Tiles API); it is stored in the browser, never in the repo.
