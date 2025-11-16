## AchieveHub 2.0

### สรุป Architecture ฟังก์ชันและขั้นตอนการทํางาน ของระบบ พร้อมไดอะแกรม
![Checkpoint 1 (1)](https://github.com/user-attachments/assets/f6e7b451-8524-45c6-882c-2e22a21cf553)



### บทวิเคราะห์ตาม Well Architected Framework ซึ่งมีความชัดเจน เจาะจง มีหลักฐานรองรับในการวิเคราะห์

### ผลการทดสอบการนําไปใช้งานจริง (หากมีจะได้รับพิจารณา *Extra credit*)

### ภาพแสดงผลรวมในการทํางานจาก Github Repo Project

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

### Impact & Next Steps: ระบบนี้สามารถต่อยอดอย่างไร

