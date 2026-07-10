# Helmet Detection using CNN (Convolutional Neural Network)

<a href="https://colab.research.google.com/drive/1T889Z3CSwMGYjFlcf1U3clqgElyDZYdd?usp=sharing" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

โปรเจกต์ Deep Learning สำหรับตรวจจับการสวมหมวกกันน็อก โดยใช้โครงสร้างกลุ่ม Convolutional Neural Network (CNN) พัฒนาและทดสอบบน Google Colab

---

## 📂 ชุดข้อมูล (Dataset)
ชุดข้อมูลที่ใช้ในโปรเจกต์นี้จัดเก็บไว้บน Google Drive แบ่งโครงสร้างออกเป็น 3 ส่วนหลัก:
- **Trainset:** ชุดข้อมูลสำหรับสอนโมเดล
- **Testset:** ชุดข้อมูลสำหรับทดสอบประสิทธิภาพ
- **Validation:** ชุดข้อมูลสำหรับปรับแต่งโมเดลระหว่างเทรน

🔗 **ลิงก์ดาวน์โหลด Dataset:** [Google Drive Folder](https://drive.google.com/drive/u/1/folders/1D4Pflrll29mNcZYTIYAh_lWeTGTQ7Nle)  
*(หมายเหตุ: หากต้องการนำโค้ดไปรันต่อ กรุณาดาวน์โหลดชุดข้อมูลนี้ไปไว้ใน Google Drive ของคุณเอง และแก้ไข Path ในตัวแปร `path` ให้ถูกต้อง)*

---

## 📊 ผลการทดลองและประสิทธิภาพโมเดล (Results)

จากการทดลองเปรียบเทียบประสิทธิภาพของสถาปัตยกรรมโมเดลรูปแบบต่างๆ ในการตรวจจับการสวมหมวกกันน็อก ได้ผลลัพธ์ดังนี้:

| Metrics | cnn_base |
| :--- | :---: |
| **Accuracy** | **0.9259** |
| **F1-Score** | **0.9250** |
| **Recall** | **0.9259** |

### 📝 สรุปผลการทดลอง
- โมเดล **`cnn_base`** ให้ประสิทธิภาพสูงที่สุดในทุกมิติ โดยสามารถทำค่า **Accuracy ได้สูงถึง 92.59%** และมีค่า F1-Score อยู่ที่ 92.50% ซึ่งแสดงถึงความแม่นยำและความเสถียรในการจำแนกรูปภาพการสวมหมวกกันน็อกได้ดีที่สุดในชุดทดสอบนี้
- โมเดลที่ใช้ Global Average Pooling ร่วมกับเทคนิคอื่นๆ (`GAP+KR` และ `VGG+GAP`) ให้ผลลัพธ์ที่ใกล้เคียงกันในช่วง 85% - 86% ซึ่งแม้จะน้อยกว่าตัว Base เล็กน้อย แต่อาจมีจุดเด่นในเรื่องของขนาดโมเดลที่กระชับและลดโอกาสการเกิด Overfitting ได้ดี

---

## 🛠️ การติดตั้งและการใช้งาน

### 1. ติดตั้ง Library ที่จำเป็น
หากต้องการรันบนคอมพิวเตอร์ส่วนบุคคล (Local Machine) ให้ติดตั้ง Library ผ่านไฟล์ `requirements.txt`:
```bash
pip install -r requirements.txt