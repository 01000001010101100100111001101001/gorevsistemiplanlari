# RİYASET - Kurumsal Yönetim Sistemi ve ERP Prototipi

Riyaset (kod adı: Nexus), işletmelerin operasyonel süreçlerini dijitalleştirmek, personel yönetimini optimize etmek ve iş akışlarını merkezi bir platform üzerinden kontrol etmek amacıyla tasarlanmış kapsamlı bir Kurumsal Kaynak Planlama (ERP) ve Yönetim Paneli prototipidir.

Bu sistem, kurumsal iş gereksinimlerinin yazılım mimarisine dönüştürülmesini simüle etmek ve operasyonel verimliliği artıracak çözümler üretmek amacıyla geliştirilmiştir.

## Temel Sistem Modülleri ve Özellikleri

* **Dinamik Yönetim Paneli (Dashboard):** İşletmenin genel durum özetini, aktif personel istatistiklerini, bekleyen iş yükünü ve finansal göstergeleri eşzamanlı olarak sunan merkezi izleme ekranı.
* **Kapsamlı Personel Yönetimi:** Organizasyon şemasındaki hiyerarşiye uygun (Yönetici, Amir, Personel, Müşteri) rol tabanlı yetkilendirme altyapısı, özlük dosyası yönetimi ve erişim kontrol mekanizmaları.
* **İş Akışı ve Talep Yönetimi:** Görevlerin oluşturulmasından tamamlanmasına kadar geçen sürecin ("Yeni", "İşlemde", "Onay Bekliyor", "Tamamlandı") uçtan uca izlenebilirliğini sağlayan operasyonel otomasyon.
* **Finans ve Bordro Entegrasyonu:** Personel hakedişlerinin hesaplanması, avans taleplerinin dijital ortamda işlenmesi ve finansal hareketlerin kayıt altına alınması.
* **Kurumsal Raporlama (PDF İşlemleri):** Sistem içerisindeki finansal dökümlerin, bordroların ve müşteri tekliflerinin dinamik olarak standart kurumsal evrak formatında (PDF) dışa aktarılması.
* **Denetim İzi ve Sistem Logları:** Sistem üzerinde gerçekleştirilen tüm veri modifikasyonlarının ve oturum hareketlerinin zaman damgalı olarak kayıt altına alındığı güvenlik modülü.
* **Modern Kullanıcı Arayüzü (UI/UX):** Tüm cihaz ekranlarıyla tam uyumlu (responsive) ve uzun süreli kullanımlar için göz yorgunluğunu minimize eden karanlık tema (Dark Theme) mimarisi.

## Teknik Altyapı ve Teknolojiler

Proje, modern web standartlarına uygun olarak hafif ve hızlı çalışacak şekilde inşa edilmiştir:

* **Arayüz Katmanı (Frontend):** HTML5, CSS3, Tailwind CSS (Utility-first framework)
* **Mantıksal Katman (Backend Simülasyonu):** Vanilla JavaScript (ES6+ standartları)
* **Veri Kalıcılığı (Persistence):** İstemci tabanlı Web Storage API (LocalStorage)
* **Dökümantasyon Araçları:** jsPDF & jsPDF-AutoTable
* **Vektörel Grafikler:** FontAwesome 6.4.0

## Kurulum ve Dağıtım Talimatları

Sistem, sunucu bağımsız (serverless) bir mimari ile çalışacak şekilde tasarlanmıştır. Harici bir web sunucusuna veya veritabanı kurulumuna ihtiyaç duymaz.

1. Proje dizinini yerel ortamınıza klonlayın veya indirin.
2. Dizin içerisinde bulunan `indeks.html` dosyasını güncel bir web tarayıcısı (Google Chrome, Microsoft Edge vb.) ile çalıştırın.
3. Sisteme ilk girişte, kaynak kod içerisindeki `defaultData` konfigürasyonunda tanımlı olan varsayılan yönetici kimlik bilgileri kullanılabilir.

## Veri Yönetimi ve Mimari Bildirim

Bu uygulama, veritabanı sunucusu simülasyonu olarak tarayıcıların yerleşik `LocalStorage` mimarisini kullanmaktadır. Bu tercih doğrultusunda:
* Sisteme girilen tüm veriler yalnızca kullanıcının kendi cihazında yerel olarak saklanmaktadır.
* Veriler kalıcılığını korur; ancak tarayıcı önbelleğinin, çerezlerin veya site verilerinin temizlenmesi durumunda sistem başlangıç durumuna (fabrika ayarlarına) dönecektir.
* Herhangi bir dış sunucu ile veri alışverişi yapılmamaktadır, bu durum uygulamanın kapalı devre sistemlerde güvenle çalışabilmesini sağlar.

## Akademik Bildirim

Bu proje, Bilişim Teknolojileri ve Yazılım Geliştirme alanı mesleki eğitim ve staj programı gereksinimleri doğrultusunda; bir işletmenin operasyonel yazılım ihtiyaçlarının analiz edilmesi, tasarlanması ve kodlanması süreçlerinin akademik bir çıktısı olarak hazırlanmıştır.
