---
title: Gizlilik Politikası
seoTitle: Gizlilik Politikası — hangi veriler işleniyor
description: Money Agenda hangi verileri işler, nerede saklar, kiminle paylaşır. Kayıtlarınız varsayılan olarak yalnızca telefonunuzda tutulur.
lang: tr
path: /gizlilik/
route: privacy
lead: Money Agenda (com.moneyagenda.app) kişisel finans ve yükümlülük takibi için tasarlanmış bir Android ve iPhone uygulamasıdır. Bu politika, uygulamanın hangi verileri işlediğini açıklar.
updated: "Son güncelleme: 30 Aralık 2026"
---

> **Özet:** Kayıtlarınız varsayılan olarak yalnızca telefonunuzda tutulur. Bulut yedeği
> için giriş yapmazsanız cihazınızdan hiçbir finansal veri çıkmaz. Ücretsiz sürümde reklam
> gösterilir; reklam ağı finansal kayıtlarınızı görmez.

## Toplanan veriler

**Giriş yapılmazsa:** Hiçbir veri toplanmaz. Tüm kayıtlar telefonunuzdaki yerel
veritabanında kalır.

**Google ile ya da iPhone'da Apple ile giriş yapılırsa** (isteğe bağlı), bulut yedeği için
şunlar işlenir:

- **Hesap bilgisi:** giriş yaptığınız hesabın adı ve e-posta adresi ile uygulamanın verdiği
  kullanıcı kimliği (uid). Apple ile girişte e-postanızı gizlemeyi seçerseniz bize yalnızca
  Apple'ın ürettiği yönlendirme adresi gelir.
- **Uygulama içi kayıtlarınız:** işlemler, hesaplar, kartlar, taksitler, krediler,
  abonelikler, bütçeler ve kategoriler

## Verinin nerede tutulduğu

Bulut yedeği Google Firebase (Firestore) üzerinde saklanır. Veriler Google Cloud'un
Avrupa bölgesinde barındırılır. Erişim, yalnızca kendi hesabınıza ait kayıtlarla
sınırlıdır; güvenlik kuralları başka bir kullanıcının verisine erişimi engeller.

## Paylaşım ve kullanım amacı

- **Finansal verileriniz satılmaz ve reklam amacıyla kullanılmaz.** Tutarlar, kart
  adları, kişi adları, kategoriler ve bütçeler reklam ağına ya da başka bir üçüncü tarafa
  hiçbir koşulda gönderilmez.
- **Uygulamada davranış analitiği yok.** Hangi ekranı ne kadar kullandığınız, neye
  dokunduğunuz, uygulamayı ne sıklıkla açtığınız ölçülmüyor. Yalnızca çökme raporlama
  var; aşağıda ayrıca açıklanıyor. (Bu web sitesi için durum en altta anlatılıyor.)
- Bulut yedeği verileri yalnızca size ait yedeğin saklanması ve cihazlarınız arasında
  eşitlenmesi için işlenir.

## Reklamlar

Uygulamanın ücretsiz sürümünde ekranın alt kısmında bir reklam şeridi gösterilir.
Reklamlar Google AdMob tarafından sunulur ve AdMob bu iş için şu verileri işleyebilir:

- Reklam kimliği (Android'de Advertising ID, iPhone'da izin verirseniz IDFA) ve yaklaşık konum
  (IP adresinden ülke/şehir düzeyinde)
- Cihaz ve uygulama bilgisi: cihaz modeli, işletim sistemi sürümü, uygulama sürümü
- Reklam etkileşimi: reklamın gösterilip gösterilmediği, tıklanıp tıklanmadığı
- Reklam bileşeninin kendi performans ve hata bilgisi

Bu verileri Google kendi sorumluluğunda işler. **Uygulama içindeki hiçbir finansal
kaydınız AdMob'a gönderilmez** — reklam şeridi uygulamanın içeriğini görmez.

Avrupa Ekonomik Alanı ve Birleşik Krallık kullanıcılarına, reklam gösterilmeden önce bir
rıza ekranı sunulur; rıza verilmezse kişiselleştirilmiş reklam gösterilmez. Rıza
tercihinizi daha sonra uygulama üzerinden değiştirebilirsiniz.

iPhone'da ayrıca Apple'ın izleme izni penceresi çıkar. **İzin vermezseniz uygulama reklam
kimliğinize erişemez**; reklam şeridi yine görünür. Kararınızı iPhone'un **Ayarlar → Gizlilik ve
Güvenlik → İzleme** bölümünden değiştirebilirsiniz.

Reklamları tamamen kaldırmak isterseniz uygulama içinden **Money Agenda Pro** satın
alabilirsiniz (aylık, 6 aylık, yıllık abonelik veya tek seferlik ömür boyu paket). Pro'da
reklam isteği hiç yapılmaz. Satın alma işlemi Android'de Google Play, iPhone'da
App Store üzerinden yürütülür; ödeme bilgileriniz uygulamaya iletilmez, uygulama yalnızca hakkın olup olmadığını öğrenir.

## Çökme raporlama

Android uygulaması beklenmedik şekilde kapanırsa, hatayı bulup düzeltebilmek için **Firebase
Crashlytics** (Google) bir çökme raporu gönderir. Rapor şunları içerir:

- Hatanın kod içinde nerede oluştuğu (yığın izi) ve uygulama sürümü
- Cihaz modeli, Android sürümü, kullanılabilir bellek ve depolama
- Çökmenin zamanı ve uygulamanın o an ne kadar süredir açık olduğu
- Cihazınıza özel, kurulumla birlikte üretilen rastgele bir kurulum kimliği

**Finansal kayıtlarınız çökme raporuna girmez.** Tutarlar, kart adları, kişi adları,
kategoriler ve bütçeler rapora yazılmaz. Bunu kazara bozmamak için kodda otomatik bir
denetim çalışıyor: doğrulama ve hata mesajlarında tutar geçiyorsa derleme başarısız olur.

Uygulama Crashlytics'e **kendi kayıtlarını, hesap bilgilerinizi ya da hangi ekranları
gezdiğinizi göndermez** — yalnızca çökmenin kendisi gider. Çökme raporları yalnızca
mağazadan kurulan sürümden gönderilir.

iPhone uygulamasında Crashlytics yoktur.

## İzinler

- **Bildirimler:** ödeme günü hatırlatmaları için
- **Tam zamanlı alarm (Android):** hatırlatmanın doğru saatte çıkması için
- **Face ID (iPhone):** uygulama kilidini açmak için; yüz bilgisi Apple'da kalır, uygulamaya gelmez
- **İzleme (iPhone):** yalnızca reklam şeridi için, yukarıda anlatıldığı gibi
- **İnternet:** bulut yedeği, döviz kuru bilgisi ve ücretsiz sürümdeki reklam şeridi için

Uygulama SMS okuma izni istemez ve bankacılık uygulamalarınıza bağlanmaz.

## Saklama ve silme

Bulut yedeğiniz, siz silene kadar saklanır. Silme iki yolla yapılabilir:

- Uygulama içinde: **Ayarlar → Hesap ve bulut yedeği → Hesabımı sil**
- [Hesap silme sayfası](/hesap-silme/) üzerinden talep

Hesap silindiğinde buluttaki kayıtlarınız kaldırılır, Apple ile giriş yaptıysanız Apple'ın
verdiği yetki de iptal edilir; telefonunuzdaki yerel kayıtlarınız
durmaya devam eder.

## Çocukların gizliliği

Uygulama 13 yaş altındaki kullanıcılara yönelik değildir ve bilerek bu yaş grubundan veri
toplamaz.

## Bu web sitesi

Yukarıdakiler **uygulama** içindir. `moneyagenda.com.tr` sitesinde iki ölçüm aracı
kullanılıyor ve ikisi birbirinden farklı çalışıyor.

### Cloudflare Web Analytics — her zaman açık

- **Çerez koymaz** ve tarayıcınızda hiçbir şey saklamaz
- **Parmak izi çıkarmaz**, sizi siteler arasında takip etmez
- Toplanan şey sayfa adresi, yönlendiren adres, ülke, tarayıcı ve cihaz türü gibi
  toplulaştırılmış bilgidir — kişiyi tanımlamaz

### Google Analytics — yalnızca siz onay verirseniz

Siteyi nasıl kullandığınızı anlamak için **Google Analytics 4** kullanıyoruz. GA4
çerez kullanır, bu yüzden önceden onayınızı istiyoruz:

- Siteye ilk gelişinizde bir onay bandı çıkar. **Reddederseniz hiçbir çerez konmaz**
  ve GA4 veri toplamaz; site aynen çalışır.
- Kararınız tarayıcınızda saklanır, her ziyarette yeniden sorulmaz. Değiştirmek için
  tarayıcınızın bu siteye ait verilerini temizlemeniz yeterli.
- Kabul ederseniz ölçülenler: sayfa görüntülemeleri, sayfayı ne kadar aşağı
  kaydırdığınız, siteden dışarı çıkan bağlantılara (örneğin Google Play düğmesi)
  tıklamalarınız, dosya indirmeleri, site içi arama, yaklaşık konum (IP'den ülke/şehir),
  cihaz ve tarayıcı türü ve siteye nereden geldiğiniz.

Reklam çerezleri ve reklam kişiselleştirme **kapalıdır ve onay verseniz de açılmaz**;
bu sitede reklam yok.

**Sitedeki hesaplayıcılar tarayıcınızda çalışır.** Girdiğiniz tutarlar, oranlar ve
tarihler hiçbir sunucuya gönderilmez; ölçüm de bunları görmez.

Uygulama ile site arasında veri alışverişi yoktur: uygulamadaki kayıtlarınız siteye,
sitedeki ölçüm de uygulamaya geçmez.

## İletişim

Sorularınız için: [yzcdev@gmail.com](mailto:yzcdev@gmail.com)
