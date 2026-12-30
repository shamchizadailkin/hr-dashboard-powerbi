# HR Dashboard | Power BI

İşçi heyəti, işə qəbul kanalları və illik dinamikanı bir yerdə izləmək üçün hazırlanmış interaktiv Power BI hesabatı.

## Ümumi baxış
![Ümumi baxış](screenshots/01-umumi-baxis.png)

Aktiv işçi sayı, təsdiqlənmiş ştat, boş ştat, orta maaş, maaş fondu, qadın payı; departament, ofis, nəsil və vəzifə səviyyəsi üzrə bölgü.

## Qəbul kanalları
![Qəbul kanalları](screenshots/02-qebul-kanallari.png)

İşə qəbul kvotası və onun dolumu, kanallar üzrə nəticələr, qalma faizi, departamentlər üzrə kvota və real qəbul.

## Trend və illik müqayisə
![Trend və illik müqayisə](screenshots/03-trend-illik-muqayise.png)

2026 və 2025 üzrə işə qəbul, işdən çıxanlar, xalis artım və çıxış səbəbləri.

## İmkanlar
- 3 əsas səhifə və 2 tooltip səhifəsi
- Bölmə, departament, ofis, cins, kanal tipi və vəzifə üzrə filterlər (səhifəyə görə)
- Səhifələrarası naviqasiya və filterləri təmizləmə düyməsi
- Status göstəriciləri və şərti formatlaşdırma

## Model
![Data modeli](model/model.svg)

İnteraktiv variant: `model/model-interactive.html` faylını yükləyib brauzerdə aç (cədvəlləri sürüşdürmək olur).

| Haradan | Haraya | Tip |
|---|---|---|
| Employees[Department] | Departments[Department] | Çox-bir |
| Quota[Department] | Departments[Department] | Çox-bir |
| Employees[Birth Date], [Hire Date], [Termination Date], [Updated On] | LocalDateTable[Date] (hər sütuna ayrıca) | Çox-bir |

Əsas cədvəllər: `Employees`, `Departments`, `Quota`. Ölçülər ayrıca `Measures1_`, `Measures2_`, `Measures3_` cədvəllərində qruplaşdırılıb. Bütün DAX kodları: [dax/measures.md](dax/measures.md).

## Struktur
| Qovluq | Məzmun |
|---|---|
| `pbix/` | Hesabat faylı (data, model və DAX kodları daxilində) |
| `report/` | Səhifə və vizualların JSON tərifləri |
| `model/` | Model diaqramı |
| `dax/` | DAX kodları və metadata sorğuları |
| `screenshots/` | Ekran görüntüləri |

## Necə açmaq olar
`pbix/HR_Dashboard.pbix` faylını Power BI Desktop-da açın.
