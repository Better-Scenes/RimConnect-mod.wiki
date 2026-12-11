We'll try out best to keep this list up to date with our releases and what we have changed over time. All times associated with a releases are ISO date strings, because dates and timezones are hard

### Mod release 2026-12-11T10:28:52.000Z
- RimWorld 1.7 compatibility. Thanks @txm3278 for the patch
- Still works on 1.6

### Mod release 2025-07-11T14:26:09.083Z
- 1.6 compatibility. Thanks @Kuuchuu for the patch and @tminz for review

### Mod release 2024-04-12T06:58:18.883Z
- Added safety check for description missing on items. Makes Rimworld work with VFE deserters (and likely other mods). Thanks Kuuchuu

### Mod release 2024-04-12T02:00:21.118Z
- Update for 1.5 compatibility. Thanks TMinz

### Mod release 2024-03-17T04:45:01.573Z
- Added ability to import and export settings. Thanks TMinz!
- Fixed some grammar. Thanks dispencerr!
- Hopefully fixed drop pods crashing through roofs. Thanks drzsda!

### Server release 2022-06-18T08:36:00.644Z
- Updated the server to recheck usernames every day and update them from Twitch to account for people changing their usernames

### Mod release 2021-11-02T00:51:25.112Z
- Fixed a bug where if you put in your RC secret AFTER loading a world, viewers wouldn't accumulate points (due to world not being set on our backend)

### Mod release 2021-09-19T05:25:28.414Z
- Added purchaser details to more events (Courtesy of AliceDTRH)

### Mod release 2021-09-05T03:03:16.754Z
- Added Harmony dependency

### Server release 2021-08-21T04:04:16.899Z
- Made some improvements to save time on large number of mods

### Mod release 2021-08-10
- Updated to work with 1.3

### Mod release 2021-07-05T22:16:43.051Z
- Updated to work with 1.3 and fixed issues from (undocumented) release 12 hours ago

### Mod release 2021-02-09T21:56:20.133Z
- Updated the settings menu to dynamically load the categories

### Mod release 2021-02-08T11:03:47.804Z
- Added the meteorite event
- Added Tamed animal events

### Mod release 2021-01-31T00:45:36.212Z
- Pawns bought by viewers will now be named after the viewers

### Mod release 2021-01-30T18:57:19.468Z
- Removed healing of crushing damage from healing nanites to prevent crushed brains being healed

### Mod release 2021-01-24T05:35:36.732Z
- Added all health effects that can be given to colonists via HediffGiver
  - blood loss, 
  - heart attack
  - heatstroke, hypothermia, 
  - bad back, 
  - frail, 
  - cataract, 
  - hearing loss, 
  - dementia, 
  - alzheimer's, 
  - asthma, 
  - artery blockage, 
  - carcinoma, 
  - trauma savant

### Mod release 2021-01-24T02:58:38.332Z
- Added Tornado event
- Added Mega Tornado event
- Added Power Beam event
- Added Orbital Bombardment event 

### Server release 2020-08-22T05:28:14.042Z
- Added a minimum limit to the amount of silver viewers can spend (30 silver)
- Did a bunch of style updates to server code, shouldn't have broken things 🤞 

### Mod release 2020-08-04T07:43:06.123Z
- Added all inspirations as products in silver store
- Added all mental breaks for polls
- Added Pawn Porn event
- Added worst colonist

### Mod release 2020-07-19T02:58:43.170Z
- Change wording for silver award setting to indicate the time period (every 2 mins)
- Add button that links to Github page for mod

### Mod and server release 2020-06-08T06:32:18.296Z
- Include setting to update silver awards for viewers
- Restructure of setting menu

### Mod release 2020-04-29T07:07:33.971Z
- Added all weather events to be available in polls
- Refactored existing game conditions to be dynamically created
- Added all game conditions available for polls as a result of above refactor
- Had a great chat with LSether on stream while I worked on it, thanks mate!

### Server release 2020-04-08T00:27:35.099Z
- Fixed a small bug where the UI showed the wrong poll winner

### Mod and Server release 2020-04-01T06:15:57.187Z
- Made user purchases show up in game with their name attributed to the purchase
- Created an endpoint for finding currently active channels (stepping stone work, more to come later)

### Mod and Server release 2020-03-25T06:45:09.049Z
- Fix animal metamorphosis to preserve animal names
- Make a fix in the mod so it doesn't stutter when Twitch events occur

### UI Release 2020-03-24T23:53:33.711Z
- Fixed a nasty bug that caused the UI to hammer our server with requests
- Updated the UI to look prettier
- Made some enhancement to the the way the UI works
    - Search bar always visible in the store
    - Errors always show at top of the store if they happen

### Mod Release 2020-03-21T22:46:00.000Z
- Actually fixed the debug window issue
- Added Animal Metamorphosis event
- Added Luciferium Addiction event
- Added Clear Addiction event
- Added Clear Filth event
- Added Good night's sleep event
- Added Wrong side of the bed event
- Fixed animal self tame event