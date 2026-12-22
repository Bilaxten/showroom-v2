# Showroom v2: Türkçe özet

Showroom, makine üreticileri için tarayıcıda çalışan bir 3B ürün sayfasıdır. Ziyaretçi makineyi döndürür, parçalarına ayırır, içine bakar ve teklif ister. Arayüz Türkçe ve İngilizcedir. Depoda iki makine var: bir turbofan motor ve bir pompa grubu. İkisi de koddan üretiliyor. Turbofan, hakai315'in CC BY 4.0 lisanslı "Roll Royce Trent XWB Engine" modelinin oranlarına bakılarak bizim yeniden kurduğumuz modeldir; kaynak sayfada belirtilir.

**Canlı demo: https://bilaxten.art/showroomv2/** · [Satış sayfası](https://bilaxten.art/showroomv2/overview/) · 30 saniyelik tanıtım filmi: [İngilizce](https://drive.google.com/open?id=1ToFwAI_dCTy6hhuM2d-mkUxCWBhOTqXo) · [Türkçe](https://drive.google.com/open?id=1pMol7VSvk2VgxAcTumMrz8-hicwUHDOm) · [Ana belge (İngilizce)](README.md)

## Ne yapar

- Üretici bir 3B model (GLB) ve bir `product.json` dosyası verir. Sayfa, tur, parça kartları, yapılandırıcı ve dil seçimi bu veriden gelir; yeni bir ürün için kod yazmak gerekmez.
- Ziyaretçi makineyi döndürür, yakınlaştırır, parçalarına ayırır, X-ray ve kesit görünümüyle içine bakar. Turbofanda hava akışını, pompada su akışını izler.
- Makineyi stüdyoda ya da kendi ortamında görür: motor için hangar, pompa için fabrika.
- Grafik gücü zayıf telefonlarda sayfa daha hafif bir görüntü kullanır. Her ziyaret küçük bir modelle başlar; tam model hazır olunca, ayrı bir yükleme ekranı olmadan onun yerine geçer.
- Pompa grubunu yapılandırır (motor, taban, boya) ve seçtiği kurulum için teklif ister. Teklif isteği üreticinin kendi e-posta adresine ya da formuna gider; arka uç yoktur.
- Görünümü bağlantı, QR kod veya PNG olarak paylaşır, desteklenen telefonlarda makineyi AR ile açar. Sayfa üreticinin kendi sitesine gömülebilir.

## Nasıl yapıldı

Proje Claude Code ile yapıldı. Ürün ve tasarım kararlarını bir kişi verdi; geliştirmeyi Claude Code yaptı. Bir ana oturum işi paketlere böldü, her paket için yazılı bir görev verdi ve sonuçları inceledi. Paketler ayrı git çalışma ağaçlarında ve dallarında, aynı anda geliştirildi. Her pakette bir geliştirici ajan çalıştı; testler paket tamamen bitince bir kez, tam tur ise her turda bir kez koşuldu. Ajan oturumlarının kayıtları yayımlanmıyor; anlatım betiklere, commit mesajlarına ve `docs/` altındaki notlara dayanıyor. Ayrıntı: [README.md](README.md#how-it-was-built).

## Teslimden önce neler denetlendi

- Ürün dosyasında eksik Türkçe metin ya da olmayan bir düğüm, malzeme veya kaynak varsa derleme durur.
- İlk ziyaretin JavaScript'i 250 kB gzip sınırını aşarsa derleme durur.
- Testler Chromium'da koşar. Firefox ve WebKit turları ile gerçek bir Android telefon ve gerçek bir iPad denemeleri daha önceki sürümlerde yapıldı.
- Kırpılmış etiket ve bölünmüş kelime denetimi iki dilde ve dört ekran genişliğinde yapılır.
- Hız tablolarının hangi sürümde ölçüldüğü yazılıdır; kötüleşen satırlar da yayımlanır. Yavaş ağ ölçümleri son sürümde tekrarlanmadı.

Komutlar, sayılar, tarihler ve hangi denetimin hangi sürümde koşulduğu [docs/EVIDENCE.md](docs/EVIDENCE.md) dosyasında. İlk ziyarette ilk 3B görüntü iPad Air 4'te 0,9, Samsung A32'de 2,3 saniyede geliyor (10 açılışın ortancası). Bilinen eksikler: gerçek bir zemine AR yerleştirmesi doğrulanmadı, gerçek cihazlarda son sürümün yalnız açılış süresi ölçüldü, dokunma denemeleri daha önceki bir sürümde yapıldı, yavaş ağ ölçümleri daha önceki bir sürümde, taklit edilmiş ağ profilleriyle tek bir masaüstü bilgisayarda alındı, 3B modeller genel modellerdir. Tam liste: [docs/ENGINEERING.md](docs/ENGINEERING.md#5-known-limits).
