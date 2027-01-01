# Betutu's Americano App — Product Requirements Document

**Version:** 0.1 (draft)
**Date:** 2027-01-01
**Owner:** Ganendra
**Status:** Draft — pre-implementation

---

## 1. Summary

A web app for running **Americano** format tennis (and padel) sessions. One organizer creates a session, enters the players, and the app generates the round-by-round pairings, collects scores, and keeps a live individual leaderboard.

Americano is a social round-robin format: partners rotate every round, points are tracked **per player**, not per team. The manual pain today is (a) working out who partners whom each round so nobody repeats, and (b) tallying points on paper while people are still playing.

## 2. Goals

| # | Goal | Success signal |
|---|------|----------------|
| G1 | Generate fair, valid Americano pairings for 4–24 players | Every player partners a distinct player each round for as long as mathematically possible |
| G2 | Score entry takes < 5 seconds per match | Organizer can enter a round's results without leaving one screen |
| G3 | Live standings visible to all players | Players can open a read-only link on their phone and see the table update |
| G4 | Zero setup friction | Session created and first round generated in under 60 seconds, no account required |

### Non-goals (v1)

- Tournament brackets, knockout stages, or elimination formats
- Payments, court booking, or venue management
- Native mobile apps
- Player ranking/ELO across sessions
- Mexicano / Team Americano variants (planned v2)

## 3. Users

- **Organizer** — the person who runs the session. Creates it, enters names, records scores. Usually on a phone, courtside, often one-handed, often in sunlight.
- **Player** — attends, wants to see standings and who they're playing next. Read-only.

## 4. Format rules (the domain)

**Americano (individual):**
- Players rotate partners every round. Each round is a set of simultaneous matches, 2v2.
- Each match is played to a fixed point total (commonly 16, 21, 24, or 32). Points are split between teams — e.g. to 21, a 15–6 result.
- Each player banks the points their *team* scored in that match, added to their personal total.
- Winner = highest individual point total at the end of the session.

**Constraints the pairing engine must respect:**
1. Players per round = courts × 4. Players not on a court that round **sit out** (bye).
2. Byes must be distributed as evenly as possible across players.
3. A player should not partner the same player twice until all partner options are exhausted.
4. Opponent repeats should be minimized after partner repeats.

**Player count handling:**
- Multiples of 4 with 1 court: clean rotation.
- Non-multiples of 4: rotating bye queue.
- Minimum 4 players. Maximum 24 (soft cap for v1).

## 5. Functional requirements

### 5.1 Session setup
- **FR-1** Organizer creates a session with: session name, list of player names, number of courts, points per match, number of rounds (or "play until stopped").
- **FR-2** Player names entered by free text, one per line or chip input. Duplicate names rejected.
- **FR-3** Settings editable before round 1 is scored; locked after (except adding a late player, see FR-10).
- **FR-4** Session persisted and reachable by URL. No login required in v1.

### 5.2 Pairing engine
- **FR-5** Generate all rounds up front from the player list, court count, and round count.
- **FR-6** Minimize partner repeats first, then opponent repeats, then bye imbalance.
- **FR-7** Organizer can manually override any pairing in an unscored round (swap two players).
- **FR-8** Show, per round, each court's two teams and the list of players sitting out.

### 5.3 Scoring
- **FR-9** For each match, organizer enters one team's score; the other is auto-filled to the configured total. Both fields editable for formats that don't sum exactly.
- **FR-10** A late-arriving player can be added mid-session; remaining unscored rounds are regenerated, played rounds untouched.
- **FR-11** Scores editable after entry. Standings recompute immediately.
- **FR-12** A round is "complete" when every court on it has a score.

### 5.4 Standings
- **FR-13** Live table: rank, player, total points, matches played, point differential, byes taken.
- **FR-14** Tiebreak order: total points → point differential → head-to-head → alphabetical.
- **FR-15** Final results screen at session end, shareable as an image or link.

### 5.5 Sharing
- **FR-16** Every session has a read-only spectator URL showing current round and standings.
- **FR-17** Spectator view auto-refreshes (poll or live update) without manual reload.

## 6. Non-functional requirements

- **NFR-1 Mobile first.** Primary viewport 390×844. Large tap targets (min 44px), high contrast for outdoor sunlight.
- **NFR-2 Offline tolerant.** Score entry works with flaky courtside signal; writes queue and sync when connection returns.
- **NFR-3 Fast.** First contentful paint under 1.5s on 4G. Standings recompute under 50ms.
- **NFR-4 No data loss.** Session state survives a page refresh or browser close.
- **NFR-5 Accessible.** Keyboard navigable, screen-reader labelled, WCAG AA contrast.

## 7. Proposed stack

- **Frontend:** Next.js (App Router) + TypeScript + Tailwind
- **State:** local-first store, synced to backend
- **Backend/DB:** Supabase (Postgres + realtime) or equivalent; single `sessions` document model is acceptable for v1
- **Hosting:** Vercel
- **Testing:** Vitest for the pairing engine (property tests against the fairness constraints), Playwright for the core organizer flow

Stack is a proposal, open to change before implementation starts.

## 8. Data model (sketch)

```
Session
  id, name, createdAt, courts, pointsPerMatch, roundCount, status

Player
  id, sessionId, name, active

Round
  id, sessionId, index, status

Match
  id, roundId, court, teamA: [playerId, playerId], teamB: [playerId, playerId],
  scoreA, scoreB

Bye
  roundId, playerId
```

Standings are derived, never stored.

## 9. Open questions

1. Should an account system exist at all in v1, or is an unguessable URL enough?
2. Fixed round count vs. open-ended "add another round" — which is the default?
3. Do we need a points-per-match override on individual matches (e.g. last round to 32)?
4. Should spectators be able to enter scores, or organizer only?
5. Padel is the more common home for Americano — do we name and market it as tennis, padel, or both?

## 10. Milestones

| Milestone | Scope |
|-----------|-------|
| M1 | Pairing engine + unit tests, no UI |
| M2 | Single-device organizer flow: setup → rounds → scoring → standings, local storage only |
| M3 | Backend persistence + spectator link |
| M4 | Offline queue, polish, accessibility pass |
