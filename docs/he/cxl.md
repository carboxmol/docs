# שפת התסריטים הקריסטלוגרפית (CXL)

**אוטומציית מאקרו, ניתוח צפיפות אלקטרונים ושחזור פרוטוקולים ב-CarboxMol**

---

## 1. מבוא ל-CXL

**CarboxMol Crystallographic Language (CXL)** היא שפת מאקרו טקסטואלית למידול מולקולרי, אימות אתרים פעילים וגילוף מפות צפיפות אלקטרונים ישירות בתוך **CarboxMol Web Studio** (`.CXL Macro Editor`) ובמנוע ה-Python (`carboxmol.macro`).

---

## 2. פקודות מאומתות (תואמות ל-Web Studio ול-`carboxmol.macro`)

```cxl
# CarboxMol Macro: Automated Active-Site Validation & Density Mapping
# Target: 3X2M (Human Aldose Reductase, 0.93 A)
load_structure 3X2M --source=pdbe --type=cif
set_view_preset crystallographic_native
style_sticks --element_colors=standard
style_waters --enabled=true
density_map 2fofc --sigma=1.4 --scope=pocket
density_map fofc_positive --sigma=3.0
density_map fofc_negative --sigma=-3.0
select_pair site_1 --res1=A:149:OD2 --res2=A:162:OE1
focus_pocket --radius=4.5
measure_distance
audit
restraint_distance --target=2.512 --sigma=0.020
model_protonation_state --state=lbhb
center_camera
```

---

## 3. שימוש ב-Python API

```python
from carboxmol.macro import parse_cxl_script, validate_cxl_script
from carboxmol.scripting import CXLInterpreter

text = open("pipeline.cxl", encoding="utf-8").read()
report = validate_cxl_script(text)
script = parse_cxl_script(text)
print(script.to_json())
results = CXLInterpreter().execute_script(text)
```
