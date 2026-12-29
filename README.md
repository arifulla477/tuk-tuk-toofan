# Tuk-Tuk Toofan

A 3D auto-rickshaw racing game that runs in the browser. Nothing to install.

- Three races: a village loop, Vijayawada to Tadepalli, and Tadepalli to Vijayawada
- 1 player, 2 players on one keyboard, or online with up to 5 players
- Works with a keyboard or a touch screen

## Controls

| | 1 player and online | 2 players: Ramu | 2 players: Avva |
|---|---|---|---|
| Drive | Arrow keys or W A S D | W A S D | Arrow keys |
| Chai boost | Space | E | K |
| Use a prize | F | F | J |
| Honk | H | Q | L |
| Back on the road | R | R | O |

P pauses. M turns sound on or off.

## Prizes

Drive through a gift box to get one of these. You can hold one at a time.

- Coconut missile: chases the rickshaw ahead of you
- Banana peel: drops behind you, and whoever touches it spins
- Shield: lasts 7 seconds and blocks one hit

## Online play

One person makes a room and shares the code. That person is the host, and only the host can start the race.
Players connect to each other directly. The free PeerJS service introduces them, and
Cloudflare's STUN server helps them find each other. Those services and the other
players in the room can see your internet address. Some strict networks block this.

## Map

The Vijayawada and Tadepalli road, river and place positions come from OpenStreetMap,
simplified and drawn at half size. Shop names and many buildings are made up.
Map data © OpenStreetMap contributors, available under the
[Open Database License](https://www.openstreetmap.org/copyright).
