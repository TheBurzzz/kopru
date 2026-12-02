# Köprü

İki Android telefon arasında SMS ve arama köprüsü. Hattın takılı olduğu telefona (**Verici**) gelen SMS'ler, doğrulama kodları ve aramalar, her zaman elindeki ana telefonda (**Alıcı**) görünür: arama çalar ve tam ekran gösterilir, kod otomatik kopyalanır, SMS'e cevap yazılabilir, arama reddedilebilir.

## Kurulum

1. [apk](apk) klasöründeki `Kopru-vX.Y.apk` dosyasını iki telefona da indirip kur.
2. İlk açılışta hattın takılı olduğu telefonda **Verici**'yi, ana telefonda **Alıcı**'yı seç.
3. Alıcı'da **QR kodu tara**'ya bas ve Verici'nin ekranındaki QR kodu okut.

## Güncelleme

Uygulama yeni sürümü kendisi fark eder (günde en fazla bir kez bu depodaki `guncelleme.json` dosyasına bakar; bunun için telefonu ayrıca uyandırmaz) ve bildirim gösterir. Bildirime ya da uygulamadaki **Güncelle**'ye dokunmak yeterli. İndirilen dosya yüklenmeden önce doğrulanır.

## Gizlilik

- Telefonlar arasındaki her şey uçtan uca şifrelenir (AES-256-GCM). Anahtar yalnızca iki telefonda ve eşleştirme QR kodundadır.
- Telefonlar yakındayken (hotspot) doğrudan, uzaktayken [ntfy.sh](https://ntfy.sh) üzerinden şifreli olarak haberleşir; ntfy.sh mesajların içeriğini göremez.
- Bu depoda yalnızca kurulum dosyaları bulunur.
