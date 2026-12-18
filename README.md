# Timmy Darts

A tablet scorer for our lunch-break 301 against **Timmy**, the extra player who throws a fixed number every round, with all our house rules built in.

**Play it:** open the GitHub Pages link of this repository on the tablet and add it to the home screen.

## What it does

- 301 (or 501), double out, entered by tapping a dartboard (or a keypad)
- Timmy with his house rules: sitting out when you're not below him, free rounds, the Stellrunde, clean 26s, 26 by subtraction, banking, trading, giving and vaulting 26s, the 123 finish (1, 2, 3 from 123 in the last round), Timmy's secret combo (three numbers for the whole game: hit all three, in any order, and you win the game on the spot; if nobody does, he shows them at the end of the game with the closest three darts), one 26 per player into a vault each game, and 26s given between any two players at any time, the Stellrunde random result, skipping a turn
- Freaky Friday Timmy and Super Madness Timmy, each with a hot or cold form per game and big swings from round to round
- Every rule can be switched on or off; "Vanilla 301" turns Timmy off
- Checkout and 26 tips, handicaps, achievements, monthly champion (most achievements), rating
- Stats per player with a dartboard heatmap and CSV export, every way to 26 (clean and by subtraction) per player, and a 26 leaderboard
- Backup export and import as a JSON file

## Where the data lives

Players, games and settings are saved in the browser of the device that runs the page. Nothing is sent anywhere. Use **Rules → Backup** to save a copy or move your games to another device.

## How it is published

The whole app is one file, `index.html`. GitHub Pages serves it straight from the `main` branch, so every commit to `main` is live within a minute or two.
