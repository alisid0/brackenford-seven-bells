# Bow & Shadow — release checklist

Known-good build: git tag `known-good-2026-11-21` (commit `a1e717d`), which is what the public URL serves.
Work happens on the `release-prep` branch and is shown on a Vercel preview address. The public URL changes only when every "must" below is ticked.

Test site for these checks: https://archery-range-test.vercel.app (the release build, not indexed by search engines). Add `?fps=1` for the frame counter and `?release=0` for all 29 stages.

## Must pass before publishing

### Fresh start
- [ ] Opens in a private window with no saved data, on Chrome, Edge and Firefox (Safari if a Mac is to hand)
- [ ] Title card shows the release name and nothing that promises unbuilt features
- [ ] A first-time player finishes stage 1 with no outside help

### Progress
- [ ] Stars, best scores and the unlocked stage survive a reload
- [x] Still plays, without saving, when the browser blocks storage (automated: tests/release.html)
- [ ] "Start over" clears progress

### Desktop
- [ ] Draw, loose and soft shots with the mouse; mouse wheel sets the draw
- [ ] Stage keys ([ and ], N, R, B) and Esc behave as described on the title card
- [ ] Every shipped stage reaches its results screen
- [ ] One star is achievable on a first try on each of the first eight stages

### Quest (real headset, Quest Browser)
- [ ] Enter VR starts an immersive session; bow is in hand
- [ ] Two-handed draw: free hand to string, trigger, pull, release
- [ ] Single-handed draw: hold any trigger
- [ ] Left-handed play: bow in the right hand
- [ ] Scoreboard and signs readable; BACK, AGAIN and NEXT signs work when shot
- [ ] Left-stick flick changes stage
- [ ] Replay plays, returns the player to the line, and can be skipped with a trigger
- [ ] Every shipped stage reaches its results screen
- [ ] Frame rate: no visible stutter on the busiest shipped stage; measured figure recorded
- [ ] No tester reports nausea

### Bell Watch (in the launch since 29 November)
- [ ] Decide which rules ship: the first cut, or the new rules (`watch2`), after playing both in the headset
- [ ] Desktop: the Bell Watch button starts a run; a full three-minute run reaches the end cloth; AGAIN starts another
- [ ] Quest: a run started from the Bell Watch button plays in VR to the end cloth, and AGAIN works when shot
- [ ] Quest: no stutter when the field is fullest (last minute), and no tester feels unwell
- [ ] Best score survives a reload
- [x] The headset menu is on (`vrmenu`, 29 November) and has a Bell Watch button; Y or B opens and closes it in VR. Passes `tests/menu.html` and `tests/pads.html` with a stand-in controller
- [ ] Quest: the menu opens on entering VR for a returning player; Y or B opens it for anyone; pointing and the trigger pick Continue, Stages, Settings and Bell Watch; the cloth is readable at 2.4 m
- [ ] The blurb in `src/config.json` and the release page mention Bell Watch (the blurb now names only the seventeen trials)

### Recovery
- [ ] Leaving VR and re-entering works
- [ ] Taking the headset off and putting it back on resumes play
- [ ] A lost controller mid-draw cancels the shot instead of firing

### Legal and assets
- [ ] Tripo plan terms allow commercial use of the hare model, and its page on Tripo is set as intended (public or private)
- [ ] OpenAI terms allow use of the concept image the hare was made from
- [ ] No third-party art, sound or code beyond three.js (MIT licence)
- [ ] No analytics, cookies or accounts added since the audit

### Release
- [ ] All scripted test pages in `tests/` pass on the release commit
- [ ] Release commit tagged; previous public build's tag noted for rollback
- [ ] Page title, description and share preview say what the game is

## Fallback (decided on Day 5)
Day 5 decides the desktop and Quest release, Trials and Bell Watch. If Bell Watch fails in the headset but the Trials pass, Bell Watch can be switched off (`watch: false`) and the Trials ship alone. Say nothing stronger about VR than what was tested on a real headset, and name on the release page only the headset models and input methods actually tested.

**VR may ship labelled "experimental, Quest Browser"** if the only failures are of this kind:
- hand tracking unreliable (then hand tracking is not mentioned, and controllers are named as the supported input);
- single-handed draw, left-handed play, or the stage stick faulty, with a working alternative;
- the replay uncomfortable (then replays are switched off in VR);
- signs or scoreboard hard to read but usable;
- occasional stutter that no tester found uncomfortable.

**The Enter VR button is withheld**, and the game ships as desktop only, if any of these is true:
- the VR session does not start, or the bow is not in hand;
- the two-handed controller draw does not work;
- a stage cannot be finished in VR;
- frame rate is low enough that a tester feels unwell, or any tester reports nausea in normal play;
- a lost controller fires an arrow, or the game cannot recover from the headset being taken off;
- any error banner appears in VR in normal play.

## Not in this release
The Claude vs Gemini arcade modes, shop and upgrades, boss, enemies that attack, new creatures, mobile touch, leaderboards, music, the Unity project. All 29 stages stay in the code; stages left out of the release are hidden, not deleted.
