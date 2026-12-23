# Network Rehberi / CCNA

**Hazırlayan:** [Buket Akdemir](https://github.com/Buketmy)

CCNA çalışırken tuttuğum Türkçe network notları. Temel kavramlardan başlayıp adresleme, alt ağlara bölme, IPv6, taşıma katmanı ve Cisco cihazlarının temel yapılandırmasına kadar gider. Şemalar bu rehber için çizildi.

### İçindekiler

1. [Ağ Nedir?](#ağ-nedir)
2. [Network Bileşenleri](#network-bileşenleri)
3. [MESAJ KODLAMASI](#mesaj-kodlamasi)
4. [IP ADRES DAĞITIMI](#ip-adres-dağitimi)
5. [MESAJ İLETİM SEÇENEKLERİ](#mesaj-i̇leti̇m-seçenekleri̇)
6. [NETWORK PROTOKOLLERİ](#network-protokolleri̇)
7. [TCP/IP KATMANLI YAPISI](#tcpip-katmanli-yapisi)
8. [OSI - Open Systems Interconnection (Açık Sistemler Ara Bağlantısı )](#osi---open-systems-interconnection-açık-sistemler-ara-bağlantısı-)
9. [VERİ BAĞLANTISI KATMANI (DATA LİNK LAYER)](#veri̇-bağlantisi-katmani-data-li̇nk-layer)
10. [MAC ADDRESS FORMAT](#mac-address-format)
11. [HUB VS SWITCH](#hub-vs-switch)
12. [NETWORK LAYER](#network-layer)
13. [IP BAŞLIKLARININ ÖZELLİKLERİ](#ip-başliklarinin-özelli̇kleri̇)
14. [AĞ ERİŞİM KATMANINDAKİ PROTOKOL → ARP (Address Resolution Protocol)](#ağ-eri̇şi̇m-katmanindaki̇-protokol--arp-address-resolution-protocol)
15. [FİZİKSEL VE MANTIKSAL ADRES](#fi̇zi̇ksel-ve-mantiksal-adres)
16. [İKİLİK – ONLUK ÇEVRİM](#i̇ki̇li̇k--onluk-çevri̇m)
17. [CIDR (Classless Inter-Domain Routing)](#cidr-classless-inter-domain-routing)
18. [NAT](#nat)
19. [FLSM](#flsm)
20. [VLSM](#vlsm)
21. [IPv6](#ipv6)
22. [TRANSPORT LAYER (TAŞIMA KATMANI)](#transport-layer-taşima-katmani)
23. [Topoloji Diyagramları](#topoloji-diyagramları)
24. [Yaygın Ağ Türleri](#yaygın-ağ-türleri)
25. [LAN ve WAN](#lan-ve-wan)
26. [İntranet ve Extranet](#i̇ntranet-ve-extranet)
27. [İnternet Bağlantı Türleri](#i̇nternet-bağlantı-türleri)
28. [Birleşik Ağlar](#birleşik-ağlar)
29. [Packet Tracer](#packet-tracer)
30. [Etkinlik: Topolojiyi Oku](#etkinlik-topolojiyi-oku)
31. [Ağ Mimarisinin Dört Hedefi](#ağ-mimarisinin-dört-hedefi)
32. [Bulut Bilişim](#bulut-bilişim)
33. [Evde Alternatif Bağlantılar](#evde-alternatif-bağlantılar)
34. [Güvenlik Tehditleri ve Çözümleri](#güvenlik-tehditleri-ve-çözümleri)
35. [İşletim Sistemi ve Cisco IOS](#i̇şletim-sistemi-ve-cisco-ios)
36. [Cihaza Erişim Yöntemleri](#cihaza-erişim-yöntemleri)
37. [IOS Modları](#ios-modları)
38. [IOS Komut Yapısı ve Kısayollar](#ios-komut-yapısı-ve-kısayollar)
39. [Cihaza İsim Verme](#cihaza-i̇sim-verme)
40. [Parolaları Yapılandırma](#parolaları-yapılandırma)
41. [Yapılandırmayı Kaydetme ve Geri Alma](#yapılandırmayı-kaydetme-ve-geri-alma)
42. [Uç Cihazda ve Switch’te IP Ayarı](#uç-cihazda-ve-switchte-ip-ayarı)
43. [İletişimin Temeli](#i̇letişimin-temeli)

## Ağ Nedir?

Ağ: Birden fazla cihazın bir araya gelmesi, veri paylaşımı, kaynak paylaşımı yapabilmeleri demektir. Kaynak paylaşıyorsak ortamda bir sunucu (kaynak) ve o kaynağı isteyen bir istemci olmalı.

**Host:** Ağa dahil olmuş, yani oturum hakkı kazanmış cihaz. Her hostun ağda onu tanımlayan bir numarası vardır, buna IP adresi denir. IP adresi hem hostu hem de bağlı olduğu ağı gösterir.

### Sunucular ve İstemciler

Sunucu, üzerindeki yazılım sayesinde diğer cihazlara hizmet veren bilgisayardır. Biz yazılımla laptopa bile sunucu rolü verebiliriz. Bir sunucuyu tek bir amaçla da kullanabiliriz çok amaçlı da. Örneğin hem e-posta hem web sunucusu olabilir. Rolü belirleyen, üzerine kurulan yazılımdır.

İstemci ise bu hizmeti isteyen taraftır. Tarayıcı (Chrome, Firefox) en bilinen istemci yazılımıdır. Aynı bilgisayarda birden çok istemci yazılımı aynı anda çalışabilir.

![İstemci ve sunucu](gorseller/istemci-sunucu.svg)

![Her hizmetin kendi istemcisi ve sunucusu vardır](gorseller/sunucu-turleri.svg)

### Peer to Peer (P2P) – Eşler Arası

Aynı bilgisayar hem istemci hem sunucu olabilir. Evlerde ve küçük işletmelerde sık görülen bu yapıya eşler arası ağ denir. P2P sayesinde bir veriyi tek tek göndermekle uğraşmadan çok sayıda kişiyle paylaşabiliriz.

| Avantajları | Dezavantajları |
| --- | --- |
| Kolay kurulur | Merkezi yönetim yoktur |
| Karmaşık değildir | Güvenliği zayıftır |
| Özel sunucu gerekmediği için ucuzdur | Büyütmesi zordur |
| Dosya ve yazıcı paylaşımına yeter | Cihazlar iki rolü birden üstlenince yavaşlayabilir |

Ek okuma: [Peer To Peer (P2P) Ağlar Nedir ve Nasıl Çalışır?](https://www.elektrikport.com/makale-detay/peer-to-peer-(p2p)-aglar-nedir-ve-nasil-calisir/15406#ad-image-0)

## Network Bileşenleri

![Ağ bileşenleri: cihazlar, medya, hizmetler](gorseller/ag-bilesenleri.svg)

### Uç Cihazlar (Endpoint / End Device / Node)

Bir ağda hizmetin gelip durduğu yerdir. Bizden sonra akan bir yer yok. Mesaj ya bir uç cihazdan çıkar ya da bir uç cihaza varır, bu yüzden her birinin kendi adresi vardır.

![Uç cihazlar](gorseller/uc-cihazlar.svg)

### Aracı Cihazlar (Intermediate Devices)

Uç cihazları ağa, ağları da birbirine bağlarlar. Verinin doğru yere gitmesini sağlar, sinyali yenileyip iletir, arızada başka yol bulur, trafiği önceliklendirir ve güvenlik ayarlarına göre izin verir ya da engellerler.

![Aracı cihazlar](gorseller/araci-cihazlar.svg)

- **Router (Yönlendirici):** Farklı ağlar arasında veri trafiğini yönlendirir
- **Switch (Anahtar):** Yerel ağda cihazlar arası bağlantıyı sağlar
- **Access Point:** Kablosuz cihazların ağa bağlanmasını sağlar
- **Firewall:** İstenmeyen trafiği engeller
- **Multilayer Switch (Çok Katmanlı Switch):** Switch’e bağlandığında switch gibi, router’a bağlandığında router gibi davranır. WAN’a çıkarken gereken bazı arayüzleri ise sunmaz.

### Ağ Medyası

Mesajın kaynaktan hedefe giderken geçtiği ortamdır.

| Medya | Veri nasıl taşınır? | Örnek |
| --- | --- | --- |
| Bakır kablo | Elektrik sinyali | UTP, STP, koaksiyel |
| Fiber optik | Işık darbesi | Tek modlu, çok modlu |
| Kablosuz | Elektromanyetik dalga | Wi-Fi, hücresel |

Seçerken dört soru sorarız: Ne kadar uzağa gidecek? Nereye kurulacak? Ne kadar veri, hangi hızda? Maliyeti ne?

### Doğru Kablo Seçimi

Genel kural: aynı tür cihazlar çapraz, farklı tür cihazlar düz kabloyla bağlanır. İki istisna vardır: PC – router ve hub – switch bağlantıları da çapraz kablo ister. (Yeni cihazlar Auto-MDIX sayesinde kablo türünü kendileri ayarlar.)

![Düz kablo mu, çapraz kablo mu?](gorseller/kablo-secimi.svg)

UTP kablonun içinde 4 bükümlü çift, yani 8 tel vardır. Büküm sayısı arttıkça kablo gürültüden daha az etkilenir. Çiftlerin etrafında koruyucu varsa STP denir. Bir bakır hattın önerilen azami uzunluğu 100 metredir.

![RJ45 renk sıraları](gorseller/rj45.svg)

## MESAJ KODLAMASI

![Bir mesajın yolculuğu](gorseller/mesaj-kodlama.svg)

> 2 cihazımız var. Birine kaynak (Source) diğerine hedef (Destination) diyoruz. Source karşı tarafa gün batımını anlatmak istiyor.Mesajı üretiyor (Message Source). Encod ediyor yani kodlara dönüştürüyor (Encoder). Sinyal halinde iletiyor (Transmitter). Kanaldan geçiyor, transmission işlemi gerçekleşiyor (Transmission Medium). Alıcı cihaza ulaşıyor (Reciever).Alıcı cihaz bunu decode ediyor yani anlamlı bir hale dönüştürüyor. Bana akşamüstünü anlatıyormuş diyor. (Message Destination)

![Protokoller neleri belirler?](gorseller/protokol-kurallari.svg)

> ⚠️ Bu standartları ve kuralları IEEE belirliyor.

| Standart | Konu |
| --- | --- |
| IEEE 802.3 | Ethernet (kablolu) |
| IEEE 802.11 | Wi-Fi (kablosuz) |

## IP ADRES DAĞITIMI

![IP adreslerini kim dağıtır?](gorseller/iana-rir.svg)

> IANA(işin annesi gibi düşünelim), IP dağıtımı yaparken dünyayı 5’e bölmüş. Bu ayırdığı 5 bölgesel kayıt birimine RIR denir.
>
> - ARIN (kanada, amerika…)
> - LACNIC (latin amerika)
> - AFRINIC (afrika)
> - APNIC (asya pasifik)
> - RIPE (türkiye, rusya, arabistan)

<!-- -->

> IANA, IP adresi dağıtır. TCP/IP port numaraları ne olmalı, bunları belirler. Örneğin DNS (53) port numarası her ülkede aynıdır. IANA bu yetkiyi ICANN firmasından alır. ICANN internet bütünlüğünü ve kararlılığını destekler. IETF de aynı şekilde bunu destekler.

Mektup zarfının bir düzeni olduğu gibi (gönderen, alıcı, içerik) ağdaki mesajın da belirli bir biçimi vardır.

> Encoding işlemi uygun formatta gerçekleşmeli. Anlatmak istediğimiz mesajları bit’lere çeviriyoruz. Sonra bunları ister ışık dalgaları ister başka bir medyayla iletiriz.

<!-- -->

> Hazırladığımız mesaj paketlerimiz karşı tarafa hızlı ulaşıyorsa akış hızlanır, tam tersiyse ona göre yavaşlar (Akış Kontrolü). Söylediğimiz anlaşılmıyorsa, yanıt gelmiyorsa anlaşılmadı diyip vazgeçeriz (Yanıt Zaman Aşımı). Bir kişi mesaj göndereceği zaman ilk Erişim Metodunu hesaplar. Kablosuz bir LAN tercih edildiyse biz buna göre medyayı, ortamımızı belirlemeliyiz (Erişim Metodu).

## MESAJ İLETİM SEÇENEKLERİ

![Unicast, multicast, broadcast](gorseller/yayin-turleri.svg)

> UNICAST: Kaynak cihaz sadece bir tane cihaza gönderim yapıyor. (one-to-one)
>
> MULTICAST: Kaynak cihaz bir gruba gönderim yapıyor.
>
> BROADCAST: Kaynak cihaz hepsine gönderim yapıyor.

## NETWORK PROTOKOLLERİ

> Network protokolleri mesajları nasıl kodlara dönüştüreceğimizi, formatlayacağımızı, kapsülleyeceğimizi, boyutunun ve zamanlamasının nasıl olacağını belirler.
>
> ⚠️ IPv4 havuzu bitince IPv6 havuzu üretildi.

<!-- -->

> MESSAGE STRUCTURE: Mesaj yapısının nasıl olacağını, düzenleneceğini belirler.
>
> Örneğin; IPv4 başlığı kullanarak mesajımızı göndereceğiz. Göndereceği ağ LAN değil diyelim. Ben bunu IPv4 başlığı kullanarak gönderebilirim dedi ve gönderdi. Router baktı, ben bunu gönderebilirim çünkü ben IPv4 başlığından anlıyorum dedi. En hızlı yoldan gönderdi. Sonra sunucu ben bu mesajı kabul edebilirim çünkü IPv4 başlığından anlıyorum dedi.
>
> Data’nın önünde bir başlık var.
>
> PATH SHARING: Router’lar öğrendikleri rotaları birbiriyle paylaşırlar. Diyelim yeni bir yol eklendi, bir hata oldu gibi durumları da birbirlerine öğretirler.
>
> SESSION MANAGEMENT: Diyelim okulun bir e-posta sunucusu var. Bizimle sunucu arasında bir oturum kurulması gerek. Network protokolleri burada oturumun yönetimini, başlangıcını, kurulmasını, sonlandırılmasını yönetir .

INFORMATION SHARING: Cihazlar hata ve sistem mesajlarını birbirine ne zaman, nasıl ileteceklerini de protokollerle belirler.

## TCP/IP KATMANLI YAPISI

![Web sayfası açarken çalışan protokoller](gorseller/tcpip-yigini.svg)

> EZBERLEMEK İÇİN KODLAMA: ATIN (APPLICATION-TRANSPORT-INTERNET-NETWORK ACCESS)

## OSI - Open Systems Interconnection (Açık Sistemler Ara Bağlantısı )

![OSI referans modeli](gorseller/osi.svg)

> EZBERLEMEK İÇİN KODLAMA: AKŞAM PAZARI SAATLERİNDE TÜM NİĞDE DOMATESLERİ PATLAKTIR

<!-- -->

> Cihazımızı açtık. Belki mesaj göndereceğiz, belki müzik dinleyeceğiz yani bir uygulama açacağız (Application-Uygulama). Presentation-Sunum katmanında , biz diyelim www.facebook.com’a girmek istedik. Sayfamız bize video mu gösterecek, sıkıştırılmış mı olacak, şifrelenmiş mi olacak, nasıl sunulacak (nasıl present edilecek?) bunu gösterir. Sonra biz her facebook’a her giriş yaptığımızda kullanıcı adı ve şifremizi yazmıyoruz, bir kere oturum açıp iç yapısında geziniyoruz. Yani eğer oturum açılması gerekiyorsa o bilgilerin tutulduğu kısım Session-Oturum katmanıdır.
>
> Diyelim ben evimden taşınacağım. Bütün eşyalarımı başka bir yere götüreceğim. Bunları küçük küçük kutulara bölüyorum. DATA benim 1. kutum. Transport katmanında bunun önüne bir başlık eklenir. Bu başlığı kutunun üzerine bir etiket yapıştırmamız gibi düşünelim (salona) gibi. Burada paket adı data olmaktan çıkıp segment header olur. TCP kullanıyorsa Segment deriz, UDP kullanıyorsa Datagram deriz.
>
> Segment header içindeki bilgiler: Çıktığınız yuva (source port), varmak istediğiniz kapı (destination port), kutunun sıra numarası, transport aşamasında tcp/udp mi kullanıyor?
>
> Network katmanına geldiğimizde mesajın ağda ilerleyebilmesi için buna bir etiket daha eklenmesi gerek. İletişim bilgilerimizi yazdık. Yani burada hem bizim hem varılmak istenen yerin IP adresi yer alır (Packet header).
>
> Data Link katmanında gördüğümüz yapıyı bir çerçeveye almış. Önüne bir başlık (Frame Header), arkaya da bir bagaj bilgisi-kuyruk bilgisi (Frame Trailer) koymuş. Bu hata kontrolü yapmaya yarıyor. Datayı alıyor, CRC kullanıyor. Diyelim ki matematikte sürekli 5’e bölücek ve kalanı sürekli buraya yazacak. Datayı aldı evirdi, çevirdi mod 5’e tabi tuttu. Gönderici cihazım kalanı 2 buldu buraya yazdı. Bu paket alan cihaza gittiğinde alıcı cihaz datayı hemen o formülün içine sokar. Çıkan sonuca baktı ve 2 yazması gerekirken 4 çıktıysa bu yolda bozulmuş diyip çöpe atacaktır. Mesajı düşürecektir.
>
> Frame headerda mac adres bilgisi vardır. Source MAC ve Destination MAC bilgisi yer alır.
>
> Fiziksel katmanda, mesaj 0-1’lere evrildi. Karşı tarafa gitti.

![Paket hangi cihazda hangi katmana kadar açılır?](gorseller/paket-yolculugu.svg)

> Switch, sadece 2.katmana kadar paketi açıp okuyabilir. Layer 2 düzey çalışır. Sadece MAC adreslerini okuyabilir ve onlarla iş yapabilir. Paketi ilettiğinde de Router 3.katmana kadar açıp nereye gitmek istediğini IP adresinden anlıyor. Paket yolda ilerlerken IP adresleri aynı kalır (NAT hariç), MAC adresleri ise her ağda değişir.

<!-- -->

> Paketlerin bölünerek iletilmesi hem trafik oluşmasını önler, hızı artırır. Hem de bir paket kaybolduğunda her şeyi baştan göndermektense sadece ilgili paketi gönderebilecekler.

![Kapsülleme: her katman kendi başlığını ekler](gorseller/kapsulleme.svg)

![OSI ve TCP/IP karşılaştırması](gorseller/osi-tcpip.svg)

| Parça | Açıklama |
| --- | --- |
| 24 x FastEthernet | Kullanıcı cihazları için portlar |
| 2 x GigabitEthernet | Router ya da başka switch bağlantısı |
| Console | İlk yapılandırma için konsol kablosu girişi |
| Mode düğmesi | LED görünümünü değiştirir, basılı tutunca sıfırlama yapar |

> En üstteki switch’in ön yüzü. Alttaki de arka yüzüdür. Ön yüzünde bulunan 24 tane port fast ethernet girişidir. 2 tane yan yana olan portlar da gigabit ethernet girişidir. Sol köşede bununa mavi küçük buton resetlemek içindir. Routerdaki gibi on/off tuşu yoktur. Altta console kablosuyla giriş yapmak için bir portumuz var.

![Laboratuvar topolojisi](gorseller/lab-topoloji.svg)

> Switch’te kanallar hep yeşil, Router’da neden kırmızı?
>
> Çünkü Router arayüzlerini varsayılan diyip kapalı tutar.
>
> İmleci Router’ımızın üzerine tıklamadan getirip bekletirsek adını, modelini, MAC adresini görürüz. Switch’in üzerine getirdiğimizde de aynı şekilde.
>
> Fareyle üzerine gelince portların durumu, IP adresi ve MAC adresi listelenir. Router ilk eklendiğinde hepsi `Down` ve `<not set>` görünür.

Router’ın adını değiştirmek için cihaza tıklayıp **Config > Settings** bölümünde **Display Name** ve **Hostname** alanlarına yeni adı yazarız. Aşağıda eşdeğer komutlar görünür:

```text
Router> enable
Router# configure terminal
Router(config)# hostname ASLAN
ASLAN(config)#
```

> Komut ekranında da cihazın üzerinde de görmek istediğimiz bir isim varsa bu şekilde değiştirebiliyoruz.

```text
ASLAN(config)# interface GigabitEthernet0/0
ASLAN(config-if)# no shutdown
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
```

> Gigabit arayüzü kapalıydı, sağ üst köşede on tuşuna basarak açtık. Router’da otomatik kapalı gelir, biz açarız. Switch’de hiç öyle bir sorun yok.

**PC0**

| Alan | Değer |
| --- | --- |
| IPv4 adresi | `192.168.10.10` |
| Alt ağ maskesi | `255.255.255.0` |
| Varsayılan ağ geçidi | `192.168.10.1` |
| DNS sunucusu | `8.8.8.8` |

⚠️ PC 0’ın IP adreslerini PC0’a tıklayıp IP Configuration’a tıklayarak yapılandırdık. Sonra bunu geldik ASLAN’a da yazdık.

```text
ASLAN(config)# interface GigabitEthernet0/0
ASLAN(config-if)# ip address 192.168.10.1 255.255.255.0
```

```text
ASLAN(config)# interface GigabitEthernet0/1
ASLAN(config-if)# ip address 172.16.16.1 255.255.0.0
ASLAN(config-if)# no shutdown
```

> ⚠️ Gigabit 0/1’i de açtık.

**PC1**

| Alan | Değer |
| --- | --- |
| IPv4 adresi | `172.16.16.100` |
| Alt ağ maskesi | `255.255.0.0` |
| Varsayılan ağ geçidi | `172.16.16.1` |
| DNS sunucusu | `8.8.8.8` |

> PC1’in de IP adresini yapılandırdık. Bunun default gateway’i ASLAN Router’ın Gig0/1 arayüzüyle aynıdır.

**Laptop0**

| Alan | Değer |
| --- | --- |
| IPv4 adresi | `192.168.10.11` |
| Alt ağ maskesi | `255.255.255.0` |
| Varsayılan ağ geçidi | `192.168.10.1` |
| DNS sunucusu | `8.8.8.8` |

> Laptop0’ın da IP adresini yapılandırdık. Burada Static bir yapılandırma yapıyoruz yani manuel olarak yazıyoruz.

**Server0**

| Alan | Değer |
| --- | --- |
| IPv4 adresi | `172.16.16.254` |
| Alt ağ maskesi | `255.255.0.0` |
| Varsayılan ağ geçidi | `172.16.16.1` |
| DNS sunucusu | `8.8.8.8` |

> Server’ımızın da IP adresini yapılandırdık.

Topolojide LAN 1 (192.168.10.0/24) muhasebe ve satışa, LAN 2 (172.16.0.0/16) ARGE ve İK’ya ait.

> Router’ın her bir arayüzü bir LAN’dır.

Server0 üzerinde **Services > DHCP** ekranı:

| Alan | Değer |
| --- | --- |
| Service | On |
| Pool Name | serverPool |
| Start IP Address | 172.16.16.0 |
| Maximum Number of Users | 512 |

> Server’ın IP adresini on tuşuna basıp açarak DHCP olarak yapılandırırsak IP adresini manuel değil de otomatik yapılandırırız. Burada karşımıza çıkan serverPool, server’ın bulunduğu yukarıda daire içine aldığımız LAN 2 havuzudur.

```text
C:\> ping 192.168.10.1
Reply from 192.168.10.1: bytes=32 time<1ms TTL=255
  Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

C:\> ping 192.168.10.11
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
```

> Kendi Routerları ile haberleşme sağlanabiliyor mu? Bunun için ping atıyoruz. Yanındaki bilgisayara da ping attık. Baktık 4 paket gönderildi, 4 paket alındı ve paket kaybı olmadı. Yani haberleşme sağlanabiliyor.

<!-- -->

> Sağda simulation kısmını seçerek paket gönderimini izlemek istedik. Show All/None kısmına tıklarsak filtreleri temizler, bir kere daha tıklarsak filtreler geri gelir. Edit Filter kısmına tıklayıp sadece ICMP ping paketini göster. Bir paket alıp PC0’dan Laptop0’a gönderdik. Paket switche geldi, switch yolladı. Paket router’a gitmedi bile. Neden? Aynı ağdalar, oraya gitmesine gerek yok. Switch MAC adreslerini bilerek bakıyor. Bir MAC tablosu tutuyor. Büyüteç iconuna tıklayıp Switch üzerine getirerek tıkladığımızda MAC tablosu seçerek tabloyu görüntüleyebilir.
>
> **Switch0 MAC tablosu (örnek)**
>
> | VLAN | MAC adresi | Port |
> | --- | --- | --- |
> | 1 | 0001.C9C5.3121 | FastEthernet0/1 |
> | 1 | 00D0.FF4C.81A3 | FastEthernet0/2 |
> | 1 | 00D0.FF52.E801 | GigabitEthernet0/1 |

Yeni bir şey eklesek DHCP’den IP alır mı?

![Yazıcı eklenmiş topoloji](gorseller/lab-topoloji-yazici.svg)

Evet. Printer0, DHCP seçilince havuzdan kendiliğinden bir adres aldı.

Printer’ın üzerine gelip config kısmına tıklayıp FastEthernet0’a tıklayıp DHCP’ye tıkladığımızda görürüz.

> ⚠️ CLI komut görünümünü ya da ağ oluşturduğumuz arayüzü büyütmek istersek yukarıdan preferences kısmına tıklayıp font’ları büyütüyoruz. Fast ethernet arayüzlerinin gözükmesini istemezsek de “Always Show Port Labels in Logical Workspace” kutucuğunun onayını kaldırıyoruz. Sonra da alttan Apply kutucuğuna tıklayarak kaydetmemiz gerekir.

## VERİ BAĞLANTISI KATMANI (DATA LİNK LAYER)

![Veri bağlantısı katmanının iki alt katmanı](gorseller/llc-mac.svg)

> Bu katman LLC ve MAC olarak ikiye ayrılır. LLC bir üst katmana bağlanmaya çalışır, MAC ise bir alt katmana bağlanmaya çalışır.

![Ethernet çerçevesi](gorseller/ethernet-cerceve.svg)

> Ethernet Frame max boyutu 1518 bytes, min boyutu 64 bytes olmalı. Sebebi de data kısmı min 46, max 1500 bytes boyutta olabiliyor ve onun üzerine ekleme yapılıyor. 46 + 18 = 64 ve 1500 + 18 = 1518 (datanın solunda ve sağındaki sayılar toplandı).
>
> Bu sayıların dışında kalırsa 64 sayısından küçükse yapılan işlem “collision fragment(çarpışma)”, “runt frame(çöpe atılır)” ve işleme tutulmaz.
>
> 1500 sayısından büyükse “jumbo” ya da “baby giant” ifadesi kullanılıyor. Bunlar da kısmen çöpe atılır. Çünkü bunlardan bazıları belli amaçlar için yola çıkmış olabiliyorlar. O yüzden kısmen diyoruz.

<!-- -->

> Type / Length kısmı IPv4 mü, IPv6 mı onu gösterir. 0x0800 ise IPv4, 0x86DD ise IPv6’dır.
>
> ```text
> 0x0800 -> 2048 -> IPv4
> 0x86DD -> 34525 -> IPv6
> ```

Preamble, `10101010` kalıbının tekrarıdır ve çerçevenin geldiğini haber verir. SFD ise `10101011` ile biter: ağ kartı bu son `11`i görünce sıradaki bitlerin MAC adresi olduğunu anlar.

> SFD, hesaba katılmaz. Amacı senkronizasyondur. FCS kısmında da hata kontrolü yapılır.

## MAC ADDRESS FORMAT

| Gösterim | Örnek |
| --- | --- |
| Tire ile (Windows) | `00-60-2F-3A-07-BC` |
| İki nokta ile (Linux) | `00:60:2F:3A:07:BC` |
| Nokta ile (Cisco) | `0060.2F3A.07BC` |

| Onluk | Onaltılık | İkilik |
| --- | --- | --- |
| 0 | 0 | 0000 |
| 1 | 1 | 0001 |
| 2 | 2 | 0010 |
| 3 | 3 | 0011 |
| 4 | 4 | 0100 |
| 5 | 5 | 0101 |
| 6 | 6 | 0110 |
| 7 | 7 | 0111 |
| 8 | 8 | 1000 |
| 9 | 9 | 1001 |
| 10 | A | 1010 |
| 11 | B | 1011 |
| 12 | C | 1100 |
| 13 | D | 1101 |
| 14 | E | 1110 |
| 15 | F | 1111 |

> Burada HEXADECIMAL kısımda 9’dan sonrasını harflerle göstermişler bir hane (bir basamak) daha artmaması için.
>
> BINARY sistemde ise  2 üzeri 0-1-2-3 olarak sayılar hesaplanarak yazılır.

Burada da 48 bitlik adresler 4’er 4’er ayırarak hesaplamışlar.

```text
0000 0000 0110 0000 0010 1111 0011 1010 0000 0111 1011 1100   (ikilik)
   0    0    6    0    2   15    3   10    0    7   11   12   (onluk)
   0    0    6    0    2    F    3    A    0    7    B    C   (onaltılık)
```

![MAC adresinin yapısı (48 bit)](gorseller/mac-yapisi.svg)

MAC adresleri ortadan 2’ye bölündüğünde ilk 24 bit üretici firmaya ait. Geri kalanını da fabrikada uydurmuş. Peki bu firmalar NIC kartlarının kaç tanesine bu adresi verebilir? 2 üzeri 24 tanesine.

![Hedef MAC adresine göre çerçeve türleri](gorseller/mac-yayin-turleri.svg)

> Normalde Source Host olan cihaz, Server’ın MAC adresini bilebilir mi? Hayır. Bu cihaz hem bir paket çıkaracak hem de bilecek. Bilemez. Bu yüzden ARP denen bir protocol var. ARP diyecek ki, şu IP’ye sahip cihazın MAC adresini öğrenir misin? Yani biz bu haberleşme paketini çıkartmadan önce bizim cihazımız bir ARP sorgusu yapıp IP’yi öğrenecek. Sonra Destination MAC’e yazacak ve öyle bu paketi çıkaracak. IPv4’te bu var.  IPv6da ARP yok. Bunun yerinde ND (komşu keşfi diye bir paket) var. Komşuyu keşfediyoruz. MAC adresini bilmiyoruz, onu öğrenmeye çalışıyoruz. IP adresinden Destination MAC’i öğrenmek ARP sorgusuyla oluyor. IPv6’da ise ND ile oluyor.

Broadcast:  Ağda kullanacağımız son adres.

Destination IP’nin 224 – 239 aralığında başladığını görürseniz bu, multicast’tir. Bir cihazdan hepsine değil ama birden fazla cihaza gitmiştir. 01-00- 5E ile başlıyorsa multicast MAC’tir.

![IP adresi sabit kalır, MAC adresi her ağda yenilenir](gorseller/ip-mac-degisimi.svg)

IP adresleri kaynaktan hedefe kadar değişmez (NAT hariç). MAC adresleri ise her ağda yenilenir: router eski çerçeve başlığını söker, yenisini yazar.

> BİR BİLGİSAYARI NETWORK’E TANIMLAYABİLMEMİZ İÇİN GEREKENLER:
>
> - IP adresi
> - Subnet Mask Bilgisi
> - Default Gateway IP’si
> - DNS Server’ın IP’si
>
> | Alan | Değer |
> | --- | --- |
> | IPv4 adresi | `192.168.10.100` |
> | Alt ağ maskesi | `255.255.255.0` |
> | Varsayılan ağ geçidi | `192.168.10.1` |
> | DNS sunucusu | `8.8.8.8` |
>
> Bu bilgiler elle yazılabilir ya da DHCP sunucusundan otomatik alınabilir. IPv6’da DHCP olmadan da cihaz, router’ın duyurusundan ağ bilgisini alıp kendi adresini oluşturabilir (SLAAC).

<!-- -->

> SORU: Bir bilgisayar Default Gateway’inin (Varsayılan ağ geçidi adresi) / (router’ın) IP adresini bilmiyorsa ne olur?
>
> CEVAP: Kendi ağı dışında başka network’e çıkamaz.

## HUB VS SWITCH

| Özellik | Hub | Switch |
| --- | --- | --- |
| Katman | 1 | 2 |
| İletim | Gelen her şeyi tüm portlardan yollar | MAC tablosuna bakıp ilgili porta yollar |
| Duplex | Half | Full |
| Collision domain | Tüm hub tek alan | Her port ayrı alan |

**HUB**

Hub mesajın kimden gelip kime gittiğini anlamaz. Paketi, geldiği port dışındaki bütün portlardan yollar, bozuk mu diye de bakmaz.

> FULL DUPLEX:  Paketleri aynı anda hem gönderebilir hem alabiliriz.
>
> HALF DUPLEX: Paketleri aynı anda hem gönderip hem alamaz. Gönderip biraz bekleyip sonra alır.

AUTO NEGOTIATION

Bağlantının iki ucu da aynı duplex modunda çalışmalıdır. Auto negotiation, iki tarafın ortak modu kendiliğinden seçmesidir.

> İki cihazımız var: Half duplex modda çalışan hub ve full duplex modda çalışan switch. Biz bu ikisini bağlarsak half duplex mi çalışır full duplex mi?
>
> Eğer ikisinin ucu da aynı modda ayarlı değilse çalışmazlar. O zaman ne yapacağız? Uyumlu hale getireceğiz. Switch’te Auto Negotiation açıktır, karşıya göre kendini ayarlar. O porta hub bağlarsak kendini half duplex moda alır.

![Aynı anda iki gönderim: çakışma](gorseller/hub-cakisma.svg)

Burada aynı anda paketleri PC0’dan PC1’e, PC2’den PC1’e göndermeye çalıştık ve paketler yandı. Bu olaya Collision (Çakışma) denir.

Collision domain, çakışan bir iletinin yayılabildiği alandır. İyi bir tasarımda bu alanlar **küçük ama sayıca fazla** olmalıdır.

> ⚠️ Bütün ağlarda Collision olur. Önemli olan bizim bunları kolay yönetilebilir hale getirmemizdir. Yani bir noktada olan sıkıntının bütün alana yayılmasını istemeyiz. Bunun için küçük küçük, bölge bölge bölmemiz gerekir. Bu da “bölge etki alanı domain” demektir.
>
> ![Ortada hub: tek collision domain](gorseller/collision-hub.svg)

> ⚠️ Burada bozuk paket her yere yayıldı.

![Ortada switch: iki ayrı collision domain](gorseller/collision-switch.svg)

⚠️ Böyle bir olayda switch sağ tarafa gitmesine engel olacaktır.

> Şuanda  collision domain 2’dir. Ortada hub varken tüm alana yayıldığı için 1’di.
>
> Bir switch’in her bir arayüzü collision domain’dir.

Hub yerine switch kullanınca collision domain’leri küçültmüş ve sayılarını artırmış olduk.

**ROUTER**

Router arayüzleri kapalı gelir, `no shutdown` ile açılır. DHCP ve ARP gibi protokoller broadcast kullandığı için bu mesajlar ağdan tamamen kaldırılamaz, ancak sınırlandırılabilir.

> ⚠️ Buket’in MAC adresi lazım. “Buket’in ev adresini bilen var mı? Acil paket göndereceğim “ diyorum. Oradan başka bir arkadaşımız “ortamda DHCP Server var mı, IP lazım bana” diyor. Bunlar broadcast paketi. Buradaki tüm arkadaşları rahatsız ediyoruz. Herkes bizi duyuyor. Broadcast storm denen bir olay var. Hepimiz “ortamda IP dağıtan bir makina var mı “ diye bağırsak seslerimiz yani bu paketler birbirine çarpacak. Buna da broadcast storm diyoruz.
>
> Peki biz bunu yönetebilir miyiz? Evet yönetebiliriz. Router bunu yapar. “Bunu üst kat, alt kat duymayacak”, der.
>
> 300 bilgisayarlık bir ağda tek bir DHCP isteği bile 300 cihaza gider. **Broadcast’i sınırlayan cihaz router’dır.**

| Cihaz | Her arayüzü ne ayırır? |
| --- | --- |
| Switch | Collision domain |
| Router | Broadcast domain (ve collision domain) |

**CİHAZIN HAFIZALARI**

```text
Switch# show flash
Directory of flash:/
    1  -rw-  4670455  <no date>  2960-lanbasek9-mz.150-2.SE4.bin
```

```text
S1# show running-config
Building configuration...
Current configuration : 1080 bytes
!
hostname S1
```

> Örneğin word’deki bir dosyamızı kaydetmediğimizde elektrik kesilirse dosya gider çünkü o anlık hafızada geçici olarak RAM’de saklanmıştır. RUN-RAM gibi düşünebiliriz, RUN RAM’de saklanıyor. RUNNING, çalışan konfigurasyondur. Ne zaman kaydetmek istersek o zaman STARTUP-CONFIG dosyasına kaydetmiş oluruz.

<!-- -->

> Kaydettiğimiz STARTUP CONFIG nereye gitti? Non-volatile RAM (NV-RAM). Kayıtlı olan konfigurasyon burada kalıcı olarak saklandı.

![Cihazın dört hafızası](gorseller/cihaz-hafizalari.svg)

> SWITCH’in 4 hafızası:
>
> IOS: IOS’un kendisi. İşletim sisteminin imaj dosyasının sıkıştırılmış hali FLASH’da.
>
> RUNNING-CONFIG: Sistem uyanırken belli bir miktarı RAM’de çalışıyor.
>
> STARTUP-CONFIG: Kaydettiğim anda STARTUP-CONFIG olarak çalışıyor. NV-RAM’de saklanıyor.
>
> SINIRLI IOS: Diyelim cihazımızda sıkıntı oldu ve belli miktarda işletim sistemi karşımıza geldi. Bu da ROM’dan gelir.

```text
S1# reload                               (yeniden başlatır)
S1# copy running-config startup-config   (kaydeder)
S1# write memory                         (kısa yoldan kaydeder)
```

> Kaydetmek için son alttaki 2 komutu kullanıyoruz.
>
> copy running-config startup-config : çalışan dosyamdan başlangıç dosyasına kaydedeceğim demek.

```text
Switch> ?
  connect  disable  disconnect  enable  exit  logout
  ping  resume  show  ssh  telnet  terminal  traceroute
```

> Switch’e tıklayıp CLI ekranına tıkladığımızda komut arayüzüne geldiğimizde Switch’in yanındaki > işareti kullanıcı modunda olduğumuzu gösterir. Burada yapabileceklerimiz kısıtlıdır. ? işareti yazdığımızda da  burada neler yapabileceğimizi, hangi komutları çalıştırabileceğimizi görürüz.

```text
Switch> enable
Switch# ?
  clear  clock  configure  copy  debug  delete  dir  erase
  ping  reload  show  vlan  write  ...
```

> ⚠️ enable yazarak ayrıcalıklı moda geçtik. disable yazarak eski kullanıcı modumuza dönebiliriz.

```text
Switch# show clock
*0:1:57.566 UTC Mon Mar 1 1993
Switch# clock set 21:20:20 july 11 2024
Switch# show clock
21:20:31.355 UTC Thu Jul 11 2024
Switch# write memory
Building configuration...
[OK]
```

> show clock yazarak saati görürüz.
>
> tarih yanlışsa ve değiştirmek istersek clock set saat:dakika:saniye ay gün yıl şeklinde yazarız. eğer clock komutundan sonra devamını bilmiyorsak sürekli ? koyarak komutların devamını öğrenebiliriz.
>
> write memory yazarak işlemleri kaydederiz.

```text
Switch# dis
% Ambiguous command: "dis"
Switch# dis?
disable  disconnect
```

> Bir komutun tamamını yazmasak çıkar mı? eğer kısaltılan komut adları aynı harfle başlıyorsa farklı harflerinin olduğu kısma kadar yazılırsa çıkar. Yazılan kısımla başlayan tek bir komut varsa direkt onu algılar. Eğer komutun devamını unutursak bir kısmını yazıp yanına ? işareti eklersek o kısımla başlayan tüm komutları gösterir.

```text
Switch# disdis
Translating "disdis"...domain server (255.255.255.255)
Switch# configure terminal
Switch(config)# no ip domain-lookup
Switch(config)# do write memory
```

> Komutu yanlış yazarsak cisco bunu cihaz adı sanar, DNS sorgusu yapmaya kalkar ve buradan nereye basarsak basalım çıkamayız. CTRL + SHIFT + 6 tuşlarına basarsak çıkabiliriz.
>
> Eğer tuş kombinasyonunu hatırlamazsak ve bizi engellemesin, akıllı davransın dersek bir komut var ancak bir üst moduna geçmemiz gerek. → configure terminal
>
> Bu komutu yazarak global konfigurasyon moduna geçtik.
>
> Sonra no ip domain-lookup yazacağız. Bu komutu yazınca yanlış yazsak bile bizi durdurmayacak, DNS sorgusu yapmayacak.
>
> İşlemleri kaydetmek için write memory yazarsak kabul etmez çünkü bu modda böyle bir komut yok. Bu yüzden do write memory komutunu yazarak işlemleri kaydederiz. kısaca do wr yazsak da kaydetmiş oluruz.
>
> Exit diyerek geri, bir önceki moda gelebiliriz.

<!-- -->

> CİHAZIN İSMİNİ BU ŞEKİLDE DEĞİŞTİREBİLİRİZ:
>
> Kaydetme kısımlarında ister do write memory yaz, ister copy running-config startup-config
>
> ```text
> Switch(config)# hostname LEO
> LEO(config)# do write memory
> LEO(config)# exit
> LEO# copy running-config startup-config
> ```

```text
LEO(config)# interface gigabitEthernet 0/2
LEO(config-if)# ?
  description  duplex  exit  ip  no  shutdown  spanning-tree  speed  switchport ...
```

> Burada bir interface seçtim ve ona gittim. Buna Sub Configuration denir. İç ağa girmiş olduk.

```text
LEO(config)# banner motd $Please only authorized access$
LEO(config)# do write memory
```

> Cihazda parola yok, elimizi kolumuzu sallayarak giriyoruz ancak güvenli değil. Bunu düzeltmemiz lazım. Önce cihaz açıldığında “yetkisiz erişim yoktur” gibi uyarılar bulunması lazım.
>
> Burada banner komutunda yazmak istediğimiz mesajdan önce istediğimiz bir alfanumerik karakteri kullanabiliriz ancak uyarı mesajını hangi karakterle başlıyorsak onunla bitirmeliyiz.
>
> Cihazı conf t moduna getirip enable password ornek123 komutuyla enable moda geçiş şifremizi belirlemiş oluruz. Sonraki girmek istediğimizde şifre sorar
>
> ```text
> LEO> enable
> Password:
> ```

```text
LEO# show running-config
!
hostname LEO
!
enable password ornek123        <- parola açık açık görünüyor
```

> Çalışan dosyaları show running-config diyerek görüntüleyebiliriz. Yaptığımız bütün işlemleri görürüz. Bu yüzden enable secret ornek123 yazarak şifrelerimizi gizleyebiliriz.

```text
LEO(config)# enable secret ornek456
LEO(config)# do write memory
```

```text
LEO(config)# do show running-config
!
enable secret 5 <MD5 özeti>
enable password ornek123
```

> do show run dediğimizde çalışma dosyalarında enable secret ile password’u şifreli gördük.

```text
LEO(config)# service password-encryption
LEO(config)# do write memory
```

Tüm servisleri hizmete açtık, kriptoladık. show run dediğimizde tüm şifreleri kriptolanmış halde görürüz.

```text
LEO# show running-config
!
service password-encryption
!
enable secret 5 <MD5 özeti>
enable password 7 <tip 7 ile gizlenmiş hâli>
```

> `service password-encryption` yalnızca açık yazılmış parolaları (tip 7) gizler ve bu yöntem kolayca çözülebilir.

<!-- -->

> ⚠️ `enable secret` zaten MD5 özetiyle saklanır, bu komuttan etkilenmez. Güvenli olan odur.

```text
LEO> enable
Password:
LEO# configure terminal
LEO(config)# line console 0
LEO(config-line)#
```

> Burada line console 0 komutunda line bağlantıyı(hattı), console (konsol kablosuyla konsol girişine bağlanmasını), 0 ise 1 tane bağlantı olduğunu gösterir. 0 yazmasının sebebi bilgisayar dünyasında 0 ile başlanmasıdır. Console kablosunun diğer adı rollover kablodur.

```text
LEO(config-line)# password ornek123
LEO(config-line)# login
LEO(config-line)# exec-timeout 15
LEO(config-line)# do write memory
LEO(config-line)# exit
```

> login yazmadan yazdığımız komut çalışmaz. İşlevli hale getirmek için login yazmalıyız.
>
> Bağlanan kişiye şu kadar süre kalsın işlem yapmadığında, bilgisayarda bir hareket olmadığında çıksın, dışarı atma süremiz olsun dersek exec-timeout 15 yazarak 15 dakika içeride kalabilir bağlanan kişi.
>
> exit yazarak da çıktık.

### Kısa Tekrar

![Switch MAC tablosuna bakarak iletir](gorseller/switch-mac-tablosu.svg)

![Router yönlendirme tablosuna bakarak iletir](gorseller/router-tablosu.svg)

![Cihaz açılırken ne olur?](gorseller/acilis-sureci.svg)

![CLI modları arasında gezinme](gorseller/cli-modlari.svg)

## NETWORK LAYER

> Bu katman ne işe yarar?
>
> Uç cihazlara ağlar üzerinden data alışverişi yapmalarına izin verir.

<!-- -->

> ⚠️ IPv4 ve IPv6 dışında OSPF ve ICMP protokolleri de vardır.
>
> OSPF: Router’ların birbirlerine rota tablolarını öğretmeyi sağlıyor.
>
> ICMP: Ping atma protokolü. Yani ping atmak 3. katmandadır.

<!-- -->

> NETWORK LAYER’DA NELER YAPILIR?
>
> - Uç cihazlar adreslenir: Adresleri verirken onları ağa dahil ediyorum. Onlara bir oturum kazandırıyorum. IP’ler eşsiz olmalı.
> - Kapsülleme(encapsulation): Transport katmanındaki bilgileri paketler. Yani elimizde bir kutu var ve onu bir kutuya daha koyuyoruz.
> - De-encapsulation: Tam tersi de olabilir. Alıcı cihaz data link’ten gelen paketi patlatıyor. İçinden 3 nolu paketi çıkarıyor.
> - Routing: En iyi yol seçimi, yönlendirme. Nereden gitmesi gerektiğine karar verir.

<!-- -->

> Paketin önüne başlık ekler. Arkasına değil çünkü onun eklendiği yer çerçeve(frame) → data link katmanı
>
> İnternet omurgasındaki bir router yüz binlerce ağı içeren tablosuna bakar ve paketin en iyi yolunu seçer.
>
> Paket hedefe ulaştığında paket başlığı yeniden sökülecek.

![Kapsülleme: her katman kendi başlığını ekler](gorseller/kapsulleme.svg)

## IP BAŞLIKLARININ ÖZELLİKLERİ

> Connectionless: Bağlantısız. Paketlerini göndermeden önce hedefle (beni tanımla, benim kullanıcı adım şu gibi) iletişim kurmuyor.
>
> Best Effort: Varacağı yere en hızlı şekilde ulaşmaya çalışır. Paketler yolda düşer mi, kaybolur mu umurunda değil. Güvenilmez.
>
> Media Independent: Ben hedefe varayım da bakırmış, fiber-optik kabloymuş önemli değil diyor.

<!-- -->

> TCP bağlantı kurmadan önce karşı tarafla tanışır, IP ise mektup gibi gönderir.
>
> Uzak bir yere posta gönderdiğinizi düşünün. Posta gider mi, gitmez mi,  düşer mi gibi şeyleri garanti etmezler. Baştan ben buyum diye iletişim kurmaya çalışmaz, bilgi gidiyor mu, gitmiyor mu diye kontrol etmez.

<!-- -->

> ![Best effort: teslim garantisi yok](gorseller/best-effort.svg)
>
> Tek derdi en yüksek hızda paketin nasıl ulaşacağı. Elinden gelenin en iyisini yapma özelliği. Paketlere sıra numarası vermez. Nasıl giderse gitsin der ama bunu en iyi yoldan yapmaya çalışır.

<!-- -->

> ![IP paketi her ortamda aynıdır](gorseller/medyadan-bagimsiz.svg)
>
> Kablolu bağlantıyla mı kablosuzla mı bakır kablo mu, fiber-optik kablo mu buna bakmaz. Hepsinde varım der.
>
> MTU (Maximum Transmission Unit): Maksimum taşıyabileceği veri miktarı.

<!-- -->

> Fragmentation ve Segmentation Farkı
>
> Segmentation: Bölümlemek demektir. Taşınmadan önce evdeki bütün eşyaları kolilere böldük.
>
> Fragmentation: Burada ise paket tek başına yola çıkmış, hatlardan geçiyor. Bu hat dar ve seni 3 küçük parçaya bölerek yollayabiliriz diyor.

<!-- -->

> ![IPv4 başlığı (20 byte)](gorseller/ipv4-baslik.svg)
>
> - IP Header: 5 x 4 = 20 byte’lık bilgi. Yani kutunun üzerine bir etiket daha yapıştırıyoruz. En alttaki katman datanın kendisi olduğu için saymıyoruz.
> - Time to Live: Her geçtiği router buradaki değerden 1 indiriyor. Sıfırlandıktan sonra bu paket ölür. Bu neyi sağlar? Sonsuza kadar bu ağda dolaşır halde kalmasın, paket çöpe düşürülsün diye yapılır.
>
> Protocol: Üst katmanı söyler. 1 = ICMP, 6 = TCP, 17 = UDP.

<!-- -->

> Header Checksum: Sadece başlıkta hata var mı diye bakıyor. Datanın full kendisinde var mı diye bakmıyor.

<!-- -->

> IDENTIFICATION: Aynı verinin parçalarına aynı kimlik numarası verilir, böylece karşı taraf birleştirebilir.
>
> FLAG
>
> | Bit | Adı | Anlamı |
> | --- | --- | --- |
> | 0 | Ayrılmış | Her zaman 0 |
> | 1 | DF (Don’t Fragment) | Parçalama |
> | 2 | MF (More Fragments) | Arkadan parça geliyor |
>
> Burada paketler ayrı ayı geçip yolun sonunda birleşiyorlar. Bu bayraklar (flag) işaretlediğimiz paketlerin o yoldan çıkınca birleştirilmesini sağlıyor.
>
> ```text
> Sürüm alanı:  0100 -> 4 (IPv4)     0110 -> 6 (IPv6)
> ```
>
> Burada 2 üzeri 0 - 2 üzeri 1 - 2 üzeri 2 - 2 üzeri 3 diye hesapladığımızda 2 üzeri 2’den 4 diyerek IPv4 olduğunu anlıyoruz. 2 üzeri 1 + 2 üzeri 2 = 6’dan da IPv6 olduğunu anlıyoruz.
>
> DSCP: Pakete öncelik vermek için kullanılır (QoS). Ses paketi işaretlenir, router onu öne alır.
>
> ECN: Ağda tıkanıklık olduğunu paketi düşürmeden bildirir. İki ucun da desteklemesi gerekir.
>
> Total Length: Başlık + veri. Örneğin 20 + 62 = 82 byte.

<!-- -->

> WIRESHARK programı bizim kendi cihazımıza giren-çıkan tüm paketleri görmemizi sağlar ama ağı izlememizi sağlamaz.
>
> Time to live değeri 63. Demek ki 64’ten düşmüş. 64’ten düştüğünü nereden anladık? Neden 128 değil? Çünkü genelde paketler o kadar çok router’dan geçmeden hedefine varır. O yüzden 128’den değil de 64’ten 63’ düşmüştür.
>
> Örneğin; bir altta [yahoo.com](http://yahoo.com) adresine ping attık. 64’ten 50’e düşmüş. 64-50 = 14 tane routerdan geçmiş.
>
> ```text
> Internet Protocol Version 4, Src: 11.11.11.10, Dst: 22.22.22.40
>   Version: 4
>   Header Length: 20 bytes
>   Total Length: 92
>   Flags: 0x02 (Don't Fragment)
>   Time to live: 63
>   Protocol: ICMP (1)
> ```
>
> ```text
> C:\> ping www.yahoo.com
> Reply from 87.248.100.215: bytes=32 time=89ms TTL=50
> ```

<!-- -->

> ![Noktalı onluk gösterim: 4 oktet, 32 bit](gorseller/oktetler.svg)
>
> Octet, 8 bitlik sayı sistemine denir. Burada 2 üzeri 0’dan başlayarak 2 üzeri 7’ye kadar değerleri 1 olanları toplayarak bu değerleri buluyoruz.

![Ağ ve host kısmı](gorseller/maske-24.svg)

| Maske | İkilik hâli | Ön ek |
| --- | --- | --- |
| 255.0.0.0 | `11111111.00000000.00000000.00000000` | /8 |
| 255.255.0.0 | `11111111.11111111.00000000.00000000` | /16 |
| 255.255.255.0 | `11111111.11111111.11111111.00000000` | /24 |
| 255.255.255.128 | `11111111.11111111.11111111.10000000` | /25 |
| 255.255.255.192 | `11111111.11111111.11111111.11000000` | /26 |
| 255.255.255.224 | `11111111.11111111.11111111.11100000` | /27 |
| 255.255.255.240 | `11111111.11111111.11111111.11110000` | /28 |
| 255.255.255.248 | `11111111.11111111.11111111.11111000` | /29 |
| 255.255.255.252 | `11111111.11111111.11111111.11111100` | /30 |

> Burada 0’lar cihaz sayısı, 1’ler ağ sayısını çıkartmayı sağlar.
>
> ![Router'ın her bacağı ayrı bir ağdır](gorseller/ag-kisimlari.svg)

```text
IP     192.168.10.25     11000000.10101000.00001010.00011001
Maske  255.255.255.0     11111111.11111111.11111111.00000000
AND    192.168.10.0      11000000.10101000.00001010.00000000
```

> Burada AND’leme işlemi yaptık ve IP ‘ler ile Subnet Mask’leri and’lediğimizde 1 x 0 ile neyi çarparsan 0 olacağı için subnet maskesinin 0 olduğu kısımlarda network adresinin aynı okteti 0 olur. Network adresi 0’ların olduğu kısımdır ve aynı ağda olup olmadığınızı bu belirler. Örneğin; ilk örnekte 192.168.1….. ile başlayan ip’lerle ben aynı ağdayım.
>
> | IP | Maske | Ağ adresi |
> | --- | --- | --- |
> | 192.168.1.10 | 255.255.255.0 | 192.168.1.0 |
> | 172.16.1.21 | 255.255.0.0 | 172.16.0.0 |
> | 192.168.5.85 | 255.255.255.0 | 192.168.5.0 |
> | 10.0.5.85 | 255.0.0.0 | 10.0.0.0 |
> | 192.168.16.65 | 255.255.255.192 | 192.168.16.64 |

![Aynı switch, farklı ağ: haberleşemezler](gorseller/ayni-switch-farkli-ag.svg)

> AYNI AĞDA DEĞİLLER, HABERLEŞEMEZLER.

<!-- -->

> PEKİ BUNLAR HABERLEŞEBİLİR Mİ? AYNI AĞDA DEĞİLLER AMA ROUTER ONLARIN HABERLEŞMESİNİ SAĞLAR.
>
> ![Farklı ağları router konuşturur](gorseller/router-iki-ag.svg)

<!-- -->

> 192.168.1.0/24 → Burada 24 tane 1 olduğunu anlıyoruz. Yani 1,2 ve 3. octetlerimizin aynı olmasını bekliyoruz. Bakıyoruz sonu 0 ve network adresi olduğunu anlıyoruz.
>
> 192.168.100.170/24 →  ilk 3 octet sabit kalmalı ve sonu 0 olmalı. Bakıyoruz ve bunun bir cihaza ait olduğunu anlıyoruz.
>
> 99.16.7.0/16 → Burada 16 tane 1 var demiş. 99.16.0.0 network adresidir ama bu gördüğümüz herhangi bir cihazın adresidir. (host adres)
>
> 192.168.2.255/24 → İlk 3 octet aynı olacak. 192.168.2.0 network adresidir. Sonu 255 çıkmış yani son kullanılabilir gözüken broadcast adresidir.
>
> 192.168.3.5/24 → Son octet dolu yani bunu bir cihaza vermiş. Host adresidir.
>
> 172.31.8.16/25 → Baştan ilk 3 tane 1’in var. 24 ilk üç octetti. Yani son octetten bir tane 1 çalmış En başındaki 1 olduğundan yani 2 üzeri 7 = 128 dersek maskenin son okteti 128 olur, yani 255.255.255.128’dir. Network adresi de 172.31.8.0 olur. Yani bu host adresidir.
>
> ```text
> 172.31.8.16      ...0001 0000
> 255.255.255.128  ...1000 0000
> AND              ...0000 0000   -> 172.31.8.0/25
> ```
>
> | Adres | Host bitleri | Tür |
> | --- | --- | --- |
> | 192.168.1.0/24 | hepsi 0 | Ağ adresi |
> | 192.168.2.255/24 | hepsi 1 | Broadcast |
> | 192.168.3.5/24 | karışık | Host |
> | 192.168.100.170/24 | karışık | Host |
> | 99.16.7.0/16 | karışık | Host |
> | 172.31.8.16/25 | karışık | Host |

<!-- -->

> **BROADCAST**
>
> Router’ın G0/0 kolunda 400 tane kullanıcı olsa ben bunları yönetmekte zorlanırım ama ben bunları daha küçük parçalara bölsem yani 400 cihazı 200-200 diye bölsem (belki kullanım gereği böyle olabilir), daha küçük broadcast domainleri elde ederim ve bunlara subnet derim. Bunlara subnet mask derim. net-subnet alt küme gibi düşünelim. Bu 172.16.0.0/16 yazanı ikiye bölsek ve 200-200 kullanıcılı ayırsak daha iyi olmaz mı?
>
> Olur diyor ve bu kavram öyle ortaya çıkıyor.
>
> ![Büyük broadcast domain ikiye bölünür](gorseller/subnet-neden.svg)
>
> Subnetingi katlar için de yapabiliriz. Apartmanda 5 tane kat var ve bunun için bölmüş. Ya da departman bazlı bölmüş (yönetim , insan kaynakları, öğrenciler, muhasebe için ayırmış). Ya da cihazın tipleri için ayırabilir. (bütün bilgisayarlar, sunucular, printerlar için). Cihazları bunun için ayırabilirsiniz

<!-- -->

> **IPv4 ADDRESS CLASSES**
>
> | Sınıf | İlk oktet | Varsayılan maske | Ağ başına host |
> | --- | --- | --- | --- |
> | A | 0 – 127 | 255.0.0.0 (/8) | 16.777.214 |
> | B | 128 – 191 | 255.255.0.0 (/16) | 65.534 |
> | C | 192 – 223 | 255.255.255.0 (/24) | 254 |
> | D | 224 – 239 | Multicast | – |
> | E | 240 – 255 | Deneysel | – |
>
> PEKİ BUNLAR NEYE GÖRE BÖLÜNMÜŞ?
>
> ```text
> A   0xxxxxxx     0 – 127
> B   10xxxxxx   128 – 191
> C   110xxxxx   192 – 223
> D   1110xxxx   224 – 239
> E   1111xxxx   240 – 255
> ```
>
> TOPLAM E’YE KADAR 5 TANE CLASS’A BÖLÜNMÜŞ.

> CLASS A, bu havuzun yarısını almış.
>
> CLASS B, havuzun çeyreğini almış.
>
> CLASS D ve E, çok küçük bir parça zaten ve bunları kullanmıyoruz. CLASS D, multicaste ayrılmış. CLASS E de experimental dediğimiz deneysel şeylere ayrılmış.
>
> ![IPv4 adres havuzunun sınıflara dağılımı](gorseller/adres-siniflari.svg)

<!-- -->

> CLASS A, B ve C bölgelerinden iç ağda kullanılabilsin diye Private adresler ayırmışlar. Alttaki adreslerin üçü CLASS A,B ve C’den alınan adresler.
>
> | Blok | Aralık |
> | --- | --- |
> | 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
> | 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
> | 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

<!-- -->

> ![Özel adresler internette yönlendirilmez](gorseller/ozel-adres.svg)
>
> İç ağda bize şekildeki üç özel bloğu kullandırıyorlar. Evimizin içinde başka dışarı çıkarken başka. Buna NAT diyoruz. Çok adresin bir taneye dönüştüğünü bilmeliyiz burada.
>
> **NAT (Network Address Translation):** Özel IP adreslerini genel IP adresine çevirerek cihazların internete çıkmasını sağlayan bir ağ teknolojisidir.

<!-- -->

> **LOOPBACK ADRESLERİ**
>
> Loopback adresleri, bilgisayarımızdaki TCP/IP yazılımı çalışıyor mu diye anlamamızı sağlar.
>
> Link-Local Adresler de özel olarak ayrılmışlar. Neden ayırmışlar?
>
> Ortamda bir sunucu vardı ve IP dağıtıyordu, biz elle yazmıyorduk. Hatta haftalık kiralayacaktı, revize edecekti. Böyle bir sunucumuz olabiliyordu, biz sadece ona ilgili havuzu tanımlıyorduk. Ama diyelim ki biz sunucuya erişemiyoruz ve cihazlar da otomatik olarak bir cihazdan al diye yapılandırılmış. O zaman APIPA’ya düştü deriz biz. Bunu nereden anlarız? 169.254 ile başlıyorsa.
>
> | Tür | Blok | Ne işe yarar? |
> | --- | --- | --- |
> | Loopback | 127.0.0.0/8 | Cihazın kendi TCP/IP yazılımını test eder |
> | Link-local (APIPA) | 169.254.0.0/16 | DHCP’ye ulaşılamayınca otomatik atanır |

<!-- -->

> ⚠️ IPv6’da NAT yok. IPv4’te var.
>
> Bir host üç yere paket gönderebilir: kendisine, aynı ağdaki bir hosta ya da uzak bir hosta. Hangisi olduğuna kendi maskesiyle karar verir.
>
> ![Hedef benim ağımda mı?](gorseller/host-karari.svg)

<!-- -->

> **DEFAULT GATEWAY**
>
> Default Gateway bizim için routerdır. Farklı ağlara girebilmemiz için ihtiyacımız vardır. Her bir arayüzü farklı bir ağdır. Broadcast domaindir.
>
> ![Her bacak kendi ağının varsayılan ağ geçididir](gorseller/varsayilan-ag-gecidi.svg)

## AĞ ERİŞİM KATMANINDAKİ PROTOKOL → ARP (Address Resolution Protocol)

ARP, MAC adresini bulmaya yarıyor. Nereden? IP adresinden.

**ARP ile karşılaştığımız ilk an:** Bilgisayara elle IP adresi yazdığımızda.

Cihaza statik olarak bir IP adresi yazmak istedik diyelim. Biz bunu yazarken hop diye ekrana bir uyarı düştü. Bu zaten kullanılmakta, alamazsın! dedi. Burada işletim sistemi arkada ARP çalıştırıyor. Almak istediğimiz IP sanki ortamda varmış gibi, kullanmak istediğimizi bize tahsis etmiş gibi davranıyor. O adresten o adrese bir paket çıkartıyor. Source da destination da bizim o almaya heves ettiğimiz o adres oluveriyor.

![Aynı ağdaki dört bilgisayar – 192.168.10.0/24](gorseller/arp-topoloji.svg)

```text
This address is already used in the network.
```

![Adres çakışması kontrolü: kendi adresini sorar](gorseller/arp-cakisma.svg)

Hedefe almak istediğimiz IP adresini yazdı. Kaynağa da sanki bu IP’yi bize vermiş gibi yazdı. Kaynak biziz. Destination MAC bilinmiyor. Herkese göndermesini sağlayacak. Kendinden kendine gibi bunu yolladı. Peki Destination MAC’i nasıl öğreneceğim? ARP sorgusu yapacağız.

**İkinci an:** Ping atarken, yani hedefin MAC adresini öğrenmemiz gerektiğinde.

Bir cihazın unicast konuşabilmesi için dört bilgi gerekir: kaynak MAC, hedef MAC, kaynak IP ve hedef IP. Öğrenilen MAC adresleri bir süre RAM’deki ARP tablosunda tutulur:

```text
C:\> arp -a
No ARP Entries Found
```

![ARP isteği ve cevabı](gorseller/arp-istek-cevap.svg)

Paketi yazmaya kalktığımızda da; sonu 12 ile biten adres bukete aitti. Onun ben MAC adresini öğrenmek istediğim için önce herkese gitsin ki, o kimse bana cevap versin. O yüzden broadcast paketi çıkıyoruz. Dolayısıyla da bana cevap veren Buket oluyor. Bak o bana ait, ben sana MAC adresimi söyleyeyim diyor. Kaynağa kendini yazıyor, hedefe de beni yazıyor. İlk paketi ben çıkardığım için kaynakta ben yazıyorum. Hedefi biliyorum buketin Ip’sini ama MAC’ini bilmiyordum. Burada noldu kaynaktaki artık hedefteki buket, paketi aldı ya cevap veriyor. Diğer herkes o ben değilim diyerek paketi çöpe atacak. Aralarından sadece buket cevap verecek. Kaynağa kendini, hedefe beni yazacak. Source IP yine kendisi, hedef IP benim IP adresim. Ben bu paketi alarak source MAC’i okuyarak öğrendim diyerek Destination MAC adresini rahatlıkla yazabileceğim PC2’nin MAC adresini öğrendiğim için.

**Üçüncü an:** Cihaz APIPA adresi seçerken.

Hepimiz diyelim ki DHCP’den IP alıyorduk. DHCP bozuldu, alamadık ve APIPA’ya düştük. APIPA’ya düşerken de 169.254 ile başlayacak ya da işletim sistemi o an hepimize bir IP atayacak. Diyelim 200 tane cihazız o ağ içerisinde. Pişti olma ihtimalimiz yine var.

O yüzden bunun önüne geçmek için işletim sistemimiz verilmek istenen IP adresini sorguluyor.

```text
Kaynak MAC: PC0          Hedef MAC: FF-FF-FF-FF-FF-FF
Kaynak IP:  169.254.209.4   Hedef IP:  169.254.209.4
-> "Bu adresi kullanan var mı?"
```

## FİZİKSEL VE MANTIKSAL ADRES

Bir bilgisayarın ağ kaynaklarına ulaşması için iki adresi olmalıdır: MAC adresi (fiziksel) ve IP adresi (mantıksal).

![Topoloji türleri](gorseller/topoloji-turleri.svg)

**MAC adresi:** Ağ kartına üretici tarafından verilir, 48 bittir (6 x 8). Kartın üzerindeki etikette yazar.

İlk 24 bit (OUI) IEEE tarafından üreticiye verilir, kalan 24 biti üretici belirler.

Windows’ta `ipconfig /all` ile görülür. [macvendors.com](https://macvendors.com) sitesine yapıştırılınca üretici firma öğrenilebilir.

**IP adresi:** Cihazın bulunduğu ağa göre değişir. IPv4 32 bittir, bu da yaklaşık 4,3 milyar adres demektir.

## İKİLİK – ONLUK ÇEVRİM

| 2⁷ | 2⁶ | 2⁵ | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Hepsi 1 ise: 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255

| İkilik | Onluk |
| --- | --- |
| 10010000 | 144 |
| 00111001 | 57 |
| 10001110 | 142 |
| 01100110 | 102 |
| 00110111 | 55 |
| 11100101 | 229 |
| 01010101 | 85 |
| 01100111 | 103 |
| 01001000 | 72 |
| 10111100 | 188 |

## CIDR (Classless Inter-Domain Routing)

`/24` gibi yazılan sayı, maskenin ilk kaç bitinin 1 olduğunu söyler. Bu kısım ağı, kalan 0’lar hostu gösterir.

```text
192.168.1.15/24
11000000.10101000.00000001.00001111
11111111.11111111.11111111.00000000
-----------------------------------  AND
11000000.10101000.00000001.00000000  -> 192.168.1.0
```

```text
172.16.15.15/16
10101100.00010000.00001111.00001111
11111111.11111111.00000000.00000000
-----------------------------------  AND
10101100.00010000.00000000.00000000  -> 172.16.0.0
```

| CIDR | Host IP | Ağ adresi |
| --- | --- | --- |
| /8 | 10.0.0.3 | 10.0.0.0 |
| /16 | 172.16.36.18 | 172.16.0.0 |
| /24 | 192.168.10.100 | 192.168.10.0 |
| /25 | 192.168.15.3 | 192.168.15.0 |

**Aynı ağdalar mı?**

| 1. cihaz | 2. cihaz | 1. ağ | 2. ağ | Sonuç |
| --- | --- | --- | --- | --- |
| 192.168.15.3/25 | 192.168.15.15/25 | 192.168.15.0 | 192.168.15.0 | Aynı ağ |
| 192.168.15.1/30 | 192.168.15.14/30 | 192.168.15.0 | 192.168.15.12 | Farklı ağ |
| 192.168.15.1/27 | 192.168.15.35/27 | 192.168.15.0 | 192.168.15.32 | Farklı ağ |

> Network adresi bir cihaza verilmez.
>
> Bizler 2 tane adresi vermeyiz: Network adresi,  broadcast adresi (kim genel yayın yapma ihtiyacı duyarsa o kullanmalıdır)
>
> Host bit sayısı: 32 bitten /sayı yazan sayıyı çıkartarak buluyoruz.
>
> | CIDR | Maske | Host biti | Kullanılabilir adres |
> | --- | --- | --- | --- |
> | /8 | 255.0.0.0 | 24 | 2^24 − 2 = 16.777.214 |
> | /16 | 255.255.0.0 | 16 | 2^16 − 2 = 65.534 |
> | /24 | 255.255.255.0 | 8 | 2^8 − 2 = 254 |
> | /25 | 255.255.255.128 | 7 | 2^7 − 2 = 126 |
> | /26 | 255.255.255.192 | 6 | 2^6 − 2 = 62 |
> | /27 | 255.255.255.224 | 5 | 2^5 − 2 = 30 |
> | /28 | 255.255.255.240 | 4 | 2^4 − 2 = 14 |
> | /29 | 255.255.255.248 | 3 | 2^3 − 2 = 6 |
> | /30 | 255.255.255.252 | 2 | 2^2 − 2 = 2 |

**Private ve public IP:** Yerel ağda özel adresler kullanılır, internete çıkarken NAT bunları genel adrese çevirir.

```text
C:\> ping 127.0.0.1
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
```

**APIPA (Automatic Private IP Addressing):** Cihaz DHCP’den adres alamazsa kendine 169.254.x.y (maske 255.255.0.0) verir. Aynı duruma düşen diğer cihazlarla konuşabilir ama bu adresler yönlendirilmez.

## NAT

![NAT: içeride aynı, dışarıda farklı adres](gorseller/nat.svg)

Örneğin, en üstteki benim evim, altındaki Emir’in evi, onun altındaki de Ayşe’nin evi olsun. Bizim router’ımız 192.168.1.1 ile bakıyor. Belki hepimiz iç yapıda aynı IP’leri kullanıyoruz. Ama dışarı çıkarken benim para verip satın aldığım en üstteki, Emir’inki onun altındaki,Ayşe’ninki onun altındaki. ISP bize bunları satmış. Ama ben Emir’in evinde gittiğimde belki orada 30 cihaz var ama hepimiz tek ISP’ye para ödediğimiz için onu kullanıp çıkıyoruz. Bu işleme NAT denir.

## FLSM

FLSM (Fixed Length Subnet Mask), bir ağı **eşit büyüklükte** parçalara bölmektir.

192.168.1.0/24 ağında `.0` ağ adresi, `.255` broadcast adresidir. Aradaki 254 adres cihazlara verilebilir.

**Örnek 1:** 192.168.1.0/24 ağını 3 departmana bölelim.

**Adım 1 – CIDR’ı hesapla:** 2ⁿ ≥ 3 olmalı, yani n = 2 bit ödünç alırız. 24 + 2 = /26.

![3 alt ağ için 2 bit ödünç alınır](gorseller/flsm-26.svg)

Her alt ağda 2⁶ − 2 = 62 host olur. 2² = 4 alt ağ çıkar, biri yedek kalır.

**Adım 2 – Alt ağları yaz:**

![192.168.1.0/24 dört eşit parçaya bölünür](gorseller/flsm-bolme.svg)

**Örnek 2:** 192.168.100.0/24 ağını 6 alt ağa bölelim. 2ⁿ ≥ 6 için n = 3, yani /27. 2³ = 8 alt ağ ve her birinde 2⁵ − 2 = 30 host.

![6 alt ağ için 3 bit ödünç alınır](gorseller/flsm-27.svg)

![192.168.100.0/24 sekiz eşit parçaya bölünür](gorseller/flsm-bolme-27.svg)

| Ağ | Kullanılabilir aralık | Broadcast |
| --- | --- | --- |
| 192.168.100.0 | .1 – .30 | 192.168.100.31 |
| 192.168.100.32 | .33 – .62 | 192.168.100.63 |
| 192.168.100.64 | .65 – .94 | 192.168.100.95 |
| 192.168.100.96 | .97 – .126 | 192.168.100.127 |
| 192.168.100.128 | .129 – .158 | 192.168.100.159 |
| 192.168.100.160 | .161 – .190 | 192.168.100.191 |
| 192.168.100.192 | .193 – .222 | 192.168.100.223 |
| 192.168.100.224 | .225 – .254 | 192.168.100.255 |

**Örnek 3:** 10.0.0.0/8 ağını 3 alt ağa bölelim. n = 2, yani /10. Her birinde 2²² − 2 = 4.194.302 host.

![10.0.0.0/8 için 2 bit ödünç](gorseller/flsm-10.svg)

| Ağ | Kullanılabilir aralık | Broadcast |
| --- | --- | --- |
| 10.0.0.0 | 10.0.0.1 – 10.63.255.254 | 10.63.255.255 |
| 10.64.0.0 | 10.64.0.1 – 10.127.255.254 | 10.127.255.255 |
| 10.128.0.0 | 10.128.0.1 – 10.191.255.254 | 10.191.255.255 |
| 10.192.0.0 | 10.192.0.1 – 10.255.255.254 | 10.255.255.255 |

## VLSM

VLSM (Variable Length Subnet Mask), her alt ağa **ihtiyacı kadar** adres vermektir. Modern ağlarda adres israf etmediği için tercih edilir.

![VLSM senaryosu: 192.168.1.0/24](gorseller/vlsm-topoloji.svg)

**Kural:** En çok adres isteyenden başla. 2ⁿ − 2 ≥ ihtiyaç olacak en küçük n’i bul, maske /(32 − n) olur.

| Bölüm | İhtiyaç | n | Ağ | Maske | Kullanılabilir aralık |
| --- | --- | --- | --- | --- | --- |
| Pazarlama & Satış | 40 | 6 | 192.168.1.0/26 | 255.255.255.192 | .1 – .62 |
| Muhasebe | 30 | 5 | 192.168.1.64/27 | 255.255.255.224 | .65 – .94 |
| İK | 20 | 5 | 192.168.1.96/27 | 255.255.255.224 | .97 – .126 |
| Teknik Destek | 10 | 4 | 192.168.1.128/28 | 255.255.255.240 | .129 – .142 |
| R1 – R2 | 2 | 2 | 192.168.1.144/30 | 255.255.255.252 | .145 – .146 |
| R2 – R3 | 2 | 2 | 192.168.1.148/30 | 255.255.255.252 | .149 – .150 |
| R1 – R3 | 2 | 2 | 192.168.1.152/30 | 255.255.255.252 | .153 – .154 |
| R3 – R4 | 2 | 2 | 192.168.1.156/30 | 255.255.255.252 | .157 – .158 |

![VLSM: herkese ihtiyacı kadar](gorseller/vlsm-bolme.svg)

> Örneğin LAN 2 için;
>
> 55’e en yakın sayı 2 üzeri 6’dan 64. 32-6 = 26
>
> 192.168.4.0/26 LAN 2’ye tahsis edilmeli
>
> 64-2(network ve broadcast adresleri) = 62 cihaz
>
> ![Alıştırma: 192.168.4.0/24](gorseller/vlsm-alistirma.svg)
>
> | Ağ | İhtiyaç | Çözüm |
> | --- | --- | --- |
> | LAN 2 | 55 | 192.168.4.0/26 |
> | LAN 1 | 25 | 192.168.4.64/27 |
> | LAN 3 | 12 | 192.168.4.96/28 |
> | A bağlantısı | 2 | 192.168.4.112/30 |
> | B bağlantısı | 2 | 192.168.4.116/30 |
> | C bağlantısı | 2 | 192.168.4.120/30 |

**/24 için hızlı tablo**

| Alt ağ sayısı | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Toplam adres | 256 | 128 | 64 | 32 | 16 | 8 | 4 |
| Maske | /24 | /25 | /26 | /27 | /28 | /29 | /30 |

## IPv6

IPv4 adresleri tükendiği için geliştirildi. 128 bittir, yani yaklaşık 340 undesilyon (3,4 x 10³⁸) adres sunar. İnternete bağlanan cihaz sayısı arttıkça (telefonlar, arabalar, sensörler) ihtiyaç da büyüyor.

![IPv6 adresi: 128 bit, 8 hextet](gorseller/ipv6-yapisi.svg)

Her hextet 16 bittir ve dört onaltılık rakamla yazılır.

**Kısaltma kuralı 1:** Hextetin başındaki sıfırlar yazılmaz. Sondakiler silinmez.

| Tam | Kısa |
| --- | --- |
| 00ab | ab |
| 0a00 | a00 |
| 0000 | 0 |

**Kısaltma kuralı 2:** Yan yana gelen sıfır hextetleri `::` ile gösterilir. Bir adreste yalnızca **bir kez** kullanılabilir.

```text
2001:0db8:0000:1111:0000:0000:0000:0200   tam
2001:db8:0:1111:0:0:0:200                 1. kural
2001:db8:0:1111::200                      2. kural
2001:db8::1111::200                       YANLIŞ, iki tane ::
```

Kaç tane 0 olduğunu anlamak için sayarak 8 tane hextet olmasına dikkat ediyoruz. Diyelim 7 tane hextet var, o zaman 1 tane 0 olduğunu anlıyoruz.

| Adres türü | Başlangıcı | Nerede kullanılır? |
| --- | --- | --- |
| Global unicast | 2000::/3 (örneklerde 2001:db8::) | İnternette |
| Link-local | fe80::/10 | Yalnızca yerel bağlantıda |

Bir bilgisayarda genellikle ikisi birden bulunur.

IPv6’da maske yazılmaz, ön ek uzunluğu kullanılır. Yerel ağlarda yaygın değer /64’tür.

| Konu | IPv4 | IPv6 |
| --- | --- | --- |
| Adres uzunluğu | 32 bit | 128 bit |
| Adres çözümleme | ARP | Neighbor Discovery |
| Başlık sağlaması | Var | Yok |
| Yapılandırma | Elle ya da DHCP | Elle, SLAAC ya da DHCPv6 |
| Broadcast | Var | Yok, multicast kullanılır |

![IPv6 başlığı (40 byte)](gorseller/ipv6-baslik.svg)

IPv4’teki başlık uzunluğu, kimlik, bayrak, parça konumu ve sağlama alanları kaldırıldı. TTL’in yerini hop limit, protokol alanının yerini sonraki başlık aldı.

Bir bilgisayarın hem IPv4 hem IPv6 adresi olabilir. Genellikle önce IPv6 denenir, olmazsa IPv4’e geçilir.

## TRANSPORT LAYER (TAŞIMA KATMANI)

Farklı cihazlardaki uygulamaların birbiriyle konuşmasını sağlar. Veriyi parçalara böler, karşıda birleştirir ve hangi parçanın hangi uygulamaya ait olduğunu port numarasıyla takip eder.

![Hangi uygulama hangi taşıma protokolünü kullanır?](gorseller/tasima-protokolleri.svg)

| Özellik | TCP | UDP |
| --- | --- | --- |
| Bağlantı | Önce oturum kurar | Kurmaz |
| Güvenilirlik | Onay alır, kaybolanı yeniden yollar | Onay yok |
| Sıralama | Sıraya dizer | Geldiği gibi verir |
| Akış kontrolü | Var | Yok |
| Başlık | 20 byte | 8 byte |
| Kullanım | Web, e-posta, dosya | Ses, canlı yayın, DNS |

![TCP başlığı (20 byte)](gorseller/tcp-baslik.svg)

| Alan | Görevi |
| --- | --- |
| Sıra numarası | Parçaları doğru sıraya dizmek |
| Onay numarası | Sırada beklenen byte’ı bildirmek |
| Bayraklar | SYN, ACK, FIN, RST gibi durumları göstermek |
| Pencere | Bir seferde kaç byte alınabileceğini söylemek |
| Sağlama | Bozulmayı fark etmek |

![UDP başlığı (8 byte)](gorseller/udp-baslik.svg)

UDP, az gecikmenin önemli olduğu işlerde (VoIP, canlı video) ve kısa soru-cevaplarda (DNS, DHCP) tercih edilir.

**Soket:** IP adresi + port numarası. Örneğin `192.168.1.5:49152`. Bir bağlantıyı iki uçtaki soket çifti tanımlar.

| Grup | Aralık | Kullanım |
| --- | --- | --- |
| Bilinen (well-known) | 0 – 1023 | Yaygın sunucu hizmetleri |
| Kayıtlı (registered) | 1024 – 49151 | Belirli uygulamalar |
| Dinamik / özel | 49152 – 65535 | İstemcinin geçici portları |

| Port | Protokol | Uygulama |
| --- | --- | --- |
| 20, 21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | UDP, TCP | DNS |
| 67, 68 | UDP | DHCP |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 161 | UDP | SNMP |
| 443 | TCP | HTTPS |

`netstat` komutu açık bağlantıları gösterir. Tanımadığın bir bağlantı güvenlik sorunu işareti olabilir.

```text
C:\> netstat
Proto  Local Address         Foreign Address      State
TCP    192.168.1.124:49158   203.0.113.10:https   ESTABLISHED
TCP    192.168.1.124:49161   203.0.113.20:http    ESTABLISHED
```

![Sunucu istemcileri port numarasıyla ayırt eder](gorseller/port-kullanimi.svg)

![TCP üçlü el sıkışma](gorseller/tcp-uclu-el-sikisma.svg)

![TCP oturumunun kapatılması](gorseller/tcp-sonlandirma.svg)

Üçlü el sıkışma üç şeyi doğrular: karşı cihaz ağda mı, istenen portta bir servis çalışıyor mu ve oturum açmaya hazır mı?

## Topoloji Diyagramları

Üç terimi karıştırmamak gerekir:

- **NIC (ağ arayüz kartı):** Cihazı ağa fiziksel olarak bağlayan kart
- **Port:** Kablonun takıldığı yer
- **Arayüz:** Router üzerinde ayrı bir ağa açılan port. Günlük kullanımda ikisi birbirinin yerine söylenir.

**Fiziksel topoloji** cihazların nerede durduğunu ve kabloların nereden geçtiğini gösterir.

![Fiziksel topoloji: cihaz nerede duruyor?](gorseller/fiziksel-topoloji.svg)

**Mantıksal topoloji** hangi cihazın hangi porta bağlı olduğunu ve adresleri gösterir.

![Mantıksal topoloji: portlar ve adresler](gorseller/mantiksal-topoloji.svg)

## Yaygın Ağ Türleri

![Küçükten büyüğe ağlar](gorseller/ag-buyuklukleri.svg)

- **Ev ağı:** Birkaç cihazı birbirine ve internete bağlar.
- **SOHO:** Küçük ofis ya da ev ofis. Çalışanın şirket kaynaklarına uzaktan ulaşmasını sağlar.
- **Orta ve büyük ağlar:** Okul ve şirketlerdeki gibi, birçok noktaya yayılmış yüzlerce hosttan oluşur.
- **İnternet:** Bütün bu ağları birleştiren ağların ağı.

## LAN ve WAN

![LAN ve WAN](gorseller/lan-wan.svg)

| | LAN | WAN |
| --- | --- | --- |
| Alan | Ev, okul, bina, kampüs | Şehirler, ülkeler, kıtalar arası |
| Yöneten | Tek kişi ya da kurum | Servis sağlayıcılar |
| Hız | Genellikle yüksek | Genellikle LAN’dan düşük |
| Teknoloji | Ethernet, Wi-Fi | Fiber, DSL, kablo, kiralık hat |

Ağları sayarken router’ların bacaklarına bakıyoruz:

![4 LAN + 4 WAN = 8 ağ](gorseller/dort-lan-dort-wan.svg)

### İnternet Kimin?

Biz TTNET’ten, Superonline’dan hizmet alıyoruz, onlar da bir üst katmandan alıyor. Katmanlar Tier 1, Tier 2, Tier 3 diye geçer.

![İnternet servis sağlayıcı katmanları](gorseller/isp-katmanlari.svg)

Burayı futbol ligleri gibi düşünelim. Aynı ligdekiler birbirine para ödemez, ama üst lige çıkmak isteyen bedelini öder.

## İntranet ve Extranet

![İntranet, extranet, internet](gorseller/intranet-extranet.svg)

- **İntranet:** Yalnızca kurumun kendi çalışanlarına açık ağ.
- **Extranet:** Kurumun dışarıdan belirli kişilere açtığı bölüm. Örneğin tedarikçinin stok ekranı ya da bir hastanenin doktorlara açtığı randevu sistemi.

## İnternet Bağlantı Türleri

**Ev ve küçük ofis**

![Ev ve küçük ofis bağlantıları](gorseller/ev-internet.svg)

| Tür | Artısı | Eksisi |
| --- | --- | --- |
| Kablo | Yüksek hız, hep açık | TV altyapısı gerekir |
| DSL | Telefon hattından çalışır, hep açık | ADSL’de yükleme indirmeden yavaştır |
| Hücresel | Çekim olan her yerde | Hız baz istasyonuna bağlıdır |
| Uydu | Kablo gitmeyen yerlere ulaşır | Çanağın uyduyu açıkça görmesi gerekir |
| Çevirmeli telefon | Ucuz | Çok yavaş |

**İşletmeler**

![İşletme bağlantıları](gorseller/isletme-internet.svg)

- **Kiralık hat:** Yalnızca o kuruma ayrılmış, aylık ya da yıllık kiralanan devre.
- **Metro Ethernet:** Ethernet’in şehir ölçeğine taşınmış hâli.
- **İşletme DSL (SDSL):** İndirme ve yükleme hızı eşittir.
- **Uydu:** Kablolu seçenek yoksa kullanılır.

## Birleşik Ağlar

Eskiden bir okulda telefon, bilgisayar ve televizyon için ayrı ayrı kablo çekilirdi ve bu ağlar birbiriyle konuşamazdı. Bugün hepsi aynı altyapıdan ve aynı kurallarla taşınıyor.

![Ayrı ağlardan birleşik ağa](gorseller/birlesen-ag.svg)

## Packet Tracer

1. [netacad.com](https://www.netacad.com) hesabına giriş yap.
2. Kaynaklar (Resources) bölümünden Packet Tracer indirme sayfasını aç.
3. İşletim sistemine uygun sürümü indirip kur.

**Open Samples** hazır örnek ağları açar. **Exit and Logout** programı kapatırken oturumu da kapatır.

## Etkinlik: Topolojiyi Oku

![Etkinlik topolojisi](gorseller/etkinlik-topoloji.svg)

**1. Kaç uç cihaz var? (bulut hariç)**

| Ev ofis | Merkez | Şube |
| --- | --- | --- |
| Masaüstü | Sunucu | Sunucu |
| Laptop | PC1 | Lazer yazıcı |
| Tablet | PC2 | IP telefon 0 |
| Yazıcı | PC3 | IP telefon 1 |
| | PC4 | Satış PC |
| | | Muhasebe PC |
| | | Akıllı telefon |
| | | Misafir laptop |

Toplam: 4 + 5 + 8 = **17**

**2. Kaç aracı cihaz var?**

| Ev ofis | Merkez | Şube |
| --- | --- | --- |
| Kablosuz router | R2 | R4 |
| Modem | S1, S2, S3 | S4 |
| | D1, D2 (çok katmanlı) | Access point |

Toplam: 2 + 6 + 3 = **11**

**3. Uç cihazların kaçı masaüstü bilgisayar değil?** Ev ofiste 3, merkezde 1, şubede 6. Toplam: **10**

**4. Kaç farklı medya kullanılmış?** Çizgi türlerine bakınca üç: yerel ağ kablosu, kablosuz ve WAN bağlantısı.

## Ağ Mimarisinin Dört Hedefi

### Hata Toleransı

Bir parça bozulduğunda ağın çalışmaya devam etmesidir. Bunun yolu yedekliliktir, yani hedefe birden fazla yol bulunması. Veri paketlere bölündüğü için her paket o an açık olan yoldan gidebilir.

![Hata toleransı: bir yol koparsa diğeri çalışır](gorseller/hata-toleransi.svg)

### Ölçeklenebilirlik

Mevcut kullanıcılar yavaşlamadan yeni kullanıcı ve ağ eklenebilmesidir. Herkes aynı standartlara uyduğu için yeni parça kolayca yerine oturur.

![Ölçeklenebilirlik: yeni ağ kolayca eklenir](gorseller/olceklenebilirlik.svg)

### Hizmet Kalitesi (QoS)

Hattın taşıyabileceğinden fazla veri gelince tıkanıklık olur ve paketler sırada bekler. QoS, bu sırada kimin önce geçeceğini belirler. Web sayfası yarım saniye geç açılsa fark etmeyiz ama telefon görüşmesi kesilirse hemen anlarız, o yüzden ses öne alınır.

![QoS: ses paketleri önce geçer](gorseller/qos.svg)

### Güvenlik

![Yetkisiz erişim engellenir](gorseller/ag-guvenligi.svg)

- **Gizlilik (Confidentiality):** Veriyi yalnızca yetkili kişi okuyabilir.
- **Bütünlük (Integrity):** Veri yolda değiştirilmemiştir.
- **Erişilebilirlik (Availability):** Yetkili kişi ihtiyaç duyduğunda veriye ulaşır.

## Bulut Bilişim

Dosyaları ve uygulamaları kendi bilgisayarımız yerine internetteki sunucularda tutmak ve kullanmaktır. Arkasında veri merkezleri vardır. Veri merkezi kurmak pahalı olduğu için küçük kuruluşlar bu gücü kiralar. Sağlayıcılar da veriyi birden fazla merkezde tutar, biri arızalanırsa diğeri devreye girer.

| Tür | Kimin için? | Not |
| --- | --- | --- |
| Genel (public) | Herkes | Ücretsiz ya da kullandıkça öde |
| Özel (private) | Tek kurum | Kurması ve bakımı pahalı, denetimi yüksek |
| Hibrit (hybrid) | Karma | Özel ve genel bulut birlikte çalışır |
| Topluluk (community) | Benzer ihtiyacı olan kurumlar | Örneğin aynı mevzuata uyan sağlık kuruluşları |

## Evde Alternatif Bağlantılar

**Güç hattı ağı (powerline):** Veriyi evdeki elektrik kablolarından geçirir. Wi-Fi’ın çekmediği odada iki adaptörle bağlantı kurulur. Gerçek ağ kablosunun yerini tutmaz ama iyi bir yedektir.

![Güç hattı ağı: veri elektrik hattından geçer](gorseller/guc-hatti.svg)

**WISP (kablosuz internet servis sağlayıcı):** DSL ya da kablonun gitmediği kırsal yerlerde, yüksek bir noktadaki antenden evin çatısındaki alıcıya internet verir. Evin içindeki kurulum diğerleriyle aynıdır.

**Kablosuz geniş bant:** Telefonların kullandığı hücresel ağı ev interneti olarak kullanır.

![Kablosuz geniş bant](gorseller/kablosuz-genisbant.svg)

## Güvenlik Tehditleri ve Çözümleri

![Tehdit hem dışarıdan hem içeriden gelir](gorseller/tehditler.svg)

| Tehdit | Ne yapar? |
| --- | --- |
| Virüs, solucan, Truva atı | Cihazda zararlı kod çalıştırır |
| Casus ve reklam yazılımı | Kullanıcı hakkında gizlice bilgi toplar |
| Sıfırıncı gün saldırısı | Henüz yaması olmayan açığı kullanır |
| Hizmet reddi (DoS) | Sistemi meşgul edip yavaşlatır ya da çökertir |
| Veri hırsızlığı | Ağdan özel bilgileri ele geçirir |
| Kimlik hırsızlığı | Giriş bilgilerini çalıp başkası gibi davranır |

**Ev ve küçük ofiste** antivirüs ve temel bir güvenlik duvarı ile başlanır. **Şirketlerde** bunlara şunlar eklenir:

- **Özel güvenlik duvarı:** Yoğun trafiği ayrıntılı süzer.
- **ACL (erişim denetim listesi):** IP adresine ve uygulamaya göre izin verir ya da engeller.
- **IPS (saldırı önleme sistemi):** Şüpheli trafiği tanır ve durdurur.
- **VPN:** Uzaktan çalışana şifreli bağlantı sağlar.

## İşletim Sistemi ve Cisco IOS

![Kabuk, çekirdek, donanım](gorseller/isletim-sistemi.svg)

- **Kabuk:** Kullanıcının komut verdiği yüz (CLI ya da GUI)
- **Çekirdek:** Yazılımla donanım arasındaki aracı
- **Donanım:** Cihazın elle tutulan kısmı

| | CLI (komut satırı) | GUI (grafik arayüz) |
| --- | --- | --- |
| Kullanım | Komut yazılır | Tıklanır |
| Öğrenmesi | Komutları bilmek gerekir | Kolaydır |
| Kaynak tüketimi | Az | Çok |
| Ağ cihazlarında | Asıl yöntem | Her özelliği sunmayabilir |

```text
[analist@pc ~]$ ls
Belgeler  Indirilenler  notlar.txt
```

Cisco router ve switch’lerin işletim sistemine **IOS** denir. Cihaza göre sürümü değişir, IOS XE, IOS XR ve NX-OS gibi türevleri vardır. Ev modemlerindeki yazılıma ise genellikle *firmware* denir ve tarayıcıdan ayarlanır. Yeni özellik gerekiyorsa cihazın IOS sürümü yükseltilebilir.

## Cihaza Erişim Yöntemleri

Yeni bir switch kutudan çıktığı gibi çalışır, yine de güvenliği için yapılandırılmalıdır.

| Yöntem | Ağ gerekir mi? | Güvenli mi? | Ne zaman? |
| --- | --- | --- | --- |
| Konsol | Hayır, özel kabloyla | Fiziksel erişim ister | İlk kurulum ve arıza |
| SSH | Evet | Evet, şifreli | Uzaktan yönetimde ilk tercih |
| Telnet | Evet | Hayır, parola açık gider | Yalnızca laboratuvarda |
| AUX | Telefon hattı ve modem | Eski yöntem | Uzaktan yedek erişim (eski cihazlar) |

Bağlanmak için PuTTY, Tera Term ya da SecureCRT gibi bir terminal programı kullanılır. SSH için bağlantı türü SSH, port 22 seçilir. Konsol için Serial seçilir, hız genellikle 9600’dür.

## IOS Modları

| Mod | İstem | Ne yapılır? | Nasıl girilir? |
| --- | --- | --- | --- |
| Kullanıcı EXEC | `Switch>` | Sınırlı izleme | Bağlanınca |
| Ayrıcalıklı EXEC | `Switch#` | Tüm izleme ve yönetim komutları | `enable` |
| Global yapılandırma | `Switch(config)#` | Cihazın tamamını etkileyen ayarlar | `configure terminal` |
| Line | `Switch(config-line)#` | Konsol, SSH, Telnet, AUX erişimi | `line console 0` |
| Interface | `Switch(config-if)#` | Port ya da arayüz ayarı | `interface ...` |

`exit` bir üst moda, `end` ya da Ctrl+Z doğrudan ayrıcalıklı moda döndürür. Bir alt moddan diğerine de geçilebilir:

```text
Switch(config)# line console 0
Switch(config-line)# interface FastEthernet 0/1
Switch(config-if)# end
Switch#
```

## IOS Komut Yapısı ve Kısayollar

![IOS komutunun parçaları](gorseller/komut-yapisi.svg)

Anahtar kelime işletim sisteminde tanımlıdır, argüman ise bizim verdiğimiz değerdir. Belgelerde `[x]` isteğe bağlı, `{x}` zorunlu, `{x | y}` ikisinden biri demektir.

| Tuş | İşlevi |
| --- | --- |
| Tab | Komutu tamamlar |
| ? | Yardım gösterir |
| Yukarı ok / Ctrl+P | Önceki komutu getirir |
| Ctrl+A / Ctrl+E | Satır başına / sonuna gider |
| Ctrl+W | Soldaki kelimeyi siler |
| Ctrl+U | Satırın başına kadar siler |
| Ctrl+Z | Ayrıcalıklı moda döner |
| Ctrl+C | Yapılandırmadan ya da kurulumdan çıkar |
| Ctrl+Shift+6 | Süren işlemi keser (ping, traceroute, DNS) |

Ekranda `--More--` görünürse Enter bir satır, boşluk bir sayfa ilerletir, başka bir tuş çıkar.

## Cihaza İsim Verme

Bütün switch’lerin adı “Switch” kalırsa uzaktan bağlandığımızda hangisinde olduğumuzu anlayamayız. O yüzden ilk iş isim vermektir. İsim harfle başlamalı, harf ya da rakamla bitmeli, boşluk içermemeli ve 64 karakterden kısa olmalıdır. Konumu anlatan bir düzen işi kolaylaştırır:

![Konuma göre isimlendirme](gorseller/kat-switchleri.svg)

```text
Switch# configure terminal
Switch(config)# hostname Sw-Kat-1
Sw-Kat-1(config)#
```

`no hostname` varsayılan ada döndürür.

## Parolaları Yapılandırma

> ⚠️ Aşağıdaki parolalar yalnızca örnektir, gerçek cihazda güçlü ve farklı parolalar kullan.

**Konsol girişi**

```text
Sw-Kat-1(config)# line console 0
Sw-Kat-1(config-line)# password ornek123
Sw-Kat-1(config-line)# login
Sw-Kat-1(config-line)# end
```

**Ayrıcalıklı mod**

```text
Sw-Kat-1(config)# enable secret ornek456
```

**Uzaktan erişim (VTY)**

```text
Sw-Kat-1(config)# line vty 0 15
Sw-Kat-1(config-line)# password ornek789
Sw-Kat-1(config-line)# login
Sw-Kat-1(config-line)# end
```

Switch’lerde genellikle 0’dan 15’e kadar 16 VTY hattı bulunur, yani aynı anda en fazla 16 kişi uzaktan bağlanabilir. İstersek hatları ayırıp farklı ayarlar verebiliriz, bu da yönetimi kolaylaştırır.

**Parolaları gizleme**

```text
Sw-Kat-1(config)# service password-encryption
```

Bu komut yapılandırma dosyasındaki açık parolaları gizler. Zayıf bir yöntemdir ve ağdan geçen parolayı korumaz, amaç ekrana bakan birinin parolayı okuyamamasıdır.

**Uyarı mesajı**

```text
Sw-Kat-1(config)# banner motd #Yalnizca yetkili erisim#
```

Mesaj, seçtiğimiz işaretle başlar ve aynı işaretle biter. Girişin yetkililere açık olduğunu yazmak hukuki açıdan da işe yarayabilir.

## Yapılandırmayı Kaydetme ve Geri Alma

| Dosya | Nerede? | Güç kesilince |
| --- | --- | --- |
| running-config | RAM | Silinir |
| startup-config | NVRAM | Kalır |

| Amaç | Komut |
| --- | --- |
| Çalışan ayarı gör | `show running-config` |
| Kayıtlı ayarı gör | `show startup-config` |
| Kaydet | `copy running-config startup-config` |
| Kaydedilmemiş değişiklikten vazgeç | `reload`, kaydetme sorusuna `no` |
| Fabrika ayarına dön | `erase startup-config`, ardından `reload` |

`reload` sırasında cihaz kısa süre devre dışı kalır, ağ kesintisi olabileceğini unutma.

**Metin dosyasına yedek alma**

1. PuTTY’de **Session > Logging** bölümünü aç, **All session output** seç ve dosya adı ver.
2. Cihazda `show running-config` çalıştır.
3. Bitince günlüğü **None** yap.
4. Geri yüklerken dosyadaki fazlalıkları temizle, global yapılandırma moduna girip metni yapıştır.

## Uç Cihazda ve Switch’te IP Ayarı

Ağdaki her uç cihazın (bilgisayar, yazıcı, telefon, kamera) bir IP adresi olmalıdır. Örnek bir ayar:

| Alan | IPv4 | IPv6 |
| --- | --- | --- |
| Adres | 192.168.1.10 | 2001:db8:acad:10::10 |
| Maske / ön ek | 255.255.255.0 | /64 |
| Varsayılan ağ geçidi | 192.168.1.1 | fe80::1 |

**Windows’ta elle ayar:** Denetim Masası > Ağ ve Paylaşım Merkezi > Bağdaştırıcı ayarlarını değiştirin. Bağdaştırıcıya sağ tıkla, Özellikler’den **Internet Protocol Version 4 (TCP/IPv4)** seç ve değerleri yaz.

**Otomatik ayar (DHCP):** Aynı pencerede adresi ve DNS’i otomatik al seçenekleri işaretlenir. Yüzlerce cihazda hem zaman kazandırır hem de aynı adresin iki kez verilmesini önler. IPv6’da bu iş için SLAAC ve DHCPv6 vardır.

**Doğrulama:**

```text
C:\> ipconfig
   IPv4 Address. . . . . : 192.168.1.10
   Subnet Mask . . . . . : 255.255.255.0
   Default Gateway . . . : 192.168.1.1
```

**Switch’e IP vermek:** 2. katman switch çalışmak için IP adresine ihtiyaç duymaz. Uzaktan yönetebilmek için sanal bir arayüze (SVI) adres verilir. Varsayılan SVI, VLAN 1’dir.

```text
Sw-Kat-1(config)# interface vlan 1
Sw-Kat-1(config-if)# ip address 192.168.1.20 255.255.255.0
Sw-Kat-1(config-if)# no shutdown
Sw-Kat-1(config-if)# exit
Sw-Kat-1(config)# ip default-gateway 192.168.1.1
```

`show ip interface brief` arayüzlerin durumunu, `ping` ise karşı tarafa ulaşıp ulaşmadığımızı gösterir.

## İletişimin Temeli

Her iletişimde üç şey vardır: gönderen, alıcı ve aradaki kanal. İki kişi konuşmadan önce ortak bir dilde anlaşmalıdır, cümle bozuksa mesaj yanlış anlaşılır. Bilgisayarlarda bu anlaşmanın adı **protokoldür**. Protokol; mesajın nasıl kodlanacağını, biçimini, boyutunu, zamanlamasını ve kime teslim edileceğini belirler.

---

**Buket Akdemir** · [github.com/Buketmy](https://github.com/Buketmy)

Bu rehber kişisel çalışma notlarından oluşur. Cisco, IOS, Packet Tracer ve CCNA, Cisco Systems’in ticari markalarıdır. Bu çalışmanın Cisco ile resmî bir bağlantısı yoktur.
