# NamazKaza Gizlilik Politikası

**Son güncelleme:** 4 Aralık 2026  
**Geliştirici:** Saye Labs  
**İletişim:** sayelabs001@gmail.com

NamazKaza; kaza namazı takibi, zikirmatik, namaz vakitleri, kıble, kaza bahçesi, hedefler, defter ve dinî içerikler sunan bir Android uygulamasıdır. Bu politika, uygulamanın hangi verileri kullandığını, nerede sakladığını ve hangi durumlarda internete bağlandığını açıklar.

## 1. Özet

- Hesap oluşturmanız gerekmez. Ad, e-posta veya telefon numarası istenmez.
- Uygulamaya girdiğiniz kayıtlar yalnızca cihazınızda saklanır. Saye Labs'ın kullanıcı verisi tuttuğu bir sunucu yoktur.
- Namaz vakitlerini almak için seçtiğiniz şehir adı Aladhan namaz vakti servisine gönderilir.
- Güncelleme olup olmadığını öğrenmek için Google Play'in uygulama içi güncelleme hizmeti kullanılır.
- Reklam, analitik, çökme raporlama veya takip SDK'sı yoktur.
- Konum izni istenmez, GPS kullanılmaz.

## 2. Cihazınızda saklanan veriler

Kullandığınız özelliklere göre uygulama şunları cihazınızda saklar:

- **Kaza takibi:** Kaza borcu hesabı, tarih tercihleri, kılınan kaza ve vakit kayıtları.
- **Zikirmatik:** Zikir listeleri, sayaçlar ve zikir takvimi.
- **Hedefler:** Eklediğiniz hedefler ve tamamlanma durumları.
- **Defterim:** Yazdığınız notlar.
- **Kaza bahçesi:** Bahçe ilerlemesi ve ağaçlara verdiğiniz isimler.
- **Namaz vakitleri:** Seçtiğiniz şehir ve indirilen vakitlerin önbelleği.
- **Tercihler:** Tema, renk paleti, bildirim ayarları ve günün sözü seçimi.
- **Söz kartı:** Kart hazırlanırken geçici olarak oluşturulan görseller.

Android'in yedekleme özelliği açıksa uygulama verilerinin bir kısmı Google hesabınıza yedeklenebilir. Bu yedekleme Android ve Google tarafından yönetilir; Saye Labs bu yedeklere erişemez.

## 3. İnternet bağlantısı ve üçüncü taraf hizmetler

### Namaz vakitleri (Aladhan)

Vakitleri almak için şu bilgiler [Aladhan API](https://aladhan.com/prayer-times-api)'sine HTTPS üzerinden gönderilir:

- seçtiğiniz şehir adı,
- tarih,
- ülke (Türkiye),
- hesaplama yöntemi (Diyanet İşleri Başkanlığı).

Bu isteğe GPS koordinatı ya da kaza, zikir, hedef, defter veya bahçe verisi eklenmez. Gelen vakitler cihazda önbelleğe alınır; aynı şehir ve tarih için tekrar istek yapılmaz. Aladhan isteği yanıtlamak için IP adresi gibi bağlantı bilgilerini kendi süreçlerinde işleyebilir.

### Güncelleme kontrolü (Google Play)

Uygulama yaklaşık 24 saatte bir, Google Play'in [uygulama içi güncelleme](https://developer.android.com/guide/playcore/in-app-updates) hizmetiyle yeni sürüm olup olmadığına bakar. Bu sırada Google Play; cihaz bilgisi, uygulama sürümü ve yüklü modüller gibi teknik bilgileri güncellemenin olup olmadığını ve boyutunu belirlemek için işler. Google bu verileri şifreli aktarır, üçüncü taraflarla paylaşmaz ve belirli bir süre sonunda siler. Ayrıntılar için [Google Gizlilik Politikası](https://policies.google.com/privacy)'na bakabilirsiniz. Güncelleme bildirimleri uygulama ayarlarından kapatılabilir.

### Diğer özellikler

Kıble, rehber, hedefler, defter, kaza takibi, zikirmatik ve kaza bahçesi internete veri göndermez. Kıble yönü cihazın pusula sensörüyle bulunur; GPS kullanılmaz.

## 4. İzinler ve bildirimler

- **Bildirim:** Günün sözü ve güncelleme bildirimleri için. İzni vermeyebilir veya sonradan kapatabilirsiniz.
- **Cihaz açılışında çalışma:** Telefon yeniden başlatıldığında zamanlanmış bildirimleri yeniden kurmak için.
- **İnternet:** Yalnızca namaz vakti isteği ve güncelleme kontrolü için.
- **Titreşim:** Zikirmatik ve dokunma geri bildirimi için.

Günün sözü bildirimleri açıksa her gün 14.30 ve 18.30'da cihazda zamanlanır. İçerik uygulamanın içinden gelir; bunun için sunucuya veri gönderilmez.

Uygulama konum, kamera, mikrofon, kişiler veya depolama izni istemez.

## 5. Paylaşım ve galeriye kaydetme

Bir sözü ya da söz kartını paylaştığınızda metin veya görsel, Android'in paylaşım ekranından seçtiğiniz uygulamaya aktarılır. O uygulamanın veriyi nasıl kullandığı kendi gizlilik politikasına bağlıdır.

Galeriye kaydettiğiniz kartlar cihazınızın galerisine eklenir. Uygulamayı sıfırlamak veya kaldırmak bu görselleri silmez; galeriden ayrıca silebilirsiniz.

## 6. Verileri silme

**Ayarlar → Tüm verileri sıfırla** ekranından silmek istediğiniz veri gruplarını seçebilirsiniz. Kaza verileri silinirse bahçe ilerlemesi ve ağaç isimleri de sıfırlanır. Uygulamayı kaldırmak da cihazdaki tüm uygulama verilerini siler.

Hiçbir veri sunucuya gönderilmediği için Saye Labs tarafında silinecek bir hesap veya kayıt yoktur.

## 7. Çocuklar

Uygulama 13 yaşın altındaki çocuklara yönelik değildir. Saye Labs çocuklardan bilerek kişisel veri toplamaz.

## 8. Bilgilendirme

Namaz vakitleri, kıble yönü ve dinî içerikler bilgi amaçlıdır. Vakitler yerel resmî takvimden birkaç dakika farklı olabilir. Uygulama dinî hüküm vermez; özel durumlarda yetkili bir din görevlisine danışmanızı öneririz.

## 9. Değişiklikler ve iletişim

Bu politika güncellenebilir; güncel metin bu sayfada yayımlanır. Sorularınız için: **sayelabs001@gmail.com**
