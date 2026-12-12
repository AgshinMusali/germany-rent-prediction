# Germany Rent Prediction

[Read in English](README.md)

## 1. Məqsəd
Bu layihədə Almaniyada kirayə mənzilin **baza kirayəsini (`baseRent`)** elan yazılmazdan əvvəl qiymətləndirən model qurulub. Model mənzili elana qoymaq istəyən ev sahibləri və kirayə bazarını araşdıran şəxslər üçün başlanğıc qiymət verir.

## 2. Dataset
Mənbə: Kaggle, "Apartment rental offers in Germany" (ImmobilienScout24 elanları). Dataset 4 snapshot-dan ibarətdir (Sep18, May19, Oct19, Feb20), cəmi 268 850 sətir və 49 sütun. Eyni mənzil bir neçə snapshot-da təkrar görünə bilər.

## 3. Hədəf: niyə `baseRent`, niyə `totalRent` yox
- `totalRent` içində istilik və xidmət haqqını daşıyır, yəni mənzilin özünün kirayəsini təmiz göstərmir.
- `totalRent` 15.1% boşdur, `baseRent` isə 0% boşdur.
- Yoxlama: `totalRent` dolu olan sətirlərin yalnız 68.4%-də `totalRent = baseRent + serviceCharge` düz çıxdı. Qalanlarında fərqin böyük hissəsi `heatingCosts` idi.

## 4. Təmizləmə qərarları
**Hədəfdəki səhvlər (sətir silindi):**
- `baseRent` 100 €-dan az və ya 100 000 €-dan çox: 217 sətir
- kirayə 1 m² üçün 100 €-dan çox: 10 sətir (train 7, val 3)

**Xüsusiyyətlərdəki səhvlər (dəyər NaN oldu, sətir qaldı):**
- sahə 5 m² və ya az
- otaq sayı 20-dən çox
- mərtəbə 100-dən çox
- tikinti ili 1500-dən əvvəl və ya 2021-dən sonra

**Boş dəyərlər:** NaN-lar yalnız train setinin medianı ilə dolduruldu (val və test-ə eyni rəqəmlər tətbiq edildi). `floor` və `yearConstructed` üçün əlavə olaraq "bu dəyər boş idi" bayraq sütunu yaradıldı.

**Qayda:** səhv hədəfdədirsə, sətir silinir (model yanlış cavabı öyrənməməlidir). Səhv xüsusiyyətdədirsə, yalnız o xana NaN olur, sətir qalır.

## 5. Bölgü
Data qrup üzrə bölündü (train 70% / val 15% / test 15%). Səbəb: eyni mənzil elanı bir neçə snapshot-da təkrar görünür (20 463 sətir, 9 206 qrup). Təsadüfi bölsəydik, eyni mənzil həm train-də, həm test-də olardı və model "imtahan sualını" əvvəlcədən görərdi (data sızması).
Qrup açarı: `geo_plz`, `street`, `livingSpace`, `noRooms`, `baseRent`, `floor`. Bir qrupun bütün sətirləri eyni hissəyə düşür.
Təmizləmədən sonra: train 188 116 / val 40 237 / test 40 270.
Yoxlama: qrup kəsişməsi 0 / 0 / 0, `baseRent` medianı üç hissədə 5 € daxilində eynidir.

## 6. Modeldən çıxarılan sütunlar
Model elandan əvvəl qiymət qiymətləndirir, ona görə elan yazılanda məlum olmayan sütunlar çıxarıldı:
- `totalRent`: içində `baseRent` var, yəni cavabın özünə yaxındır (sızma)
- `serviceCharge`, `heatingCosts`: elanla birlikdə təyin olunur, elandan əvvəl məlum deyil
- `baseRentRange`, `rent_m2`: hədəfdən hesablanmış sütunlardır
- `scoutId`: identifikator, mənzil haqqında məlumat vermir

## 7. Model müqayisəsi
Modellər sadədən mürəkkəbə doğru sınandı. Hər model eyni val setində MAE (orta mütləq səhv, avro ilə) ilə ölçüldü. Sütun sayı addımdan addıma dəyişdiyi üçün müqayisə yalnız ümumi istiqamət göstərir.

| Model | Val MAE (€) |
| --- | --- |
| Global median | 311.2 |
| Əyalət + sahə qutusu | 172.4 |
| Xətti reqressiya (22 sütun) | 239.1 |
| Log-xətti reqressiya | 218.2 |
| Random Forest (22 sütun) | 152.2 |
| Random Forest (67 sütun) | 113.0 |
| HistGradientBoosting (67 sütun) | 95.6 |
| HistGradientBoosting + `krs_med` (3 seed ortası) | 91.0 |

Əsas nəticələr:
- Sadə qutu falçısı xətti reqressiyadan yaxşı idi: mürəkkəb model avtomatik yaxşı deyil.
- Ən böyük qazanc modeli dəyişməkdən (Random Forest → HistGradientBoosting) və yer məlumatı (rayon, poçt kodu) əlavə etməkdən gəldi. Parametr tənzimləməsi cəmi ~2 € verdi.

Random Forest bir-birindən müstəqil çox ağacın proqnozunun ortasını alır. HistGradientBoosting isə ağacları ardıcıl qurur və hər yeni ağac əvvəlkilərin səhvlərini düzəldir. Bu data üçün ikinci yanaşma daha dəqiq çıxdı.

## 8. Yekun nəticə
Dondurulmuş konfiqurasiya: HistGradientBoosting (learning_rate 0.1, max_iter 500), 68 sütun.
Nəticə (3 seed, MAE, avro ilə):
- Validation: 91.0 ± 0.7
- Test: 91.9 ± 0.9

Test seti bütün qərarlar verildikdən sonra yalnız bir dəfə açıldı. Test val-dan 0.9 € yüksəkdir. Ehtimal olunan izah: bütün seçimlər (sütunlar, model) val-a baxaraq edilib, yəni val bir az xoşagələndir. Fərq həm də seed yayılması səviyyəsindədir, yəni real fərq olduğuna sübut yoxdur.

## 9. Hüdudlar
- **Dataset Almaniyanı tam əks etdirmir:** bu, ImmobilienScout24 elanlarıdır. Bəzi əyalətlərin (məsələn NRW, Sachsen) payı bütün ölkəninkindən fərqli ola bilər.
- **Test tam yeni dövr deyil:** train, val və test eyni 4 snapshot-dan gəlir (2018–2020). Qrup üzrə bölgü eyni mənzilin təkrarlanmasının qarşısını alır, amma modelin gələcək bazarda necə işləyəcəyini göstərmir. Zaman bölgüsü (Sep18–Oct19 train, Feb20 test) hələ sınanmayıb.
- **Hədəfdə hələ səhvlər qala bilər:** 227 aşkar səhv sətir silindi, amma qalan səhvlərin sayı məlum deyil.
- **Elan qiymətləri:** data Immoscout24-dən yığılmış kirayə elanlarından ibarətdir. Ona görə `baseRent` elanda yazılan istənilən qiymətdir, bağlanmış (imzalanmış) kirayə deyil.
- **Snapshot tarixləri:** Kaggle təsvirində üç yığma tarixi yazılıb (2018-09, 2019-05, 2019-10), amma faylda dörd tarix var (əlavə olaraq 2020-02). Səbəbi sənədləşdirilməyib, ona görə datanın özünə əsaslanıram.

- ## 10. Repo strukturu
- `01_exploration.ipynb`: araşdırma və təcrübələr (data yoxlamaları, təmizləmə qərarları, baseline-lar, model müqayisəsi). 3, 4 və 7-ci bölmələrdəki rəqəmlərin mənbəyi.
- `02_final_pipeline.ipynb`: xam datadan yekun nəticəyə qədər təmiz pipeline (bölgü, təmizləmə, sütunlar, HistGradientBoosting, 3 seed ilə val və test). Yuxarıdan aşağı işləyir. 8-ci bölmədəki rəqəmlərin mənbəyi.

Dataset (`immo_data.csv`, 274 MB) repo-ya daxil deyil. Kaggle-dan ("Apartment rental offers in Germany") yüklə və Colab-da işlətmək üçün Google Drive-da `/content/drive/MyDrive/immo_data.csv` yoluna qoy.
