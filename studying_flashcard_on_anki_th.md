[English](./index.md) | **ภาษาไทย**
# การใช้งาน flashcard ผ่านแอปพลิเคชั่น Anki
## รู้จัก Anki
### Anki คืออะไร
Anki คือแอปพลิเคชั่น flashcard ที่ใช้หลักการ spaced repitition ซึ่งเป็นระบบจัดตารางทบทวน flashcard ที่ช่วยให้จดจำได้ดียิ่งขึ้น
### Anki ใช้งานได้ฟรีหรือไม่ สามารถดาวน์โหลดได้ที่ไหน
Anki ใน PC (Windows/macOS/Linux) และ Android สามารถใช้งานได้ฟรี ส่วนใน iOS เป็นแอปพลิเคชั่นเสียเงิน ราคา 999 บาท
#### Link สำหรับดาวน์โหลด Anki
* [PC](https://apps.ankiweb.net/#downloads)
* [Android](https://play.google.com/store/apps/details?id=com.ichi2.anki)
* [iOS](https://apps.apple.com/th/app/ankimobile-flashcards/id373493387)
นอกจากนี้ยังสามารถใช้งานบนเว็บไซต์ได้ที่ [AnkiWeb](https://ankiweb.net) (บน iOS ก็สามารถใช้งานบนเว็บไซต์ผ่าน browser ได้) แต่จำเป็นสมัคร account และอัปโหลด deck ผ่านแอปพลิเคชั่นก่อน
### การใช้งาน  Anki จำเป็นต้องสมัคร account หรือไม่
ไม่จำเป็นต้องสมัครสมาชิกสำหรับการใช้งานแอปพลิเคชั่น แต่การสมัครสมาชิกจะทำให้สามารถข้อมูล sync กับอุปกรณ์เครื่องอื่นที่ log in ไว้ได้ ส่วนการใช้งานบนเว็บไซต์ (AnkiWeb) ต้องสมัครสมาชิก
## เริ่มต้นใช้งาน Anki
### การ  import deck (สาธิตผ่าน macOS)
หลังจากดาวน์โหลดและติดตั้ง Anki เรียบร้อยแล้ว เมื่อเปิดแอปขึ้นมาจะมีแค่ deck `Default` ซึ่งยังไม่มีข้อมูลอะไร ต้อง import deck ที่มีข้อมูลก่อนจึงจะสามารถใช้งาน flashcard ได้
![รูป Anki เมื่อเปิดขึ้นครั้งแรกหลังจากการติดตั้ง](./image/anki_first.png)
ในการสาธิตนี้จะใช้ deck [Let's Learn Mandarin - Book 5 (คลิกเพื่อดาวน์โหลด)](https://drive.google.com/uc?export=download&id=1zb5hw5n_ElKeoFjs2mKTYQYEPJcAmct2) เพื่อนำมา import การ import ทำได้โดยการกดปุ่ม `Import File`
![รุปปุ่ม import file Anki](./image/anki_import_file.png)จากนั้นเลือกไฟล์ที่ต้องการ (ในที่นี้คือ `Let's Learn Mandarin - Book 5.apkg`) ที่ได้ดาวน์โหลดมา
![รูปเลือกไฟล์เพื่อ import deck](./image/finder_select_file.png)
เมื่อเลือกไฟล์แล้วกด `Import`
![รูป import deck Anki](./image/anki_import_deck.png)
จะได้หน้า `Overview` ขึ้นมา สามารถกดปิดไปได้เลย
![รูป overview หลังจาก import deck Anki](./image/anki_import_overview.png)
deck ที่ import มาเสร็จแล้วจะแสดงผลขึ้นมาแบบนี้ เนื่องจาก deck `Let's Learn Mandarin` เป็น deck ที่แบ่งเป็น deck ย่อย แต่ในที่นี้มีเพียง `Book 5` การเข้าใช้งานจึงเลือก `Book 5` หากมี deck ย่อยอื่นๆ เช่น `Book 1`, `Book 2`, `Book 3` ก็สามารถเลือกใช้งานเฉพาะ deck ย่อยนั้นๆ ได้ ส่วนถ้าอยากใช้งานแบบ deck ใหญ่ซึ่งได้รวม deck ย่อยๆ ทั้งหมด ก็สามารถเลือกใช้งาน deck ใหญ่ `Let's Learn Mandarin` ได้เช่นกัน
![รูป Anki แสดง deck ที่ได้ import มาแล้ว](./image/anki_show_deck.png)
### เปิดระบบจัดตารางทบทวน FSRS
Anki มี algorithm **FSRS** (Free Spaced Repetition Scheduler) ซึ่งช่วยในการจัดตารางการทบทวนแบบ spaced repetition ซึ่งช่วยให้สามารถจดจำได้ดีขึ้น FSRS ไม่ได้เปิดใช้งานมาให้ตั้งแต่แรก จึงแนะนำให้กดเปิด โดยขั้นตอนแรกให้กดรูปฟันเฟือง
![รูปเลือกรูปฟันเฟือง Anki](./image/anki_deck_gear.png)
จากนั้นจะมีตัวเลือกขึ้นมา ให้เลือก `Options`
![รูปเลือก Options หลังจากกดปุ่มฟันเฟือง Anki](./image/anki_gear_option.png)
จะได้หน้าต่าง `Option` ขึ้นมา จากนั้นให้เลื่อนลงไปยังคำว่า **FSRS** แล้วกดเปิด จากนั้นให้กด `Save`
![รูปเปิดใช้งาน FSRS Anki](./image/anki_enable_fsrs.gif)
FSRS มีระบบ *Optimize* ซึ่งช่วยปรับปรุงการทบทวนจากบันทึกการใช้งาน flashcard ที่ผ่านมา Anki ได้แนะนำให้กดปุ่ม `Optimize Current Preset` ทุกๆ เดือน สามารถศึกษาเกี่ยวกับ FSRS เพิ่มเติมได้ที่ link นี้ [FAQ about FSRS](https://docs.ankiweb.net/faqs/frequently-asked-questions-about-fsrs) และ [Algorithm used in Anki](https://docs.ankiweb.net/faqs/what-spaced-repetition-algorithm#fsrs)
## การทบทวน flashcard ใน Anki
 กดเลือก deck ที่ต้องการที่จะใช้งาน flashcard ในที่นี้คือ deck `Let's Learn Mandarin - Book 5`
![รูปเลือก deck เพื่อนำมาใช้งาน flashcard Anki](./image/anki_select_deck.png)
จะได้หน้าต่างแสดงรายละเอียดการทบทวนของ deck ขึ้นมา ให้กด `Study Now`
![รูปแสดงรายละเอียดการทบทวนของ deck Anki](./image/anki_review_summary.png)
เมื่อกด `Study Now` แล้วจะมี flashcard ขึ้นมา โครงสร้าง flashcard ใน Anki มีหลากหลายแบบ แต่ใน deck `Let's Learn Mandarin 5 - Book 5` ที่ได้นำมาสาธิตนี้ ด้านหน้าของ flashcard  จะเป็นคำศัพท์ที่มีตัวอย่างการใช้งานในประโยค ซึ่งคำศัพท์จะทำตัวเน้นสีน้ำเงินไว้ เมื่อดูเสร็จแล้วให้กด `Show Answer` หรือปุ่ม `Spacebar` บนคีย์บอร์ด flashcard จะพลิกไปด้านหลัง
![รูปแสดงด้านหน้าของ flashcard Anki](./image/anki_card_front.png)
ใน deck นี้ โครงสร้างด้านหลังของ flashcard จะเป็นคำศัพท์ในรูปแบบอักษรจีน พินอิน ความหมายภาษาอังกฤษ ตัวอย่างคำศัพท์ในประโยค ความหมายประโยคภาษาอังกฤษ ปุ่มเล่นเสียงคำศัพท์และประโยค เมื่อดู flashcard เสร็จแล้วจะมีปุ่มให้กดบันทึกว่าจำได้หรือไม่ซึ่งมีทั้งหมด 4 ปุ่ม โดยแบ่งเป็นปุ่มจำไม่ได้ 1 ปุ่ม คือปุ่ม `Again` สามารถใช้ปุ่มเลข `1` บนคีย์บอร์ดได้ ส่วนปุ่มจำได้จะมีทั้งหมด 3 ปุ่ม แบ่งตามระดับการจำได้ ได้แก่ `Hard` (ปุ่มเลข  `2` บนคีย์บอร์ด), `Good` (ปุ่มเลข `3`, `Spacebar` หรือ `Enter` บนคีย์บอร์ด) และ `Easy` (ปุ่มเลข `4` บนคีย์บอร์ด)
**สำคัญมาก: ไม่ควรกดปุ่ม `Hard` หากจำไม่ได้ เพราะอาจทำให้การจัดตารางทบทวนไม่ถูกต้องได้ จึงแนะนำให้ใช้เพียงแค่ 2 ปุ่ม คือปุ่ม `Again` และ `Good` สำหรับบันทึกว่าจำได้หรือไม่ก็เพียงพอแล้ว**
![รูปแสดงด้านหลังของ flashcard Anki](./image/anki_card_back.png)
เมื่อบันทึกเสร็จแล้วจะขึ้น flashcard ใบถัดไป สามารถทำตามขั้นตอนเดิมเพื่อทบทวน flashcard ได้เลย ค่าตั้งต้น Anki จะแนะนำ flashcard ใบใหม่มาให้ 20 ใบต่อวัน หากต้องการเพิ่มหรือลดสามารถกดปุ่มฟันเฟือนของ deck เลือก `Options` แล้วปรับจำนวนการแนะนำ flashcard ใหม่ตามต้องการได้
## การใช้งานหลายเครื่องหรือการใช้งานบนเว็บ (ต้องสมัคร account)
หากต้องการใช้งาน Anki บนอุปกรณ์หลายเครื่อง เช่น ใช้งานบนโทรศัพท์มือถือเวลาอยู่นอกบ้านหรืออยู่บนรถสาธารณะ ร่วมกับใช้งานผ่าน PC เมื่ออยู่บ้าน ซึ่งจะช่วยทำให้การทบทวนสะดวกสามารถทำได้ทุกวัน ใช้งานได้ในช่วงเวลาและสถานที่ต่างๆ ได้อย่างยืดหยุ่น สามารถทำได้ด้วยการสมัคร account แล้วนำไป log in ในอุปกรณ์เครื่องที่ต้องการจะใช้งาน การสมัคร account สามารถสมัครได้ตาม link นี้ [Sign Up](https://ankiweb.net/account/signup) หรือหากกดปุ่ม `Sync` จะมีหน้าต่างขึ้นมาให้ log in ก็สามารถกด link sign up ในนั้นได้เช่นกัน
![ รูปปุ่ม Sync Anki](./image/anki_sync.png)
เมื่อสมัคร account เสร็จแล้วให้ทำการ log in ระบบจะดำเนินการอัปโหลดข้อมูล ข้อมูลเหล่านี้จะ sync ในอุปกรณ์เครื่องอื่นๆ หรือ [AnkiWeb](https://ankiweb.net) ที่ log in ไว้ด้วย account เดียวกัน
การ sync ข้อมูลระหว่างอุปกรณ์สามารถทำได้ด้วยการกดปุ่ม `Sync` หรือเมื่อปิดแอปพลิเคชั่นใน PC จะมีการ sync อัตโนมัติ อย่างไรก็ตามแนะนำให้กด `Sync` ด้วยตนเองทุกครั้งหลักทบทวนเสร็จหรือหลัง import deck เพื่อทำให้ข้อมูลในอุปกรณ์ต่างๆ เชื่อมต่อกันเป็นปัจจุบัน รวมถึงเมื่อเปิดแอปพลิเคชั่นในอุปกรณ์เครื่องอื่นก็ควรกด `Sync` เพื่อดาวน์โหลดข้อมูลล่าสุดเช่นกัน
![รูปหน้า log in Anki](./image/anki_login.png)
## แนะนำ deck สำหรับเรียนภาษาจีน
AnkiWeb มีระบบ [Anki Shared Deck](https://ankiweb.net/shared/decks) ซึ่งทำให้ผู้ใช้สามารถแชร์ deck ที่ตัวเองทำกับผู้อื่นแล้วดาวน์โหลดไปใช้งานได้
shared deck สำหรับเรียนภาษาจีนที่มีคำศัพท์พร้อมตัวอย่างการใช้งานในประโยคส่วนใหญ่เป็น deck ที่ใช้ภาษาจีนตัวย่อ ไม่ค่อยมี deck ที่ใช้ภาษาจีนตัวเต็มจีนตัวเต็มนัก แต่ก็สามารถใช้เรียนภาษาจีนได้เช่นกัน ใน shared deck มี deck ที่ต้นฉบับเป็นภาษาจีนตัวย่อแต่ว่าสามารถเปลี่ยนเป็นจีนตัวเต็มได้ เช่น [HSK (ระบบเก่า 2.0)](https://ankiweb.net/shared/by-author/132435921) ส่วน deck [HSK (ระบบใหม่ 3.0)](https://ankiweb.net/shared/by-author/801432412) ณ ปัจจุบัน ยังไม่มี deck ที่สามารถเปลี่ยนเป็นภาษาจีนตัวเต็มได้
### วิธีเปลี่ยนภาษาจีนตัวย่อเป็นภาษาจีนตัวเต็มใน deck HSK (ระบบเก่า 2.0)
เมื่อ import deck `HSK (ระบบเก่า 2.0)` แล้วให้กดที่ชื่อ deck เพื่อเข้าหน้ารายละเอียดการทบทวน
![รูปกดชื่อ deck HSK Anki](./image/anki_deck_hsk.png)จากนั้นให้กด `Browse`
![รูปกดปุ่ม Browse deck HSK (ระบบเก่า 2.0) Anki](./image/anki_deck_hsk_browse.png)เมื่อเข้าหน้า *Browse* มาแล้วให้กดปุ่ม `Cards...`
![รูปกดปุ่ม Cards... ในหน้า Browse ของ deck HSK (ระบบเก่า 2.0) Anki](./image/anki_browse_card.png)
เมื่อเปิดหน้า *Card* ขึ้นมาให้แก้ไขข้อความจาก `Simplified` → `Traditional` และ `SentenceSimplified` → `SentenceTraditional` เมื่อแก้แล้วจะได้ดังรูปนี้
![รูปแก้ไขข้อความ Front Template ในหน้า Card Anki](./image/anki_card_template_front.png)
จากนั้นกดปุ่ม `Back Template` เพื่อพลิกไปด้านหลังและแก้ไขข้อความจาก จาก `Simplified` → `Traditional` และ `SentenceSimplified` → `SentenceTraditional` เหมือนด้านหน้า เสร็จแล้วจึงกด `Save` และปิดหน้าต่าง *Browse* ได้เลย เท่านี้ก็เสร็จสิ้นแล้วสำหรับการเปลี่ยนภาษาจีนตัวย่อเป็นภาษาจีนตัวเต็มใน deck `HSK (ระบบเก่า 2.0)` สามารถเริ่มการทบทวน deck นี้ได้ตามสะดวก
![รูปแก้ไขข้อความ Back Template ในหน้า Card Anki](./image/anki_card_template_back.png)
