# Version history

## v7 — 2026-12-19
- One-time patch-log box: after an update, a short "what's new" message shows once; tapping acknowledge hides it until the next version. First-time users don't see it.

## v6 — 2026-12-17
- Tapping "แชร์ข้อความ" (Share) now closes the camera automatically to save battery.
- Removed the DO / SC mode buttons at the top — the job type is already chosen in the share sheet, so scanning no longer needs a mode up front. SPXTH parcels are still grouped at the end of a DO share.

## 2026-12-14
- License switched to plain MIT; README added with the project story.

## v5 — 2026-11-26
- Parcel-number validation: accepts SPX `TH…` / `SPXTH…`, J&T `JTTH…`, and 12-digit numbers starting 62 / 82 / 86 / 91. Non-parcel codes get a distinct buzz and red flash and are skipped.
- SPXTH parcels are flagged for a separate Drop-off round and grouped at the end of the shared DO message.

## v4 — 2026-11-26
- WhatsApp direct-send: the destination number is entered once and stored only in the device's localStorage (never in code or this repo), shown masked, with change/delete supported.

## v3 — 2026-11-26
- Camera stays off until opened, with a big stop-camera button under the viewfinder.
- WhatsApp share sheet (DO big / SC) with a DO/SC header line in the shared message.

## v2 — 2026-11-26
- Rebuilt scanner: live camera via getUserMedia + BarcodeDetector, Chrono Trigger menu theme.

## 2026-10-28
- Initial upload.
