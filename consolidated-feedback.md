# ROASPIG — Consolidated QA Feedback
**Date:** 07/04/2026  
**Testers:** Estifanos F. (EF), Raz Muhammad (AH), Yunus (yb), Thomas Duringer (TD), Jelena P. (JP)  
**Sources:** 5 XLSX workbooks (QA Report + Improvement Suggestions sheets), 1 general feedback file

| Category | Count |
|---|---|
| Bugs | 42 |
| UX / Confusion Issues | 37 |
| Improvement Suggestions | 26 |
| **Total** | **105** |

> **Cross-tester duplicates** are flagged — items independently reported by multiple testers are stronger signals of priority.

---

## Section 1 — Bugs

### Image Generation

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| EF_001 | Estifanos | After generating an image with a Prompt Enhancement, the internal system prompt used for generation is exposed to the user in the "Generation Prompt" field under Metadata (Details view). Also visible in Recent Activity. | Always | [jam.dev](https://jam.dev/c/9ce007a8-171f-4658-9825-65cc2c19814a) |
| EF_002 | Estifanos | "Translate" button fails to translate prompts into Japanese, Korean, or Chinese. | Always | [jam.dev](https://jam.dev/c/6bb4151e-07ee-4720-a9be-f9cd1a0c7ae3) |
| EF_003 | Estifanos | When "Localize" is set to Korean and CTA language is set to Arabic, the system ignores Arabic and uses Korean for the CTA text instead. | Always | [jam.dev](https://jam.dev/c/04a9063a-112b-4354-8f87-bd119c6ea40c) |
| EF_004 | Estifanos | Arabic text rendered on the generated image does not match the Arabic text entered in the prompt. | Sometimes | [jam.dev](https://jam.dev/c/8dc9c10e-8276-45b7-a2d0-c847ea4d0a51) |
| TD_002 | Thomas | "Variation" button shows a loading indicator but produces no output and no feedback — silent failure. | Always | [prnt.sc](https://prnt.sc/r8SiGQ_xbLog) |
| TD_003 | Thomas | Clicking "Translate" (e.g. to German) shows a success message ("Translated to german") but produces no visible change in the prompt or output. **⚠️ Also in Thomas general feedback.** | Always | [prnt.sc](https://prnt.sc/W6gbODDoMXXM) |
| TD_004 | Thomas | When generation quota is exceeded, a raw API error (429 RESOURCE_EXHAUSTED) is shown directly to the user instead of a friendly message. | Always | [prnt.sc](https://prnt.sc/1WpmquF5bKqL) |
| TD_005 | Thomas | When a reference image and a prompt are both provided, the output reproduces only the reference image — the prompt is fully ignored. **⚠️ Also reported by Jelena (JP_004).** | Always | [prnt.sc](https://prnt.sc/_H9Q4kzaz3T-) |
| TD_012 | Thomas | After deleting a generated image, a grey placeholder tile with an exclamation mark remains in the grid instead of the item being removed from the DOM. | Always | [prnt.sc](https://prnt.sc/znKQNE_ZX4DF) |
| JP_001 | Jelena | When generating multiple images (4–10), only some complete successfully — others return a 429 or timeout error. Trigger condition unclear (number of images, model, or settings combination). | Sometimes | [prnt.sc](https://prnt.sc/oI6l1Fv_ynGL) |
| JP_002 | Jelena | Error messages during image generation are cut off and partially outside the visible area — cannot be scrolled, expanded, or reopened. User cannot understand what went wrong. | Always | [prnt.sc](https://prnt.sc/oI6l1Fv_ynGL) |
| JP_003 | Jelena | Error notifications disappear before they can be read and cannot be brought back. User loses all information about the failure. | Always | [jumpshare](https://jumpshare.com/share/CXHsnR9nSaVqgPfzhNEf) |
| JP_004 | Jelena | Uploading a reference image causes the system to generate exact copies of that image instead of using it as stylistic inspiration. Prompt is completely ignored. **⚠️ Also reported by Thomas (TD_005). Also filed by Jelena as improvement JP_I11.** | Always | [jumpshare](https://jumpshare.com/share/KgmYj0uDNlxOjAMowgnU) |

### Video & Hook Generation

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| TD_010 | Thomas | Hook video generation ignores the prompt entirely and outputs a generic animation (door opening) with no relation to the entered concept. | Always | [prnt.sc](https://prnt.sc/8InQVIwd3SIb) |
| yb_010 | Yunus | Videos generated on the platform have no audio, but when uploaded to the Subtitles section, the system treats them as complete/valid — contradictory and confusing. | — | — |
| JP_005 | Jelena | Video generation follows the uploaded reference image (e.g. black heels) instead of the prompt (e.g. "red heels") — unclear which input takes priority. | Sometimes | — |
| JP_006 | Jelena | Generated videos contain unrealistic movement (e.g. a character's leg rotates or moves backward unnaturally), making output feel visibly AI-generated. | Sometimes | [video link](https://storage.googleapis.com/10x-roas-v3/prod/5c4c5d4a-d6de-4dbc-8e23-ec5f89bb53d4/videos/609c46d4c36141058f46691d15651d3d.mp4) |
| JP_007 | Jelena | Uploading an intentionally unrelated/irrelevant image and generating a video produces output with no warning — no input validation or mismatch detection. | Always | — |
| JP_008 | Jelena | One generated video contained an unpleasant, unexpected sound that did not match the content. | Once | [video link](https://storage.googleapis.com/10x-roas-v3/prod/5c4c5d4a-d6de-4dbc-8e23-ec5f89bb53d4/videos/08e2d59aaed642039b14f5d136c84663.mp4) |

### Mixer

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| JP_009 | Jelena | Videos shown as completed in Mixer history cannot be clicked, opened, previewed, or downloaded — generated content is entirely inaccessible. **Also filed by Jelena as improvement JP_I23.** | Always | — |

### Subtitles

> Note: yb_010 (in Video section above) is related — both yb_010 and JP_010 stem from the same gap: the platform generates audio-less videos, but the Subtitles section assumes audio exists.

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| JP_010 | Jelena | Subtitles cannot be generated for videos without audio. The limitation itself is logical, but it is not communicated to the user before testing — discovered only by trial and error. | Always | — |

### Bulk Edit

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| EF_005 | Estifanos | "Run Bulk Edit" runs indefinitely and never completes. | Always | [jam.dev](https://jam.dev/c/ba04550f-9c89-4a7a-8fff-bbf5e9d195ad) |

### Media Library

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| yb_003 | Yunus | Images in Recent Activity temporarily fail to appear with no loading indicator shown during the delay. | Sometimes | — |
| yb_004 | Yunus | Renaming an image pre-fills the rename field with the server-side filename (e.g. "apple.png") instead of the UI display name. | Always | — |
| yb_007 | Yunus | Column visibility preferences (hiding type, status, size, etc.) are not persisted — they revert to defaults on page reload. | Always | — |
| TD_011 | Thomas | The card-based layout implies drag-and-drop support for moving files into folders, but dragging does nothing. | Always | [prnt.sc](https://prnt.sc/ba2Pu3sH7bKb) |

### Download / Export ⚠️ Reported by 4 testers

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| TD_001 | Thomas | Clicking "Download" on a generated image opens it in a new browser tab instead of downloading the file. | Always | — |
| TD_008 | Thomas | Clicking "Download" in Media Library opens the asset in a new browser tab instead of downloading it. | Always | [prnt.sc](https://prnt.sc/AI0w1CqHd4oN) |
| EF_I03 | Estifanos | Clicking Download on a selected video opens it in a new tab — user must then download again from that tab. *(Filed as improvement, functionally a bug.)* | Always | [jam.dev](https://jam.dev/c/bda9f70a-61ab-4ee3-aa3a-992c9f93724d) |
| JP_011 | Jelena | Download button in Media Library opens the video in a new browser tab. Actual download is hidden inside the video player's three-dot menu — not intuitive. **⚠️ Confirmed by 4 testers total.** | Always | [jumpshare](https://jumpshare.com/share/6wnzi8CEtsV3UTuqboQ4) |

### Brand DNA / Settings

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| TD_013 | Thomas | Entering an invalid URL (e.g. "kjkjkj") and clicking "Extract Brand DNA" shows a success message despite completely invalid input. | Always | [prnt.sc](https://prnt.sc/LIAwh5ZRUXxE) |
| TD_014 | Thomas | Following TD_013 — the system generates and saves arbitrary/nonsensical data (fake logo URL, tagline, description) from an invalid URL. No validation blocks the save. *(Data integrity risk.)* | Always | [prnt.sc](https://prnt.sc/3hWX87cuqPD9) |
| TD_015 | Thomas | Entering invalid values in any Brand DNA field (e.g. invalid paint color) generates and saves nonsensical output across all fields — no input, output, or save validation exists. *(Systemic.)* | Always | [prnt.sc](https://prnt.sc/kjbcy4k26Kkp) |
| yb_005 | Yunus | Brand settings disappear after using one AI service — the brand data is lost/reset after a single use. | Always | — |

### Profile / Account ⚠️ Profile picture issue reported by 2 testers

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| TD_009 | Thomas | After uploading a new profile photo, it disappears and the default letter avatar is shown instead — upload not persisted. **⚠️ Also reported by Yunus (yb_008).** | Always | [prnt.sc](https://prnt.sc/iBSqCOktaeZT) |
| yb_001 | Yunus | 10 credits were deducted even though no credit-consuming action was performed on the main page. | Always | — |
| yb_002 | Yunus | When registering without a last name, the profile name displays with a spurious "Name" prefix. | Always | — |
| yb_006 | Yunus | Updating first and middle name fields causes the profile picture to fail to load and shows "failed to update". | Sometimes | — |
| yb_008 | Yunus | Profile picture disappears after logout and login cycle. **⚠️ Overlaps with TD_009.** | Always | — |

### UI / Navigation

| ID | Tester | Description | Repro | Link |
|---|---|---|---|---|
| TD_006 | Thomas | Clicking the "Settings" button (bottom-left of sidebar) shows visual interaction feedback but no settings panel opens. | Always | [prnt.sc](https://prnt.sc/x6MFEG2NntDe) |
| TD_007 | Thomas | Filter buttons ("All", "Images", "Videos") in Media Library do not show a pointer cursor on hover, making them appear non-interactive. | Always | [prnt.sc](https://prnt.sc/Q297xSHnhNEk) |
| yb_009 | Yunus | The Subtitles section is not responsive and does not adapt to smaller screen sizes. | Always | — |

---

## Section 2 — UX / Confusion Issues

### Interactivity & Visual Feedback

| ID | Tester | Description | Severity |
|---|---|---|---|
| TD_104 | Thomas | "Resend verification email" on the dashboard banner has no pointer cursor — unclear it is clickable. | High |
| TD_105 | Thomas | Multiple interactive elements ("Start Generating", links, buttons) across the dashboard lack pointer cursor on hover — unclear what is clickable. | High |
| TD_109 | Thomas | "Current Generation" image has no hover cursor; Generation History images do — inconsistent interaction signal within the same screen. | Medium |
| TD_120 | Thomas | "Recent Activity" section looks interactive (styled like a list of clickable items) but clicking does nothing. **⚠️ Also in Thomas general feedback.** | Medium |
| TD_122 | Thomas | Edits to AI Description, Notes, and Tags fields auto-save on blur with no visible confirmation — users have no way to know changes were saved. | High |
| AH_I02 | AH / Raz | No loading or progress indicator during image or video generation — users may think the system is not responding. **⚠️ Also reported by Jelena (JP_I09).** | — |
| yb_I01 | Yunus | Curly brace syntax in the Meta Upload settings is confusing and adds unnecessary complexity. | Medium |
| JP_I09 | Jelena | No progress percentage or estimated time shown during image generation — unclear if it will take seconds or minutes. **⚠️ Also reported by AH (AH_I02).** | High |
| JP_I14 | Jelena | Credit usage is shown as a percentage (e.g. "10% used") but there is no breakdown of what actions consumed credits or how they are calculated. | High |

### Prompting & Generation Behavior

| ID | Tester | Description | Severity |
|---|---|---|---|
| AH_I01 | AH / Raz | Prompt Enhancement options are not explained anywhere — beginners don't know what each preset does or how it affects the output. | — |
| AH_I03 | AH / Raz | Aspect Ratio options (1:1, 16:9, 9:16) are not described — users don't understand how the output will differ between ratios. | — |
| TD_106 | Thomas | The system silently auto-corrects prompts (e.g. "read sneaker" → "red sneaker") without notifying the user. **⚠️ Also reported by Jelena (JP_I08).** | Medium |
| TD_108 | Thomas | Nonsense text prompts generate unpredictable output with no explanation of how the system interpreted the input. | Medium |
| TD_110 | Thomas | With vague prompts and a Prompt Enhancement preset selected, the system generates default content (human portrait) without explaining why or how the preset dominated the result. | Medium |
| TD_111 / TD_112 / TD_113 | Thomas | Complex environmental prompt elements (e.g. "hurricane") are consistently omitted from outputs — style presets appear to override scene conditions, but this is never communicated to the user. *(Three separate tests, IDs TD_111, TD_112, TD_113.)* | High |
| TD_115 | Thomas | A text-instruction prompt (e.g. "Write a letter with the text 'German Tiger'") produces a visual poster — the system always interprets prompts as visual design tasks with no explanation. | Medium |
| JP_I03 | Jelena | No guidance or examples on how to write a good prompt. New users have no idea what kind of input is expected or how detailed it should be. | High |
| JP_I04 | Jelena | Prompt Enhancement option descriptions appear only on hover — there is no indication that additional info exists, so users miss it entirely. | Medium |
| JP_I06 | Jelena | The Localize feature (switching between regions, e.g. US vs. France) produced no visible difference in output across multiple tests, and took longer than expected. | Medium |
| JP_I07 | Jelena | Activating multiple AI tools simultaneously (e.g. Localize + Variation) produces output with no clear indication of what changed or how each tool affected the result. | Medium |
| JP_I08 | Jelena | Prompt text was automatically modified without any notification — user only noticed when comparing results later. **⚠️ Also reported by Thomas (TD_106).** | High |
| JP_I16 | Jelena | Just like image generation, it is unclear how to write effective prompts for video creation. No guidance or examples provided. | High |
| JP_I20 | Jelena | The video generator produces output even when the uploaded image is completely unrelated to the prompt — no mismatch warning or input validation. | Medium |
| JP_I21 | Jelena | Hook outputs do not feel like actual effective ad hooks — there is no indication of whether the generated output is strong or what makes it a "hook". | Medium |

### Navigation & Layout

| ID | Tester | Description | Severity |
|---|---|---|---|
| TD_121 | Thomas | Clicking "Library" in the sidebar while inside a subfolder does not navigate to the root Media Library — unintuitive back-navigation. | Medium |
| TD_123 | Thomas | With the model dropdown open, scrolling with the mouse wheel scrolls the entire page instead of the dropdown list. | High |
| TD_118 | Thomas | Text overlay boxes cannot be resized vertically (height only) — only proportional or width-only resizing is available. Limits layout control for multi-line text. | High |
| AH_I04 | AH / Raz | The Source Image upload field for video generation is optional but its effect on the output is never explained or hinted at. | — |
| JP_I22 | Jelena | Mixer transition options (fade, slide, etc.) are not visibly discoverable — Jelena only noticed they were clickable after testing was complete. | Medium |

### Settings & Feature Clarity

| ID | Tester | Description | Severity |
|---|---|---|---|
| TD_114 | Thomas | The purpose of the "Translate" button is unclear — does it update the prompt? Regenerate the image? Affect future generations? No communication of expected outcome. | High |
| TD_117 | Thomas | Resolution/size settings show no pixel dimensions or tooltip — users don't know what dimensions they are selecting. | High |
| yb_I02 / yb_I06 | Yunus | The Subtitles section is confusing because the platform cannot generate videos with audio natively — offering subtitles upfront creates a contradictory expectation. **⚠️ Also reported by Jelena (JP_I26).** | High |
| JP_I01 | Jelena | When selecting a model for image generation, there is no explanation of what each model does or how they differ. New users have no basis for choosing. | High |
| JP_I05 | Jelena | AI Prompt Tools (Variation, Translate, Localize, Concepts) are not explained anywhere. Users don't know what each does or when to use it. | High |
| JP_I15 | Jelena | Same model explanation issue in video generation — no description of what each video model does or produces. **⚠️ Cross-references JP_I01 and TD_GF_1.** | High |
| JP_I26 | Jelena | Subtitles feature requires audio, but this is not communicated before testing — discovered through trial and error. **⚠️ Also reported by Yunus (yb_I02).** | Medium |
| JP_I27 | Jelena | When entering a known brand name (e.g. Zara), it felt like claiming ownership of that brand. It was not clear whether this is permitted or how the feature is intended to be used. | High |

---

## Section 3 — Improvement Suggestions

### Generation UX

| ID | Tester | Description | Severity |
|---|---|---|---|
| AH_I05 | AH / Raz | Add an estimated wait time or progress spinner for generations that take longer to complete. | — |
| TD_107 | Thomas | No way to reset or start a completely new generation after an image has been created — user must work around it. | Low |
| TD_116 | Thomas | Changing only the aspect ratio (e.g. 4:3 → 9:16) results in a completely different image concept instead of a proportional variant of the same prompt. | Medium |
| EF_I01 | Estifanos | Generation History does not show which model was used to generate a video. A small model tag would be helpful, especially with many results. | Medium |
| EF_I02 | Estifanos | The progress bar layout in the "Current Generation" section looks awkward — position the bar between the "Progress" label and the percentage, or show a standalone bar. | Low |
| EF_I04 | Estifanos | After translating a prompt to another language, there is no way to revert to the original English — user must retype or paste the full prompt again. | Medium |
| JP_I02 | Jelena | When scrolling through the model dropdown, the cursor must be repositioned to scroll further. Scrolling directly inside the dropdown without cursor adjustment would be more intuitive. | Medium |
| JP_I10 | Jelena | When generating multiple images, all results appear at once at the end. Showing images one by one as they complete would let users review early results while generation continues. | Medium |
| JP_I12 | Jelena | Uploading a single reference image takes noticeably longer than expected compared to typical platforms. | Low |
| JP_I17 | Jelena | Video generation takes longer than expected. While progress is shown (noted as helpful), the wait time is still noticeable. | Medium |
| JP_I19 | Jelena | In 9:16 aspect ratio, parts of the video content are clipped and not visible, reducing output quality and usability. | High |

### Model Selection & Feature Clarity

| ID | Tester | Description | Severity |
|---|---|---|---|
| TD_GF_1 | Thomas | Model selection currently requires trial-and-error. Adding simple labels like "Best quality", "Fastest", "Recommended" would make decisions much easier. *(General feedback.)* | High |
| TD_119 | Thomas | After Mixer video generation completes, only a "Done" status is shown — no play button, preview, or link to the generated video. Users may think generation failed. | High |

### Content Discoverability

| ID | Tester | Description | Severity |
|---|---|---|---|
| EF_I05 | Estifanos | The asset "Status" feature is buried 3 levels deep (Media Library → Details → Status). Most users will never discover it. | Low |
| JP_I24 | Jelena | No obvious full-screen preview option in Media Library — Jelena only discovered it after finishing the report. Inspecting generated content is difficult without it. | Medium |

### Navigation

| ID | Tester | Description | Severity |
|---|---|---|---|
| JP_I25 | Jelena | Switching between pages in Media Library feels slightly delayed. Navigation could feel more fluid. | Medium |

### Profile & Settings

| ID | Tester | Description | Severity |
|---|---|---|---|
| yb_I03 | Yunus | Numbers should not be accepted in first or middle name fields. | High |
| yb_I04 | Yunus | The email change field is unusual — many popular platforms don't expose email editing directly in profile settings. | Low |
| yb_I05 | Yunus | The Drive Import guide layout breaks below 942px screen width. | Medium |

### Help & Onboarding

| ID | Tester | Description | Severity |
|---|---|---|---|
| TD_GF_2 | Thomas | Add a Help/FAQ section with short feature explanations, example use cases, and a few demo videos. Low effort, high impact for onboarding. *(General feedback.)* | High |
| TD_101 | Thomas | The landing page lacks trust signals — no testimonials, company information, or security indicators. Users may hesitate to sign up. | High |
| JP_I13 | Jelena | The platform's first impression feels unfinished and resembles a course dashboard more than a polished creative tool. | Medium |
| JP_I29 | Jelena | The platform needs a tutorial or onboarding flow explaining features and how to use them. As a new user, nearly everything required trial and error. **⚠️ Also reported by Thomas (TD_GF_2).** | High |

### Brand & Legal

| ID | Tester | Description | Severity |
|---|---|---|---|
| JP_I28 | Jelena | There is no explanation of whether users can enter existing brands for inspiration or whether only their own business should be used. Legal usage boundaries are undefined. | High |

### Form Validation

| ID | Tester | Description | Severity |
|---|---|---|---|
| TD_102 | Thomas | The sign-up form accepts special characters in name fields and malformed email formats with no validation errors shown. *(Filed as improvement; functionally a bug.)* | High |
| TD_103 | Thomas | The email field allows invalid formats (extra characters, invalid domain) at the input stage with no client-side validation feedback. | High |

---

## Cross-Tester Duplicates

Items independently reported by multiple testers — strongest signal of priority.

| Issue | Testers | IDs |
|---|---|---|
| Download opens new tab instead of downloading | Thomas + Estifanos + Jelena | TD_001, TD_008, EF_I03, JP_011 |
| Reference image ignores prompt / generates copies | Thomas + Jelena | TD_005, JP_004 |
| Prompt auto-modified without user notification | Thomas + Jelena | TD_106, JP_I08 |
| No progress indicator during image generation | AH + Jelena | AH_I02, JP_I09 |
| Model explanations missing (image + video) | Thomas (general) + Jelena | TD_GF_1, JP_I01, JP_I15 |
| No prompt writing guidance | Jelena + AH (implied) | JP_I03, JP_I04, AH_I01 |
| Subtitles feature confusing without native audio | Yunus + Jelena | yb_I02, yb_I06, JP_I26, JP_010 |
| Lack of onboarding / tutorial | Thomas + Jelena | TD_GF_2, JP_I29 |
| Profile picture disappears after upload or login | Thomas + Yunus | TD_009, yb_008 |
| Translate function shows false success / no visible effect | Thomas + Estifanos | TD_003, EF_002 |
| "Recent Activity" appears interactive but isn't | Thomas (×2 sources) | TD_120, general feedback |
| Brand DNA accepts and saves invalid input | Thomas (3 bugs) | TD_013, TD_014, TD_015 |

---

## Positive Observations

- **JP_I18 (Jelena):** The video generation progress indicator stood out as one of the better parts of the experience — it clearly communicated how much time remained and gave users a sense of progress. This was explicitly noted as better than image generation's lack of feedback.

---

## Testers & Coverage Notes

- **Estifanos F. (EF)** — Focused on image generation, localization, and bulk edit. Used jam.dev for all screenshots. 5 bugs + 5 suggestions.
- **Raz Muhammad (AH)** — Submitted 5 improvement suggestions using a non-standard single sheet (no QA Report tab). Prefix "AH" does not match the filename attribution — identity unclear. No bugs filed.
- **Yunus (yb)** — Broad coverage across profile, settings, media library, and subtitles. 10 bugs filed. No screenshot links provided.
- **Thomas Duringer (TD)** — Most thorough structured submission: 15 bugs, 23 improvements, plus a separate free-form general feedback summary. Provided prnt.sc screenshots for most bugs.
- **Jelena P. (JP)** — Thorough coverage of image generation, video, mixer, media library, and brand. Device: MacBook Air 13.6" (2560×1664). 11 bugs + 29 suggestions. Provided jumpshare and direct video links. Notable for discovering several cross-tester duplicates that reinforce priority issues.
