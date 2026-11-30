# **Online alışverişte satın alma niyeti**

BIL545 Veri Madenciliği dersi kapsamında UCI Online Shoppers Purchasing Intention veri kümesiyle yürütülen e-ticaret oturumu analizi.

## İçindekiler

- [Öğrenci](#öğrenci)
- [Proje dosyaları](#proje-dosyaları)
- [Veri kümesi](#veri-kümesi)
- [Proje 1: Veri ve öznitelik analizi](#proje-1-veri-ve-öznitelik-analizi)
- [Proje 2: Oturum analizi](#proje-2-oturum-analizi)
- [Sonuç ve sınırlılıklar](#sonuç-ve-sınırlılıklar)
- [Colab ve teslim](#colab-ve-teslim)
- [Katkı ve yapay zekâ beyanı](#katkı-ve-yapay-zekâ-beyanı)

## Öğrenci

| İsim Soyisim | Okul numarası |
|---|---:|
| Şahin Güngördü | 264312011 |

## Proje dosyaları

- [Proje 1 notebook'u](proje1/BIL545_Proje1_EkPaket2_OznitelikSecimi.ipynb): Tam kapsamlı Bölüm 1 ve Ek Paket 2 tek Colab defterinde.
- [Proje 1 sunumu](proje1/BIL545_Proje1_Sunum.pptx): 16 slayt.
- [Proje 2 notebook'u](proje2/BIL545_Proje2_OnlineShoppers.ipynb): Öğretim üyesinin Proje 2 taslağından doldurulan Bölüm 1–3 ve Ek Paket analizleri.
- [Google Drive proje klasörü](https://drive.google.com/drive/folders/1nhzVjE6sals8WUfmC3DE99l9NttwBMJh?usp=sharing): Proje dosyaları.

Proje 1'in Bölüm 2 ve Bölüm 3'ü bu notebook'ta henüz yer almıyor; bunlar grubun diğer teslim çalışmalarıyla birleştirilmelidir.

## Veri kümesi

- **Kaynak:** [UCI Machine Learning Repository — Online Shoppers Purchasing Intention](https://archive.ics.uci.edu/dataset/468/online%2Bshoppers%2Bpurchasing%2Bintention%2Bdataset)
- **Boyut:** 12.330 oturum, 17 girdi özniteliği ve Revenue hedefi.
- **Lisans:** CC BY 4.0; veri atfı notebook'ta verilmiştir.
- **Gözlem:** Bir satır bir e-ticaret oturumudur. Revenue, satın alma ile sonuçlanan oturumun etiketidir; anketle ölçülmüş zihinsel niyet değildir.
- **Veriyi alma:** CSV depoya konmaz. Notebook çalışma dizininde online_shoppers_intention.csv varsa onu okur; yoksa UCI dataset id 468'den indirir.

## Proje 1: Veri ve öznitelik analizi

### Bölüm 1 — Veri, ön işleme ve sızıntı

- Ön işleme, kodlama ve değerlendirme 5 kat × 3 tekrar tabakalı grup çapraz doğrulamasında karşılaştırılır. Tam aynı girdi vektörüne sahip oturumlar katlar arasında ayrılmaz; 125 yinelenen tam satır sessizce silinmez.
- Veri kümesinde eksik değer yoktur. Sıfırlar eksik kodu sayılmaz; eksiklik göstergesi eklemek AP'yi değiştirmemiştir. Bu nedenle MCAR/MAR/MNAR mekanizması bu örneklemden tahmin edilemez.
- Dummy baseline Average Precision değeri 0,155'tir. Bölüm 1'in ilk modeli olan dengeli lojistik regresyon 0,649 ± 0,028 AP, 0,903 ± 0,010 ROC-AUC ve 0,812 ± 0,015 dengeli doğruluk vermiştir.
- TrafficType için bütün one-hot kodlama, nadir kategori birleştirme ve kat içi OOF hedef kodlama AP sonuçları sırasıyla 0,649 ± 0,028, 0,650 ± 0,028 ve 0,651 ± 0,028'dir.
- Bütün-veride ön işleme ve bütün hedeflerle hedef kodlama ayrıca bilerek hatalı negatif kontroller olarak gösterilmiştir. Sızıntılı kontrolün skoru gerçek başarım olarak kullanılmaz.
- Weka ZeroR ve Python Dummy doğrulukları eşleşmiştir (0,844). Weka J48 0,897 ± 0,001, Python'un one-hot entropi ağacı 0,866 ± 0,009 doğruluk vermiştir. J48 nominal alanlarda C4.5 çok-yollu bölmeler, Python karşılaştırması ise one-hot CART kullanır; fark açıkça raporlanmıştır ve bu iki ağacın birebir aynı olduğu iddia edilmez.

### Ek Paket 2 — Öznitelik seçimi ve kararlılığı

Filtre (F-skoru), sarmalayıcı (RFE) ve gömülü (ExtraTrees) seçiciler aynı lojistik regresyon modeli ve aynı dış CV katlarıyla karşılaştırılmıştır. Kararlılık, 100 tabakalı %70 alt örneklemde seçilme sıklığıyla ölçülmüş; yönergedeki **>%80** eşiği kullanılmıştır.

| Özellik kapsamı | Seçimsiz | Filtre | RFE | ExtraTrees |
|---|---:|---:|---:|---:|
| PageValues dahil AP (ortalama ± std) | 0,649 ± 0,028 | 0,651 ± 0,028 | 0,650 ± 0,026 | 0,651 ± 0,029 |
| PageValues hariç AP (ortalama ± std) | 0,324 ± 0,019 | 0,326 ± 0,018 | 0,321 ± 0,017 | 0,324 ± 0,023 |

PageValues dahil yöntemlerin ortak kararlı alanları ExitRates, PageValues, Month, OperatingSystems, Browser, TrafficType ve VisitorType'tır. PageValues çıkarıldığında ortak kararlı küme ExitRates, Month, OperatingSystems, Browser, TrafficType ve VisitorType olur. Filtre ve ExtraTrees çok sayıda ham alanı seçmiştir; yüksek kararlılık tek başına seyrek bir özellik listesi anlamına gelmez.

PageValues çıkarılınca seçimsiz AP 0,649'dan 0,324'e düşmüştür. Bu, ölçütün PageValues'a duyarlı olduğunu gösterir; tek başına hedef sızıntısını kanıtlamaz. UCI tanımındaki zamanlama nedeniyle bu alanın gerçek tahmin anında kullanılabilirliği doğrulanmalıdır.

## Proje 2: Oturum analizi

- **Bölüm 1 — Kümeleme:** k=3 en yüksek alt örneklem kararlılığını verdi (ARI 0,953; silhouette 0,307). DBSCAN seçilen ayarda tek yoğun küme ve %5,1 gürültü buldu.
- **Bölüm 2 — Aykırı oturumlar:** Isolation Forest ve LOF sıralamalarının Spearman uyumu 0,345 oldu. En aykırı %2 oturumu çıkarmak sonuçları sınırlı ölçüde değiştirdi.
- **Bölüm 3 — Alt gruplar:** Month, VisitorType ve Weekend gruplarındaki hata ölçüleri raporlandı. Veride hassas demografik alan bulunmadığından bu analiz adillik garantisi vermez.
- **Ek Paket 1:** Küme bilgisini eklemek CV Average Precision'ı değiştirmedi (0,378); küme başına modellerin test AP'si global modelden düşüktü (0,350 ve 0,362).
- **Ek Paket 2 / Seçenek A:** Bağlam-only, PageValues hariç web/oturum-only ve birleşik hatların CV Average Precision değerleri sırasıyla 0,256, 0,305 ve 0,378 oldu.

## Sonuç ve sınırlılıklar

Bu tarihsel ve tek siteye ait örneklemde lojistik baseline, çoğunluk baseline'ından daha iyi ayırt etme sağlamıştır. Öznitelik seçicilerin AP artışı çok küçük kalmıştır. PageValues çıkarılınca AP belirgin biçimde düşmüştür; bu değişim gerçek tahmin zamanı bilgisi olmadan nedensel ya da sızıntı kanıtı sayılmaz.

Proje 1 Bölüm 2'nin nihai modeli paylaşılmadığı için Bölüm 1 ve Ek Paket 2'de ortak karşılaştırıcı olarak dengeli lojistik regresyon kullanılmıştır. Bölüm 2'de farklı bir model seçilirse Ek Paket 2'nin o modelle yeniden çalıştırılması gerekir. Proje 1 Bölüm 2 ve Bölüm 3 bu deftere henüz eklenmemiştir. Bulgular nedensel etkiyi veya başka site ve dönemlere genellemeyi göstermez.

## Colab ve teslim

1. İlgili notebook'u GitHub'dan Colab'da açın.
2. CSV dosyası yoksa veri UCI'dan indirilir. Weka hücresi Colab'da Java'yı ve Weka 3.8.7'yi hazırlar.
3. **Çalışma zamanı → Tümünü çalıştır** ile kodu ve çıktıları baştan sona çalıştırın.
4. Her proje için GitHub ve STIX'e yüklenen notebook kopyalarının aynı olduğundan emin olun.

## Katkı ve yapay zekâ beyanı

| İsim Soyisim | Okul numarası | Katkı beyanı |
|---|---:|---|
| Şahin Güngördü | 264312011 | Proje konusunu ve veri kümesini sağladı, çalışma kapsamını belirledi. Kod ve analiz taslağında ChatGPT desteği kullanıldı; öğrenci teslim öncesi sonuçları gözden geçirmeli ve sunumda yöntem ile yorumları savunmalıdır. |

**Yapay zekâ kullanımı:** ChatGPT yönerge sınıflandırması, analiz planı, notebook kodu/metni ve README taslağı için kullanıldı. Kullanım notebook içinde de beyan edilmiştir.
