# Simple Machine Learning — Handwritten Digits Recognition

Lab notebook ที่ใช้ scikit-learn จำแนกตัวเลขมือเขียน (0–9) จากชุดข้อมูล `load_digits()`
ภาพขนาด 8×8 พิกเซล 1,797 ตัวอย่าง (64 ฟีเจอร์ต่อภาพ)

## ขั้นตอนใน notebook

1. **โหลดและสำรวจข้อมูล** — `load_digits()` พิมพ์คำอธิบายชุดข้อมูล และวาด 10 ภาพแรก
2. **แบ่งข้อมูล** — `train_test_split` 80/20 พร้อม `stratify` ให้สัดส่วนคลาสเท่ากัน
3. **เปรียบเทียบโมเดล** — KNN, Decision Tree, SVM, GaussianNB, MultinomialNB
   วัดด้วย `accuracy_score` แล้ววาดกราฟแท่งเทียบกัน
4. **เลือกโมเดลที่ดีที่สุด** — ใช้ `SVC()` ฝึกกับชุด train
5. **ทำนายภาพจริง** — อ่าน `digit5.png` แปลงเป็นเกรย์สเกล สเกลค่าเป็น 0–16
   ให้ตรงรูปแบบของ sklearn แล้ว predict

## วิธีใช้

```bash
pip install -r requirements.txt
jupyter notebook Lab10_1_Simple_MachineLearning_Digits_Recognition.ipynb
```

หรือเปิดใน Google Colab ได้โดยตรง

## หมายเหตุ

- เซลล์สุดท้ายต้องมีไฟล์ `digit5.png` ขนาด **8×8 พิกเซล** อยู่ในโฟลเดอร์เดียวกัน
  โค้ดไม่ย่อขนาดภาพให้ ถ้าภาพใหญ่กว่านี้จำนวนฟีเจอร์จะไม่ตรง 64 และ `predict` จะ error
- ไม่ได้กำหนด `random_state` ใน `train_test_split` ค่า accuracy แต่ละรอบจะขยับเล็กน้อย
- การเลือกโมเดลในแล็บนี้ตัดสินจากชุด test โดยตรง งานจริงควรใช้ validation set
  หรือ cross-validation แทน
