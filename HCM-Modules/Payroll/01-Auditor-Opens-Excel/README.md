# 01 · The auditor will open Excel

**Oracle Fusion Payroll · Fast Formula**  
By Alaaeldin Abdelmoneim

[English PDF](Auditor_Opens_Excel_ENGLISH.pdf) · [النسخة العربية PDF](Auditor_Opens_Excel_ARABIC.pdf)

A payroll specialist checks a 5% shift allowance in Excel. The exact amount is 888.90 × 5% = 44.445. Excel shows **44.45** while the payslip shows **44.44**. What value actually reached `ROUND`?

## Reproduce the case in TEST

1. Use a 31-day period with 31 days worked. Keep the unrounded allowance at 44.445.
2. Compare `(amount / 31) * 31` with `(amount * 31) / 31`. Log both values at full available precision before rounding. The first calculation can lose precision in the daily rate.
3. Apply the agreed rounding rule at the same step in both systems. With two decimals and half-up rounding, an exact 44.445 pays 44.45. A value just below the midpoint can pay 44.44.
4. Repeat for a partial month and a split month. Compare the sum of rounded lines with the rounded total.

## حالات اختبار للمراجعة

| الحالة | المثال | النتيجة المتوقعة |
| --- | --- | --- |
| شهر كامل | راتب 888.90 وبدل وردية 5% | القيمة الدقيقة 44.445 تصبح 44.45 عند تقريب النصف لأعلى. |
| أقل من المنتصف | قيمة فعلية 44.44495 | التقريب المباشر إلى منزلتين يعطي 44.44. التقريب أولًا إلى أربع منازل يرفعها إلى 44.4450 فتُصرف 44.45. |
| شهر مقسّم | بدل 2,000 موزّع على ثلاث فترات متساوية | مجموع الفترات بعد التقريب 2,000.01. إذا نصّت السياسة على تسوية الفرق في الفترة الأخيرة، تصبح قيمتها 666.66. |

See pages 2–6 for the calculation and pages 7–11 for the audit checklist and worked examples. Confirm the rounding policy before changing a production formula.

[Back to the Consultant Hub](../../../README.md)
