# Duello

A multiplayer language game you play with friends, on your own phones, in the same room.

Live at [duelloapp.com](https://duelloapp.com) and on Google Play (Android only for now).

My code is private, so this repo has no code. It has the story: why I built Duello, how it works, what broke, and what I learned.

## Why I made it

Most language apps are solo. You tap alone, and nobody hears you speak.

Duello started as a small experiment. A friend and I asked an AI chat for a sentence in Arabic. We typed 1 to translate it to German and 2 to translate it to Spanish. Then we took turns saying the translation out loud and judging each other. It was fun, and we learned more than we expected. So I built a game that does all of that automatically.

## How a round works

1. The host picks the native language everyone in the room shares.
2. Each player joins on their own phone and picks the language they want to practice.
3. A player gets a sentence in the shared native language and says the translation out loud.
4. The other players are the voters. They see the correct translation, plus its pronunciation written in the native language, and score the player 5, 3, 1 or 0.
5. Scores update live. At the end there is a recap and a scoreboard.

Rooms take 1 to 8 players. The game supports 12 languages. The web version lets guests create and join rooms without an account.

## Architecture

```mermaid
flowchart LR
    App["React Native app (Expo)"] -->|REST| API["Laravel API"]
    App <-->|WebSockets| Reverb["Laravel Reverb"]
    API --> Queue["Redis queues"]
    Queue --> Gen["GenerateSentences job"]
    Gen --> AI["AI provider (GPT-4o mini)"]
    Queue --> Tally["TallyVotes delayed job"]
    Tally --> Reverb
    API --> DB[("Database")]
    Gen --> DB
```

- **Frontend:** React Native with Expo, NativeWind for styling, Zustand for state, Reanimated for the animated parts (countdown ring, scoreboard counters).
- **Backend:** Laravel. Reverb handles real-time events, and queues handle the slow work.
- **Game data:** a round is split into `RoomRound` and `RoundSet`, with `SetVote` and `SetResult` hanging off the set. This keeps "what was asked" separate from "what people voted".
- **Scoring:** when voting ends, a delayed `TallyVotes` job counts the votes and broadcasts the result through sockets. There is no results endpoint, the scores come through the socket.

## Decisions and why

**Everyone in a room shares one native language.** It keeps the rule simple. Sentences are fetched by native language, and friends only need one language in common.

**Pronunciation written in the voter's own language.** The first version had a problem: a voter can't judge a friend's pronunciation of a language they can't read. The fix is that the same AI call that creates the sentence and its translations also returns a pronunciation for each translation. It is stored as a row in the sentence translations table and shown only to voters, under the correct translation.

**One AI call per sentence set.** A `GenerateSentences` job runs per source language, level and difficulty. One call returns the sentence plus translations into all the other languages. Jobs retry with exponential backoff when the provider fails.

**A 3x3 difficulty matrix.** Beginner, intermediate and advanced levels, each with easy, medium and hard sentences. Simple to reason about and easy to generate.

**Two layers of "no repeated sentences".** A hard exclusion inside a room (never repeat in the same game), and a rolling window per user in Redis (so one person doesn't keep seeing the same sentences across games).

**The AI provider lives in config, not in an admin panel.** I work solo and I care about cost. I started with Gemini 2.5 Flash and later switched to GPT-4o mini. Choosing the provider through `.env` and config files keeps this flexible without building admin tools.

**Ads that don't ruin the game.** Banners paid pennies, so I added one interstitial video ad when a player taps "Play again" on the results screen. The backend picks only one eligible player per finished game (not ad-free, past a cooldown, past a grace period for newcomers, and the one who has gone longest without an ad). The cooldown only updates when the app reports that the ad was actually shown. "Play again" itself sends nothing to the server.

**Feedback collector.** After a player has finished a few games, the app asks how it's going. Happy players get sent to leave a store review. Unhappy players get a text box to tell me what to fix. This way the angry feedback comes to me, not to the store page.

**No speech-to-text (yet).** I drafted a system that transcribes and scores speech, but I never built it. Friends judging each other is the point of the game, and it works without it.

## Hard problems I solved

**Countdown timers started late on some Android phones.** The cause was clock skew: phones don't agree on what time it is. Now every broadcast event carries a `serverNow` timestamp, and the app keeps a `serverTimeOffset` so all timers are anchored to the server's clock, not the phone's.

**Joiners got lag, doubled audio and duplicate screens.** The lobby screen had a `useEffect` depending on the whole `room` object, so it re-ran on every update, and it navigated with `router.push`, so screens stacked up. Depending on only the values I needed, and using `router.replace`, fixed it.

**WebSocket reconnection failed with 403.** Broadcast auth rejected players when the room was no longer in the waiting state, which broke reconnecting mid-game. The fix was to let existing players through.

**UI library trouble on web.** A toast library caused web-compatibility problems, so I rebuilt the toasts from plain components. Moving to NativeWind and react-native-reusables fixed other web crashes and theme glitches.

## Testing and shipping

- 94 backend tests (PHPUnit feature tests for the room and game APIs) and 84 frontend tests.
- GitHub Actions runs the tests on every push to main, and deploys only if they pass. It takes 2 to 10 minutes.
- Mobile builds go out with EAS Build. I trigger one after a bug, a UI issue or a security fix.
- It went through Google Play closed testing before getting approved. I also wrote the store listing, privacy policy, terms and landing page myself.

## What I learned

- **Never trust the phone's clock.** The server decides the time.
- **Be careful with what a `useEffect` depends on.** One object in the wrong place caused a bug that looked like three different bugs.
- **Real-time features are mostly about edge cases.** Reconnecting, late joiners, and two devices disagreeing are where the work is.
- **Content that shows the voting moment works best for marketing.** Short videos of real rounds beat plain text. Even a small thing like a "POV:" text hook took one of my videos from 150 views to 860.
- **Building solo means picking the boring option.** Config files instead of admin panels, queues instead of clever code, tests before deploys.

## Stack

React Native, Expo, TypeScript, NativeWind, Zustand, Reanimated, Laravel, Laravel Reverb, Redis, queues, PHPUnit, GitHub Actions, EAS Build, AdMob.
