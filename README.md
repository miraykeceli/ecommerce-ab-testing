# E-Ticaret Açılış Sayfası A/B Testi Analizi

Bir e-ticaret şirketinin yeni açılış sayfası (`new_page`) tasarımının, mevcut eski sayfaya (`old_page`) kıyasla kullanıcı dönüşüm oranını artırıp artırmadığını istatistiksel olarak değerlendiren uçtan uca A/B testi çalışması.

## İş Problemi ve Amaç
Şirket, dönüşüm oranını yükseltmek amacıyla yeni bir açılış sayfası tasarlamıştır. Amaç, bu yeni tasarımın canlıya alınmaya değer olup olmadığına veriye dayalı olarak karar vermektir.

* **Sıfır Hipotezi ($H_0$):** $p_{\text{new}} = p_{\text{old}}$ (İki sayfa arasında anlamlı bir fark yoktur)
* **Alternatif Hipotez ($H_1$):** $p_{\text{new}} \neq p_{\text{old}}$ (İki sayfa arasında anlamlı bir fark vardır)
* **Anlamlılık Düzeyi:** $\alpha = 0.05$ (%95 güven düzeyi)

## Veri Seti ve Temizleme Süreci
Kaggle "E-commerce A/B Testing" (`ab_data.csv`) veri seti kullanılmıştır (2–24 Ocak 2017 tarihleri arası):
* **Ham Veri:** 294.478 satır, 5 sütun (eksik değer yok).
* **Grup–Sayfa Uyuşmazlıkları:** `control` grubunda `new_page` gören **1.928** ve `treatment` grubunda `old_page` gören **1.965** hatalı kayıt çıkarıldı.
* **Tekrar Eden Kullanıcı:** Bağımsız gözlem varsayımını korumak için iki kez kaydedilen `user_id: 773192` kullanıcısının çift kaydı temizlendi.
* **Temiz Nihai Veri:** **290.584** benzersiz kullanıcı (`control`: 145.274, `treatment`: 145.310).

## Yöntem ve Bulgular
1. **Dönüşüm Oranları:**
   * `control` (Eski Sayfa): **%12.04** (17.489 dönüşüm)
   * `treatment` (Yeni Sayfa): **%11.88** (17.264 dönüşüm)
   * Gözlemlenen Fark (`Treatment - Control`): **-0.16 yüzde puan** (`-0.001578`)
2. **Güç Analizi (Power Analysis):** %80 güç ve $\alpha = 0.05$ düzeyinde %0.5'lik küçük bir mutlak artışı bile yakalamak için grup başına **67.673** kullanıcı yeterlidir. Mevcut örneklem (~145 bin/grup) fazlasıyla yeterlidir.
3. **İstatistiksel Test Sonuçları:**
   * **İki Oran Z-Testi:** $z = -1.3109$, $p = 0.1899$
   * **Ki-Kare Bağımsızlık Testi:** $\chi^2 = 1.7036$, $p = 0.1918$ (Yates düzeltmeli doğrulama)
   * **%95 Güven Aralığı (Fark):** `[-0.00394, +0.00078]` (`-0.39` ile `+0.08` yüzde puan arası)

![A/B Testi Sonuç Grafiği](ab_test_sonuc_grafigi.png)

## Sonuç ve İş Önerisi
* $p = 0.1899 > 0.05$ olduğundan **$H_0$ reddedilemez**. Yeni ve eski sayfa arasında istatistiksel olarak anlamlı bir fark bulunmamaktadır.
* Farkın %95 güven aralığı **0'ı kapsamakta** ve üst sınır (`+0.08` puan) iş açısından ihmal edilebilir düzeyde kalmaktadır.
* **Karar:** Yeni açılış sayfası **canlıya alınmamalı**, mevcut eski sayfa korunmalıdır.

## Kullanılan Araçlar
* Python (`pandas`, `numpy`, `statsmodels`, `scipy`, `matplotlib`)
* Jupyter Notebook
```[cite: 1, 2, 3, 4, 5]
