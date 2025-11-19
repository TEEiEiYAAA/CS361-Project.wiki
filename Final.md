## AchieveHub 2.0

## สรุป Architecture ฟังก์ชันและขั้นตอนการทํางาน ของระบบ พร้อมไดอะแกรม
> AchieveHub 2.0 เป็นระบบเว็บไซต์สำหรับนักศึกษาและอาจารย์ในสาขาวิทยาการคอมพิวเตอร์ ใช้ในการจัดการกิจกรรม (Activities Management) และติดตามการเข้าร่วมกิจกรรมของนักศึกษาโดยรวม ระบบถูกพัฒนาในรูปแบบ Serverless Architecture บน AWS เพื่อรองรับผู้ใช้จำนวนมาก ดูแลง่าย และสามารถขยายระบบในอนาคตได้
### ภาพรวมสถาปัตยกรรมของระบบ (System Architecture Overview)
> <img width="900" height="600" alt="Workflow AchieveHub (4)" src="https://github.com/user-attachments/assets/c11f954b-0b36-4155-a30a-fc6a2c97dcba" />
>

> ผู้ใช้ (User) เข้าถึงหน้าเว็บที่โฮสต์อยู่บน S3 Static Web จากนั้นหน้าเว็บจะเรียกใช้งาน API Gateway เพื่อส่งคำขอเข้าสู่ระบบ หลังจากนั้น API Gateway จะส่งคำขอไปยัง AWS Lambda เพื่อประมวลผลตามฟังก์ชันที่กำหนด
> 
> ในส่วนของ Lambda มีการกำหนดสิทธิ์การเข้าถึงผ่าน IAM และทำงานร่วมกับ DynamoDB ในการจัดเก็บและดึงข้อมูล พร้อมทั้งบันทึกการทำงานและเหตุการณ์ต่าง ๆ ลงใน CloudWatch เพื่อใช้สำหรับการตรวจสอบและติดตามระบบ

### ขั้นตอนการเข้าสู่ระบบ (Login Flow)
> 1. ผู้ใช้ (ทั้งอาจารย์และนักศึกษา) เข้าเว็บไซต์ผ่าน URL ที่โฮสต์บน S3 Static Web Hosting
> 2. ระบบแสดงหน้า login.html ที่ถูกโหลดจาก S3
> 3. เมื่อผู้ใช้กดปุ่ม “Login” ระบบจะส่งคำขอไปยัง TU Authentication API
> 4. TU API จะยืนยันตัวตนและส่งข้อมูล Role (Student/Advisor) กลับมายังระบบ
> 5. หากผ่านการตรวจสอบ → ระบบพาผู้ใช้ไปยังหน้าเว็บที่ตรงกับบทบาทของตน เช่น 
>      * Student → หน้าแนะนำกิจกรรม (Recommend Activities) 
>      * Advisor → หน้า overview สำหรับจัดการกิจกรรม

### ฟังก์ชันของระบบ (System Functionalities)
> #### ระบบ AchieveHub2.0 มีทั้งหมด 2 Role มีฟังก์ชันทั้งหมด ดังนี้
## 🧑‍🎓 Student
> * ดูหน้าแนะนำกิจกรรม (Recommend Activities)
> * ดูรายละเอียดของแต่ละกิจกรรม
> * ลงทะเบียนเข้าร่วมกิจกรรม
> * ดูกิจกรรมทั้งหมดที่ได้ลงทะเบียนไว้
> * ยืนยันเข้าร่วมกิจกรรมด้วยพิกัด 
> * ทำแบบประเมินกิจกรรม
> * ทำแบบทดสอบกิจกรรม
> * ดูทักษะที่ได้รับ
> * รับเกียรติบัตร
> * ดูปฎิทินกิจกรรม
>
> ### ภาพรวมขั้นตอนการทำงานของนักศึกษา
> <img width="940" height="800" alt="Workflow AchieveHub (1)" src="https://github.com/user-attachments/assets/0606c41f-183c-4ad4-8ced-c6adac482124" />

>
## 🧑‍🏫 Advisor
> * ดูรายการกิจกรรมทั้งหมด พร้อมฟังก์ชันกรองตาม PLO
> * ดูรายละเอียดของแต่ละกิจกรรม
> * ดูรายชื่อผู้เข้าร่วมกิจกรรม
> * ตรวจสอบข้อมูลนักศึกษาที่อยู่ภายใต้การให้คำปรึกษา
> * เพิ่มกิจกรรมใหม่ (Add Activity) พร้อมอัปโหลดรูปผ่าน Presigned URL → S3
> * แก้ไขกิจกรรม (Edit Activity)
> * ลบกิจกรรม (Delete Activity)
>
> <img width="940" height="800" alt="Workflow AchieveHub" src="https://github.com/user-attachments/assets/530bc53e-53d7-4bf8-82f9-35e4adce17a7" />
>




### ภาพรวมขั้นตอนการทำงานของระบบทั้งหมด (System Workflow Summary)
> <img width="600" height="960" alt="Workflow AchieveHub" src="https://github.com/user-attachments/assets/60d973d8-821c-4771-bb40-c53fb8a16b06" />



***

## บทวิเคราะห์ตาม Well Architected Framework ซึ่งมีความชัดเจน เจาะจง มีหลักฐานรองรับในการวิเคราะห์
1. Operational excellence
-  ใช้ Lambda เข้ามาลดภาระ DevOps และใช้ API Gateway ในการจัดการ request อัตโนมัติ

2. Reliability
-  ระบบมีความน่าเชื่อถือสูง (Reliable) เนื่องจากใช้สถาปัตยกรรมแบบ Serverless ทั้งหมด โดยอาศัยบริการที่เป็น Managed Services ของ AWS บริการเหล่านี้ถูกออกแบบมาให้มีความทนทาน และมี High Availability ที่สูง

3. Security
- ระบบมีความปลอดภัยมากขึ้น เนื่องจากสามารถ login โดยใช้รหัสเดียวกับ server ของธรรมศาสตร์ และ มีการใช้ IAM เข้ามาควบคุมการเข้าถึงใน Lambda

4. Cost optimization
-  ระบบใช้โมเดล Pay-as-you-go (จ่ายเท่าทีใช้) อย่างเต็มรูปแบบ ระบบมีการใช้ Amazon S3 และ DynamoDB ซึ่งถือหนึงในบริการเป็น serverless ที่จะช่วยให้ประหยัดค่าใช้จ่ายในด้าน storage 

5. Performance efficiency
-  ใช้ S3 เก็บไฟล์ได้เร็วและขยายได้ ระบบถูกออกแบบมาให้มีประสิทธิภาพสูงและสเกลอัตโนมัติโดยใช้ Lambda และ API Gateway ฐานข้อมูล DynamoDB ถูกตั้งค่าให้ใช้ Capacity แบบ "On-demand" เพื่อรองรับการอ่าน/เขียนที่ไม่แน่นอน

6. Sustainability
-  ความยั่งยืนของระบบนี้มาจากการเป็น Serverless โดยตรง การใช้ Lambda ช่วยลดการใช้พลังงานมหาศาล เพราะระบบจะใช้พลังงาน (Compute) ก็ต่อเมือมีคนเรียก API เท่านัน


***

## ผลการทดสอบการนําไปใช้งานจริง (หากมีจะได้รับพิจารณา *Extra credit*)


***

## ภาพแสดงผลรวมในการทํางานจาก Github Repo Project
> <img width="800" height="1000" alt="image" src="https://github.com/user-attachments/assets/0ad9c21c-269d-47f2-9441-a107551ff27c" />



> ***

## Lessons Learned: อะไรที่ได้เรียนรู้ทางเทคนิคและการทํางานเป็นทีมของแต่ละคน
_Thawanhathai Thiamthong_ (6609650111)
> 
> 🧩 Technical
> * ได้พัฒนาการฝั่งหลังบ้านการทำงานของระบบหลักอยู่หลายส่วน และมีความลึกกว่าเดิมจากวิชาก่อนหน้า
> * ได้เรียนรู้การออกแบบ Schema ขั้นสูง ในตาราง CompletedSkills และการออกแบบความสัมพันธ์แบบ One-to-Many เช่น Skill Group ในตาราง Skills เพื่อรองรับ Logic ที่ซับซ้อน
> * ได้พัฒนา Lambda Function ที่ไม่ใช่แค่ CRUD ธรรมดา แต่ต้องทำ Data Aggregation โดยการดึงข้อมูลจาก 3 ตารางพร้อมกัน มารวมกันเพื่อสร้าง Dashboard สรุปผล
> * แก้ปัญหา Race Condition (Script โหลดไม่ทันกัน) โดยการสลับลำดับการโหลด auth-check.js และไฟล์ JS ประจำหน้านั้นๆ
> * เข้าใจการจัดการ State การล็อกอิน ย้ายจาก localStorage ไป sessionStorage และการส่ง Token ผ่าน Header Authorization เพื่อยืนยันตัวตน
> 
> 🤝 Teamwork
> * เรียนรู้การแตก Task งานใหญ่ๆ ให้เป็นชิ้นย่อยๆ เพื่อวางแผนใน GitHub Project ทำให้เห็นภาพรวมและแบ่งงานกับสมาชิกในทีมได้ชัดเจนขึ้น 
> * จากการทำงานร่วมกัน ทำให้เราเห็นข้อดีของกันและกัน พบเจอปัญหาและช่วยกันหาทางออกในบางเรื่องได้ดี เป็นการฝึกสกิลอย่างนึง
> * การสื่อสารเราต้องดี ต้องสามารถอธิบายสิ่งที่ทำอยู่ได้ เพราะเราเป็นคนทำมันเอง เมื่อติดปัญหาอะไร ควรบอกเพื่อนๆเสมอ เพราะจะช่วยกันแก้ได้


_Kanokporn Phanpunya_ (6609650152)
> 
> 🧩 Technical
> * เรียนรู้การเลือกใช้ API Gateway + Lambda + DynamoDB ให้เหมาะกับงานที่เป็น Serverless
> * การจัดการไฟล์และ Library ที่ต้องใช้ Native Dependencies เนื่องจากพบปัญหา Pillow / fpdf2 ใช้ไม่ได้บน Lambda เพราะต้องการ native library
> * เรียนรู้วิธีแก้โดยการใช้ EC2 เพื่อสร้าง build environment ให้เหมือน Lambda Runtime ทำให้เข้าใจความแตกต่างระหว่าง OS development machine vs Lambda execution environment
> * การทำ PDF Certificate Generation เพื่อรองรับภาษาไทย ทำให้ฝึกใช้งาน fpdf2 และจัดการฟอนต์ 
> 
> 🤝 Teamwork
> * การสื่อสารภายในทีม ให้เข้าใจทิศทางและรายละเอียดงานให้ตรงกัน
> * หากมีปัญหาให้บอกคนในทีม เพื่อให้ทีมช่วยกันแก้ไขได้ทันเวลา ลดความล่าช้าในการทำงาน
> * อัปเดตความคืบหน้าและอธิบายงานที่ได้รับผิดชอบให้เพื่อนร่วมทีมทราบ เพื่อให้ทุกคนเห็นภาพรวมและร่วมผลักดันงานไปในทิศทางเดียวกัน


_Kullaset Natepeth_ (6609650194)
>
> 🧩 Technical
> * เรียนรู้การเชื่อมต่อสถาปัตยกรรม  API Gateway → Lambda → DynamoDB → S3 และเข้าใจการทำงานร่วมกันของแต่ละส่วน
> * พัฒนาการจัดการข้อมูลทั้งการดึง อัปเดต และลบให้ถูกต้องตามโครงสร้างข้อมูลของระบบ
> * ฝึกดีบักปัญหาที่เกิดจากการเชื่อมต่อหลายส่วน เช่น  ข้อมูลไม่ขึ้น หรือ response ไม่ตรงตามที่คาด
> * เรียนรู้การอัปโหลดไฟล์ผ่าน Presigned URL รวมถึงการจัดการ Content-Type และ error ต่าง ๆ ที่เกิดในกระบวนการ
>
> 🤝 Teamwork
> * อัปเดตความคืบหน้าและปัญหาที่พบเพื่อให้ทีมช่วยกันแก้ไขและทำให้ระบบพัฒนาต่อได้อย่างต่อเนื่อง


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

_Teerat Srisukho_ (6609650442)
>
> 🧩 Technical
> * การจัดการฐานข้อมูล NoSQL (DynamoDB)
เข้าใจว่าการเลือก Partition Key และ Sort Key (เช่น activityId, studentId)  มีผลโดยตรงต่อประสิทธิภาพในการดึงข้อมูล ซึ่งแตกต่างจากการออกแบบฐานข้อมูลแบบ SQL
> * การเชื่อมต่อ Frontend กับ Backend (API Integration)
ได้เรียนรู้การเชื่อมต่อ Static Website (HTML/JS บน S3) เข้ากับ Backend (Lambda) ผ่าน API Gateway
> * CORS (Cross-Origin Resource Sharing)
ซึ่งในต้อง "Enable CORS"  เพื่ออนุญาตให้เว็บที่อยู่บนโดเมน S3 สามารถเรียก API ได้
> * ได้เรียนรู้การใช้ GET Method
> 
> 🤝 Teamwork
> * การทำงานเป็นทีมได้รู้ว่าเวลาพูดหรือเสนออะไรควรต้องมีการจดไว้เพื่อให้ทุกคนสามารถเข้าใจได้ตรงกันมากยิ่งขึ้น

_Parin Jiramahapokee_ (6609650475)
> 
> 🧩 Technical
> * Cloud Data Architecture: เรียนรู้วิธีการออกแบบการเก็บข้อมูลแบบผสมผสาน (Hybrid Storage) โดยใช้ S3 เก็บ Static Content (โจทย์ข้อสอบ/โครงสร้างหลักสูตร) และใช้ DynamoDB เก็บ Dynamic Data (ผลการสอบ/สถานะผู้ใช้) เพื่อลดภาระ Database
> * AWS Integration & Debugging: เข้าใจการทำงานของ API Gateway อย่างลึกซึ้ง โดยเฉพาะการตั้งค่า CORS Policy และ Lambda Proxy Integration เพื่อแก้ปัญหาการส่งข้อมูลระหว่าง Frontend และ Backend
> * Frontend-Backend Logic: เรียนรู้การจัดการ Business Logic ฝั่ง Client-side (การตรวจคำตอบ/คำนวณคะแนน) เทียบกับ Server-side และเทคนิค Data Merging ใน JavaScript เพื่อรวมข้อมูลจากหลายแหล่ง (S3 + API) มาแสดงผลในหน้าเดียว
> * State Management: เข้าใจเรื่องการจัดการ Session และ LocalStorage เพื่อแก้ปัญหา Login Loop และการส่งต่อข้อมูลระหว่างหน้าเว็บ
> 
> 🤝 Teamwork
> * Data Contract Agreement: ได้เรียนรู้ว่าการตกลงรูปแบบข้อมูล (JSON Schema) และชื่อตัวแปร (Naming Convention) กับทีม Backend ให้ตรงกันตั้งแต่แรกสำคัญมาก เพื่อลดปัญหา Integration Error ภายหลัง
> * Troubleshooting Together: เมื่อเจอปัญหาทางเทคนิค (เช่น API ยิงไม่เข้า) การแชร์หน้าจอเพื่อช่วยกัน Debug ระหว่าง Dev ฝั่ง Frontend และ Backend ช่วยให้แก้ปัญหาได้เร็วกว่าทำคนเดียว
***

### Impact & Next Steps: ระบบนี้สามารถต่อยอดอย่างไร

