# The booth

Your webcam in a page, with lettering that opens **behind** you when you click. One take of your laptop, nothing to edit.

1. Open the page on a laptop, in Chrome, and press **Start the camera**. The picture stays on the page: nothing is recorded or sent.
2. Stand your phone up so it films the laptop's screen and you mouthing along.
3. Press **space**: 3, 2, 1. The pill at the top says when to click. Three clicks, three looks. A fourth brings the messages.
4. **R** starts it again.
5. Have the song as a file? Pick it on the first page and it plays when the count ends, from its beginning. `?song=30` starts it 30 seconds in.
6. In Instagram, put the song on the take, lined up with the end of the count.

**Change the words:** add them to the address before you press Start, one for each look: `?words=call me|call me|call me?`
**Change the timing**, in seconds from the end of the count: `?clicks=0.5,3.6,6.7&gone=3.0,6.2,9.0&drums=14.5`
**Change the lines the pill gives you:** `?sing=1,4,7&lines=first line|second line` (when each line starts, then when the last one goes)

To run your own copy, put this folder on any website, or run `python3 -m http.server 3000` in it and open http://localhost:3000.

The look is from @itsmaddykim's reel (instagram.com/p/DhBRYYmMKhT). The code here was written from scratch and is MIT-licensed, like the rest of this repository.
In `mediapipe/`: Google's MediaPipe Tasks Vision 1.5.0, Apache-2.0 (`LICENSE`, `NOTICE`). `looks.mp4` is a free Mixkit clip (mixkit.co, 43834) with the booth over it. In `fonts/`: Playfair Display and Great Vibes, SIL Open Font License, one licence file each.
