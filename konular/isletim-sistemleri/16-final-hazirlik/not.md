# İşletim Sistemleri: Finale Hazırlık — Dönemin Tamamı

Dönemin ilk yarısında tek bir bilgisayarı birçok programa paylaştırdık; ikinci yarısında o programların **birbirine karışmadan birlikte çalışmasını**, verinin **bilgisayar kapanınca da yaşamasını** ve kimin neye **erişebileceğini** çözdük. Bu not yarıyıl sonu sınavının biçimini, nasıl çalışmanız gerektiğini ve sınavla aynı biçimde yazılmış on örnek soruyu toplar. Cevaplar ve kısa çözümler kapalı kutulardadır: önce kendiniz çözün, sonra açın.

---

## 1. Sınavın Biçimi

| | |
| --- | --- |
| **Biçim** | Tamamı çoktan seçmeli |
| **Soru sayısı** | 20, her biri 5 puan |
| **Seçenek** | 5 seçenek, **yalnızca biri doğru** |
| **Bağlı sorular** | Bazı sorular ortak bir duruma bağlıdır: "aşağıdaki iki soruyu bu duruma göre cevaplayınız" |
| **Hesap makinesi** | **Kullanılmaz.** Sayılar elle hesaplanacak kadar küçüktür |
| **Kapsam** | Dönemin tamamı; **ağırlık 9–15. haftalarda** |

Ara sınavdan farkı:

- **Soru sayısı azaldı, süre aynı kaldı.** Soru başına daha fazla zamanınız var; çizelgeyi kâğıda çizmeye ayırın.
- **İlk yedi hafta da kapsamda.** Ağırlığı azdır ama sıfır değildir.

Kısaltmaları ve İngilizce terimleri ezberlemeniz gerekmez; kavramın ne yaptığını bilmeniz gerekir.

> Tarih, saat ve süre ders sayfasında yazılıdır.

---

## 2. Nasıl Çalışmalı?

1. **Haritayla başlayın.** [15. haftanın notundaki](../15-sanal-makineler-ve-konteynerler/not.md) "Dönemin Haritası" tablosunda her satırın temel sorusunu kendi cümlenizle cevaplayın. Cevaplayamadığınız satır, döneceğiniz haftadır.
2. **Elle izlemeleri kapatıp baştan çözün.** Aşağıdaki tablo hangi haftada neyi izlemeniz gerektiğini gösterir.
3. **"Sık Yapılan Hatalar" bölümlerini okuyun.** Yanlış seçenekler büyük ölçüde oradaki yanılgılardan gelir.
4. **Yapay zekâ aracına çizelge çözdürmeyin.** Bu tür hesaplarda sık yanılırlar. Kavramı açıklatmak için kullanın, sayıyı simülatörle kontrol edin.

| Hafta | Kâğıtta yapabilmeniz gereken |
| :---: | ---------------------------- |
| 3–4 | Zamanlama çizelgesi kurup ortalama dönüş ve yanıt süresini bulmak |
| 5–7 | Sanal adresi çevirmek; sayfa hatalarını saymak |
| 9 | İki iş parçacığının komutlarını iç içe izleyip son değeri bulmak |
| 10 | Semaforun değerini ve uyuyanları adım adım izlemek |
| 11 | Banker: ihtiyaç, müsait, güvenli sıra, isteğe karar |
| 12 | Disk kafasının yolunu hesaplamak |
| 13 | Bağ sayısı, en büyük dosya boyutu, yol çözümlemedeki okumalar |
| 14 | Bir izin dizisine bakıp kimin ne yapabileceğini söylemek |
| 15 | Sanal makine ile konteyneri mekanizmalarıyla ayırmak |

---

## 3. Örnek Sorular

Bu sorular **sınavdaki sorular değildir**; sınavla aynı biçimde, aynı tür düşünmeyi isteyen örneklerdir.

### Örnek 1 — Zamanlama

A işi 0. birimde gelir ve 5 birim işlemci ister; B işi 1. birimde gelir ve 2 birim ister. **STCF** (kalan süresi en kısa olan önce, kesintili) ile ortalama dönüş süresi kaçtır?

A) 4,50 · B) 5,00 · C) 5,50 · D) 6,00 · E) 7,00

<details>
<summary>Cevap ve çözüm</summary>

**A.** Çizelge `A B B A A A A`. B gelince kalan süresi (2) A'nınkinden (4) kısadır, işlemciyi alır. Dönüş süreleri: B 3 − 1 = 2, A 7 − 0 = 7 → 9 / 2 = 4,50. C kesintisiz SJF'nin sonucudur: B, A'nın bitmesini bekler.

</details>

### Örnek 2 — Adres çevirme

Sayfa boyutu **256 bayt**. Sayfa tablosu: 0. sayfa → 5. çerçeve, 1. sayfa → 2. çerçeve, 2. sayfa → 7. çerçeve, 3. sayfa → geçersiz. Sanal adres **700**'ün fiziksel karşılığı nedir?

A) 188
B) 700
C) 1468
D) 1980
E) Geçersiz adres hatası

<details>
<summary>Cevap ve çözüm</summary>

**D.** 700 = 2 × 256 + 188: sayfa 2, ofset 188. 2. sayfa 7. çerçevededir: 7 × 256 + 188 = 1792 + 188 = 1980. A'yı seçen yalnızca ofseti yazmış; C'yi seçen 0. sayfanın çerçevesini kullanmış.

</details>

### Örnek 3 — Kilit ne sağlar?

`x` ortak değişkeninin başlangıç değeri **5**'tir. İki iş parçacığı aynı kilidi doğru biçimde kullanıyor:

```c
/* İP1 */  kilitle(&k);  x = x + 10;  birak(&k);
/* İP2 */  kilitle(&k);  x = x * 2;   birak(&k);
```

İkisi de bittiğinde `x` kaç olabilir?

A) Yalnızca 20
B) Yalnızca 30
C) 20 ya da 30
D) 10, 15, 20 ya da 30
E) 10 ya da 15

<details>
<summary>Cevap ve çözüm</summary>

**C.** Kilit iki işlemin **iç içe geçmesini** önler, ama hangisinin **önce** çalışacağını belirlemez. Önce İP1: (5 + 10) × 2 = 30. Önce İP2: 5 × 2 + 10 = 20. D kilit **olmasaydı** doğru olurdu: biri ötekinin işini ezebilir ve 10 ya da 15 kalabilirdi.

</details>

### Örnek 4 — Semaforla sıralama

`s` semaforunun başlangıç değeri **0**'dır.

```c
/* İP1 */  yaz("A");  sem_post(&s);  yaz("B");
/* İP2 */  sem_wait(&s);  yaz("C");
```

Ekranda hangi sıralar görülebilir?

A) Yalnızca ABC
B) ABC ya da ACB
C) Yalnızca ACB
D) ABC, ACB ya da CAB
E) Üç harfin her sırası

<details>
<summary>Cevap ve çözüm</summary>

**B.** C, `sem_post`'tan önce yazılamaz; `sem_post` da A'dan sonradır. Demek ki **A her zaman C'den önce** gelir. B ile C arasında ise hiçbir sıralama yoktur: `sem_post`'tan sonra ikisi yarışır. A'yı seçen, İP2'nin İP1 **bitene** kadar beklediğini sanıyor; İP2 yalnızca `sem_post`'u bekler.

</details>

### Örnek 5–6 — Bağlı sorular: Banker algoritması

**5. ve 6. soruları aşağıdaki duruma göre cevaplayınız.** Tek tür kaynaktan toplam **12** tane var.

| Proses | Tahsis | Maks |
| :----: | :----: | :--: |
| P0 | 4 | 9 |
| P1 | 2 | 4 |
| P2 | 3 | 8 |

**Örnek 5.** Aşağıdakilerden hangisi güvenli bir sıradır?

A) P0, P1, P2
B) P2, P1, P0
C) P0, P2, P1
D) P2, P0, P1
E) P1, P0, P2

**Örnek 6.** Banker aşağıdaki isteklerden hangisini **hemen verir**?

A) P0 → 2
B) P2 → 2
C) P0 → 1
D) P1 → 3
E) P2 → 3

<details>
<summary>Cevap ve çözüm</summary>

Önce iki sütunu kurun: müsait = 12 − (4 + 2 + 3) = **3**; ihtiyaç = Maks − Tahsis → P0 **5**, P1 **2**, P2 **5**.

**Örnek 5: E.** Başta yalnızca P1 sığar (2 ≤ 3). Biter, elindekini bırakır: müsait 5. Sonra P0 (5 ≤ 5) → 9, sonra P2. Öteki seçenekler P0 ya da P2 ile başlıyor: 5 > 3.

**Örnek 6: C.** P0'a 1 verilirse müsait 2 kalır, P1 yine bitebilir → 4; P0'ın kalan ihtiyacı 4, biter → 9; P2 biter. Güvenli. A ve B'de müsait 1'e iner ve kimse bitemez; E'de 0'a iner. D, P1'in ihtiyacını (2) aşıyor. İsteğin müsaite sığması yetmez: **verdikten sonra** güvenli bir sıra kalmalıdır.

</details>

### Örnek 7 — Disk zamanlama

Disk 0–199 numaralı silindirlerden oluşuyor. Kafa **60**'ta ve **aşağı** (küçük silindirlere doğru) gidiyor. Kuyruk: **95, 20, 70, 150**. **LOOK** (o yöndeki son isteğe kadar gidip dönen asansör) ile kafanın toplam yolu kaç silindirdir?

A) 40 · B) 90 · C) 130 · D) 170 · E) 220

<details>
<summary>Cevap ve çözüm</summary>

**D.** Sıra 20, 70, 95, 150: (60 − 20) + (150 − 20) = 40 + 130 = 170. E, kafa **yukarı** giderken çıkar: 90 + 130 = 220. Diskin ucuna kadar giden SCAN 210 yapardı. Önce yönü ve "uca kadar mı, son isteğe kadar mı" sorusunu işaretleyin.

</details>

### Örnek 8 — Klasörlerin bağ sayısı

Yeni oluşturulmuş boş bir klasörün bağ sayısı 2'dir. Bu klasörün içinde `mkdir k` çalıştırılıyor. Bulunduğunuz klasörün ve `k`'nin bağ sayıları sırasıyla kaçtır?

A) 2 ve 1
B) 3 ve 2
C) 2 ve 2
D) 3 ve 1
E) 3 ve 3

<details>
<summary>Cevap ve çözüm</summary>

**B.** `k`'yi iki giriş gösterir: bulunduğunuz klasördeki `k` adı ve `k`'nin kendi içindeki `.` girişi → 2. `k`'nin içindeki `..` girişi de üst klasörü gösterir; onun bağ sayısı 2'den 3'e çıkar. Kontrol (ext4 dosya sisteminde, ör. WSL'in ev klasöründe): `stat -c "%n %h" . k`.

</details>

### Örnek 9 — İzinler

`yedekle` programının sahibi **ayse**, grubu **muhasebe**'dir ve `chmod 750 yedekle` çalıştırılmıştır. **mehmet** muhasebe grubundadır, **can** değildir. Hangisi doğrudur?

A) mehmet programı okuyup çalıştırabilir ama değiştiremez; can hiçbir şey yapamaz
B) mehmet programı okuyup değiştirebilir ama çalıştıramaz; can yalnızca okuyabilir
C) mehmet ve can programı yalnızca çalıştırabilir
D) mehmet her şeyi yapabilir; can okuyup çalıştırabilir
E) Programı yalnızca ayse çalıştırabilir

<details>
<summary>Cevap ve çözüm</summary>

**A.** r = 4, w = 2, x = 1. 7 = `rwx` (sahip), 5 = 4 + 1 = `r-x` (grup), 0 = `---` (diğer). B'yi seçen 5'i 6 (`rw-`) gibi okuyor.

</details>

### Örnek 10 — Konteyner

WSL'de `uname -r` (çekirdeğin sürümünü yazar) çalıştırılıyor. Sonra `unshare` ile yeni proses, kullanıcı ve makine adı alanları açılıyor ve aynı komut **içeride** yineleniyor. İçeride ne görünür?

A) Boş satır; konteynerin çekirdeği yoktur
B) Hata; içerideki root çekirdeğe erişemez
C) Hipervizörün sürümü
D) Konteyner için başlatılan yeni çekirdeğin sürümü
E) Dışarıdakiyle aynı sürüm

<details>
<summary>Cevap ve çözüm</summary>

**E.** Konteyner ayrı bir çekirdek başlatmaz; içerideki prosesler de dışarıdakiyle **aynı çekirdeğe** sistem çağrısı yapar. Ad alanları proses numaralarının ve makine adının **görünümünü** değiştirir, çekirdeği değil. D bir **sanal makinede** doğru olurdu. A'yı seçen "kendi çekirdeği yok" ile "çekirdeği yok"u karıştırıyor.

</details>

---

## 4. Kendinizi Sınayın

Cevaplar verilmez. Simülatörü olan her soruyu `-c` ile kontrol edin.

1. Örnek 3'teki kilitleri kaldırın ve `x`'in 10 kaldığı bir iç içe geçme sırası yazın.
2. Örnek 4'te ekrana yalnızca `ABC` çıkmasını sağlamak için `sem_post`'u nereye taşırsınız?
3. Örnek 5'teki toplam kaynak sayısı 11 olsaydı durum güvenli olur muydu?
4. `python disk.py -a 10,22,3 -p FIFO` ve `-p SSTF` için isteklerin hangi sırayla karşılanacağını tahmin edin. Hangisinin arama süresi daha kısadır?
5. `python vsfs.py -s 6 -n 4` çıktısındaki her adımda hangi işlemin yapıldığını bulun.
6. Ara sınavda yapamadığınız konuyu bulun ve o haftanın elle izlemesini baştan çözün. Örnekler: [Ara Sınava Hazırlık](../08-ara-sinav-hazirlik/not.md).

---

*Öğr. Gör. Turgay Taymaz · Afyon Kocatepe Üniversitesi*
*Bu materyal CC BY-NC-SA 4.0 ile lisanslanmıştır. Kullanırken kaynak gösteriniz.*
*Kaynak: https://github.com/ttaymaz/ders-notlari*
