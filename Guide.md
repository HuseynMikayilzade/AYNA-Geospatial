# AYNA Geofəza Tapşırığı — Təqdimat üçün tam bələdçi

Bu sənəd komandanın təqdimata hazırlaşması üçündür. Burada tapşırığın nə tələb etdiyi, bizim nə etdiyimiz, hər addımın səbəbi, nəticələr, məhdudiyyətlər və münsiflərin verə biləcəyi suallara hazır cavablar toplanıb. Bütün rəqəmlər `notebooks/Namiq_İsmayıllı.ipynb` faylındakı kodun və yadda saxlanmış nəticələrin özündən götürülüb.

> **Rəqəm yazılışı haqqında qeyd.** Mətndə onluq kəsrlər Azərbaycan qaydası ilə vergüllə yazılır (məsələn, 57,14 km). Rəsmi cavablar isə tapşırığın tələb etdiyi formatda, nöqtə ilə verilir (məsələn, `57.14`).

---

## 1. Qısa xülasə

AYNA (Azərbaycan Yerüstü Nəqliyyat Agentliyi) Bakıdakı velosiped zolaqlarının və velosiped parkinqlərinin koordinatlarını açıq məlumat kimi dərc edib. Tapşırıq iki hissədən ibarətdir: dəqiq geofəza hesablamaları (3 sual) və AYNA rəhbərliyinə strateji tövsiyə (maksimum 99 söz).

| Sual | Cavab |
|---|---|
| 1.1 — Zolaqların ümumi uzunluğu və ən çox zolağı olan küçə | `57.14, 8 Noyabr pr.` |
| 1.2 — Zolaqlara 50 m və daha yaxın olan parkinqlərin sayı | `87` |
| 1.3 — Şəhər çərçivəsindən kənarda qalan parkinqlər | `4: MPV-144-2, MPV-145-2, MPV-146-2, MPV-147-2` |
| Hissə 2 — Yeni zolaq üçün tövsiyə | Mövcud **«Vaqif pr.»** zolağını **şimal** istiqamətində uzatmaq |

---

## 2. Tapşırıq nə tələb edirdi?

### 2.1. Hissə 1: Dəqiq geofəza hesablamaları

- **Sual 1.1.** "Mövcud zolaqlar" qatındakı velosiped zolaqlarının **EPSG:32639** proyeksiyasında ümumi uzunluğu neçə kilometrdir (vergüldən sonra 2 rəqəm)? Ən çox velosiped zolağı olan küçə və ya prospekt hansıdır?
  Format: `Uzunluq km, Küçə adı` (nümunə: `17.19, 8 Səməd Vurğun k.`).
- **Sual 1.2.** "velosiped məntəqələri yeni" qatındakı 185 parkinqdən neçəsi mövcud velosiped zolaqlarına **50 metr və daha yaxın** məsafədə yerləşir?
  Format: yalnız tam ədəd.
- **Sual 1.3.** Bakının mərkəzi şəhər çərçivəsindən (enlik 40,30–40,46; uzunluq 49,70–50,05) kənarda neçə parkinq qalır və onların adları nədir?
  Format: `Say: Məntəqə adları` (nümunə: `4: MPV-144-2, …`).

### 2.2. Hissə 2: Strateji təhlil

AYNA rəhbərliyinə **"tənha" parkinqləri** şəbəkəyə ən tez qoşmaq üçün növbəti mərhələdə yeni velosiped zolağını hansı əsas istiqamət və ya küçə üzrə salmağı təklif edərdiniz və niyə? Əsaslandırma **maksimum 99 söz** olmalıdır.

### 2.3. Məlumat mənbələri və təhvil qaydaları

- **Velo Zolaq** — OpenData.az, AYNA: "Velosiped zolaqlarının coğrafi koordinatları" (`movcud-zolaqlar-velo.kmz`).
- **Velo Parkinq** — OpenData.az, AYNA: "Velosiped parkinq məntəqələrinin coğrafi koordinatları" (`mpv-v-mps.-son.kmz`).
- Notebook-da istifadə edilən fayl adları endirilən faylların **orijinal adları ilə eyni** olmalıdır.
- Yalnız notebook göndərilir. Fayl adı komanda adı və rəhbərin adı ilə adlandırılmalıdır (tapşırıqdakı nümunə: `Ayna_AynurNağıyeva.ipynb`).

---

## 3. Biznes konteksti: bu tapşırıq niyə vacibdir?

**AYNA nə istəyir?** Velosiped parkinqi yalnız təhlükəsiz yolla ona çatmaq mümkün olanda faydalıdır. Parkinq zolaqdan uzaqdırsa, istifadəçi ora avtomobil axınının içindən getməli olur. Belə parkinq az istifadə olunur, qoyulan investisiya isə tam qaytarılmır.

**"Tənha" parkinq** — ən yaxın velosiped zolağından 50 m-dən uzaqda yerləşən parkinqdir. 50 m həddi tapşırığın 1.2-ci sualından götürülüb. Bizim hesablamaya görə 185 parkinqdən **98-i** (53%) tənhadır. Deməli, parkinq şəbəkəsinin yarıdan çoxu zolaq şəbəkəsi ilə fiziki olaraq bağlı deyil.

**Rəhbərlik üçün əsas sual:** məhdud büdcə ilə növbəti zolağı harada salmaq lazımdır ki, ən çox tənha parkinq şəbəkəyə ən qısa müddətdə qoşulsun? Bu, investisiya prioriteti sualıdır. Biz cavabı məlumatlara əsaslanaraq verdik:

- yeni zolaq sıfırdan deyil, **mövcud zolağın davamı** kimi təklif olunur. Bu, şəbəkənin bütövlüyünü qoruyur və adətən daha ucuz başa gəlir;
- seçim konkret ölçülə bilən göstəricilərə əsaslanır: hansı mövcud zolağa ən çox tənha parkinq yaxındır;
- şəhərdən çox uzaq olan 4 parkinq ayrıca, uzunmüddətli mərhələ kimi göstərilir. Onlar tez qoşula bilməz və təhlili təhrif etməməlidir.

---

## 4. Məlumatlar

### 4.1. KMZ və KML nədir?

**KML** (Keyhole Markup Language) Google Earth-in coğrafi obyektləri saxlamaq üçün istifadə etdiyi XML formatıdır. **KMZ** isə içində KML faylı olan ZIP arxividir. KML standartına (2.2) görə koordinatlar həmişə **WGS84 uzunluq/enlik** sistemində, yəni **EPSG:4326**-da saxlanılır. Faylların heç birində koordinat sistemi ayrıca göstərilməyib, buna görə standartın tələbi tətbiq edilib.

### 4.2. Faylların məzmunu

| Fayl | Ölçü | İçindəki qatlar |
|---|---|---|
| `movcud-zolaqlar-velo.kmz` | 11 816 bayt | **Mövcud zolaqlar** — 61 xətt (LineString) |
| `mpv-v-mps.-son.kmz` | 87 908 bayt | **velosiped məntəqələri yeni** — 185 nöqtə; əlavə olaraq köhnə "Velosiped yolları 2025 yanvar" qatı (45 xətt) və Google Earth-dən qalmış 649 + 10 əlaqəsiz nöqtə |

**Vacib məqam:** parkinq arxivində cəmi 889 obyekt var, onlardan yalnız 185-i lazım olan parkinqlərdir. Faylın hamısını oxuyub "bütün nöqtələr parkinqdir" desəydik, nəticə tamamilə səhv olardı. Buna görə qatları adına görə seçdik (bax: 5.2).

### 4.3. Məlumat keyfiyyəti ilə bağlı aşkar etdiklərimiz

- **Boş seqment:** zolaqlar qatında "8 Noyabr pr." adlı bir seqmentin koordinatı yoxdur. Onu silmədik, uzunluğu 0 m kimi hesablandı.
- **Təkrarlanan adlar:** 61 seqmentdə 54 unikal ad var. Bəzi küçələr bir neçə seqmentə bölünüb (məsələn, "8 Noyabr pr." — 3 seqment).
- **Yazılış uyğunsuzluqları:** eyni küçə müxtəlif cür yazılıb: `Kövkəb` / `Keykab`, `Xəqani` / `Xaqani`, `Bulvar` / `Bulvar 2`.
- **Parkinqlər təmizdir:** 185 nöqtənin hamısının adı unikaldır, boş və ya təkrarlanan koordinat yoxdur, hündürlük (z) dəyərləri sıfırdır.

---

## 5. Texnoloji yanaşma

### 5.1. İstifadə olunan alətlər

- **Python 3.12**, Jupyter Notebook.
- **geopandas** — coğrafi cədvəllər, proyeksiya, məkan birləşmələri.
- **shapely** — həndəsi əməliyyatlar (uzunluq, məsafə, birləşmə).
- **pyproj** — koordinat sistemləri arasında çevirmə.
- **pyogrio / GDAL** — müstəqil yoxlama üçün ikinci KML oxuyucusu.
- Standart kitabxanalar: `zipfile`, `xml.etree` (KMZ-ni açmaq və KML-i oxumaq üçün).

### 5.2. Məlumatların yüklənməsi

1. **Faylın tapılması.** Notebook KMZ fayllarını əvvəlcə öz qovluğunda, sonra `data/raw/` və `../data/raw/` qovluqlarında axtarır. Fayl adları orijinaldır.
2. **Öz KML oxuyucumuz.** KMZ arxivi açılır, `doc.kml` oxunur və hər obyekt (Placemark) **qovluq yolu** ilə birlikdə cədvələ yazılır. Beləliklə, hansı obyektin hansı qata aid olduğu dəqiq bilinir.
3. **Qatın seçilməsi.** Tapşırıq qatları adı ilə göstərir ("Mövcud zolaqlar", "velosiped məntəqələri yeni"). Biz də məhz bu qatları qovluq adına görə seçdik. Seçilmiş qatın içində heç bir obyekt süzülmür.
4. **Bütövlük yoxlamaları** (`assert`): zolaqlar yalnız xətt, parkinqlər yalnız nöqtədir; parkinq sayı dəqiq 185-dir; adlar unikaldır; koordinatlar UTM 39N zonasına düşür; hündürlük sıfırdır.
5. **GDAL ilə çarpaz yoxlama.** Eyni qatları müstəqil oxuyucu (GDAL) ilə də oxuduq. O da 61 zolaq və 185 parkinq göstərdi və koordinat sistemini EPSG:4326 kimi təyin etdi. Bu, öz oxuyucumuzun səhvsiz işlədiyini təsdiqləyir.

### 5.3. Proyeksiya: niyə EPSG:32639?

- EPSG:4326-da koordinatlar **dərəcə** ilə verilir. Dərəcə ilə uzunluğu və məsafəni metrlə düzgün ölçmək olmaz, çünki bir dərəcə uzunluğun metr qarşılığı enlikdən asılı olaraq dəyişir.
- **EPSG:32639** — "WGS 84 / UTM zone 39N" proyeksiyasıdır. Vahidi **metrdir**. UTM 39-cu zona 48°–54° şərq uzunluqlarını əhatə edir, Bakı (~49,8° ş.u.) bu zonanın içindədir. Bu proyeksiyanı tapşırığın özü tələb edir.
- Bütün uzunluq və məsafələr EPSG:32639-da hesablandı. Orijinal EPSG:4326 məlumatları dəyişməz saxlanıldı (onlar 1.3-cü sualda lazımdır).
- **Yoxlama:** koordinatları EPSG:32639-a çevirib geri qaytardıq. Maksimal xəta ~2·10⁻¹⁴ dərəcədir, yəni çevirmə itkisizdir.

---

## 6. Sual 1.1: Ümumi uzunluq və aparıcı küçə

### Metod

1. "Mövcud zolaqlar" qatının 61 seqmenti EPSG:32639-a çevrildi.
2. Hər seqmentin uzunluğu metrlə hesablandı. Boş seqmentin uzunluğu 0 m-dir.
3. Bütün uzunluqlar toplandı: **57 138,14 m → 57,14 km**.
4. Küçə reytinqi üçün seqmentlər mənbədəki **dəqiq ada** görə qruplaşdırıldı və uzunluqlar toplandı.

### Nəticə

| Yer | Küçə | Seqment | Uzunluq | Pay |
|---|---|---|---|---|
| 1 | **8 Noyabr pr.** | 3 | 13,856 km | 24,3% |
| 2 | Neftçilər pr-Bulvar | 1 | 2,263 km | 4,0% |
| 3 | Xətai pr. | 1 | 2,015 km | 3,5% |
| 4 | 28 may küç. | 1 | 1,935 km | 3,4% |
| 5 | Mətbuat pr. | 1 | 1,907 km | 3,3% |

"8 Noyabr pr." ikinci yerdəki küçədən **11,59 km** irəlidədir. Bu, bütün şəbəkənin təxminən dörddə biridir. Onun seqmentləri 7 607,4 m, 6 248,9 m və 0 m (boş seqment) uzunluğundadır.

**Cavab:** `57.14, 8 Noyabr pr.`

### Adların normallaşdırılması (yalnız müqayisə üçün)

Adlarda yazılış fərqləri olduğuna görə yoxladıq: adları birləşdirsək, lider dəyişərmi?

**Qayda:** iki ad yalnız o halda birləşdirilir ki, (a) onlar ancaq yazılışla, transliterasiya ilə və ya sondakı seqment nömrəsi ilə fərqlənsin **və** (b) həndəsələri bir-birinə 50 m-dən yaxın olsun.

- Birləşdirildi: `Keykab xanım Səfərəliyeva 2` → `Kövkəb Xanım Səfərəliyeva küç.` (17,4 m), `Bulvar 2` → `Bulvar` (0,1 m).
- Yoxlama üçün saxlanıldı: `Xəqani küç.` / `Xaqani küçəsi` (2,5 m). Ehtimal ki, eyni küçədir, amma birləşdirilmədi.
- Ayrı saxlanıldı: fərqli küçələr, birləşdirici keçidlər və ərazi adları (məsələn, `28 may HUB` obyekt adıdır, küçə deyil).

**Nəticə:** normallaşdırmadan sonra da, hətta "yoxlama" cütü birləşdirilsə də, lider **8 Noyabr pr.** olaraq qalır. Rəsmi cavab mənbədəki dəqiq adlara əsaslanır.

---

## 7. Sual 1.2: Zolaqlara 50 m və daha yaxın parkinqlər

### Metod

1. 185 parkinq və 60 boş olmayan zolaq seqmenti EPSG:32639-dadır. Boş seqmentin həndəsəsi olmadığı üçün o, məsafə hesablamasına daxil edilmir.
2. Hər parkinq üçün **zolaq xəttinə ən qısa düz məsafə** metrlə hesablandı. Məsafə zolağın başlanğıc nöqtəsinə deyil, xəttin özünə ölçülür.
3. Parkinq `məsafə ≤ 50 m` olduqda sayılır. "50 metr və daha yaxın" ifadəsi 50 m-in özünü də daxil edir.
4. **Üç müstəqil üsul** eyni nəticəni verməlidir:
   - bütün zolaqların birləşməsinə məsafə;
   - hər seqmentə məsafələrin minimumu;
   - `sjoin_nearest` (geopandas-ın ən yaxın obyekt birləşməsi).

   Üç üsul tam üst-üstə düşdü.

### Nəticə

- 50 m və daha yaxın: **87** parkinq; 50 m-dən uzaq: **98** parkinq.
- **Həddə həssaslıq yoxdur:** 50 m-ə ən yaxın uyğun gələn məsafə 45,71 m, ən yaxın uyğun gəlməyən isə 54,97 m-dir. Dəqiq 50 m-də heç bir parkinq yoxdur. Kiçik ölçmə fərqləri cavabı dəyişməz.
- Məsafələrin medianı 86,3 m, minimumu 0,3 m, maksimumu təxminən 24,3 km-dir.

**Cavab:** `87`

---

## 8. Sual 1.3: Şəhər çərçivəsindən kənar parkinqlər

### Metod

- Yoxlama parkinqlərin **orijinal WGS84 koordinatları** (KML-dən oxunan dəyərlər) üzərində aparıldı. Proyeksiya edilib geri çevrilmiş koordinatlar istifadə olunmadı, çünki çərçivə dərəcə ilə verilib.
- Parkinq kənarda sayılır, əgər: `enlik < 40,30` və ya `enlik > 40,46` və ya `uzunluq < 49,70` və ya `uzunluq > 50,05`.
- Sərhədin üzərindəki nöqtələr **daxildə** sayılır. Amma faktiki olaraq heç bir parkinq sərhədin üzərində deyil: ən yaxın parkinq sərhədə 0,033 dərəcə məsafədədir.

### Nəticə

| Parkinq | Uzunluq | Enlik | Pozulan şərt |
|---|---|---|---|
| MPV-144-2 | 49,982424 | 40,591873 | enlik > 40,46 |
| MPV-145-2 | 49,970107 | 40,588524 | enlik > 40,46 |
| MPV-146-2 | 49,937782 | 40,578539 | enlik > 40,46 |
| MPV-147-2 | 49,936281 | 40,582805 | enlik > 40,46 |

Dördü də çərçivənin **şimalında**, ən yaxın zolaqdan təxminən 22–24 km uzaqdadır.

**Cavab:** `4: MPV-144-2, MPV-145-2, MPV-146-2, MPV-147-2`

---

## 9. Hissə 2: Strateji tövsiyə

### 9.1. Tənha parkinqlər

98 tənha parkinq iki qrupa bölündü:

- **Çərçivədən kənar qrup (4 parkinq)** — 1.3-cü sualdakı parkinqlər. Onlar şəbəkədən 21,5–24,3 km uzaqdadır və tez qoşula bilməz. Buna görə ayrıca baxılır.
- **Şəhərdaxili tənha parkinqlər (94)** — qalanların hamısı.

Şəhərdaxili tənha parkinqlərin ən yaxın zolağa məsafəyə görə bölgüsü:

| Məsafə | Parkinq sayı |
|---|---|
| 50–500 m | 37 |
| 0,5–1 km | 15 |
| 1–2 km | 23 |
| 2–5 km | 19 |

### 9.2. Metod: "lövbər zolaq" (anchor lane)

Bu metod heç bir sərbəst parametr (klaster radiusu və s.) tələb etmir:

1. Hər şəhərdaxili tənha parkinq **ən yaxın mövcud zolağa** (mənbədəki ada görə) aid edilir.
2. Hər zolaq üçün iki göstərici hesablanır:
   - ona ən yaxın olan tənha parkinqlərin **ümumi sayı**;
   - bunlardan **1 km daxilində** olanların sayı.
3. Hər iki göstəricidə birinci olan zolaq **lövbər zolaq** seçilir. Hər iki göstərici fərqli lider göstərsəydi, kod dayanacaq və tövsiyənin yenidən baxılmasını tələb edəcəkdi.
4. **İstiqamət:** lövbər zolağın ən yaxın nöqtəsindən ona aid parkinqlərin mərkəzinə (sentroidinə) olan kompas bucağı hesablanır və 8 istiqamətli kompasa (şimal, şimal-şərq, …) çevrilir.
5. **Yayılma yoxlaması:** lövbər zolağa aid parkinqlərin neçə faizinin əsas istiqamətdən ±67,5° sektorda yerləşdiyi yoxlanılır.

### 9.3. Nəticələr

| Zolaq | Ən yaxın tənha parkinq | Onlardan 1 km daxilində | Median məsafə |
|---|---|---|---|
| **Vaqif pr.** | **27** | **9** | 1 686 m |
| Mətbuat pr. | 14 | 8 | 795 m |
| 8 Noyabr pr. | 13 | 6 | 1 062 m |
| Xətai pr. | 13 | 5 | 1 183 m |
| Şəfayət Mehdiyev küç. | 7 | 4 | 947 m |

- **Lövbər zolaq: Vaqif pr.** Hər iki göstəricidə birincidir, ikinci yerdə Mətbuat prospektidir (14 və 8).
- Vaqif prospektinin mövcud zolağı 821 m uzunluğundadır.
- **İstiqamət:** bucaq 344°-dir. 8 istiqamətli kompasda bu, **şimal** sektoruna düşür. Dəqiq desək, şimaldan bir qədər qərbə (təxminən 16°) meyillidir.
- **Yayılma:** 27 parkinqin **96%-i** əsas istiqamətdən ±67,5° sektorda yerləşir. Parkinqlər zolaqdan 58 m-dən 4 188 m-ə (~4,2 km) qədər məsafədədir.

**Kontekst üçün klasterlər (reytinqə təsir etmir):** tənha parkinqlər 300 m radiuslu buferlərlə qruplaşdırılanda ən böyük qrup 13 parkinqdən ibarətdir və onlardan 10-u Vaqif prospektinə ən yaxındır. Vaqif prospektinin şimalında daha iki kiçik qrup var (4 və 3 parkinq).

### 9.4. Xəritənin oxunuşu (`outputs/maps/part2_map.png`)

- **Sol panel:** bütün 185 parkinq və zolaqlar. Boz xətlər mövcud zolaqlar, qırmızı qalın xətt Vaqif prospektidir. Yaşıl nöqtələr 50 m daxilindəki 87 parkinq, narıncı nöqtələr 94 şəhərdaxili tənha parkinq, qırmızı üçbucaqlar Vaqif prospektinə ən yaxın 27 parkinq, bənövşəyi kvadratlar isə çərçivədən kənar 4 parkinqdir (yuxarı sağ küncdə).
- **Sağ panel:** şəhər mərkəzinin yaxından görünüşü. Qırmızı ox Vaqif prospektindən parkinqlərin mərkəzinə doğru təklif olunan istiqaməti (şimal) göstərir.
- Oxlar EPSG:32639 koordinatlarıdır (metr). "1e6" yazısı şaquli ox dəyərlərinin milyonla vurulduğunu bildirir.

### 9.5. Təqdim olunan mətn (90 söz)

> Tövsiyə: yeni zolaq mövcud «Vaqif pr.» zolağının davamı kimi şimal istiqamətində salınmalıdır. Səbəb: 185 parkinqdən 98-i zolaqlardan 50 m-dən uzaqdır. Şəhərdaxili 94 tənha parkinqdən ən çoxu — 27-si — «Vaqif pr.» zolağına ən yaxındır; onlardan 9-u 1 km daxilindədir, 96%-i isə əsas istiqamətdən ±67,5° sektorda, zolaqdan 4,2 km-ə qədər məsafədə yerləşir. Hər iki göstəricidə ikinci yerdə «Mətbuat pr.» zolağıdır (müvafiq olaraq 14 və 8). Şəhər çərçivəsindən kənardakı 4 parkinq şəbəkədən 22–24 km uzaqdadır və ayrıca, uzunmüddətli mərhələdə nəzərdən keçirilməlidir. Yol şəbəkəsi, trafik və təhlükəsizlik məlumatları olmadığından dəqiq marşrut yerində yoxlanmalıdır.

Bu mətn `optimization-ai-text-corrections` budağındakı versiyadır. `main` budağında köhnə versiya (75 söz) qalıb.

### 9.6. Biznes əsaslandırması

- **Ən çox fayda:** Vaqif pr. istiqaməti ən çox tənha parkinqə (27) xidmət edir, bu da ikinci namizəddən (14) təxminən iki dəfə çoxdur.
- **Şəbəkənin bütövlüyü:** yeni zolaq mövcud zolağın davamıdır, ayrıca təcrid olunmuş zolaq deyil. İstifadəçi parkinqdən bütöv şəbəkəyə çıxa bilir.
- **Mərhələli yanaşma:** əvvəlcə 1 km daxilindəki 9 parkinq tez qoşula bilər, sonra zolaq şimala doğru uzadılaraq qalan parkinqlərə çatır (4,2 km-ə qədər).
- **Növbəti namizəd:** Mətbuat pr. (14 parkinq; median məsafə daha qısadır — 795 m) növbəti mərhələ üçün güclü variantdır.
- **Uzunmüddətli mərhələ:** şəhərdən kənardakı 4 parkinq 22–24 km uzaqlıqdadır. Onları qısa müddətdə zolaqla qoşmaq real deyil.

---

## 10. Yoxlamalar və təkrarlana bilmə

Notebook-da hər mühüm addım `assert` ilə yoxlanılır. Yoxlama uğursuz olarsa, notebook dayanır və səhv cavab çap edilmir.

- Qatlar düzgün seçilib: 61 zolaq, 185 parkinq; həndəsə tipləri düzgündür; adlar unikaldır.
- GDAL eyni sayları göstərir (61 və 185).
- Koordinat sistemləri düzgündür: orijinal EPSG:4326, hesablama EPSG:32639; geri çevirmə xətası < 10⁻⁶ dərəcə.
- Boş seqment uzunluğa dəqiq 0 m əlavə edir.
- Üç məsafə üsulu üst-üstə düşür.
- Çərçivə şərti iki fərqli yazılışla yoxlanılır və eyni nəticə verir.
- Hissə 2-nin lideri və ikincisi iki fərqli göstəricidə eynidir.
- Hissə 2 mətni 99 sözdən çox deyil.
- Son hücrə bütün əsas yoxlamaları təkrarlayır və cavabları yalnız bundan sonra çap edir.

**Təkrarlana bilmə:** bütün cavablar notebook-dakı dəyişənlərdən çap olunur, əl ilə yazılmış rəqəm yoxdur. Mənbə faylların SHA-256 heşləri notebook-da göstərilir. Belə ki, kimsə fərqli versiyalı fayl istifadə etsə, bunu dərhal görmək olar.

---

## 11. Məhdudiyyətlər (dürüst cavab üçün)

- **Düz xətt məsafəsi.** Bütün məsafələr düz xətt üzrədir, yol boyunca marşrut uzunluğu deyil. Yol şəbəkəsi məlumatı verilməyib.
- **Olmayan məlumatlar:** trafik intensivliyi, yol eni, təhlükəsizlik, tikinti imkanı, parkinqlərin istifadə statistikası.
- **Parametrlər:** 1 km, ±67,5° və 300 m klaster radiusu mühəndislik seçimidir. 50 m isə tapşırıqdan gəlir. Lider iki göstəricidə eyni olduğuna görə nəticə parametrlərə həddindən artıq həssas deyil, amma bu tam həssaslıq analizi deyil.
- **Ad uyğunsuzluqları.** Küçə reytinqi mənbədəki adlardan asılıdır. Normallaşdırma lideri dəyişmir, amma aşağı yerlərin sırası dəyişə bilər.
- **Çərçivə.** Mərkəzi şəhər çərçivəsi tapşırıqda verilmiş sadə düzbucaqlıdır, rəsmi inzibati sərhəd deyil.
- **Tövsiyə istiqamətdir, marşrut deyil.** Konkret küçə boyunca marşrut yerində yoxlanmalıdır.

---

## 12. Olası suallar və cavablar

### Texniki suallar

**1. Niyə məhz EPSG:32639?**
Tapşırıq bunu tələb edir. Bu, metrlə işləyən UTM 39N proyeksiyasıdır və Bakı bu zonanın içindədir (48°–54° ş.u.). Dərəcə ilə uzunluq ölçmək düzgün olmazdı.

**2. Koordinatlar ilkin olaraq hansı sistemdədir?**
KML standartına görə WGS84 (EPSG:4326). Faylda ayrıca koordinat sistemi göstərilməyib. GDAL da EPSG:4326 təyin etdi.

**3. Niyə hazır kitabxana ilə deyil, öz KML oxuyucunuzla oxudunuz?**
Parkinq arxivində dörd qat və 889 obyekt var. Bizə hər obyektin hansı qovluğa aid olduğunu dəqiq bilmək lazım idi. Öz oxuyucumuz qovluq yolunu saxlayır. Nəticəni isə GDAL ilə müstəqil yoxladıq, saylar üst-üstə düşdü.

**4. Parkinq faylında başqa qatlar da var. Onları niyə nəzərə almadınız?**
Tapşırıq məhz "velosiped məntəqələri yeni" qatını göstərir. Digər qatlar köhnə zolaq xətləri (2025 yanvar) və Google Earth-dən qalmış əlaqəsiz nöqtələrdir. Onları daxil etsəydik, parkinq sayı 185 deyil, 800-dən çox olardı.

**5. Boş seqmentlə nə etdiniz?**
"8 Noyabr pr." adlı bir seqmentin koordinatı yoxdur. Onu silmədik, uzunluğunu 0 m kimi saydıq. Ümumi uzunluğa təsiri sıfırdır. Məsafə hesablamasında isə həndəsəsi olmadığı üçün istifadə edilmədi.

**6. Niyə küçələri dəqiq adla qruplaşdırdınız?**
Bu, mənbəyə ən sadiq və təkrarlana bilən yanaşmadır. Normallaşdırmanı ayrıca yoxladıq: lider yenə də 8 Noyabr prospektidir, fərq isə 11,59 km-dir.

**7. Ümumi uzunluğa HUB, bulvar və ərazi adlı seqmentlər də daxildir. Bu düzgündürmü?**
Bəli. Sual "Mövcud zolaqlar" qatının ümumi uzunluğunu soruşur. Bu seqmentlər həmin qatın bir hissəsidir və onları çıxarmaq üçün tapşırıqda heç bir əsas yoxdur.

**8. "50 metr və daha yaxın" necə şərh olundu?**
`məsafə ≤ 50 m`, yəni 50 m-in özü də daxildir. Faktiki olaraq dəqiq 50 m-də parkinq yoxdur (ən yaxın dəyərlər 45,71 m və 54,97 m), buna görə şərh cavaba təsir etmir.

**9. Məsafə nəyə qədər ölçülür?**
Zolaq xəttinin ən yaxın nöqtəsinə, düz xətt üzrə və metrlə. Zolağın başlanğıc nöqtəsinə və ya mərkəzinə deyil.

**10. Niyə üç müxtəlif üsul?**
Hesablama səhvini istisna etmək üçün. Birləşmiş şəbəkəyə məsafə, hər seqmentə məsafələrin minimumu və `sjoin_nearest` eyni nəticəni verdi.

**11. `sjoin_nearest`-də bərabər məsafəli hallar necə həll olunur?**
Parkinq iki zolağa eyni məsafədədirsə, birinci tapılan saxlanılır. Bu, yalnız "ən yaxın zolağın adı" sütununa təsir edir, məsafəyə və 87 cavabına isə təsir etmir.

**12. 1.3-cü sualda niyə proyeksiya edilmiş koordinatları istifadə etmədiniz?**
Çərçivə dərəcə ilə verilib. Ona görə orijinal WGS84 koordinatlarını birbaşa yoxladıq ki, çevirmədən yaranan heç bir yuvarlaqlaşdırma olmasın.

**13. Sərhədin üzərindəki nöqtələr necə sayıldı?**
Daxildə. Amma heç bir parkinq sərhədin üzərində deyil, ən yaxın nöqtə sərhədə 0,033° məsafədədir.

**14. ±67,5° haradan gəlir?**
8 istiqamətli kompasda hər sektor 45°-dir. ±67,5° əsas sektorla yanaşı, iki qonşu sektoru da əhatə edir (cəmi 135°). Bu, "parkinqlər ümumilikdə bu istiqamətdədirmi?" sualına cavab verən təsviri yoxlamadır. Lövbər zolağın seçiminə təsir etmir.

**15. Niyə 1 km?**
Bu, "tez qoşula bilən" parkinqlər üçün praktik həddir. Əsas göstərici isə ümumi saydır. Vaqif pr. hər iki göstəricidə birincidir, buna görə seçim yalnız 1 km-dən asılı deyil.

**16. 300 m klasterlər nə üçündür?**
Yalnız kontekst üçündür: parkinqlərin harada sıx yerləşdiyini göstərir. Reytinqə və tövsiyəyə təsir etmir.

**17. Nəticələr təkrarlana bilərmi?**
Bəli. Notebook başdan sona xətasız işləyir, cavablar dəyişənlərdən çap olunur, mənbə faylların heşləri göstərilir və hər addım `assert` ilə yoxlanılır.

**18. Notebook-u necə işə salmaq olar?**
İki KMZ faylı notebook-un yanında və ya `../data/raw/` qovluğunda orijinal adları ilə olmalıdır. Python 3.12 və geopandas, shapely, pyproj, pyogrio paketləri lazımdır. Sonra bütün hücrələr ardıcıl işə salınır.

### Biznes suallar

**19. Niyə məhz Vaqif prospekti?**
Şəhərdaxili 94 tənha parkinqdən ən çoxu — 27-si — Vaqif pr. zolağına ən yaxındır. Bu, ikinci namizəddən (Mətbuat pr., 14) təxminən iki dəfə çoxdur. 1 km daxilindəki parkinqlərin sayında da Vaqif pr. birincidir (9).

**20. Mətbuat prospektinin parkinqləri daha yaxındır (median 795 m). Niyə onu seçmədiniz?**
Düzdür, Mətbuat prospektinin parkinqləri orta hesabla daha yaxındır. Amma tapşırıq tənha parkinqləri ən çox qoşmağı soruşur. Vaqif pr. istiqaməti təxminən iki dəfə çox parkinqə xidmət edir. 1 km daxilində isə fərq kiçikdir (9 və 8). Mətbuat pr. növbəti mərhələ üçün ən güclü variantdır.

**21. "Ən tez qoşmaq" nəyə görə ölçülür?**
Mövcud zolaqdan uzatma: yeni zolaq sıfırdan başlamır, şəbəkəyə dərhal bağlı olur. Üstəlik, ilk 9 parkinq 1 km daxilindədir və birinci mərhələdə qoşula bilər.

**22. "Şimal istiqaməti" konkret hansı küçədir?**
Məlumatlarda yol şəbəkəsi yoxdur. Buna görə biz konkret küçə deyil, mövcud zolağa bağlı istiqamət təklif edirik. Dəqiq marşrut yol şəbəkəsi, trafik və təhlükəsizlik məlumatları ilə yerində müəyyən edilməlidir.

**23. Yeni zolaq nə qədər uzun olmalıdır?**
Biz marşrut uzunluğunu hesablamadıq, çünki yol məlumatı yoxdur. Düz xətt üzrə Vaqif prospektinə aid parkinqlər zolaqdan 58 m-dən ~4,2 km-ə qədər məsafədədir. İlk mərhələ (1 km daxilində 9 parkinq) qısa uzatma ilə həll oluna bilər.

**24. Bu təklifin dəyəri və ya büdcəsi nə qədərdir?**
Məlumatlarda xərc göstəricisi yoxdur, buna görə büdcə hesablamadıq. Mövcud zolağın uzadılması adətən yeni, təcrid olunmuş zolaqdan daha səmərəlidir, amma bunu rəqəmlə sübut edə bilmərik.

**25. Şəhərdən kənardakı 4 parkinqlə nə etmək lazımdır?**
Onlar şəbəkədən 22–24 km uzaqdadır və hamısı çərçivənin şimalındadır. Qısa müddətdə zolaqla qoşulması real deyil. Ayrıca, uzunmüddətli mərhələ kimi və ya yerli şəbəkə yaradılması baxımından nəzərdən keçirilməlidir.

**26. 98 tənha parkinq çoxdurmu?**
Bəli, bu, bütün parkinqlərin 53%-idir. Yəni parkinq şəbəkəsinin yarıdan çoxu zolaq şəbəkəsi ilə birbaşa bağlı deyil. Bu, növbəti investisiyanın zolaqlara yönəldilməsinin vacibliyini göstərir.

**27. Təhlili daha da yaxşılaşdırmaq üçün hansı məlumatlar lazımdır?**
Yol şəbəkəsi (marşrut məsafəsi üçün), parkinqlərin istifadə statistikası, trafik intensivliyi, yol eni və təhlükəsizlik göstəriciləri, tikinti xərcləri.

**28. Nəticə nə dərəcədə etibarlıdır?**
Hissə 1-in cavabları dəqiq və çoxsaylı yoxlamalarla təsdiqlənib. Hissə 2 isə məlumatlara əsaslanan istiqamət tövsiyəsidir. Lider iki fərqli göstəricidə eynidir, amma son marşrut sahə yoxlaması tələb edir.

**29. Xəritədə nə görürük?**
Bax: 9.4. Qısaca: yaşıl — zolağa yaxın parkinqlər, narıncı — tənha parkinqlər, qırmızı üçbucaqlar — Vaqif prospektinə aid parkinqlər, qırmızı ox — təklif olunan istiqamət, bənövşəyi — şəhərdən kənar parkinqlər.

**30. Niyə notebook-un bir hissəsi ingilis dilindədir?**
Texniki izahlar ingilis dilində yazılıb, Hissə 2-nin cavabı isə Azərbaycan dilindədir. Bu barədə komanda qərar verməlidir (bax: bölmə 15).

---

## 13. Terminlər lüğəti

| Termin | İzah |
|---|---|
| CRS / koordinat sistemi | Koordinatların hansı sistemdə ifadə olunduğunu təyin edir |
| EPSG:4326 (WGS84) | Dərəcə ilə uzunluq/enlik sistemi; GPS və KML standartı |
| EPSG:32639 (UTM 39N) | Metrlə işləyən proyeksiya; Bakını əhatə edən zona |
| Proyeksiya | Yer kürəsinin səthini müstəviyə köçürmək üsulu |
| KML / KMZ | Google Earth formatı / onun ZIP arxivi |
| Qat (layer) | Eyni tipli obyektlər qrupu (məsələn, bütün zolaqlar) |
| LineString | Xətt həndəsəsi (zolaq seqmenti) |
| Point | Nöqtə həndəsəsi (parkinq) |
| Seqment | Zolağın ayrıca xətt hissəsi |
| Tənha parkinq | Ən yaxın zolaqdan 50 m-dən uzaq olan parkinq |
| Lövbər zolaq | Yeni zolağın uzadılacağı mövcud zolaq |
| Kompas bucağı (bearing) | Şimaldan saat əqrəbi istiqamətində ölçülən bucaq |
| Sentroid | Nöqtələr qrupunun həndəsi mərkəzi |
| `sjoin_nearest` | Hər obyekti ən yaxın obyektlə birləşdirən məkan əməliyyatı |
| Bufer | Obyekt ətrafında verilmiş radiusda zona |
| GDAL | Coğrafi məlumatları oxumaq üçün standart açıq kitabxana |
| `assert` | Şərt ödənməsə, kodu dayandıran yoxlama |

---

## 14. Fayl strukturu və işə salma

```
AYNA-Geospatial/
├── notebooks/Namiq_İsmayıllı.ipynb    ← təqdim olunan notebook
├── data/raw/movcud-zolaqlar-velo.kmz  ← zolaqlar (orijinal ad)
├── data/raw/mpv-v-mps.-son.kmz        ← parkinqlər (orijinal ad)
├── outputs/maps/part2_map.png         ← Hissə 2 xəritəsi
└── Guide.md                           ← bu bələdçi
```

- GitHub: `HuseynMikayilzade/AYNA-Geospatial` (private).
- `main` budağında ilkin versiya, `optimization-ai-text-corrections` budağında isə düzəldilmiş Hissə 2 mətni var.
- İşə salmaq üçün: KMZ fayllarını yerində saxlayın, `notebooks/` qovluğunda Jupyter-i açın və bütün hücrələri ardıcıl işə salın. Notebook xəritəni `outputs/maps/` qovluğu mövcud olduqda yadda saxlayır.

**Təhvildən əvvəl yoxlanılmalı məsələlər:**

- Fayl adı formatı: tapşırıqdakı nümunə `Ayna_AynurNağıyeva.ipynb` formasındadır (komanda adı + rəhbərin adı və soyadı). `Namiq_İsmayıllı.ipynb` adının bu formata uyğun olduğunu təsdiqləyin.
- Notebook-dakı hücrə icra nömrələri ardıcıl deyil (bəzilərində nömrə yoxdur). Təhvildən əvvəl notebook-u başdan sona bir dəfə təmiz işə salmaq tövsiyə olunur.
- Notebook-un dili: izahlar ingilis dilindədir, tapşırıq isə Azərbaycan dilindədir.

---

## 15. Süni intellekt istifadəsi və şəffaflıq

- Bu notebook-un kodu, təhlili, izahları və Hissə 2 mətni süni intellekt aləti (Claude) ilə hazırlanıb. Bu bələdçi də həmin alətlə yazılıb.
- Tapşırıqla bağlı bildirişdə deyilir: "Tapşırığın icrasında süni intellekt alətlərindən istifadə edilməsi məqsədəuyğun deyil." Bu cümlə `Hackathon Seçim Tapşırığı V2.docx` faylında yoxdur, mənbəyi və dəqiq mətni təsdiqlənməlidir.
- **Tövsiyə:** təhvildən əvvəl təşkilatçılarla dəqiqləşdirin: süni intellekt köməyi qəbul edilirmi və bu barədə məlumat vermək tələb olunurmu?
- Münsiflər soruşsa, süni intellektdən istifadə barədə dürüst cavab verin. Bu bələdçinin məqsədi işi başqa cür təqdim etmək deyil, komandanın metodu tam başa düşməsi və onu izah edə bilməsidir.
