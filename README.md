# Coffee Bean Quality Detection (ENGSE601 · T10)

โปรแกรมตรวจจับและจำแนกคุณภาพเมล็ดกาแฟสารแบบเรียลไทม์ด้วยแบบจำลอง YOLO26 ขณะเมล็ดเคลื่อนผ่านกล้องบนชุดคัดแยก 4 สเตชั่น แล้วส่งสัญญาณ 0/1 ผ่าน USB Serial ให้หัวเป่าลมคัดเมล็ดเสียออก พร้อม Dashboard แสดงจำนวนเมล็ดดี/เสียและสาเหตุของเมล็ดเสีย

## ทีม

| ชื่อ-สกุล | GitHub | หน้าที่ |
|---|---|---|
| สาริศา ถวัลย์วราศักดิ์ | `O0MlM` | ทุกส่วน (ทำโครงงานคนเดียว) |

## เทคโนโลยี

Python · PyTorch · Ultralytics YOLO26 · OpenCV · pySerial · FastAPI · SQLite · Chart.js · Label Studio

## เอกสาร

| เอกสาร | ไฟล์ |
|---|---|
| แบบเสนอโครงงาน | `docs/srs/proposal.pdf` |
| SRS | `docs/srs/SRS-T10.docx` / `.pdf` |
| เอกสารออกแบบ | `docs/design/SDD-T10.docx` / `.pdf` · `docs/design/openapi.yaml` |
| V&V Profile | `docs/vv/00-vv-profile.md` |
| ใบงานครั้งที่ 1 | `docs/vv/01-case-analysis.pdf` |
| V&V Strategy | `docs/vv/02-vv-strategy.md` |
| จุดตรวจ CP1–CP5 | `docs/vv/cp1/` … `docs/vv/cp5/` |
