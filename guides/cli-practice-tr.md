# Üç vendor, üç ücretsiz CLI alıştırması

Cisco IOS · FortiGate · F5 BIG-IP

Kurulum yapmadan CLI modlarını, cihaz durumunu okumayı ve yapılandırmayı kaydetmeyi deneyin. Bu rehber komutları ve kontrol noktalarını içerir; siteye gitmeden de bir CLI oturumunun akışını inceleyebilirsiniz.

Bağlantıları açıp TR dilini seçin. Bu üç örnek için hesap veya ödeme gerekmez. Çalışmaları bağlantı verilen eğitim simülatöründe yapın.

24 Aralık 2026 tarihinde misafir oturumunda TR ve EN olarak doğrulandı: bu üç labın her dilde 20 görevi tamamlandı.

## Cisco IOS: modlar ve yardım

Amaç: kullanıcı, ayrıcalıklı ve yapılandırma modlarını ayırt etmek. Prompt değişimini izleyin; komut çıktısı ile cihaz kipini birlikte okuyun.

[Labı aç](https://cyberwebeyeos.com/?lang=tr#/lab/ios-00)

Soru işareti yardım içindir: show yazıp boşluk bıraktıktan sonra ? tuşuna basın. shw vlan brief kasıtlı hatadır; ^ işaretini okuyup doğru komutla devam edin.

```text
enable
configure terminal
interface g0/1
exit
end
show ?
sh ver
conf t
do show ip interface brief
end
shw vlan brief
show vlan brief
```

Kontrol noktaları: Prompt önce Switch>, enable sonrası Switch# olmalı. exit bir seviye yukarı çıkar; end ayrıcalıklı moda döner. sh ver sürümü gösterir; do show yapılandırma kipinden kontrol yapar.

![Cisco IOS: modlar ve yardım](../images/tr-ios-00.png)

## FortiGate: config, edit, set, next, end

Amaç: FortiOS CLI hiyerarşisini öğrenmek, varsayılan ayarı ve kaydedilmeyen değişikliği ayırt etmek.

[Labı aç](https://cyberwebeyeos.com/?lang=tr#/lab/fgt-00)

config yazıp boşluk ve ? ile bölümleri keşfedin. abort örneği yalnız o düzenleme oturumundaki kaydedilmemiş değişiklikten çıkmayı gösterir.

```text
get system status
config ?
config system global
set hostname FGT-A
end
show full-configuration system global
config system global
set admintimeout 30
abort
config firewall address
edit TEST-HOST
set subnet 192.0.2.10/32
next
end
show firewall address
show system global
```

Kontrol noktaları: Cihaz adı FGT-A olmalı. TEST-HOST adres nesnesi 192.0.2.10/32 olmalı. admintimeout 5 olarak kalır; show varsayılan değerleri gizleyebilir. Son soruda varsayılan değer açıklamasını seçin.

![FortiGate: config, edit, set, next, end](../images/tr-fgt-00.png)

## BIG-IP: bash ile tmsh arasındaki fark

Amaç: yapılandırmayı list, durumu show ile okumak ve değişikliği kalıcı kaydetmek.

[Labı aç](https://cyberwebeyeos.com/?lang=tr#/lab/f5-01)

İlk tmsh komutu bash kabuğundan tmsh içine geçirir. list net yazıp boşluk ve ? ile bağlama duyarlı yardımı açın. İki soruyu arayüz çıktısından cevaplayın.

```text
tmsh
show sys version
list net vlan
show net interface
list net ?
modify sys global-settings hostname bigip-lab.lab.example
save sys config
quit
tmsh list sys global-settings hostname
```

Kontrol noktaları: Bağlantısız veri arayüzü 1.4 olarak görünür. Cihaz adı bigip-lab.lab.example olmalı. save sys config yapılmayan değişiklik yeniden başlatmada kaybolur; bu soruda ilgili seçeneği işaretleyin.

![BIG-IP: bash ile tmsh arasındaki fark](../images/tr-f5-01.png)

## Ne ücretsiz, ne Premium?

Bu rehberdeki ios-00, fgt-00 ve f5-01 misafire ücretsizdir. Başka ücretsiz örnekler de vardır; tam liste Ücretsiz dene sayfasındadır. Her vendor veya öğrenme yolunda ücretsiz lab bulunmaz. Ücretsiz hesap tek başına Premium erişim sağlamaz.

İngilizce gezinme ve çevrilmiş CLI örnekleri vardır. Çeviri kapsamı ürün ve derse göre değişir; WAF ve DDoS dahil bazı içerikler Türkçe kalmaktadır.

CyberWebEyeOS bağımsız bir eğitim simülatörüdür. Gerçek vendor işletim sistemi çalıştırmaz; vendor onayı veya sertifika sınavı başarı garantisi sunmaz.

[Ücretsiz örneklerin tam listesi](https://cyberwebeyeos.com/?lang=tr#/ucretsiz)

Bir sonraki oturumda komutları kopyalamadan aynı sonucu üretmeyi deneyin. Ardından ücretsiz örnek listesinden ikinci bir lab seçin; hangi çıktıyla doğruladığınızı not edin.
