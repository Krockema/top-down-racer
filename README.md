# Top-Down Racer

A browser racing game in a single HTML file, plus one library file for online play. No build step, no installation.

## Play

Play online: https://krockema.github.io/top-down-racer/

Or open `index.html` in a browser. The 3D view loads Three.js from a public CDN, so it needs an internet connection.

## What's inside

- **Single player:** eight tracks (Green Park, City, Desert, Jungle, Lava, Waterfall, Ice, Neon Coaster), five laps per race, ghost car, jumps, and a car workshop with cosmetic parts
- **Three cameras:** isometric, top-down and 3D chase view
- **Two-player table race:** six one-screen tracks with cars on invisible rails, made to be projected flat onto a table. Three of them have loops or corkscrews
- **Computer opponent:** the table race also works alone, against a weak, medium or strong computer driver
- **Items on the road:** shield, oil slick and grip tires in the table race, with a button to switch them off
- **Track records:** the best lap of every table track is kept, separately for Easy and Pro, and separately for races with and without items

- **Online table race:** the same race on two devices, connected with an invite link

## Play online

1. Open the table race and press **Play online**.
2. Send the link to the other player and keep the page open.
3. When both are connected, the player who sent the link picks the track and starts.

The two browsers connect directly to each other (WebRTC). There is no game server, and nothing about the race is stored. Public [Nostr](https://nostr.com) relays introduce the two browsers, and public STUN servers from Google and Cloudflare tell them their internet addresses. The other player's browser sees your IP address, as with any direct connection.

Some company networks, VPNs and mobile networks block direct connections. The game then says so, and one side needs another network. A TURN relay would solve this, but it needs an account with a provider.

Online play needs the hosted page. It does not work from a local file.

## Controls

| Single player | Key |
|---|---|
| Drive and steer | Arrow keys or WASD |
| Handbrake | Space |
| Camera | V |
| Steering mode | C |
| Restart | R |
| Sound: loud, quiet, off | M |

| Table race | Gas | Change lane |
|---|---|---|
| Player 1 | W | A or D |
| Player 2 | Arrow up | Arrow left or right |

Online and against the computer, both sets of keys drive your own car.

Game controllers and touch screens work too.

## Items in the table race

Items work the moment you drive over them. After one is taken, another one appears at the same spot two seconds later, often in the other lane.

| Item | What it does |
|---|---|
| Shield (blue) | Saves you once, from oil or from flying off in Pro |
| Oil slick (purple) | Drops behind you. The other car spins and slows down if it drives over it. It dries up after 25 seconds, and your own oil does not harm you |
| Grip tires (green) | Lets you take the next three bends faster, without lifting at the stripe in Easy |

Switch them off with **Items off** in the table race menu. Online, the player who sent the link decides.

## Good to know

- Scores, table race records, coins and settings are stored in the browser. Laps driven by the computer or by the other player online do not count as your records. The shared score board only works in the version hosted on Claude.
- `lib/trystero.min.js` is [Trystero](https://github.com/dmotz/trystero) 0.27.0 (MIT), which connects the two browsers. It is loaded only for online play. To rebuild it, run `npm i trystero@0.27.0 esbuild`, then `echo "export {joinRoom} from 'trystero'" | npx esbuild --bundle --minify --format=esm --target=es2020`.
- All sounds and graphics are generated in code.
