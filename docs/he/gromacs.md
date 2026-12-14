# חבילת סימולציות GROMACS MD ב-CarboxMol

**אוטומציה של דינמיקה מולקולרית, שדות כוח וניתוח מסלולים**

---

## 1. סקירה כללית

CarboxMol כוללת חבילת **GROMACS Molecular Dynamics (MD)** המאפשרת מעבר ישיר בין מודלים סטטיים לדינמיקה פיזיקלית מלאה בתמיסה.

### שדות כוח נתמכים
* **AMBER99SB-ILDN:** מותאם לקיפול חלבונים ורוטמרים של שרשראות צד.
* **CHARMM27 / CHARMM36m:** קומפלקסים של חלבון-חומצות גרעין ומערכות ממברנליות.
* **OPLS-AA/L:** פרמטרי כלל-האטומים עם פוטנציאלים מאוזנים.
* **GROMOS 54a7:** דגימה מהירה בסקאלת זמנים רחבה.

---

## 2. שלבי סימולציה אוטומטיים

```text
שלב 1: יצירת טופולוגיה (pdb2gmx)
שלב 2: בניית תיבת ממס (TIP3P / SPC/E)
שלב 3: הוספת יונים לנטרול מטען (0.15 M NaCl)
שלב 4: מזעור אנרגיה (Steepest Descent) ואיזון NVT / NPT
שלב 5: סימולציית MD סופית (2 fs timestep, PME)
```

---

## 3. דוגמת קוד ב-Python (גשר חישוב מקומי)

בסטודיו האינטרנטי ניתן לייצא ישירות סקריפט `.sh` מוכן להרצה ב-GROMACS. בסביבת שרת מקומית שבה מותקן `gmx`, ניתן להפעיל את `carboxmol.gromacs`:

```python
from carboxmol.gromacs import GromacsPipeline, PipelineConfig

cfg = PipelineConfig(
    forcefield="amber99sb-ildn",
    water_model="spce",
    box_type="cubic",
    box_clearance_nm=1.0,
    salt_concentration_m=0.15,
    prod_duration_ns=1.0,
)
pipe = GromacsPipeline(workdir="md_4LGN", config=cfg)
result = pipe.run_full_pipeline("4LGN.pdb")
```

---

## 4. ניתוח מסלול
* **RMSD:** בדיקת יציבות המבנה בהשוואה למבנה ההתחלתי.
* **RMSF:** גמישות שיירים והשוואה לגורמי B קריסטלוגרפיים.
* **רדיוס סיבוב ($R_g$):** דחיסות המבנה לאורך זמן.
