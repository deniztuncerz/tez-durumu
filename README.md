<div align="center">
  <h1>🧠 Tez-Durumu: Otonom Sistemler ve Ajan Yönetimi Platformu</h1>
  <p><i>Akademik Araştırma ve Geliştirme Süreçlerinin Yapay Zeka Ajanları ile Orkestrasyonu</i></p>
  
  [![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg?style=flat-square)]()
  [![AI Integration](https://img.shields.io/badge/AI--Agentic%20Workflow-blue.svg?style=flat-square)]()
  [![Architecture](https://img.shields.io/badge/architecture-microservices%20--%20event%20driven-orange.svg?style=flat-square)]()
  [![License](https://img.shields.io/badge/license-Private-red.svg?style=flat-square)]()
</div>

<br/>

## 1. Yönetici Özeti (Executive Summary)

**Tez-Durumu**, karmaşık araştırma ve yazılım geliştirme süreçlerini otomatize etmek, ilerlemeyi anlık izlemek ve otonom sistemler aracılığıyla süreç verimliliğini maksimize etmek amacıyla tasarlanmış, ileri düzey bir ajan tabanlı (agentic) yönetim platformudur. Geleneksel proje yönetim araçlarının ötesine geçerek, belirli spesifikasyonlara göre atanmış yapay zeka ajanlarının entegre bir ekosistem içinde birbirleriyle haberleştiği, otonom kararlar alabildiği ve çıktı üretebildiği entegre bir mimari kurgulanmıştır.

Sistem, temel düzeyde tekrarlayan görevleri asgariye indirirken, bilişsel yük gerektiren analiz, raporlama ve mimari tasarım süreçlerinde insan seviyesine (human-in-the-loop) yakın destek sağlamaktadır. Bu proje, sadece bir otomasyon aracı değil, spesifik problemlere yönelik hızlıca çözüm üretebilen ölçeklenebilir ve esnek bir **Otonom Ajan Fabrikası** niteliği taşımaktadır.

---

## 2. Sektörel Değer ve Öne Çıkan Özellikler

Endüstriyel ölçekteki projelerde (Savunma, Telekomünikasyon, Enerji vb.) doğru kaynak tahsisi ve süreç optimizasyonu kritik öneme sahiptir. Bu sistem, kurumsal iş akışlarına esneklik katan şu mühendislik yetkinliklerini öne çıkarmaktadır:

- 🤖 **Dinamik Ajan Üretimi ve Orkestrasyonu:** İhtiyaca yönelik spesifik yeteneklerle (Skillset) donatılmış AI ajanlarının modüler bir şekilde oluşturulabilmesi ve yönetilebilmesi. Sistemin çekirdek yapısı, yeni fonksiyonların (ajan yeteneklerinin) sisteme "plug-and-play" mantığıyla dahil edilmesine olanak tanır.
- 🔄 **Otonom Sistemler ve Haberleşme:** Ajanlar arası bağlam (context) yönetimi ve veri senkronizasyonu ile asenkron görevlerin bağımsız modüller tarafından eşzamanlı olarak yürütülmesi.
- 📊 **Otomatize Veri İşleme ve Format Dönüşümü:** Dağınık verilerin anlamlı içgörülere (Markdown raporları, etkileşimli Dashboard'lar veya kurumsal `.pptx` formatlarına) dönüştürülmesi için otonom veri boru hatları (data pipelines) inşa edilmiştir.
- 🛡️ **Hata Toleransı ve Çevik Geri Besleme:** Sistem, kendi içinde çıktıları valide eden otonom kontrol mekanizmalarına sahip olup, olası senaryo sapmalarında kendini düzelten (self-healing) iteratif döngüler üzerine kurgulanmıştır.

---

## 3. Kullanılan Teknolojiler (Tech Stack)

Uygulama, yüksek performans, asenkron iletişim ve mimari esneklik (maintainability) prensipleri gözetilerek modern tekonoloji yığınları kullanılarak inşa edilmiştir:

| Kategori | Teknolojiler | Kullanım Amacı / Gerekçe |
| :--- | :--- | :--- |
| **Ajan Motoru & AI** | LLM APIs, Prompt Engineering | Karar destek algoritmalarının oluşturulması ve otonom ajan (Agentic) iş akışları |
| **Backend & Runtime** | Node.js, JavaScript, Shell | Çekirdek operasyonların işletimi ve donanım/yazılım haberleşme senaryoları |
| **Veri & Entegrasyon** | RESTful API, Git Hooks | Versiyon kontrol, dış veri kaynaklarıyla haberleşme ve otomatize senkronizasyon |
| **Frontend / İzleme** | HTML5, Tailwind CSS | Ajan ağından gelen telemetri ve sistem analizlerinin izlendiği Dashboard (Gösterge Paneli) tasarımı |
| **Dosya & Format Yön.**| PPTX Generator, Markdown | Ajan tarafından üretilen mantıksal verinin, son kullanıcı standartlarında dokümanlara dönüştürülmesi |

---

## 4. Sistem Mimarisi ve İş Akışı (Workflow)

Mimari tasarım, gevşek bağlı (loosely-coupled) bileşenlerin olay odaklı (event-driven) bir yaklaşımla iletişim kurmasını esas alır. Süreç akışı aşağıdaki modüler yapı üzerinden asenkron şekilde yürütülmektedir:

1. **Girdi ve Bağlam (Context) Toplama:** Temsilci ajan ağı (Agent Network), projenin yapısal durumunu lokal dokümanlardan veya dış entegrasyonlardan tarayarak anlık durumu (state) hafızaya alır.
2. **Görev Tahsisi ve Ajan Tetikleme (Spawning):** Elde edilen veri özetine ve kullanıcı hedeflerine göre, spesifik amaca hizmet eden (Örn: literatür inceleyen ajan, sunum tasarlayan ajan vb.) özel yetenekli `Skill` ajanları devreye alınır.
3. **Bilişsel İşleme (Cognitive Processing):** Çekirdek ajan motoru (Core Engine), algoritmalar sayesinde veriyi filtreler, mantıksal bağlantılar kurar ve sistem darboğazlarını analiz eder.
4. **Çıktı Jenerasyonu (Output Delivery):** Geliştirilen çözümler dosyalanır; sistem bir `.pptx` dokümanı derleyebilir, detaylı bir mimari rapor (`.md`) üretebilir veya interaktif arayüz üzerinden eş zamanlı güncellemeler yapabilir.
5. **Konfigürasyon Döngüsü:** Çıktı verileri ana klasöre işlendikten sonra sistem mevcut durumunu modifiye eder ve yeni otonom kararlara (next actions) zemin hazırlar.

---

## 5. Kritik Mühendislik Noktaları

Ar-Ge süreçlerini stabilize etmek ve sistemi kurumsal ölçeğe taşımak adına çeşitli darboğazlar (bottlenecks) ele alınmış ve çözümlenmiştir:

- **Modüler Ajan Çatısı (Pluggable Agent Framework):** Yazılım ekosisteminde monolotik karmaşıklığı önlemek adına her ajanın operasyonel becerileri (Örn; `.agents/skills/pptx`) tamamen izole edilmiştir. Yeni bir yetkinlik eklenirken mevcut motor stabilitesinin bozulmaması sağlanmıştır (Open-Closed Principle).
- **Asenkron Dağıtık İşlemler ve Veri Kaybı Önleme:** Sistemin, özellikle dosya I/O veya dış API taleplerinde takılmasını engellemek amacıyla vaatler (Promises) ve olay kuyrukları senkron olarak ele alınmış, donanım kaynak blokajlarına (deadlock) engel olunmuştur.
- **Güvenli Kontekst Mimarisi (Context Integrity):** Sistem içine beslenen verilerin yüksek güvenlik standartlarında parse edilmesi, gereksiz verinin (noise) filtrelenerek yüksek bellek kullanımından kaçınılması ve büyük veri analitiğinde performans optimizasyonu sağlanması.

---

## 6. Proje Ağacı (Repository Structure)

Sistemin klasör hiyerarşisi, bakım yapılabilirliği artırmak ve ajan modüllerini mantıksal düzlemde mikro-bileşenlere ayırmak üzere oluşturulmuştur:

```text
seminer_tez_durumu/
├── .agents/                    # Ajan çekirdek yapılandırmaları ve davranış modeller
│   ├── skills/                 # Otonom fonksiyonların barındığı izole yetenek modülleri
│   │   ├── pptx/               # Kurumsal seviyede slayt üretebilen spesifik ajan modülü
│   │   └── data_logger/        # Durum ve veri madenciliği modülü
│   └── knowledge_base/         # Ajan ortak belleği (Context Reference)
├── src/                        # Sistem orkestrasyonu (Engine)
│   ├── build_dashboard.js      # İzleme konsolunun dinamik jeneratörü
│   └── generate_thesis_*.js    # Doküman ve format mutasyon scriptleri
├── docs/                       # Mimari raporlar ve literatür çıktıları
│   ├── simulink_*.md           # Model tabanlı simülasyon stratejisi notları
│   └── tez_durumu.md           # Sistem ana hatları ve iş akışı raporu
├── monitor/                    # Dinamik Ajan Gösterge Paneli
│   └── index.html              # Kurumsal arayüz entegrasyonu (Glassmorphism & UX)
└── README.md                   # Üst Düzey Proje Dokümantasyonu
```

---

## 7. Gelecek Yol Haritası (Future Roadmap)

Sistemin kapasitesi, ilerleyen dönemlerde büyük ölçekli ve çok paydaşlı enterprise projelere tam entegre olmak üzere genişletilecektir:

- [ ] **Milyon Veri İzleci (Swarm of Agents):** Farklı bilgisayarlarda veya sunucularda koşan ajanların, merkezi bir MQTT veya gRPC hattı üzerinden gerçek zamanlı konfigürasyon paylaşması (Multi-Agent System).
- [ ] **Dinamik Vektör Hafızası Entegrasyonu:** Uzun süreli proje anıları için vektör veritabanları (Vector DB) eklenerek ajanların arama ve eşleştirme yeteneklerinin makine öğrenmesi algoritmalarıyla kesintisizleştirilmesi.
- [ ] **Donanım ve Otonom Simülasyon Haberleşmesi:** Dijital İkiz (Digital Twin) yapılarıyla entegre olarak, donanım kaynaklı verilerin direkt ajanlar tarafından analiz edilip, CI/CD pipeline'ları ile otonom iyileştirmelerin canlı sisteme deploy edilmesi.
- [ ] **Gelişmiş RBAC (Role-Based Access Control):** Kurumsal güvenlik seviyeleri baz alınarak ajan yetkilerinin denetlenmesi ve veri şifreleme modüllerinin aktifleştirilmesi.

---

> 🔒 **Gizlilik ve Kod Erişimi Notu:**  
> *Ticari/Akademik kısıtlamalar nedeniyle bu projenin kaynak kodları gizli bir depoda (private repository) tutulmaktadır. Bu depo, sistemin mimari özetini ve teknik yetkinlikleri sergilemek amacıyla dışa açık (public) olarak oluşturulmuştur.*
