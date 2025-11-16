## AchieveHub 2.0

## สรุป Architecture ฟังก์ชันและขั้นตอนการทํางาน ของระบบ พร้อมไดอะแกรม
### ภาพรวมสถาปัตยกรรมของระบบ (System Architecture Overview)
> <img width="900" height="600" alt="Workflow AchieveHub (4)" src="https://github.com/user-attachments/assets/c11f954b-0b36-4155-a30a-fc6a2c97dcba" />

AchieveHub 2.0 เป็นระบบเว็บไซต์สำหรับนักศึกษาและอาจารย์ในสาขาวิทยาการคอมพิวเตอร์ ใช้ในการจัดการกิจกรรม (Activities Management) และติดตามการเข้าร่วมกิจกรรมของนักศึกษาโดยรวม > ระบบถูกพัฒนาในรูปแบบ Serverless Architecture บน AWS เพื่อรองรับผู้ใช้จำนวนมาก ดูแลง่าย และสามารถขยายระบบในอนาคตได้

### ผู้ใช้งานและบทบาทในระบบ (User Roles) ระบบรองรับผู้ใช้งานทั้งหมด 2 บทบาท ได้แก่
1) นักศึกษา (Student)
> * เข้าดูรายการกิจกรรมในสาขา
> * ลงทะเบียนเข้าร่วมกิจกรรม
> * ดูผลการเข้าร่วม
> * ขอรับเกียรติบัตร (Certificate) หากผ่านเงื่อนไข

2) อาจารย์ (Advisor)
> * ดูรายชื่อนักศึกษาที่ตนรับผิดชอบ (ตามข้อมูล TU API)
> * ตรวจสอบกิจกรรมที่นักศึกษาเข้าร่วม
> * เพิ่มกิจกรรมใหม่ลงในระบบ
> * แก้ไขข้อมูลกิจกรรม
> * ลบกิจกรรมที่ไม่ต้องการ
> 
> บทบาทของผู้ใช้งานจะถูกกำหนดจากข้อมูลที่ส่งมาจาก TU Authentication API หลังจากทำการ Login

### ฟังก์ชันของระบบ (System Functionalities)
> #### จากไดอะแกรม ระบบประกอบด้วยฟังก์ชันสำคัญดังนี้:


### ขั้นตอนการทำงานของระบบ (System Workflow Summary)
> <img width="1000" height="1500" alt="Workflow AchieveHub (1)" src="https://github.com/user-attachments/assets/4109f3d8-0615-42b9-8899-3defea0af6b3" />


***

## บทวิเคราะห์ตาม Well Architected Framework ซึ่งมีความชัดเจน เจาะจง มีหลักฐานรองรับในการวิเคราะห์


***

## ผลการทดสอบการนําไปใช้งานจริง (หากมีจะได้รับพิจารณา *Extra credit*)


***

## ภาพแสดงผลรวมในการทํางานจาก Github Repo Project


***

### Lessons Learned: อะไรที่ได้เรียนรู้ทางเทคนิคและการทํางานเป็นทีมของแต่ละคน
> _Kanokporn Phanpunya_ (เขียนไงไม่รู้เขียนไปก่อนสบายใจดี)
> 
> 🧩 Technical
> * เรียนรู้การเลือกใช้ API Gateway + Lambda + DynamoDB ให้เหมาะกับงานที่เป็น Serverless
> * การจัดการไฟล์และ Library ที่ต้องใช้ Native Dependencies เนื่องจากพบปัญหา Pillow / fpdf2 ใช้ไม่ได้บน Lambda เพราะต้องการ native library
> * เรียนรู้วิธีแก้โดยการใช้ EC2 เพื่อสร้าง build environment ให้เหมือน Lambda Runtime ทำให้เข้าใจความแตกต่างระหว่าง OS development machine vs Lambda execution environment
> * การทำ PDF Certificate Generation เพื่อรองรับภาษาไทย ทำให้ฝึกใช้งาน fpdf2 และจัดการฟอนต์ 
> * 
> 
> 🤝 Teamwork
> 
> 

_Chonrathan Sinlapachan_ (6609650269)
> 
> 🧩 Technical
> * เข้าใจการออกแบบและเชื่อมต่อสถาปัตยกรรม Frontend → API Gateway → Lambda → DynamoDB → S3 และปรับ workflow ให้ครบทุกหน้าใช้งานจริง
> * พัฒนาและดีบัก Lambda หลายฟังก์ชัน โดยเฉพาะปัญหา field ไม่ตรง, query ไม่ดึงข้อมูล, ทำให้เรียนรู้การจัดการ payload และ mapping ข้อมูลที่ถูกต้อง
> * แก้ปัญหา Frontend ไม่มี element ที่ชัดเจน ทำให้ JS ดึงข้อมูลไม่ได้ → เรียนรู้ความสำคัญของการออกแบบ element ให้สอดคล้องกับ logic ของ JS
> * ปรับปรุง JS ฝั่ง Frontend ให้ดึง/ส่งข้อมูลถูกต้อง รวมถึงการแสดงผลให้ตรงออกแบบ
> * แก้ปัญหาการอัปโหลดรูปผ่าน Presigned URL เช่น fileType เพี้ยน, ค่าไม่ส่ง, upload 403 ทำให้เข้าใจ flow ของการ PUT ลง S3 อย่างถูกต้อง
> * พัฒนาทักษะการใช้งาน REST API จากเดิมที่เคยใช้แค่ HTTP ทำให้เข้าใจโครงสร้าง API ชัดเจนขึ้น
> 
> 🤝 Teamwork
> * พัฒนาทักษะในการเชื่อมงานหลายส่วนของระบบเข้าด้วยกัน (UI + Lambda + DynamoDB) และสื่อสารเพื่อให้ทีมเข้าใจ logic และ field ที่ใช้ในแต่ละหน้า

***

### Impact & Next Steps: ระบบนี้สามารถต่อยอดอย่างไร

