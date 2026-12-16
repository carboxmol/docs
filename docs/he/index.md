# תיעוד CarboxMol

**שולחן עבודה קריסטלוגרפי תלת-ממדי, סטודיו WebGL אינטראקטיבי וחבילת סימולציות GROMACS MD**

**מחברים:** סולימאן מ. חג'יזאדה ופרופ' גריב נ. מורשודוב  
*גרסה:* 0.8.3  
*פלטפורמה:* פלטפורמת ביולוגיה מבנית CarboxMol  
*אימייל מחבר מתכתב:* `suleyman.hacizade1@gmail.com`  
*סטודיו רשמי ברשת:* [https://carboxmol.github.io/studio.html](https://carboxmol.github.io/studio.html)  
*פורטל תיעוד:* [https://carboxmol.readthedocs.io/en/latest/](https://carboxmol.readthedocs.io/en/latest/)

---

## 1. סקירה כללית

**CarboxMol** היא פלטפורמת קוד פתוח מתקדמת עבור קריסטלוגרפיה מקרו-מולקולרית תלת-ממדית, עידון במרחב האמיתי (Real-Space Refinement), הדמיית WebGL מואצת בחומרה וסימולציות דינמיקה מולקולרית (MD) מבוססות GROMACS.

### יכולות ליבה
* **סטודיו WebGL אינטראקטיבי ו-PWA:** תצוגת סרטים (Cartoon), כדורים ומקלות (Ball-and-stick), ספירות CPK ומשטחי ממס עבור מודלים המכילים מעל 100,000 אטומים ב-60 FPS.
* **צפייה וחיתוך מפות צפיפות אלקטרונים (Carving):** קריאה של מפות בינאריות (BinaryCIF/CCP4/MRC), חיתוך איזו-קווי מתאר לפי סטיות תקן ($\sigma$), וגילוף מפה מקומי עבור אתרים קטליטיים ($2mF_o - DF_c$ ו-$mF_o - DF_c$).
* **מנוע קואורדינציה של מתכות ביו-אי-אורגניות:** סיווג גאומטריות של יוני מתכת ($\text{Zn}^{2+}, \text{Mg}^{2+}, \text{Ca}^{2+}, \text{Fe}^{2+}/\text{Fe}^{3+}$) ל-4 תיאומים (טטרהדרלי, מישורי-מרובע) ו-6 תיאומים (אוקטהדרלי).
* **ניתוח אינטראקציות לא-קוולנטיות (PLI):** זיהוי גשרי מלח, קשרי מימן, וערימת $\pi\text{--}\pi$.
* **שפת תסריטים קריסטלוגרפית (CXL):** אוטומציה של תהליכי מידול באמצעות שפת מאקרו ייעודית (`.cxl`).
* **ממשק שורת פקודה (CLI) ושרת מיקרו-שירותים:** כלי פקודה ישיר (`carboxmol`) לתהליכי עבודה מהירים.

---

## 2. גישה לסטודיו האינטרנטי והתקנת PWA (ללא תוכנה שולחנית נפרדת)

**CarboxMol** פועלת אך ורק כ**אפליקציית WebGL תלת-ממדית בדפדפן וכאפליקציית Web מתקדמת (PWA)** — ללא צורך בהורדת תוכנת התקנה שולחנית נפרדת:

* **פתיחה ישירה בדפדפן:** [https://carboxmol.github.io/studio.html](https://carboxmol.github.io/studio.html)
* **התקנה כ-PWA בכל מערכות ההפעלה:**
  * **Chrome / Edge / Brave (macOS, Windows, Linux):** לחץ על סמל **Install CarboxMol** בשורת הכתובת.
  * **Safari ב-macOS:** בחר **File -> Add to Dock...**.
  * **iOS / iPadOS (Safari):** הקש על **שיתוף -> הוסף למסך הבית**.
  * **Android (Chrome / Edge):** הקש על התפריט -> **התקן אפליקציה**.

### גשר פיתוח מקומי אופציונלי (קוד מקור טרום-השקה)
למפתחים עם גישה למאגר המקור (טרם פורסם ב-PyPI הציבורי):
```bash
git clone https://github.com/carboxmol/carboxmol.git
cd carboxmol
pip install -e .
python -c "import carboxmol; print('CarboxMol version:', carboxmol.__version__)"
```

---

## 3. סטודיו ומשאבים גרפיים

* **סטודיו WebGL אינטראקטיבי (PWA):** [https://carboxmol.github.io/studio.html](https://carboxmol.github.io/studio.html)
* **אתר רשמי:** [https://carboxmol.github.io/](https://carboxmol.github.io/)
* **מדריך PWA וגישה:** [https://carboxmol.github.io/downloads.html](https://carboxmol.github.io/downloads.html)
