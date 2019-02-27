# How to use Sub Timings Beautifier

Obviously, a versatile tool like this requires some explanation. Below you will find instructions and examples per feature.

![Main screen](https://i.imgur.com/CU8tq6W.png)

### 1. Video
Select the video you wish to beautify the subtitle for. Sub Timings Beautifier will extract the exact frame's timecodes and shot cuts from this video.

If timecodes and shot cuts have already been extracted (there will be files with the suffix ".timecodes.txt" and ".shotcuts.txt" in the same folder as the video), they will be loaded and you can continue directly.

### 2. Detect shotcuts
Use this box to specify if you want to detect shot cuts or not. If this option is not checked, Sub Timings Beautifier will align the timings to the frame's timecodes, but not snap the timings to shot cuts.

If you already have a list with shot cuts (in seconds or milliseconds), you can import them by clicking the "Import..." button.

### 3. Threshold
Here you can set the sensitivity that will be used by FFmpeg for detecting shot cuts.

For a video with well-lit images, you can set this value to around 0.15 or 0.20. For a video with a lot of dark images (e.g. taking place at night), you will need much lower values, possibly below 0.10, to detect all shot cuts. However, you may get _false positives_ in well-lit scenes.

### 4. Analyze video
Click this button to start analyzing the video (extracting frame timecodes and detecting shot cuts, if checked). This may take some time, depending on - namely - the video's resolution.

The detected timecodes and shot cuts will be written (as milliseconds) to files in the same directory as the video. You can then import these into e.g. Subtitle Edit.

### 5. Timecodes progress bar
The first bar shows the progress of extracting the frame timecodes.

### 6. Delete timecodes
Click this button to delete the extracted frame timecodes from memory and disk.

### 7. Shot cuts progress bar
The second bar shows the progress of detecting the shot cuts.

### 8. Delete shot cuts
Click this button to delete the detected shot cuts from memory and disk, for example when you want to re-detect the shot cuts using a different threshold value.

### 9. Status
Shows the current status / progress.

### 10. Copy shot cuts to clipboard
After the shot cuts have been detected, you can copy them to the clipboard (as milliseconds) with this button and paste them into e.g. Subtitle Edit.

### 11. Maximum shot cut offset
This settings defines the maximum distance of a cue from a shot cut for that cue to be snapped to the shot cut. Cues that are further from the shot cut, will be untouched.

In the case of two connected subtitles, the cue that is closest to the shot cut (either title 1's out-cue or title 2's in-cue) will be placed on the shot cut.

![](https://i.imgur.com/NgmOgbH.png)

### 12. Only allow gaps before shot cuts
Some subtitling guideliens (such Netflix's) only allow gaps _before_ shot cuts. You can check this box to enforce that.

In the case of two connected subtitles, title 2's in-cue will always be placed on the shot cut, even if title 1's out-cue is closer to the shot cut.

![](https://i.imgur.com/MaMWVsx.png)

### 13. Snap "free" in cues to shot cuts if within X frames
If an in-cue is free, i.e. there are no subtitles closely before it, you can have the in-cue snapped to the closest shot-cut if it's within the set distance (in frames).

**Note:** If there's a shot cut near the in-cue within the distance set in option 11, the in-cue will be placed on the shot cut anyway.

![](https://i.imgur.com/9P33yLV.png)

### 14. Extend only
By default, the in-cue will only be moved backwards (extending the subtitle). Disable this option to also shorten subtitles by moving the in-cue forwards to a shot-cut if it's within the set distance.
**Be really careful with this**, as this might result in subtitles showing up after an actor has started speaking.

**Note:** If there's a shot cut near the in-cue within the distance set in option 11, the in-cue will be placed on the shot cut anyway, even it would make the subtitle shorter.

![](https://i.imgur.com/brgv5av.png)

### 15. Snap "free" out cues to shot cuts if within X frames
If an out-cue is free, i.e. there are no subtitles closely after it, you can have the out-cue snapped to the closest shot-cut if it's within the set distance (in frames). Basically, this means the subtitle will get extended to disappear exactly on a shot cut, resulting in a nicer sync.

**Note:** If there's a shot cut near the out-cue within the distance set in option 11, the out-cue will be placed on the shot cut anyway.

![](https://i.imgur.com/MfbJodd.png)

### 16. Extend only
By default, the out-cue will only be moved forwards (extending the subtitle). Disable this option to also shorten subtitles by moving the out-cue backwards to a shot-cut if it's within the set distance.
**Be really careful with this**, as this might result in subtitles disappearing before an actor has finished speaking.

**Note:** If there's a shot cut near the out-cue within the distance set in option 11, the out-cue will be placed on the shot cut anyway, even it would make the subtitle shorter.

![](https://i.imgur.com/E1oKb0P.png)

### 17. For "free" out cues, overshoot shot cuts by X frames
Some guidelines require that if titles overshoot shot cuts, they should overshoot it by a minimum amount of frames (e.g. 12 for Netflix). Use this option to enforce that.

If the in-cue of the next subtitle is within the set amount of frames, the subtitle will not get extended further, of course. Instead, it will get extended until the next subtitle, taking the gap into account.

Similarly, if there is another shot cut within the set amount of frames, the subtitle will get extended until that next shot cut.

![](https://i.imgur.com/IEFYX1E.png)

### 18. Gap
The gap (or "interval", the amount of time between two connected subtitles) that will be used.

This is measured in frames, conforming to the accuracy level of videos. The amount of milliseconds this results in, is therefore subject to the video's FPS (frames per second).

### 19. Detect max. gap (ms)
This is the maximum distance between two subtitles for them to be recognized as connected subtitles. For connected subtitles, the gap will be applied and if the cues are near shot cuts, they will be snapped to them (see 11).

De default value should be fine in most cases. If you're processing ripped teletext or DVB subtitles, you might want to increase this value, since connected subtitles can have a gap of up to 400 millseconds.

![](https://i.imgur.com/g4r3Q1P.png)

### 20. Connect max. gap (ms)
This is a feature similar to Subtitle Edit's "Bridge gap in durations". All gaps that are shorter than the set value, will be adjusted to the set gap's length (see 18), basically connecting the subtitles. This will make all the gaps consistent, resulting in a more even rhythm and thus an even "flashing" (disappearing and appearing) of the subtitles.

Of course, the tool takes shot cuts into account. For example, if there's a gap of 400 milliseconds between two subtitles, but title 1's out-cue is on a shot cut, nothing will be changed. This makes this feature quite _foolproof_.

This feature and its default value of 1000 millseconds are derived from the following Dutch subtitling guideline:
> If the amount of time between two subtitles is less than 1 second, the two titles should be connected, taking the gap into account.

(from [Hoek & Sonépouse Ondertiteling BV](http://www.opensubtitles.org/addons/documents/subtitling_guide_nl.html))

You can lower the value, but that would undo the effect of making the caps consistent. However, if you create subtitles and sometimes use 980 ms gaps, you could set the value a bit lower.

![](https://i.imgur.com/4vl5EdK.png)

### 21. Also connect TO shot cuts
As stated in option 20, when the gap between two subtitles is smaller than the set value but title 1's out-cue is on a shot cut, the gap will not be touched.
However, in the case title 1's out-cue is "free" and title 2's in-cue is on the shot cut, the two subtitles will still be connected. This is because the effect when viewing feels a bit "off" in my experience.
You can disable this option if you want the gaps to be left untouched in this situation as well.

![](https://i.imgur.com/dFmPmGf.png)

### 22. Extend out cues where/until possible by X ms
If you check this option, all titles will be extended with the specified amount of milliseconds, as far as possible:
- If the next subtitle "in the way", the subtitles will be connected, respecting the gap.
- If there's a shot cut "in the way", the subtitle will be extended until that shot-cut. If the subtitle's out-cue is already on a shot cut, the subtitle will not be extended.

**Note:** other operations, such as snapping cues and bridging gaps, will be performed after this operation.

![](https://i.imgur.com/1NfwKfE.png)

You could use this option for subtitles where all titles could be extended to improve readability, without ruining out-cues that are synced to shot cuts.

However, most American subtitles (and translated American subtitles, used by Netflix and Amazon Prime Video) have such appalling syncs that this feature just isn't enough. Those contain subtitles that appear **after** actors have started speaking and subtitles that disappear **before** actors are done speaking, because they are synced to shot cuts too rigorously (you can read the ridiculous timing guidelines [here](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617-Timed-Text-Style-Guide-General-Requirements)).

In that case, you could either apply this function and check everything manually afterwards, or extend **all** subtitles with Subtitle Edit, fix incorrectly extended titles (e.g. forced narratives) and then use Sub Timings Beautifier to snap the new timings to near shot cuts.

### 23. Process SRT
Click this button to open the .srt file you wish to beautify. After processing, you will be asked where the beautified .srt file should be saved.

### 24. Make back-up when overwriting existing file
If you're overwriting an existing file during saving and this option is enabled, Sub Timings Beautifier will create a backup of the file that's being overwritten (changing the file extension to ".backup.srt").

If the backup already exists, it will add a number to the extension (e.g. ".backup 2.srt"). That way, you'll never lose work.