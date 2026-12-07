# Catio Games deployment

The [CatioDutchBlitz repository](https://github.com/jtbaldwinii/CatioDutchBlitz) is the source of truth for both games and the PWA. GitHub Pages uses GitHub Actions as the publishing source and keeps `games.catioresort.com` as its custom domain. The Publish Catio Games workflow builds the current source `main` every ten minutes and on pushes to this repository. To publish immediately, select the workflow in Actions and choose Run workflow.

The shared build now includes Flip 7 and checks that every referenced JavaScript and CSS asset is present before publishing.

Latest release: atomic Flip 7 score submission, reopened-round confirmations and compact saved entries (source 4f97d05).

Release: all Flip 7 score entry panels collapsed by default.

Release: hide new Flip 7 game setup during active gameplay.

Release: persistent Flip 7 game completion results for participating players.

Release: display pending Flip 7 round points in green beside confirmed totals.

Release: contrasting gold tentative Flip 7 points using external CSS.

Release: automatically select Flip 7 when seven number cards are chosen.


Release: lock and visibly label game creator in all game rosters (source c8fec0c).


Release: Flip 7 recommended player-count guidance in manual and online setup; online roadmap documented (source cb4d196).


Release: sort online Flip 7 player hands numerically and improve move submission feedback (source a0c13f9).


Release: highlight duplicate number cards in red and label busts (source 5087e41).


Release: prominent shared Flip 7 round and final scoring results, ending explanation and winner announcement.


Release: muted action-card colors, shared event announcements and sticky personal hand with compact large-table layout (source b19e39e).


Release: separate online play/history, categorized games, round scoring, rematch and persistent test designation (source 83a2a37).


Release: faster Flip 7 selected-game synchronization, single-flight polling, immediate control feedback, shorter announcements and latency diagnostics (source cceae34).


Release: color-coded online Flip 7 player status backgrounds.


Release: horizontal player score headings and removal of Second Chance player background tint.


Release: full-width horizontal Flip 7 scoreboard rows for all player counts.


Release: animated card reveal and deal toward recipient, consistent hand column and card dimensions.


Release: optional host-controlled shared risk assessment with next-card bust probability and rematch persistence.


Release: longer named card reveals, slower opening deal, double-spin landing and icicle freeze treatment (source c6753a6).


Release: computer opponents for Flip 7 online test games, mixed strategies, automatic turns and readiness, solo and mixed tables.


Release: Frosted Glass frozen player rows and four-tier color-coded bust risk indicators.


Release: computer-player personality labels on lobby and scoreboard, descriptive strategy options.


Release: eight named computer personalities with distinct gameplay strategies, CPU identification, and stronger Frosted Glass snowflake contrast.


Release: compact Flip 7 scoreboard typography, CPU badges and lobby-only personality descriptions.


Release: defer Flip 7 decision controls and round results until card reveals, landing animations and major announcements finish (source 0d90fa2).


Release: face-down scoreboard cards reveal on landing flip; staged visible hand and pending score.


Release: automatic Hot Dice checkbox selection for Farkle special-roll presets consuming all six dice.
