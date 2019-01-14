[join beta program](https://play.google.com/apps/testing/cool.mixi.dica)

## v0.2.2-19011403 (Beta)

- Feature: comments list, implement forum thread indent, more clearly know someone is reply to who 
- Feature: more clearly and simple status page UI
- Feature: comments collapse/expand 
- UI: private status (lock icon ) optimal
- Enhance: enable debuggable mode
- Locale: dutch translation update
- Bug fixed

## v0.2.1-19011201

- fixed: URL got truncate
- fixed: status text - url process
- fixed: When using Scrambled Exif share photo to DiCa, will crash
- enhance: UI beautify compose dialog enhancement
- enhance: RETWEET shouldn't directly submit, should popup dialog for compose.

## v0.2.0-19010702

- fixed: public status photo won't backslash anymore
- enhance: status action bar keep in single line (German)
- enhance: user profile introduce max show 8 lines (scrollable)

## v0.1.9-19010401

- fixed: public status with attach photo(s), will became backslash photo(s)

## v0.1.9-18122601 (beta)

- fixed: pick photo(s) share to DiCa orientation is wrong
- fixed: pick photo(s) share to DiCa won't refresh timeline
- enhance: status post with photos, photo now will set the right permission too

## v0.1.8-18122502

- fixed: some device image from camera, rotation would wrong
- fixed: sometime select photo, but back to compose window, photo not show
- fixed: picture are cropped when despite OK
- remove words (unofficial client)

## v0.1.7-18122301 

- enhance: reload feed after post or comment 
- enhance: show number of comments (require newest friendica develop branch)
- enhance: query timeout, refreshing gif should stop
- enhance: ignore t.co, fetch website meta
- enhance: tag (not click / search) TTL set to 1 day
- after click on submit status button, keyboard should hide
- fixed FC when render statuses

## v0.1.6-18122002

- Feature: hashtag linkable
- Feature: hashtag search page
- Feature: login page can quick select Friendi.ca server list; new registration link ( create account API later)
- Feature: multiple photos upload support (maximum 3 photos)
- Filter pod_feeder link
- Better UI/UX for compose dialog and show posting progress
- When publish status, even compose dialog close, still work (no recommend to do so)
- When not publish yet, dialog close; open compose dialog again, will keep last state which you selected photos.
- Change temp file directory from sdcard to app cache folder; and delete on exit

## v0.1.6-18122001 (beta)

- Hashtag page
- Hashtag linkable

## v0.1.6-18121805 (beta)

- Better UI/UX - show posting progress and status
- When publish status, even compose dialog close, still work (no recommend to do so)
- When not publish yet, dialog close; open compose dialog again, will keep last state which  you selected photos.
- Change temp file directory from sdcard to app cache folder; and delete on exit

## v0.1.6-18121702 (beta)

- Enhancement: multiple photos upload support (maximum 3 photos)
- Enhancement: Share to DiCa also support multiple photos
- Enhancement: compose dialog UI more pretty :)
- Compatible with old API version
(require newest friendica develop branch)

## v0.1.5-18121701

- Enhancement: notification and user introduce item clickable (ex. ex. user follow)
- Enhancement: filter more duplicate content url
- Enhancement: use App Bundle 

## v0.1.4-18121402 (beta)

- Enhancement: notification click event
- Enhancement: filter more duplicate content url
- Enhancement: use App Bundle 

## v0.1.4-18121402 (production)

- Feature: Notification (15 min)

## v0.1.4-18120702 (beta)

- Enhancement: reduce memory usage
- Enhancement: quote style improvement
- Enhancement: filter more duplicate content (most of all is RSS feed)
- Enhancement: filter duplicate likes

## v0.1.3-18120601 (production)

- Enhancement: filter more duplicate image / content
- Feature: mention ( internal / external network ) (extract timeline status user as cached user for later use)
- System: Upgrade to AndroidX 
- UI: redesign compose dialog ( expand width / align bottom )
- Enhancement: speed up / smooth timeline loading (cache website meta)
- Enhancement: skip duplicate image (proxy image)

## v0.1.2-18120202 (production)

- Feature: Public Networks Timeline
- Support: Android5.0+
- Bug fixed

## v0.1.1-18120101 (production)

- Feature: sticker

## v0.1.0-18113001 (production)

- Fixed: some website preview icon not display
- Fixed: some photo scale in wrong resolution
- Fixed: reduce some denied photo

## v-0.1.0-18112801 (beta)

- Read without interruption (remember last sinceID)
- Keep image origin resolution
- Separate upload media and post status process for prevent photo not shown
- Post status for public but suddenly become private privilege

## v-0.0.9-18112501 (production release)

- Feature: #nsfw function tag
- Feature: share via DiCa
- Locale: De enhancement
- Locale: add Dutch

## v-0.0.8-18112201 

- fixed: tag location not work
- fixed: user page delete status hidden wrong index status
- optimal: add timeout or error message when stream fetch error
- optimal: reduce bandwidth and server loading

## v-0.0.8-18112101 (Beta)

- fixed: when delete status, hide wrong status index
- fixed: post status w/ photo, GEO tag will forgot to upload
- improve: UI change for user page
- improve: UI when address fetched, view will refresh

## v-0.0.7-18112001 

- feature: status menu (delete status / open link)
- feature: status page photo can show fullscreen, and enable zoomIn
- fixed: media photo don't reuse cookie, will show access deny icon (please clear cache for let image show again)
- fixed: photo not cached
- fixed: same photo show twice, should be filter

## v0.0.6-18111901

- Feature: Support Diaspora* / Mastodon, and other who implement webFinger website
- Feature: Click email will automatic dig user info, direct to use page, even data not exists on your network
- Feature: All user page, when local status is not collected(before version will show empty data), DiCa
now would dig this user public feed
- Feature: Able to retweet Off-Site network status
- Enhance: after posted status failure / success will display toast.

## v0.0.5-18111501 (Beta)

- Retweet
- Status Content enhance 
    - Style QUOTE
    - Style Recycling Status
    - Style TAG
    - Style Large font
    - Style Website info

## v0.0.4-18111301 (Beta)

- Bug fixed
- Status Content enhance 
    - Style QUOTE
    - Style Recycling Status
    - Style TAG


## v0.0.4-18111104

- Show GPS location on status, enable click to open GoogleMap (require newest friendica API branch: develop)
- Show status source if exists
- Reusable cookies for reduce API server loading
- Confirm fix photo access deny (clear cache require)
- Filter (home) login site name 
- Bugs fixed

## v0.0.3-18111102 (Beta)

* Feature: favorites
* Feature: able to see who likes
* Bug fix