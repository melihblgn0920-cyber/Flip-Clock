# Tab A8 Flip Clock — GitHub Actions ile APK Derleme

Bu klasördeki dosyalar **Samsung Galaxy Tab A8** için hazırlanan Flip Clock v2 uygulamasını bulutta otomatik olarak `.apk` dosyasına çevirir.

## Adım Adım Kullanım

1. **Yeni GitHub Deposu Oluştur:** https://github.com/new adresine git, bir isim ver (ör. `tab-a8-flip-clock`) ve **Create repository** de.
2. **Dosyaları Yükle:** Bu zip dosyasının **içindeki tüm dosya ve klasörleri** (özellikle gizli `.github` klasörü dahil!) deponun ana dizinine yükle.
   - *Önemli Not:* Tarayıcıdan sürükle-bırak yaparken `.github` klasörü gizli olduğu için atlanabilir. En garantisi: GitHub'da **Add file → Create new file** diyerek `.github/workflows/build-apk.yml` yolunu elle oluşturup içeriğini yapıştırmak veya PC'de **Git / GitHub Desktop** ile yüklemektir.
3. **APK'yı İndir:** Dosyaları yükledikten sonra deponun **Actions** sekmesine gir. `Build Android APK` işlemi bittiğinde (yaklaşık 2–4 dk) üzerine tıkla ve en alttaki **Artifacts → `tab-a8-flip-clock-apk`** dosyasını indir.
4. **Tab A8'e Kur:** İnen `.zip` içindeki `app-debug.apk` dosyasını tabletine atıp dokunarak kur (Bilinmeyen kaynaklara izin vermen gerekebilir).
