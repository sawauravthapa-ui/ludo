# Ludo With Friends

Online Ludo for 2-4 players with chat, computer players, WhatsApp/Facebook invites and install-to-phone.

## Try it on your computer
1. Install Node.js 18 or newer (nodejs.org).
2. In this folder run: `node server.js`
3. Open http://localhost:3000

Links with "localhost" only work on your own computer. Put the game online to invite friends.

## Put it online (example: Render.com)
1. Create a GitHub repository and upload these files (keep the `public` folder).
2. On Render: New > Web Service > pick the repository.
3. Runtime: Node. Build command: `npm install`. Start command: `node server.js`.
4. Deploy. You get an https address: that is the link you share.

Any Node host with HTTPS works. Check the host's current free-plan limits.

## Good to know
- "Download" means install from the browser (Add to Home screen). This is not an APK or a Play Store app.
- Rooms are kept in memory, so a server restart ends current games.
- Friends must join before the game starts.
- A disconnected player's turns are played automatically after 20 seconds.

## Rules used
Roll 6 to leave home. A 6, a capture or reaching home gives another turn. Three 6s in a row lose the turn.
Star and start squares are safe. An exact roll is needed to finish.
