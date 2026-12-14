# CarboxMol Kristalloqrafik Dili (CXL) ilə Skriptləşdirmə

**Makro Avtomatlaşdırması, Elektron Sıxlığı Konturlaması və Təkrarolunan Tədqiqat**

---

## 1. CXL Giriş

**CarboxMol Kristalloqrafik Dili (CXL)** CarboxMol Veb Studiyası daxilində (`.CXL Macro Editor` panelində) və Python makro mühərrikində (`carboxmol.macro`) avtomatlaşdırılmış molekulyar vizuallaşdırma, aktiv mərkəz fokuslanması və kristalloqrafik validasiya üçün nəzərdə tutulmuş mətn-əsaslı skript dilidir.

---

## 2. Qrammatika və Dəstəklənən Əmrlər

* Hər sətirdə bir əmr yazılır; birinci token əmrin adıdır (böyük/kiçik hərf fərqi yoxdur).
* `#` ilə başlayan sətirlər şərh sayılır (`# Açar: Dəyər` forması metadata kimi oxunur).
* `--açar=dəyər` formalı parametrlər açar-dəyər arqumentləri kimi ötürülür.

| Qrup | Dəstəklənən Əmrlər |
| :--- | :--- |
| Yükləmə | `load`, `load_structure`, `load_cif`, `load_file`, `fetch`, `fetch_pdb`, `open` |
| Elektron sıxlığı | `density`, `density_map`, `load_density`, `map_fetch`, `map_contour`, `set_sigma` |
| Seçim və kamera | `select`, `select_pair`, `set_active_site`, `focus_pocket`, `focus_residue`, `center`, `center_camera`, `zoom`, `zoom_pair` |
| Ölçmə | `measure`, `measure_distance`, `measure_dist`, `distance`, `measure_angle`, `measure_dihedral` |
| Görünüş | `set_view_preset`, `style_cartoon`, `style_sticks`, `style_waters`, `color`, `show`, `hide`, `surface`, `set_background` |
| Kimya və audit | `protonate`, `model_protonation_state`, `set_proton_state`, `audit`, `audit_atoms`, `validate`, `metal`, `pli` |
| Məhdudiyyətlər və ixrac | `restrain`, `restraint_distance`, `export_restraints`, `refine`, `screenshot`, `save` |

---

## 3. İşlək Nümunə Skript (Veb Studio və `carboxmol.macro` üçün Təsdiqlənib)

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

## 4. Python API ilə Validasiya

```python
from carboxmol.macro import parse_cxl_script, validate_cxl_script
from carboxmol.scripting import CXLInterpreter

text = open("pipeline.cxl", encoding="utf-8").read()
report = validate_cxl_script(text)
script = parse_cxl_script(text)
print(script.to_json())
results = CXLInterpreter().execute_script(text)
```
