# วิธีการแก้ไขปัญหา

---
### หากโยน Script แล้วไม่สามารถเข้า Router ได้ทำอย่างไร
> ถ้ามีการโยน Script แล้วหากสัญญาณซิมอ่อน, ไม่สามารถออกเน็ตได้ หรือ package ไม่ถึงในการตอบกลับไปยัง HQ Router จะทำการ Restart อัตโนมัติ ให้รอสักครู่ประมาณ 2-3 นาที
### Script การทำงานเป็นอย่างไร
> การทำงานจะทำงานผ่าน Automate Task โดยใช้ crontab ของ Unix บน Router เอง โดยการทำงานมีดังนี้
> * chkservice.sh : เช็คการทำงานของ IPSec, Sim Signal ทุกๆ 9 โมงเช้าของทุกวัน
> * ipsec_check.sh : เช็คการทำการของ IPSec, Sim Signal ทุกๆนาที
### Script นี้ใช้ภาษาอะไรพัฒนา
> Script ทั้งหมดนี้ใช่ภาษา Bash Script หรือ Shell Script สามารถ Run ได้เฉพาะ Linux OS เท่านั้น
