# Loan Application Form (React)

Simple React project form to request a loan, with validation and modal feedback.

## 🧩 تقنية المشروع

- React 19
- Vite
- CSS Plain
- Hooks (`useState`)

## 🚀 المميزات

- حقول:
  - الاسم
  - رقم الهاتف
  - العمر
  - موظف؟ (checkbox)
  - مرتب (dropdown يظهر فقط إن كان موظف)
- تحقق:
  - رقم الهاتف يجب أن يرتفع في طول 10-12 خانات
  - العمر بين 18 و 100
- Modal يظهر:
  - نجاح إن صحّ
  - رسالة خطأ إن فشل
- زر إرسال مع تعطيل حتى تُملأ الحقول الأساسية.

## 🛠 تركيب وتشغيل

```bash
git clone <repo-url>
cd loan-application-form
npm install
npm run dev
