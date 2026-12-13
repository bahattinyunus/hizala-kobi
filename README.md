
# hizala-kobi 🎯

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-sharp)](http://makeapullrequest.com)

**hizala-kobi**, Türkiye'deki Küçük ve Orta Büyüklükteki İşletmelerin (KOBİ), mühendislerin ve yazılım geliştiricilerin; uluslararası standartlar, kalite yönetim sistemleri, teknik belgeler ve endüstriyel akreditasyon süreçleri arasında kaybolmasını engellemek amacıyla geliştirilen **açık kaynaklı bir süreç hizalama ve denetim kılavuzudur.**

Şirketlerin operasyonel süreçlerini küresel standartlara (ISO, CE, SPICE vb.) uygun hale getirmelerini kolaylaştıracak modüler kontrol listeleri (checklists) ve adım adım yol haritaları sunar.

---

## 📌 Neden Hizalamak?

Bir işletmenin can suyunu alıp büyüme evresine geçmesi için en kritik eşik **standartlaşmadır**. Standartlaşma ise süreçlerin rastgele değil, uluslararası kabul görmüş normlara göre "hizalanması" ile mümkündür. 

Ancak ISO, CE veya yazılım yetkinlik belgelerinin (SPICE) resmi dokümanları ve başvuru süreçleri, KOBİ'ler için çoğunlukla ağır bir bürokratik jargon barındırır. Bu repo; karmaşık standart maddelerini, bir mühendisin veya sistem mimarının anlayabileceği netlikte **"Uygulanabilir Kontrol Listelerine"** dönüştürür.

---

## 🗺️ Standartlar & Belgelendirme Haritası

Proje, endüstriyel ve yazılımsal standartları ana iş kollarına göre kategorize eder:

### 🏭 1. Genel Yönetim & Kalite Sistemleri
* **ISO 9001 (Kalite Yönetim Sistemi):** Sektör bağımsız, müşteri memnuniyeti ve süreç odaklı yaşam döngüsü yönetimi.
* **ISO 14001 (Çevre Yönetim Sistemi):** Atık yönetimi, geri dönüşüm ve minimum çevresel etki.
* **ISO 45001 / OHSAS 18001 (İş Sağlığı ve Güvenliği):** İş kazalarını önleme, meslek hastalıkları takibi ve risk analizi.

### 💻 2. Bilgi Teknolojileri & Yazılım Yetkinlikleri
* **ISO 27001 (Bilgi Güvenliği Yönetim Sistemi):** Bilginin gizliliği, bütünlüğü ve erişilebilirliği (CIA Triad) denetimi.
* **ISO/IEC 15504 (SPICE):** Yazılım süreç iyileştirme, yetenek belirleme ve müşteri gereksinimleri yönetim modeli.
* **ISO/IEC 15288 & 12207:** Sistem ve yazılım yaşam döngüsü süreçleri, konfigürasyon yönetimi.
* **ISO 9241-151:** Web kullanıcı arayüzleri (Web UI) ergonomisi ve kullanılabilirlik kriterleri.

### 📦 3. Ürün Uygunluk & Sektörel Belgeler
* **CE İşaretlemesi:** AB ve Türkiye pazarında serbest dolaşım, ürün doğrulama ve tip inceleme modülleri.
* **Helal Uygunluk Belgesi:** SMIIC standartlarına göre gıda/hizmet zincirinde 1 yıl geçerli sertifikasyon süreçleri.
* **ISO 22000 (Gıda Güvenliği):** Hammaddeden son ürüne kadar kritik kontrol noktaları (HACCP) yönetimi.
* **ISO 28000 (Tedarik Zinciri Güvenliği) & ISO 22301 (İş Sürekliliği):** Kesinti anlarında operasyonları sürdürebilme kapasitesi.

---

## 🛠️ Repo Yapısı (Architecture)

Repodaki klasör mimarisi, bir firmanın sıfırdan başlayıp denetime hazır hale gelmesini sağlayacak şekilde tasarlanmıştır:

```text
hizala-kobi/
├── standards/                 # Standartların özetleri ve temel gereksinimleri
│   ├── iso-9001/
│   ├── iso-27001/
│   └── spice-15504/
├── checklists/                # Denetime hazırlık için interaktif kontrol listeleri (.md)
│   ├── gap-analysis.md        # Boşluk Analizi Şablonu
│   └── internal-audit.md      # İç Tetkik Soru Listeleri
├── templates/                 # Süreç formları, risk matrisleri ve döküman taslakları
│   └── risk-assessment-matrix.xlsx
├── LICENSE
└── README.md

```

---

## 🤝 Katkıda Bulunun (Contribute)

Bu proje **Build in Public** felsefesiyle yaşayan bir dokümantasyondur. Uluslararası standartlar revize edildikçe veya yeni regülasyonlar geldikçe kılavuzların güncellenmesi gerekir.

1. Bu depoyu çatallayın (Fork).
2. İlgili standart klasöründe bir dal açın (`git checkout -b iso-27001-guncelleme`).
3. Eksik maddeleri veya kontrol listelerini ekleyin (`[ ]` biçiminde).
4. Değişikliklerinizi taahhüt edin (`git commit -m 'ISO 27001:2022 yeni kontrolleri eklendi'`).
5. Bir Çekme İsteği (Pull Request) oluşturun.

---

## 📄 Lisans

Bu proje **MIT Lisansı** altında lisanslanmıştır. Detaylar için [LICENSE](https://www.google.com/search?q=LICENSE) dosyasına göz atabilirsiniz.

---

> 💡 *Yasal Uyarı: Bu repo bağımsız bir açık kaynak girişimidir. Resmi belgelendirme süreçlerinde Türk Standartları Enstitüsü (TSE), TÜRKAK akredite kuruluşları ve resmi ISO kılavuzları yasal bağlayıcılığa sahiptir.*

```

ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>hizala-kobi 🎯 — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/hizala-kobi#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/hizala-kobi#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
