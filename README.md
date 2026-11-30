# Room 404: The Night Clerk
 
**A haunted hotel hiding behind a broken link.**
 
Made for the haX.baby 404 Hackathon. Track: **Haunted**.
 
**Try it:** https://nowhere-to-be-found.vercel.app/room-404
(Any made-up path after the address works. That is the whole idea.)
 
> Tagline: *Check out: not recorded.*
 
---
 
## The idea
 
An error page is the one place nobody expects to be scared, and the one place everybody ends up. So I turned the 404 page into a haunted hotel.
 
Type a wrong address and you do not get an error message. You get a locked door with **your own wrong URL on the brass plate**, as if Room 404 had been waiting for you.
 
---
 
## What happens
 
1. **You enter the dark.** A start screen gives a content warning and lets you choose sound or silent.
2. **You hold a torch.** It lights only a small circle. Move it with the mouse, your finger, or the arrow keys.
3. **The Night Clerk waits in the corner.** He is tall, pale, with a stitched face. A key lies in the dark. The door is locked.
4. **He vanishes, but only when your light is on him.** You must look at him for about 2.5 seconds, so you always see it happen.
5. **The footsteps begin.** They come in walks: closer, passing by, fading away. Never a steady beat.
6. **The silence.** About 10 seconds later the steps stop. When you move your torch, his face is suddenly there, you hear a breath, and the light dies for two seconds.
7. **One scare only, every time.**
   - Fast player: grabs the key, runs to the door, gets the scare at the door, then the door opens.
   - Slow player: gets the scare wherever they are, finds the key, reaches the door, and it opens with no second scare.
8. **The lobby.** Behind the door is an empty front desk where the dread keeps going.
### Inside the lobby
 
| Thing | What it does |
|---|---|
| Guest register | Remembers the wrong URLs you typed on earlier visits. Come back a few times and it says you do not remember writing the lines above. |
| Desk bell | Ring it 3 times and all sound cuts out for 4 seconds. Then the steps return, nearer. |
| Clock stopped at 4:04 | It is still ticking. Click it 4 times to find a card behind it. |
| Portrait | The eyes follow your torch. |
| Mailbox | A note addressed to the exact URL you got lost on. |
| Key rack | No key for Room 404. You are carrying it. |
| Footsteps and creaks | They never stop, even here. |
 
The way out is always clear: a green **EXIT** sign, a **Check out (go home)** button, and a **Try one level up** button when your wrong URL has several parts.
 
---
 
## How it is built
 
The whole experience is **one file: `404.html`**. No frameworks, no libraries, no build step.
 
- **Hosting:** Vercel, deployed from this GitHub repo. Any address that does not exist loads `404.html` and returns a real 404 status.
- **The torch:** a moving circle of light over a dark layer, with a small flicker. The blackout after the scare uses the same layer.
- **Sound made in code:** there are no audio files. I use the browser's Web Audio API.
  - Each footstep is built from noise: a heel click, a low thud, and a toe slap, filtered and panned left and right.
  - Distance is faked with volume, brightness, and echo.
  - The creaks, the breath, and the bell are also made in code.
  - Audio starts only after the visitor clicks, as browsers require.
- **The scare timing:** a small state machine tracks whether you have the key, whether the chase has started, and whether the scare already happened. That is how the page guarantees one scare, in any order of play.
- **The register's memory:** the browser's local storage. The page remembers you without any server.
- **The only image:** `clerk.png`. It is the clerk in the corner and also the scare face.
- **Your URL on the door:** read from the address bar, decoded, and shortened if it is too long.
---
 
## Care for the visitor
 
A scary page should still be safe to visit.
 
- Content warning before anything happens
- Choice of **sound** or **silent**, plus a **Mute** button
- **Bigger light** option
- **Home** link always visible
- Works with touch, mouse, and keyboard
- Calmer, slower blackout for people who set "reduce motion"
- A plain "go home" message if scripts are turned off
- A real 404 status, so search engines and tools are not confused
---
 
## Files
 
- `404.html` : the whole haunted experience
- `clerk.png` : the Night Clerk
- `index.html` : a plain placeholder for the main address (the project is the 404 page)
- `License` : MIT LICENSE
---
 
## Run it yourself
 
1. Put `404.html` and `clerk.png` in a GitHub repo.
2. Deploy the repo on Vercel.
3. Open your site address with any made-up path, for example `/room-404`.
Note: the page loads the clerk from `/clerk.png`, so test it on the live site, not by double-clicking the file.
 
Tip: if the sound is too quiet or too loud, change the number next to `VOL` near the top of the script in `404.html`.
 
---
 
## AI disclosure
 
See the AI tools section of the submission. In short: I designed the concept and every scare rule and tested everything myself. Claude (Anthropic) helped write and revise the code from my design decisions.
 
---
 
*You are not lost. You are checked in.*
