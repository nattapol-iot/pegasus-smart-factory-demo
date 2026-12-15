# PEGASUS Smart Factory

[เปิดเดโม](https://nattapol-iot.github.io/pegasus-smart-factory-demo/) · [หมวดความสูญเสีย](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/master/loss-category) · [ภาพรวมการผลิต](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/production/overview)

เดโมใช้ข้อมูลโรงงานสมมติ เปิดในเบราว์เซอร์ได้ทันที เลือกภาษาไทยที่ปุ่มรูปโลก มุมขวาบนมีปุ่ม **Demo** สำหรับดูคู่มือ

## ลองใช้งาน

1. เปิด [ภาพรวมการผลิต](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/production/overview) แล้วเลือก **ผัง 3 มิติ** ลากเพื่อหมุนผัง เลือกเครื่องเพื่อดู OEE และจำนวนชิ้นงาน
2. เปิด [หมวดความสูญเสีย](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/master/loss-category) แล้วเพิ่มรหัส `wait-crane` ชื่อ `Waiting for crane` ตั้งกลุ่มเป็น **วัสดุ** และเลือก **ต้องระบุปัญหา** บนมือถือแตะรหัสในตารางเพื่อแก้ไขได้
3. เปิด [รายงานการผลิต](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/production/report) เลือกเมื่อวานและกะกลางวัน แตะช่วงเวลาแรก แล้วเลือก **เครื่องเสีย** เลือกเครื่องจักรและหมวดที่เพิ่งเพิ่ม กรอก 5 นาที ระบุปัญหา แล้วบันทึก
4. ดู **รายการที่บันทึกเอง** แล้วเปิด **รายงานรายเดือน** เลื่อนลงไปที่ตาราง **เวลาสูญเสียแยกตามหมวด** ตรวจยอด 5 นาทีของรหัส `wait-crane` แล้วเลือก **ส่งออก** ที่ตารางนั้นเพื่อดาวน์โหลด Excel หรือ CSV
5. เปิด [สรุปตัวชี้วัด KPI](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/analysis/kpi-scorecard) แล้วเลือก **ส่งออก PDF** เพื่อดาวน์โหลดตารางและกราฟย้อนหลัง 6 เดือน หรือเปิด [ศูนย์รายงาน](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/analysis/report-center) แล้วกดปุ่ม ▶ ที่รายงานรายวัน
6. ที่ [ตัวนับอายุเครื่องมือ](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/analysis/tool-counter) เลือก **รายละเอียดเครื่องมือ** ทดลองเปลี่ยนเครื่องมือ แล้วดูประวัติการเปลี่ยน หรือลองรับทราบเหตุใน [รายการแจ้งเตือน](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/alarm/log)
7. หากต้องการเริ่มใหม่ เลือก **Administrator → คืนค่าข้อมูลตัวอย่าง** แล้วยืนยัน คำสั่งนี้ล้างรายการที่แก้ไขทั้งหมดในเดโมบนเบราว์เซอร์นั้น

ข้อมูลที่แก้ไขจะอยู่ในเบราว์เซอร์ของผู้ทดลองแต่ละคนเท่านั้น กรุณาใช้ข้อมูลสมมติ ระบบจำลองคำสั่งเครื่องจักรและการส่งรายงาน ไม่มีการส่งคำสั่งหรืออีเมลจริง หาก PDF มีอักขระที่ฟอนต์ไม่รองรับ ให้ใช้ปุ่ม **พิมพ์** แล้วเลือกบันทึกเป็น PDF

## English

Open the [interactive demo](https://nattapol-iot.github.io/pegasus-smart-factory-demo/) and select **Demo** for a walkthrough. All equipment and records are fictional. Changes are saved in this browser. Use **Administrator → Reset demo** to start again. Do not enter private information.

[Third-party notices](LICENSES.txt)
