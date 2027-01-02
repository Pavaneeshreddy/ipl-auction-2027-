# IPL 2027 Auction

A browser game for running an IPL 2027 player auction with friends, live, each on their own phone.

- **Mega auction (IPL 2025 mega-auction rules)**: ₹120 Cr purse, 18–25 players, max 8 overseas. Each team keeps up to 6 players from its 2026 squad, at most 5 capped and 2 uncapped. Capped players cost ₹18, 14, 11, 18 and 14 Cr, uncapped ₹4 Cr. Unused slots become **Right to Match** cards: when one of your old players is sold, you can match the price, the buyer gets one final raise, and you decide again.
- **Mini auction (IPL 2026 mini-auction rules)**: teams keep most of their 2026 squad at contract prices and fill the gaps. No RTM, and overseas players are paid at most ₹18 Cr; anything bid above that goes to the BCCI player welfare fund.
- **Max bid per player** (₹25 Cr by default in mega): when bidding hits it, every team that matches goes into a tie-break draw.
- **Draft option**: snake draft from the whole pool, 1–6 rounds, at retention slab prices.
- **Invite friends**: one tap opens Share, WhatsApp, Telegram, SMS, Email, X or Messenger with a join link that fills in the room code.
- **Realistic matches**: the match engine is tuned against the IPL 2026 season (9.9 an over, 192 average first-innings score, ~9.5 sixes per innings, ~31 runs per wicket), uses real 2026 strike rates and economies, phase-aware bowling, chase pressure, home conditions and innings luck.
- **Public and private rooms**: private rooms are code-only; public rooms are listed under **Public rooms** on the home screen so anyone with the link can browse and join. The host can switch between them in the lobby.
- **Online rooms**: the host creates a room and shares a 5-letter code. Anyone with the link joins, takes a team and bids, retains, uses RTM and raises live from their own phone. Teams nobody takes are played by the computer.
- **Auction drama**: an auctioneer voice calls each player, every bid, "going once, going twice" and SOLD, with bid sounds, a hammer, and confetti for big buys and RTM steals. A Sound on/off button sits in the top bar.
- **Real IPL 2026 stats** on each player card for the season's top 16 run-scorers and top 17 wicket-takers (Orange and Purple Cap included).
- **Squad analysis**: Best XI (max 4 overseas, a keeper, 5 bowling options), role balance, team rating, a predicted points table, and **Play the 2027 season**: each human team picks its playing XI (max 4 overseas, a keeper) and up to 5 Impact options, then all 70 league games (7 home, 7 away at each team's real home ground, each ground playing differently) and the playoffs are simulated ball by ball from the squads you bought, with full scorecards, Player of the match, the points table with NRR, Orange and Purple Cap races, a champion and season awards (MVP, Best buy, Costliest flop). Everyone in an online room sees the same season.
- **Trade window**: after the auction, swap players and cash with other teams. Computer teams accept only for more value; friends accept or reject on their own phones. Closes when the season starts.
- **Injuries, form and captains**: players' form rises and falls with their performances, injuries keep players out for 1–4 matches (bench players step in), captains get a small boost, and a news feed and season highlights cover it all.
- **Awards and history**: Steal of the auction, Most expensive buy, Biggest gamble, Biggest spender, Smartest auction, RTM king and more. Every finished auction is saved under **Past auctions** on each phone, and **Share result card** makes an image of your squad and the awards for WhatsApp or Instagram.
- **Any number of teams**: set each franchise to You, Computer or Off. Play a full 10-team auction or a 2–9 team league with just your friends; the draft, trades and the season adjust (14 league games per team, playoffs for 4+ teams, a final for 2–3).
- Computer teams send trade offers for your players: accept, reject, counter or ask for more. They also trade with each other. The window closes when the season starts.
- **Same-device mode**: pass one phone around instead.

## How to start

- **Quick play vs computer**: tap it, pick Mega or Mini, tap your team. The auction starts at once and the computer runs the other 9 teams.
- **Auto play**: one tap and the computer bids for your team and runs the whole auction to the results in seconds. Available in Quick play, on the start, retention and draft screens, and on the bidding panel (with Take back control). Online, each player can switch it on; when everyone has, the room finishes at full speed.
- **Play with friends**: create an online room, share the code or tap Invite friends; friends tap Join with a code (or find it under Public rooms).
- **Custom room**: every rule (retentions/RTM, draft, purse, max bid, teams You/Computer/Off, timer).

## Play

Open the deployed page, tap **Create room** and choose **Online, live**. Friends open the same link, tap **Join online room** and enter the code.

The host's device runs the auction, so keep it open until the end. If anyone reloads or drops off for a moment, the game puts them back in the same room and team by itself, host included (a lot that was running restarts). Friends can join any time, even mid-auction, and take over a computer team.

Phones connect directly through the free [PeerJS](https://peerjs.com) cloud server. A phone that can't connect directly goes through PeerJS's free relay server, which can be slow or busy. If some players still can't join, create a free TURN server account (for example on metered.ca) and add its details to `EXTRA_ICE` near the top of `index.html`.

## Deploy

It's a single static `index.html` with no build step. Deploy it to Vercel (Framework Preset: Other), Netlify or GitHub Pages.

Player list, 2026 teams and ratings are a game snapshot, not official IPL data.

## Creator

Made by **Pavaneesh Reddy**. Suggestions, bugs or ideas for updates:

- Instagram: [@this_engineer_explores](https://www.instagram.com/this_engineer_explores/)
- Email: [Pavaneesh99@gmail.com](mailto:Pavaneesh99@gmail.com)

## Choosing your bowlers

On the Playing XI screen, tap **Bowling** under a player to decide who bowls (at least 5, 4 overs each). Specialist batters and keepers never bowl, and batting all-rounders are marked as part-timers.

## Batting order

The **Batting order** tab on the Playing XI screen sets who bats where. The suggested order follows each player's usual position.

## 3-year cycle

Play 2027, 2028 and 2029 in one room. Start with a mega auction (then mini, mini) or a mini auction (then mega, mini). Squads and contract prices carry over, ratings change with age and form, and made-up young players join the pool. Nobody is retired by the game.

- **Prediction**: plays the season 150 times with the real match engine and shows average points, playoff and title chances.
- **Captains**: computer teams choose by real captaincy experience.
- **Change your team mid-season**: changes start from the next match nobody in the room has seen.
- Players who left the IPL before 2027 are no longer in the pool.

## Squads

Retentions and "Keep squads" use the real 2027 squads and prices after the December 2026 auction. Ratings are the game's own estimates.

## Player stats

During the season, **My players** shows runs, average, strike rate, wickets, economy, best figures, last 5 scores and form for every player of any team. Tap a player for match-by-match figures.

**Impact Player:** each team names up to 5 options and one comes on when the match needs him, in either innings: a batter after early wickets, in a slow innings or a tough chase; a bowler when runs are leaking or there is a total to defend. The scorecard says who came on, when and why. You rank your options 1 to 5; they are used in that order and only play as Impact, not in the XI, unless injuries leave nobody else.

**Playoff venues:** last year's champions host Qualifier 2 and the final; last year's runners-up host Qualifier 1 and the Eliminator. For 2027 that is Bengaluru and Ahmedabad. This is the game's rule, not an official schedule.

**Auto play:** a bar at the bottom shows progress, with **Take back control** always in reach and a choice of speed: Slow, Fast or Finish now.

**Reloads:** your place in the season is saved on your device after every match, so a reload carries on from there.
