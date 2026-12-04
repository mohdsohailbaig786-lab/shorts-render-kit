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
