# Shorts Render Kit — Fikr_e_Akhirat_77

Live page: https://mohdsohailbaig786-lab.github.io/shorts-render-kit/

## Istemaal (Roman Urdu)
1. Page kholo aur files load hone do.
2. Preview dabao aur awaaz ke saath poora video dekho.
3. Render Video dabao. Taqreeban 95 second tak tab khula aur phone unlocked rakho.
4. File download hogi; agar khud save na ho to Download video dabao.
5. WebM ya MP4 file seedha YouTube par upload karo.

Kisi file ko select karne ya sign-in ki zaroorat nahin. Render isi browser mein hota hai; export upload nahin hota. Pehli dafa internet chahiye, khaas taur par font aur music ke liye. Phone ki memory ya browser support kam ho to current Chrome/Edge/Safari ya desktop azmao.

## Reuse
CONFIG index.html ke script ke shuru mein hai: narration file, duration, clips ka order, speed, music aur volume. Agli narration ke liye narration.mp3 badlo aur captions.js mein start/end/text update karo. Har caption ko poori Urdu phrase rakho; letters mein mat toro. Noto Nastaliq Urdu Google Fonts se load hota hai, Arabic/serif fallback ke saath.

## Prepared composition
- 1080x1920 canvas, 30 fps target, 94.5 seconds, nine 10.5-second shots with 1.2-second crossfades; slow playback/looping and gentle continuous pan.
- 43 short caption phrases. The supplied 11-paragraph script is preserved in order, normalizing whitespace only. Paragraph listening anchors and word-count interpolation give approximate timings, not forced alignment. Review the Preview before publishing.
- Narration full gain; music gain 0.065 with final fade. Source clip audio is muted.
- Actual supported MediaRecorder MIME is used: MP4 where supported, otherwise WebM. Never rename a WebM as MP4.
- Recording itself was not tested in the task browser: its privacy guard blocks canvas captureStream. Preview and deployment checks do not establish a successful video export on every phone.

## Media sources and inspection
All shortlisted clips were watched for people, faces, human figures and text; none were seen. Only symbolic imagery is used.

| Shot/source | File | Notes |
|---|---|---|
| https://www.pexels.com/video/overcast-on-sky-12460328/ | clips/clip1.mp4 | Moving clouds; used in shots 1 and 4. |
| https://www.pexels.com/video/dramatic-cloudscape-under-grey-sky-29326055/ | clips/12641928_1080_1920_30fps.mp4 | Very slow clouds, treeline and birds; gentle continuous pan added. |
| https://www.pexels.com/video/clouds-on-sky-12328908/ | clips/12328908-hd_1080_1920_60fps.mp4 | Moving cloud timelapse. |
| https://www.pexels.com/video/dramatic-solar-eclipse-hidden-by-stormy-clouds-39026230/ | clips/16606250_1080_1840_60fps.mp4 | Moving clouds/eclipse; cover-cropped to vertical canvas. |
| https://www.pexels.com/video/tranquil-full-moon-behind-clouds-at-twilight-38221562/ | clips/16227191_1080_1920_60fps.mp4 | Circular light and slowly drifting clouds. |
| https://www.pexels.com/video/crescent-moon-surrounded-by-dark-clouds-39005014/ | clips/16597028_1080_1920_60fps.mp4 | Crescent and moving clouds. |
| https://www.pexels.com/video/dynamic-abstract-light-particles-explosion-35044924/ | clips/14845174_540_960_30fps.mp4 | Moving particles. 540x960 variant: full HD exceeded the download tool limit, and the 720p file could not be uploaded by the task browser. Output remains 1080x1920, but this shot is upscaled. |
| https://www.pexels.com/video/abstract-animation-of-particles-in-motion-37384001/ | clips/15833888_1080_1920_30fps.mp4 | Moving abstract spheres and central light. |

Dropped: https://www.pexels.com/video/dramatic-timelapse-of-stormy-sky-31410686/ — footage appeared virtually still except birds, so the verified moving first cloud clip replaces it. Other included files are 1080 pixels wide. The root clip1.mp4 is an unused duplicate; the renderer uses the clips folder.

Pexels license: https://www.pexels.com/license/ . Media retain their source license; no ownership or stock-library redistribution rights are claimed.

Music: Dark Ambient Soundscape Dreamscape by SolarFLEX, https://pixabay.com/music/ambient-dark-ambient-soundscape-dreamscape-569591/ . Listened throughout: instrumental, no sung, spoken or chanted voices. Fetched directly into browser memory; no unchanged music.mp3 is distributed in this public repository. If music loading fails, narration-only mode remains usable and the page says so.

The track is registered with YouTube Content ID; a quick search did not find a suitable unregistered alternative. A claim is still possible despite licensed use. Keep the track page, its available license certificate and Pixabay terms as documentation for a dispute: https://pixabay.com/service/terms/ and https://pixabay.com/service/license-summary/ . License does not guarantee an automated claim will never occur.

Narration/script source: the owner's audio-section repository, read only. Reference style: https://www.youtube.com/watch?v=kFwXAoHKe3Y . Export approach informed by the owner's bayan-video-studio MediaRecorder fallback; no other repositories were edited.


## FA01 — Qabr ki tanhai

Live studio: https://mohdsohailbaig786-lab.github.io/shorts-render-kit/qabr-tanhai.html

This is an independent new page. The previous index.html and captions.js are unchanged. Pure HTML/CSS/JS; no frameworks or paid services.

### Narration and captions
The owner chose the actual 72.07998-second recording, beginning “Kya aapne kabhi socha hai ki qabr mein pehli raat kaisi hogi?”, rather than the originally supplied different script. There is no ending dua in this recording. The 36 short Urdu/Roman phrases transcribe that recording; the Prophet’s honorific is written in full Urdu script. No people or sacred figures are depicted.

Original narration URL (tried first): https://raw.githubusercontent.com/mohdsohailbaig786-lab/audio-section/main/fikr-e-akhirath/FA01-qabr-ki-tanhai.mp3 . The identical, unmodified FA01-qabr-ki-tanhai.mp3 is bundled as a local backup. The audio-section repository was not changed. All media are loaded into memory before rendering; rendering makes no external service calls.

None of the five supplied source tags supports this recording’s garden/pit quotation; no unrelated citation or grading is displayed. This quotation needs separate scholarly source/authenticity verification before publication. No new hadith attribution or grading is claimed here.

### Use
1. Wait for Ready and play the narration.
2. Default phrase starts are proportional to Roman word count, not forced alignment. Edit seconds or tap Set current time as each phrase begins. Preview phrase seeks the audio. Starts must increase; phrase 1 remains at zero.
3. Save timings stores starts on this browser only (localStorage FA01-timings-v1); another device has its own copy. Auto-distribute restores proportional defaults; save again to keep them.
4. Ambient slider defaults to 4%; set to zero for narration only.
5. Render video records in real time at 1080×1920, target 30fps, with original narration, quiet mixed instrumental, muted video clips, 1.2-second crossfades, vignette and centered off-white Nastaliq captions. Keep Chrome visible and phone unlocked for about 73 seconds.
6. Download FA01-qabr-ki-tanhai.mp4 if supported, otherwise FA01-qabr-ki-tanhai.webm. WebM is explicitly labeled, never renamed MP4.

Seven scenes run about nine seconds each, followed by original code-generated warm gold particles for the final reflective question (not a dua). Frames cover-crop the source; 540px footage is upscaled to the 1080px output.

### FA01 media credits
Each clip was inspected throughout: no humans, faces, text or disrespectful imagery observed. Clip sound is always muted.

| Bundled file | Source | Creator | Bytes | Dimensions |
|---|---|---|---:|---|
| fa01-scene1.mp4 | https://www.pexels.com/video/cloud-over-tree-in-evening-13674123/ | ✨ | 3825279 | 540×960 |
| fa01-scene2.mp4 | https://www.pexels.com/video/overcast-on-sky-12460328/ | Altaf Shah | 1044686 | 540×960 |
| fa01-scene3.mp4 | https://www.pexels.com/video/dramatic-cloudscape-under-grey-sky-29326055/ | Mubashir  Khan | 1557849 | 540×960 |
| fa01-scene4.mp4 | https://www.pexels.com/video/clouds-on-sky-12328908/ | Altaf Shah | 2277023 | 540×960 |
| fa01-scene5.mp4 | https://www.pexels.com/video/dramatic-solar-eclipse-hidden-by-stormy-clouds-39026230/ | AAD | 598441 | 540×920 |
| fa01-scene6.mp4 | https://www.pexels.com/video/tranquil-full-moon-behind-clouds-at-twilight-38221562/ | Natalie Minich | 341390 | 540×960 |
| fa01-scene7.mp4 | https://www.pexels.com/video/dramatic-lightning-storm-over-forest-38321123/ | Rufina Rusakova | 885977 | 540×960 |

Pexels License: https://www.pexels.com/license/ . Media retain their source license; bundled only for this video composition, not as an independent stock library.

Music: “Dark Drone” by Alexandr Kazantsev (bearstockmusic), https://pixabay.com/music/ambient-dark-drone-588593/ ; bundled fa01-ambient.mp3, 4,353,462 bytes. Instrumental ambient synth pads, no vocals or recognizable sung melody heard in full-track inspection. Pixabay Content License, **not CC0**: https://pixabay.com/service/license-summary/ and https://pixabay.com/service/terms/ . The source listed Content ID unregistered when checked; this does not guarantee freedom from automated claims. The file remains under its source license and is not offered as a standalone music download.

Font: Noto Nastaliq Urdu, Arabic WOFF2, 164,864 bytes. The actual WOFF2 is base64-embedded in qabr-tanhai.html rather than a separate binary file because the task file tool refuses font/octet-stream attachments. It is committed and renders offline without Google Fonts requests. Original: https://fonts.gstatic.com/s/notonastaliqurdu/v23/LhWNMUPbN-oZdNFcBy1-DJYsEoTq5pudQ9L940pGPkB3Qu3-PK-V2t_8.woff2 . The full copyright and SIL Open Font License 1.1 text are included in the HTML comment. License source: https://github.com/google/fonts/blob/HEAD/ofl/notonastaliqurdu/OFL.txt .

New-page media total: 15750167 bytes. Including the self-contained HTML/font: 15996949 bytes (16.00 MB decimal). Existing assets for the previous Short are not loaded by this page and are additional repository storage.

### Verification limits
Narration decoding/playback, all seven video decoders, Urdu font, preview, editing and timing storage are checked separately from recording. Actual canvas recording/export cannot be tested in the task browser, whose privacy guard blocks captureStream. Chrome Android and Windows use feature-detected codecs, but a successful final export on the owner’s device is not yet confirmed.

Final visual-verification caveat: task-browser screenshots showed black regions over the canvas, including an independent simple drawing test. A saved preview screenshot shows part of the stock footage and Urdu caption, but the complete canvas composition was not visually confirmed. The unsaved DOM-preview experiment was discarded; deployed HTML keeps the original canvas pipeline. Timing persistence, decoded media and DOM Urdu font rendering passed. A real Chrome Android/Windows export and complete visual review remain for the owner.
