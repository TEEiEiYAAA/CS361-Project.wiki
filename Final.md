## AchieveHub 2.0

## สรุป Architecture ฟังก์ชันและขั้นตอนการทํางาน ของระบบ พร้อมไดอะแกรม
### ภาพรวมสถาปัตยกรรมของระบบ (System Architecture Overview)
> <img width="900" height="600" alt="Workflow AchieveHub (4)" src="https://github.com/user-attachments/assets/c11f954b-0b36-4155-a30a-fc6a2c97dcba" />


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
> **(Technical) การจัดการไฟล์และ Library ที่ต้องใช้ Native Dependencies** 
> * พบปัญหา Pillow / fpdf2 ใช้ไม่ได้บน Lambda เพราะต้องการ native library
> * เรียนรู้วิธีแก้โดยการใช้ EC2 เพื่อสร้าง build environment ให้เหมือน Lambda Runtime
> * ทำให้เข้าใจความแตกต่างระหว่าง OS development machine vs Lambda execution environment
>
> **(Tachnical) การทำ PDF Certificate Generation เพื่อรองรับภาษาไทย**
> * ฝึกใช้งาน fpdf2 และจัดการฟอนต์ 
> * เรียนรู้การจัดการไฟล์ภาพพื้นหลัง, การใส่ Unicode, และการส่งไฟล์เก็บบน S3
> 
> _Chonrathan Sinlapachan_ (6609650269)

***

### Impact & Next Steps: ระบบนี้สามารถต่อยอดอย่างไร

