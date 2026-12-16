# Elektron Sıxlığı Xəritələrinin İzlənməsi və Real Fəzada Kəsilməsi (Carving)

**CCP4/MRC İkili Xəritə Formatı, $\sigma$-Səviyyəli İzokonturlar və Aktiv Mərkəzin Kəsilməsi**

---

## 1. Kristalloqrafik Elektron Sıxlığı Xəritələri

Struktur modelləri təcrübi elektron sıxlığı paylanması $\rho(\mathbf{r})$ ilə müqayisə edilərək dəqiqləşdirilir:

$$\rho(\mathbf{r}) = \frac{1}{V} \sum_{\mathbf{h}} |F(\mathbf{h})| \exp[-2\pi i \mathbf{h} \cdot \mathbf{r} + i \alpha(\mathbf{h})]$$

### Dəstəklənən Xəritə Növləri
* **$2mF_o - DF_c$ Xəritəsi:** Əsas bərpa olunmuş elektron sıxlığı. Standart vizuallaşdırma səviyyəsi $1.0\sigma - 1.5\sigma$-dir.
* **$mF_o - DF_c$ Fərq Xəritəsi:** Təcrübi difraksiya ilə atom modeli arasındakı fərqləri göstərir. Müsbət sıxlıq ($+3.0\sigma$, yaşıl tor) modeldə çatışmayan atomları və ya həlledici molekullarını; mənfi sıxlıq ($-3.0\sigma$, qırmızı tor) isə model xətalarını bildirir.

---

## 2. İkili Xəritə Formatları

* **BinaryCIF (VolumeServer):** `maps.rcsb.org` və PDBe DensityServer üzərindən sıxılmış (~300 KB–1.5 MB) format — Safari/WebKit, Chrome, Firefox və mobil PWA-larda həm $2mF_o - DF_c$, həm də $mF_o - DF_c$ xəritələrini bir neçə saniyəyə yükləyir.
* **CCP4:** Standart kristalloqrafik xəritə formatı (Mode 2: 32-bit kəsr ədədlər). Elementar qəfəs parametrlərini ($a, b, c, \alpha, \beta, \gamma$), fəza qrupunu və statistik göstəriciləri saxlayır.
* **MRC / MRC2014:** Birhissəcikli kriyo-EM yenidənqurmaları üçün universal format.

---

## 3. Ortogonal Chicken-Wire (2× Catmull-Rom) və `10.5 Å` Fokus Sahəsi

CarboxMol Studio (`v0.8.3`) xəritələri susmaya görə **2× Catmull-Rom trikubik sub-grid (`~0.21 Å`)** dəqiqləşdirməsi ilə 3 ortogonal müstəvidə (`XY/YZ/XZ`) birbaşa GPU `GL_LINES` xətləri kimi göstərir (`G` düyməsi ilə **3D Mesh** rejiminə keçid mümkündür).

* **Standart səviyyələr:** $2mF_o - DF_c$ safir-kobalt (`#4b7df5`, **$1.5\sigma$**), $+mF_o - DF_c$ yaşıl (`#2bd965`, **$+3.0\sigma$**), $-mF_o - DF_c$ qırmızı (`#f0445c`, **$-3.0\sigma$**).
* **Fokus radiusu (`10.5 Å`):** Seçilmiş mərkəz $\mathbf{r}_0$ ətrafında zülal, su molekulları və modelə salınmamış fərq zirvələrini bütöv göstərir.
* **Canlı Sigma Histoqramı (`U`):** Histoqram üzərində klik/çəkmə ilə kontur səviyyəsini interaktiv tənzimləmə və çox-atomlu RSCC (`CC`) hesablaması.
