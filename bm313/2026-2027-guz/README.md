# BM313 — İşletim Sistemleri

## 2026–2027 Güz Dönemi

**Bilgisayar Mühendisliği** · Mühendislik Fakültesi · Afyon Kocatepe Üniversitesi
Öğr. Gör. Turgay Taymaz
Kısa adres: `tymz.org/bm313`

## Değerlendirme ve Sınav Takvimi

| Değerlendirme | Ağırlık | Tarih | Kapsam |
| ------------- | :-----: | ----- | ------ |
| **Ara Sınav** | %40 | **13 Kasım 2026 Cuma, 11.00** | 1.–7. hafta · Sanallaştırma |
| **Yarıyıl Sonu Sınavı** | %60 | **15 Ocak 2027 Cuma, 11.00** | Dönemin tamamı · ağırlık 9.–15. haftalarda |

**Ara sınav biçimi:** 25 çoktan seçmeli soru, 5 seçenek, yalnızca biri doğru · **40 dakika** · hesap makinesi kullanılmaz. Bazı sorular ortak bir duruma bağlıdır. Biçimin ayrıntısı ve cevaplı örnek sorular: **[Ara Sınava Hazırlık](../../konular/isletim-sistemleri/08-ara-sinav-hazirlik/not.md)**

**Yarıyıl sonu sınavı biçimi:** 20 çoktan seçmeli soru × 5 puan, 5 seçenek, yalnızca biri doğru · **40 dakika** · hesap makinesi kullanılmaz. Ara sınavdakine göre soru başına daha fazla süre vardır. Bazı sorular ortak bir duruma bağlıdır. Çalışma önerileri ve cevaplı örnek sorular: **[Finale Hazırlık](../../konular/isletim-sistemleri/16-final-hazirlik/not.md)**

## Çalışma Ortamı

Birinci haftadan itibaren Python 3 ve OSTEP simülatörleri gerekir; ikinci haftadan itibaren C örneklerini kendi bilgisayarınızda çalıştırmak isteyenler için WSL ve `gcc` isteğe bağlıdır. Adım adım kurulum: **[Çalışma Ortamı](../../konular/isletim-sistemleri/00-calisma-ortami/not.md)**

Derste gösterilen C kodlarında işaretçi ve `struct` geçer. Bu konular size yabancıysa 5. haftadan önce **[Bu Ders İçin Yeterli C](../../konular/isletim-sistemleri/00-c-isaretci-ve-struct/not.md)** notunu okuyun.

## Haftalık Plan

Ders içeriği [`konular/isletim-sistemleri/`](../../konular/isletim-sistemleri/) altında ders kodundan bağımsız olarak tutulur. OSTEP sütunu haftanın ileri okumasıdır.

| Hafta | Konu | OSTEP | Ders notu |
| :---: | ---- | :---: | :-------: |
| 1 | Ders tanıtımı · İşletim sistemi ne yapar: sanallaştırma, eşzamanlılık, kalıcılık | 2, 4 | [not](../../konular/isletim-sistemleri/01-isletim-sistemine-giris/not.md) |
| 2 | Proses API'si, sistem çağrıları, kullanıcı ve çekirdek modu | 5, 6 | [not](../../konular/isletim-sistemleri/02-proses-api-ve-sistem-cagrilari/not.md) · [kod](../../konular/isletim-sistemleri/02-proses-api-ve-sistem-cagrilari/kod/) |
| 3 | CPU zamanlama 1: FIFO, SJF, STCF, Round Robin | 7 | [not](../../konular/isletim-sistemleri/03-cpu-zamanlama/not.md) |
| 4 | CPU zamanlama 2: MLFQ, orantılı pay, çok çekirdekli sistemlere bakış | 8–10 | [not](../../konular/isletim-sistemleri/04-mlfq-ve-orantili-pay/not.md) |
| 5 | Bellek 1: adres uzayı, adres çevirme, segmentasyon | 13, 15, 16 | [not](../../konular/isletim-sistemleri/05-adres-uzayi-ve-segmentasyon/not.md) · [kod](../../konular/isletim-sistemleri/05-adres-uzayi-ve-segmentasyon/kod/) |
| 6 | Bellek 2: sayfalama ve TLB | 18, 19 | [not](../../konular/isletim-sistemleri/06-sayfalama-ve-tlb/not.md) · [kod](../../konular/isletim-sistemleri/06-sayfalama-ve-tlb/kod/) |
| 7 | Bellek 3: takas, sayfa hatası, sayfa değiştirme algoritmaları · ara sınava hazırlık ve örnek sorular | 21, 22 | [not](../../konular/isletim-sistemleri/07-takas-ve-sayfa-degistirme/not.md) · [hazırlık](../../konular/isletim-sistemleri/08-ara-sinav-hazirlik/not.md) |
| 8 | **Ara Sınav Haftası** | | |
| 9 | İş parçacıkları, yarış durumu ve kilitler | 26–28 | [not](../../konular/isletim-sistemleri/09-is-parcaciklari-ve-kilitler/not.md) · [kod](../../konular/isletim-sistemleri/09-is-parcaciklari-ve-kilitler/kod/) |
| 10 | Koşul değişkenleri ve semaforlar | 30, 31 | [not](../../konular/isletim-sistemleri/10-kosul-degiskenleri-ve-semaforlar/not.md) · [kod](../../konular/isletim-sistemleri/10-kosul-degiskenleri-ve-semaforlar/kod/) |
| 11 | Kilitlenme: koşulları, önleme, kaçınma, tespit | 32 | [not](../../konular/isletim-sistemleri/11-kilitlenme/not.md) · [kod](../../konular/isletim-sistemleri/11-kilitlenme/kod/) |
| 12 | G/Ç aygıtları, disk ve disk zamanlama | 36–38 | [not](../../konular/isletim-sistemleri/12-gc-aygitlari-ve-disk/not.md) |
| 13 | Dosya sistemleri ve günlükleme | 39, 40, 42 | [not](../../konular/isletim-sistemleri/13-dosya-sistemleri/not.md) · [kod](../../konular/isletim-sistemleri/13-dosya-sistemleri/kod/) |
| 14 | Koruma ve güvenlik | 53–55 | [not](../../konular/isletim-sistemleri/14-koruma-ve-guvenlik/not.md) · [kod](../../konular/isletim-sistemleri/14-koruma-ve-guvenlik/kod/) |
| 15 | Sanal makineler ve konteynerler · dönem kapanışı · finale hazırlık | Ek: VM | [not](../../konular/isletim-sistemleri/15-sanal-makineler-ve-konteynerler/not.md) · [kod](../../konular/isletim-sistemleri/15-sanal-makineler-ve-konteynerler/kod/) · [hazırlık](../../konular/isletim-sistemleri/16-final-hazirlik/not.md) |

## Sunumlar

Derste kullanılan sunumlar sınıf içi materyaldir ve ham haliyle paylaşılmaz. Ders notları sunumdaki kavramları, şemaları ve çözümlü örnekleri eksiksiz içerir; sınava hazırlanırken **ders notunu** esas alınız.
