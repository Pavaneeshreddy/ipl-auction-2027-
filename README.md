# IPL 2027 Auction

A browser game for running an IPL 2027 player auction with friends, live, each on their own phone.

- **Mega or mini auction**: ₹120 Cr purse and the full player pool, or ₹60 Cr and the top 120 players.
- **Before the auction**: each team retains 1 player, drafts 1 player, or starts empty.
- **Online rooms**: the host creates a room and shares a 5-letter code. Anyone with the link joins, takes a team and bids live. Teams nobody takes are played by the computer.
- **Same-device mode**: pass one phone around instead.

## Play

Open the deployed page, tap **Create room** and choose **Online, live**. Friends open the same link, tap **Join online room** and enter the code.

The host's device runs the auction, so keep it open until the end. Phones connect directly through the free [PeerJS](https://peerjs.com) cloud server.

## Deploy

It's a single static `index.html` with no build step. Deploy it to Vercel (Framework Preset: Other), Netlify or GitHub Pages.

Player list, 2026 teams and ratings are a game snapshot, not official IPL data.
