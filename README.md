# SPX Scanner

Free standalone web app for small parcel-shop operators in Thailand to scan
drop-off (DO) and self-collection (SC) parcels with a phone camera.
No install, no account — open the page and scan.

**Use it:** https://dadadecodes.github.io/spx-scanner/

เว็บสแกนพัสดุฟรีสำหรับร้านรับส่งพัสดุ ใช้กล้องมือถือสแกนงาน Drop-off /
Self-Collection ได้เลย ไม่ต้องติดตั้ง ไม่ต้องสมัครบัญชี

I maintain SPX Scanner, a free standalone web app (no install, no account) for small parcel-shop operators in Thailand to scan drop-off and self-collection parcels with a phone camera. The carrier provides no dedicated scanning app for partner shops here, so I built this to help fellow operators and save work time. It validates tracking formats (SPX, SPXTH, J&T, Shopee), flags duplicates and invalid codes, separates SPXTH into its own round, and shares clean lists via WhatsApp.

## What it does

- Scans parcel barcodes/QR codes in the browser (camera opens only when you tap)
- Validates carrier tracking-number formats (SPX, SPXTH, J&T, Shopee)
- Flags duplicates and codes that are not parcel numbers
- Separates SPXTH parcels into their own round, with a warning
- Shares clean DO/SC tracking lists via WhatsApp
- Runs fully in the browser; your settings stay in your phone's local storage

## Why

Built from daily use at a parcel shop in Chiang Rai and shared free so fellow
operators doing the same job can use it on any phone.

## Why no APK (yet)?

The scanner is still in real-world testing at the shop, and so far the web
version has turned out to be convenient and lightweight — nothing to
install, nothing taking up space on the phone, and updates arrive on their
own. So there is no APK for now.

If you would like an APK version, speak up — open an issue and let me know.
If enough people want one, it can happen.

ยังไม่ทำเป็น APK เพราะตอนนี้ยังอยู่ในขั้นตอนทดสอบการใช้งานจริงที่หน้าร้าน
และพบว่าการใช้งานผ่านหน้าเว็บก็สะดวกดี เบาเครื่อง ไม่ต้องติดตั้ง
ไม่เปลืองพื้นที่มือถือ อัปเดตเองอัตโนมัติ

แต่ถ้าใครต้องการเวอร์ชัน APK ส่งเสียงมาได้เลย เปิด issue บอกกันไว้
ถ้ามีคนอยากได้มากพอ ก็ทำขึ้นมาได้ครับ

## License

MIT — free to use, copy, modify and share. See [LICENSE](LICENSE).
