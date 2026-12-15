# PEGASUS Smart Factory

[เปิดเดโม](https://nattapol-iot.github.io/pegasus-smart-factory-demo/) · [หมวดความสูญเสีย](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/master/loss-category) · [ภาพรวมการผลิต](https://nattapol-iot.github.io/pegasus-smart-factory-demo/#/production/overview)

เดโมใช้ข้อมูลโรงงานสมมติ เปิดในเบราว์เซอร์ได้ทันที เลือกภาษาไทยที่ปุ่มรูปโลก มุมขวาบนมีปุ่ม **Demo** สำหรับดูคู่มือ

## ลองใช้งาน

1. เปิด **Production Overview** แล้วเลือก **3D layout** ลากเพื่อหมุนผัง จากนั้นเลือกเครื่องเพื่อดู OEE การเดินเครื่อง และจำนวนชิ้นงาน
2. ไปที่ **Master Management → Loss Category** แล้วเพิ่มหมวด `wait-crane` ชื่อ `Waiting for crane` ตั้งกลุ่มเป็น **Material** และเปิด **Problem required**
3. ไปที่ **Production Report** เลือกวันที่เมื่อวานและกะกลางวัน กดดินสอในแถวแรก เลือก **Breakdown** เลือกเครื่องและหมวดที่เพิ่งเพิ่ม ระบุ 5 นาทีและบันทึกรายละเอียดปัญหา
4. ตรวจรายการใน **Manual records** และดูผลรวมรายเดือน จากนั้นกด **Export** เพื่อดาวน์โหลด Excel หรือ CSV
5. เปิด **Tool Counter → Tool detail** ทดลองเปลี่ยนเครื่องมือ แล้วตรวจประวัติใน **Change history** หรือลองรับทราบเหตุใน **Alarm Log**
6. หากต้องการเริ่มใหม่ เลือก **Administrator → Reset demo** แล้วยืนยัน

ข้อมูลที่แก้ไขจะอยู่ในเบราว์เซอร์ของผู้ทดลองแต่ละคนเท่านั้น กรุณาใช้ข้อมูลสมมติ ระบบจำลองคำสั่งเครื่องจักรและการส่งรายงาน ไม่มีการส่งคำสั่งหรืออีเมลจริง การออก PDF ใช้คำสั่งบันทึกเป็น PDF ในหน้าต่างพิมพ์

## English

Open the [interactive demo](https://nattapol-iot.github.io/pegasus-smart-factory-demo/) and select **Demo** for a walkthrough. All equipment and records are fictional. Changes are saved in this browser. Use **Administrator → Reset demo** to start again. Do not enter private information.

[Third-party notices](LICENSES.txt)
