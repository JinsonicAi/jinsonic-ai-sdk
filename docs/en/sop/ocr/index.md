# Check a label and a meter reading with OCR

At a packing station, the first step verifies that the model label reads `AB-001`. The second checks that a meter reads between 20 and 25. Both appear in the same camera view and can share one OCR source. Give each step its own region and acceptance condition so the operator can see what the station is waiting for.

## 1. Choose the condition

| Process requirement | Set up the step | Acceptance |
| --- | --- | --- |
| A label must read `合格` or show a specific model | Add a text check and enter one expected label | One entire line in the region must match. Neither `不合格` for `合格` nor `AB-0011` for `AB-001` passes. |
| A reading must be between 20 and 25 | Add a numeric check, choose the range option and enter both bounds | Both 20 and 25 pass. |
| Pressure must be at most 0.8, or weight at least 5 | Choose the range option and fill in only the relevant bound | An upper bound of 0.8 means ≤ 0.8. A lower bound of 5 means ≥ 5. |
| A selector must be set to 3 | Choose the exact-value option and enter 3 once | A reading of 3.0 also passes. To require the printed characters `03`, use a text check. |

Text matching preserves case, punctuation, internal spaces and leading zeros. Ordinary spaces at the ends of a line are ignored. Numeric checks accept signed decimal readings. Express a tolerance as the actual permitted band. For example, 23.5 with a tolerance of 0.2 gives a lower bound of 23.3 and an upper bound of 23.7.

## 2. Load the recording and mark the regions

1. Create a general SOP task or open an existing one. Open the step editor and arrange two steps in order. In the example the step names mean “Verify model label” and “Check meter reading”.
2. In the video area, upload a local recording that shows both the label and the meter clearly. You can also use an existing local recording. Camera configuration can wait until you prepare the saved task for live operation.
3. Pause on a sharp frame. Use the region drawing control to outline the model label. Leave a little space around its characters and name the region, for example “Model label”. Keep any other copy of the same text outside the region.
4. Draw a separate “Meter display” region around the whole reading. Include the sign, decimal point and final digit. Exclude the serial number, date and other displays.
5. Scrub through the clip. Check frames at the beginning and end of product movement as well as the reference frame. If a digit leaves the box, adjust the region or camera angle before validation.

[![Separate model and meter regions on the AX local-video canvas](../../../assets/sop/ax-ocr-regions-4k.png)](../../../assets/sop/ax-ocr-regions-4k.png)

## 3. Verify the complete model label

1. Select the first step, open its check relationships and add a text check. The editor connects OCR. Object, hand and person checks can be added separately when required.
2. Select the text condition in the relationship diagram. Enter `AB-001` as the expected text, then move focus out of the field. Check that the diagram displays the full label.
3. Set the check region to “Model label”. A full-frame check could also match a label elsewhere in the picture.
4. Validate a clip containing `AB-0011` followed by `AB-001`. The former should leave the step waiting and the latter should pass. For a Chinese status label, try `不合格` followed by `合格`.

[![Expected label and region in the AX step editor](../../../assets/sop/ax-ocr-label-4k.png)](../../../assets/sop/ax-ocr-label-4k.png)

## 4. Configure the meter range or exact value

1. Select the second step, open its check relationships, add a numeric check and select “Meter display”. The second step has its own condition and region even when it shares OCR with the first step.
2. Choose the range option and enter `20` for the lower bound and `25` for the upper bound. For a one-sided specification, leave the other bound empty. Supply at least one bound and keep the lower bound at or below the upper bound.
3. If the meter displays a unit, you can enter its symbol in the display-unit field. Enter bounds in the same unit as the display. For example, if the meter shows kPa, enter kPa values. The unit field does not convert readings.
4. For a set point or selector position, choose the exact-value option and enter the value once, for example `23.5`. A numeric reading of `23.50` passes and `23.51` waits.
5. Check the relationship diagram before saving. It should show either the interval 20–25 or an equality condition with 23.5, according to your process.

[![Inclusive lower and upper bounds in the AX step editor](../../../assets/sop/ax-ocr-range-4k.png)](../../../assets/sop/ax-ocr-range-4k.png)

[![One exact numeric value in the AX step editor](../../../assets/sop/ax-ocr-exact-4k.png)](../../../assets/sop/ax-ocr-exact-4k.png)

## 5. Validate the recording, then run the saved task

1. Use stage validation to test the selected step and clip. Include a correct label, a near match, an in-range reading and an out-of-range reading. Use plan validation with a clip spanning both steps to check their order.
2. Read the **observed value, requirement and step status** together. A different label or an out-of-range reading keeps the current step waiting. If a number is unreadable or the region contains multiple numeric candidates, inspect the frame and region before you accept the setup.
3. Finish editing, then save the task in the task editor. Reopen it and check the regions and conditions. Recorded validation is an editing operation and does not contribute to production counts.
4. For live operation, configure the station's RTSP camera on the saved task. Start the task, open the station view and start a workpiece according to the selected operating mode. Check step order, completion and the outcome for that workpiece. Recheck the regions after moving or zooming the camera.

**Observed on AX650N in a controlled station run**

| What appeared in the recording | What the station did |
| --- | --- |
| Model `AB-0011` | The first step waited. The meter step had not started. |
| Model changed to `AB-001` | The first step passed and the meter step started. |
| Meter showed `31.0` | The second step waited because 31.0 exceeded 25. |
| Meter changed to `23.5` | The second step passed. The workpiece was recorded as compliant when finished. |

The editor validated a local file. The controlled live station received the same recording over RTSP. The screenshots and walkthrough below were captured directly from the Chinese-language browser running on the AX650N at 3840 × 2160. The source clip is 4K. The editor on this board plays a 1920 × 1080 preview proxy. The station results above come from the running OCR and SOP components. English captions are available in the player.

The walkthrough trims loading pauses and holds on the recorded region and label settings so you can read the fields.

<video data-sop-demo controls muted playsinline preload="none" width="3840" height="2160" poster="../../../assets/sop/ax-ocr-range-4k.png" aria-label="Configure label and numeric checks on AX650N">
  <source src="../../../assets/sop/ax-ocr-workbench-4k.mp4" type="video/mp4">
  <track kind="captions" srclang="en" label="English" src="../../../assets/sop/ax-ocr-workbench-en.vtt" default>
  <track kind="captions" srclang="zh" label="中文" src="../../../assets/sop/ax-ocr-workbench-zh.vtt">
</video>

## 6. Investigate a waiting step

| What you see | What to check |
| --- | --- |
| The meter reads `31.0` and the step waits | Read the active bounds. With 20–25 configured, waiting is the expected outcome. Locate the frame showing `23.5` in the recording and check that the same step passes. |
| The label is visible but the model never matches | Enlarge the original frame. Compare the full line, leading zeros and final character. For `AB-001`, validate rejection of `AB-0011` and acceptance of the correct label. |
| The editor reports insufficient device storage | Check the partition that holds SOP media on the box. Make room for both the original video and the playback proxy, select the retry control, then confirm that the main player can play and seek before validating a clip. |

[Open the original 4K walkthrough](../../../assets/sop/ax-ocr-workbench-4k.mp4) · [Back to the SOP System User Manual](../index.md)
