# Akademik İlan Takip Sistemi

Türkiye'deki devlet ve vakıf üniversitelerinin akademik kadro ilanlarını otomatik olarak toplayan, taranmış PDF ve görsel ilanları OCR ile metne çeviren, kadro satırlarına ayıran ve tezli yüksek lisans mezunu bir Elektrik-Elektronik Mühendisinin başvurabileceği Öğretim Görevlisi kadrolarını sınıflandıran bir belge işleme ve izleme sistemidir. Sistem bir VDS sunucusunda sürekli çalışmakta olup web paneli, Telegram botu ve iPhone'a kurulabilen uygulama (PWA) üzerinden kullanılmaktadır.

> Bu depo, sistemin tanıtımı amacıyla hazırlanmıştır. Kaynak kodu paylaşılmamaktadır.

---

## 1. Problem

Akademik kadro ilanları Resmî Gazete'de üniversite bazında ayrı PDF dosyaları olarak yayımlanmaktadır. Bu dosyaların önemli bir kısmı taranmış görüntüdür. Yardımcı kaynaklarda ise kadro tabloları çoğunlukla görsel olarak paylaşılmaktadır. Kadro şartları serbest metin hâlinde, kuruma göre değişen kalıplarla yazılmaktadır (lisans ve yüksek lisans alanları, doktora şartı, ALES/YDS şartı, tecrübe şartı). Bir yılda binlerce kadro satırı arasından ilgili birkaç kadronun elle bulunması pratik değildir.

## 2. Sistem Mimarisi

```mermaid
flowchart LR
    subgraph Kaynaklar
        RG[Resmî Gazete<br/>Rektörlük ilanları · PDF]
        MN[ilan.memurlar.net<br/>metin + görsel tablolar]
    end
    T[Zamanlayıcı<br/>systemd timer · günde 2] --> C
    RG & MN --> C[Toplama ve<br/>ham arşiv]
    C --> X[Metin çıkarma<br/>pdfplumber · PyMuPDF<br/>Tesseract OCR tur]
    X --> A[Ayrıştırma<br/>üniversite · ilan no<br/>son başvuru · kadro satırları]
    A --> D[Tekilleştirme]
    D --> S[Sınıflandırma<br/>unvan · alan · eleme · uyarı]
    S --> DB[(SQLite)]
    DB --> W[Web paneli<br/>FastAPI · PWA]
    DB --> B[Telegram botu<br/>bildirim + komutlar]
    DB --> P[Web Push<br/>son başvuru hatırlatmaları]
    C & X & A & S -.-> L[(Log + çalışma kayıtları<br/>sağlık izleme)]
    DB -.-> Y[(Gece yedeği<br/>yerel + Google Drive)]
```

## 3. İşleme Hattı

| Aşama | Açıklama |
|---|---|
| **Toplama** | Resmî Gazete ilan arşivinden "…Rektörlüğünden" PDF'leri ve memurlar.net akademik ilan kategorileri günde iki kez taranır. Ham dosyalar arşivlenir; böylece kural değişikliklerinde yeniden indirme yapılmadan tüm geçmiş tekrar işlenebilir. |
| **Metin çıkarma** | Metin içeren PDF'lerde pdfplumber ile metin ve tablo okunur. Taranmış sayfalar PyMuPDF ile görüntüye çevrilip Tesseract (Türkçe model) ile OCR'lanır. Karışık (metin + taranmış) belgeler sayfa bazında işlenir. OCR kullanılamadığında belge "elle kontrol" olarak işaretlenir ve OCR kullanılabilir hâle geldiğinde otomatik olarak yeniden işlenir. |
| **Ayrıştırma** | Üniversite, ilan numarası, son başvuru tarihi ve kadro satırları çıkarılır. Tablolu PDF'lerde başlık eşleme, OCR metninde satır penceresi yöntemi kullanılır. |
| **Tekilleştirme** | Aynı ilan farklı kaynaklardan gelebildiği için üniversite + yayın tarihi (±1 gün) + ilan numarası ile tekilleştirilir. |
| **Sınıflandırma** | Unvan, alan eşleşmesi, eleme ve uyarı kurallarıyla her kadro satırı `uygun`, `şartlı`, `belirsiz`, `uygun değil` ya da `bilgi` sınıfına atanır. Şart metni lisans ve yüksek lisans önermelerine bölünerek değerlendirilir. Örneğin EEM yalnızca yüksek lisans listesinde geçiyor ve lisans şartı başka bir alanı işaret ediyorsa kadro uygun sayılmaz. ALES, YDS, tecrübe ve yabancı dil gibi şartlar kadroyu elemez, uyarı etiketi olarak gösterilir. |
| **Bildirim** | Yalnızca yeni uygun/şartlı kadro bulunduğunda kısa Telegram mesajı ve Web Push bildirimi gönderilir. |

## 4. Doğrulama: 365 Günlük Geriye Dönük Test

Sınıflandırma kurallarının isabeti, Resmî Gazete'nin bir yıllık arşivi üzerinde sınanmıştır (26.11.2025 – 25.11.2026).

| Ölçüt | Değer |
|---|---|
| İşlenen rektörlük dokümanı | 2.039 (indirme hatası 0) |
| Metin çıkarma | 1.486 metinli PDF · 424 tamamen OCR · 129 karışık |
| Çıkarılan kadro satırı | ~18.300 (13.908 tablodan, 4.358 OCR metninden) |
| Öğretim Görevlisi satırlarının sınıfları | 34 uygun · 117 şartlı · 94 belirsiz · 1.315 uygun değil |

**Referans kontrolü:** Elle sayılmış bir üniversitenin 2026 ilanları ile sistem çıktısı karşılaştırılmıştır. 131 öğretim üyesi kadrosunun 126'sı doğru sınıflandırılmış, kalan 5'inde taranmış belgedeki unvan OCR ile okunamamıştır. 2 Öğretim Görevlisi kadrosunun ikisi de doğru tespit edilmiştir. Taranmış 6 sayfalık, 78 kadroluk bir ilan OCR ile 76 satıra ayrılmıştır.

**Hata analizi ve iyileştirme:** Yanlış pozitif ve kaçırılan kadrolar elle denetlenmiş, hatalar kalıplara ayrılmıştır (ör. "EEM yalnız yüksek lisans şartında geçiyor", "yalnız program adı eşleşiyor", "alan belirtmeyen lisans şartı"). Her kalıp için kural düzeltilmiş, denetimden çıkan gerçek vakalar regresyon testlerine eklenmiştir. Son denetim örnekleminde 12 kayıttan 11'i doğru pozitiftir. Kalan durum, kabul listesindeki yakın bölümlerden kaynaklanmakta olup uyarı etiketiyle gösterilmektedir.

Kurallar değiştiğinde tüm arşiv birkaç saniyede yeniden sınıflandırılabilmekte, ham PDF'ler ise ağ erişimi olmadan baştan işlenebilmektedir.

## 5. Kullanıcı Arayüzleri

**Web paneli (PWA):** Bana uygun · Belirsiz · EEM ilgili ama uygun değil · Kaydettiklerim · Başvurduklarım · Tüm kadrolar sekmeleri bulunmaktadır. Her kadro için kaydet / başvurdum / ilgisiz işaretleri ve not alanı vardır. Ayrıca metin içinde aranabilir ilan arşivi, aylık istatistikler ve sistem durumu sayfası yer almaktadır. Panel, iPhone'da ana ekrana eklenerek uygulama gibi kullanılabilmektedir.

**Telegram botu:** Long-polling ile çalıştığı için sunucuda dışarıya port açılmasına gerek yoktur. `/uygun`, `/yeni`, `/ara`, `/durum` komutları desteklenir. Yalnızca yetkili sohbetler komut kullanabilir; yetkisiz erişim istekleri yöneticiye bildirilir.

**Hatırlatmalar:** Son başvuru tarihine göre kadro durumuna bağlı kurallarla hatırlatma gönderilir (işaretlenmemiş uygun kadroya bir kez kritik uyarı, kaydedilmiş kadroya son günlerde günlük hatırlatma vb.). Her akşam günün kontrol özeti gönderilir. Gece saatlerindeki sistem uyarıları sabaha ertelenir.

## 6. İşletim ve Güvenilirlik

- **Zamanlama:** Toplama, web, bot, yedek ve akşam kontrolü ayrı systemd servisleri ve zamanlayıcıları olarak çalışır. Her servisin bellek sınırı ve otomatik yeniden başlatma ayarı vardır.
- **İzlenebilirlik:** Dönen dosya logu (90 gün) ve her çalışma için veritabanında `runs` kaydı (taranan/yeni/uygun ilan sayısı, hata) tutulur. Bir kaynak 24 saattir başarıyla taranamadıysa panelde kırmızı gösterilir ve uyarı gönderilir.
- **Yedekleme:** Her gece veritabanının tutarlı bir kopyası alınır, yerelde 30 gün ve Google Drive'da 90 gün saklanır. Yedek alınamazsa uyarı gönderilir.
- **Güvenlik:** Scrypt ile özetlenmiş şifreler, HttpOnly/Secure oturum çerezi, IP bazlı deneme kilidi, fail2ban entegrasyonu, Caddy ile otomatik HTTPS ve arama motorlarına kapalı yapı kullanılmaktadır. Gizli bilgiler `.env` dosyasında tutulur, depoya girmez.
- **Testler:** Sınıflandırma, işleme hattı, web, bot, hatırlatma ve push modülleri pytest ile test edilmektedir. Sınıflandırma testlerinin önemli bir kısmı gerçek ilan metinlerinden alınmış vakalardır.

## 7. Kullanılan Teknolojiler

| Alan | Teknoloji |
|---|---|
| Dil | Python |
| Belge işleme | pdfplumber, PyMuPDF, Tesseract OCR (Türkçe), BeautifulSoup/lxml |
| Web | FastAPI, Jinja2, uvicorn, PWA (manifest + service worker), Web Push |
| Veri | SQLite |
| Bildirim | Telegram Bot API (long-polling), pywebpush |
| Altyapı | Ubuntu VDS, systemd, Caddy, fail2ban, rclone (Google Drive yedeği) |
| Test | pytest |

## 8. Geliştirme Planı

- `belirsiz` sınıfında kalan kadroların bir LLM ile yapılandırılmış çıktı (uygunluk + tek cümle gerekçe) üretilerek ikinci aşamada değerlendirilmesi ve sonuçların geriye dönük test setiyle ölçülmesi
- Üniversite duyuru sayfalarının erken uyarı kaynağı olarak eklenmesi

---

**Geliştirici:** Deniz Can Aykurt · [LinkedIn](https://linkedin.com/in/denizcanaykurt) · denizcanaykurt@outlook.com
