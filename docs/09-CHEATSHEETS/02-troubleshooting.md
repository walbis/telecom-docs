# Sorun Giderme Rehberi

## Özet

Bu doküman telekomünikasyon ağlarında karşılaşılan yaygın sorunları, teşhis yöntemlerini ve çözüm önerilerini içerir.

---

## Hızlı Teşhis Akış Şeması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                              SORUN TEŞHİS AKIŞ ŞEMASI                                                           │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│                                    ┌─────────────────┐                                                          │
│                                    │  SORUN TESPİTİ  │                                                          │
│                                    └────────┬────────┘                                                          │
│                                             │                                                                   │
│                              ┌──────────────┼──────────────┐                                                   │
│                              │              │              │                                                   │
│                              ▼              ▼              ▼                                                   │
│                    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                                           │
│                    │ Bağlantı    │  │ Performans  │  │ Ses/Video   │                                           │
│                    │ Yok         │  │ Düşük       │  │ Kalitesi    │                                           │
│                    └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                                           │
│                           │                │                │                                                   │
│              ┌────────────┼────────────┐   │   ┌────────────┼────────────┐                                     │
│              │            │            │   │   │            │            │                                     │
│              ▼            ▼            ▼   │   ▼            ▼            ▼                                     │
│         ┌────────┐  ┌────────┐  ┌────────┐│┌────────┐ ┌────────┐  ┌────────┐                                   │
│         │SIM/USIM│  │Sinyal  │  │Core    │││Throughput│ │Gecikme │  │Jitter  │                                   │
│         │Sorunu  │  │Yok     │  │Network │││Düşük   │ │Yüksek  │  │Yüksek  │                                   │
│         └───┬────┘  └───┬────┘  └───┬────┘│└───┬────┘ └───┬────┘  └───┬────┘                                   │
│             │           │           │     │    │          │           │                                        │
│             ▼           ▼           ▼     │    ▼          ▼           ▼                                        │
│         [A.1]       [A.2]       [A.3]     │ [B.1]      [B.2]       [B.3]                                        │
│                                           │                                                                    │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## A. Bağlantı Sorunları

### A.1 SIM/USIM Sorunları

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   SEMPTOMLAR                          │ OLASI NEDENLER                  │ ÇÖZÜM                                │
│   ────────────────────────────────────┼─────────────────────────────────┼────────────────────────────────────  │
│   "SIM not detected"                  │ • SIM fiziksel hasar            │ • SIM'i çıkarıp takın               │
│   "Invalid SIM"                       │ • SIM yuvası kirli              │ • Temiz bez ile silin               │
│   "Insert SIM"                        │ • SIM süresi dolmuş             │ • Operatör ile iletişim             │
│                                       │ • SIM bloke (3x yanlış PIN)     │ • PUK kodu ile aç                   │
│   ────────────────────────────────────┼─────────────────────────────────┼────────────────────────────────────  │
│   "SIM registration failed"          │ • Abone profili eksik (HSS/UDM) │ • Operatör tarafı kontrol           │
│   "Network rejected"                  │ • IMSI blacklist                │ • EIR kontrolü                      │
│                                       │ • AKA authentication hatası     │ • SIM değişimi gerekebilir          │
│   ────────────────────────────────────┼─────────────────────────────────┼────────────────────────────────────  │
│   "SIM locked"                        │ • Cihaz SIM lock                │ • Unlock kodu gerekli               │
│   "SIM not allowed"                   │ • Roaming izni yok              │ • Operatör ayarları                 │
│                                                                                                                 │
│                                                                                                                 │
│   SIM Teşhis Kontrolleri:                                                                                      │
│   ───────────────────────                                                                                      │
│   1. SIM'i farklı cihazda dene → SIM mi cihaz mı sorunu?                                                       │
│   2. Farklı SIM'i aynı cihazda dene → Cihaz SIM yuvası kontrolü                                                │
│   3. SIM PIN/PUK durumu kontrol → Bloke olmuş olabilir                                                         │
│   4. Operatör tarafı abone durumu → Aktif mi, fatura sorunu var mı?                                            │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### A.2 Sinyal/Kapsama Sorunları

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   SİNYAL SEVİYESİ YORUMLAMA:                                                                                   │
│   ──────────────────────────                                                                                   │
│                                                                                                                 │
│   │ RSRP (dBm)    │ Kalite       │ Beklenen Performans                │ Eylem                    │            │
│   ├───────────────┼──────────────┼────────────────────────────────────┼──────────────────────────┤            │
│   │ > -80         │ Mükemmel     │ Yüksek hız, düşük gecikme          │ Sorun başka yerde        │            │
│   │ -80 to -90    │ İyi          │ Normal performans                  │ Kabul edilebilir         │            │
│   │ -90 to -100   │ Orta         │ Azalmış hız, handover artabilir    │ İzlenmeli                │            │
│   │ -100 to -110  │ Zayıf        │ Kesintiler olabilir                │ Kapsama iyileştirmesi    │            │
│   │ < -110        │ Çok Zayıf    │ Bağlantı kopabilir                 │ Acil müdahale            │            │
│                                                                                                                 │
│   │ RSRQ (dB)     │ Kalite       │ Anlam                                                        │            │
│   ├───────────────┼──────────────┼──────────────────────────────────────────────────────────────┤            │
│   │ > -10         │ Mükemmel     │ Düşük girişim                                                │            │
│   │ -10 to -15    │ İyi          │ Normal                                                       │            │
│   │ -15 to -20    │ Orta         │ Girişim var, hücre yoğun                                     │            │
│   │ < -20         │ Kötü         │ Yüksek girişim, hücre aşırı yüklü                            │            │
│                                                                                                                 │
│                                                                                                                 │
│   SINYAL SORUNLARI TEŞHİS:                                                                                     │
│   ────────────────────────                                                                                     │
│                                                                                                                 │
│   Sorun: "No Service" / "Searching..."                                                                         │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │ 1. Uçak modu açık mı?                               → Uçak modunu kapat                              │   │
│   │ 2. Manuel ağ seçimi yapılmış mı?                    → Otomatik seçime al                             │   │
│   │ 3. Desteklenen bantlar uyumlu mu?                   → Cihaz spesifikasyonlarını kontrol et           │   │
│   │ 4. Bina içi penetrasyon sorunu mu?                  → Pencere kenarına git, dışarı çık               │   │
│   │ 5. Hücre yayında mı? (site bakımda olabilir)        → Operatör ile iletişim                          │   │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                                 │
│   Sorun: Sinyal var ama sık kopuyor                                                                            │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │ 1. Hücre kenarında mı?                              → RSRP < -100 dBm ise normal                     │   │
│   │ 2. Ping-pong handover var mı?                       → Handover parametreleri ayarlanmalı             │   │
│   │ 3. Girişim yüksek mi?                               → RSRQ < -15 dB ise girişim var                  │   │
│   │ 4. Hareket halinde mi?                              → Hız yüksekse Doppler etkisi                    │   │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                                 │
│                                                                                                                 │
│   INDOOR KAPSAMA SORUNLARI:                                                                                    │
│   ─────────────────────────                                                                                    │
│                                                                                                                 │
│   │ Malzeme              │ Sinyal Kaybı (dB) │ Çözüm Önerisi                                    │             │
│   ├──────────────────────┼───────────────────┼──────────────────────────────────────────────────┤             │
│   │ Cam (normal)         │ 2-3 dB            │ Pencere kenarı genelde yeterli                   │             │
│   │ Cam (enerji verimli) │ 10-20 dB          │ WiFi Calling, femtocell, DAS                     │             │
│   │ Tuğla duvar          │ 6-10 dB           │ Her duvar penetrasyon kaybı ekler                │             │
│   │ Beton                │ 10-15 dB          │ İç mekan çözümü gerekebilir                      │             │
│   │ Metal kaplama        │ 15-25 dB          │ Sinyal neredeyse geçmez, aktif çözüm şart        │             │
│   │ Bodrum               │ 20-30+ dB         │ Repeater veya DAS gerekli                        │             │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### A.3 Core Network Sorunları

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   CORE NETWORK SORUN BELİRTİLERİ:                                                                              │
│   ───────────────────────────────                                                                              │
│                                                                                                                 │
│   │ Belirti                        │ Olası Sorunlu Bileşen    │ Kontrol Edilecekler                │           │
│   ├────────────────────────────────┼──────────────────────────┼────────────────────────────────────┤           │
│   │ Attach reject                  │ MME/AMF, HSS/UDM         │ Reject cause code analizi          │           │
│   │ Authentication failure         │ HSS/AUSF, SIM            │ AKA vector, Ki senkronizasyonu     │           │
│   │ No IP address                  │ P-GW/SMF/UPF, DHCP       │ IP pool, APN/DNN konfigürasyonu    │           │
│   │ Internet erişimi yok           │ P-GW/UPF, DNS, NAT       │ DNS, default route, NAT tablosu    │           │
│   │ Belirli site erişilemiyor      │ Firewall, DPI            │ Policy rules, URL filtering        │           │
│   │ VoLTE/VoNR çalışmıyor          │ IMS, P-CSCF, DNS         │ IMS registration, SIP signaling    │           │
│                                                                                                                 │
│                                                                                                                 │
│   ATTACH REJECT CAUSE CODES:                                                                                   │
│   ──────────────────────────                                                                                   │
│                                                                                                                 │
│   │ Cause Code │ Anlam                              │ Olası Çözüm                              │               │
│   ├────────────┼────────────────────────────────────┼──────────────────────────────────────────┤               │
│   │ #2         │ IMSI unknown in HSS                │ Abone kaydı kontrol, SIM değişimi        │               │
│   │ #3         │ Illegal UE                         │ IMEI blacklist kontrolü (EIR)            │               │
│   │ #6         │ Illegal ME                         │ Cihaz sertifikası, TAC kontrolü          │               │
│   │ #7         │ EPS services not allowed           │ Abonelik tipi, servis izinleri           │               │
│   │ #11        │ PLMN not allowed                   │ Roaming anlaşması, PLMN listesi          │               │
│   │ #12        │ Tracking Area not allowed          │ TAI list, mobility restriction           │               │
│   │ #13        │ Roaming not allowed in TA          │ Roaming konfigürasyonu                   │               │
│   │ #14        │ EPS services not allowed in PLMN   │ Servis kısıtlaması                       │               │
│   │ #15        │ No suitable cells in TA            │ Hücre konfigürasyonu                     │               │
│   │ #25        │ Not authorized for this CSG        │ Closed Subscriber Group üyeliği          │               │
│   │ #40        │ No EPS bearer context activated    │ Default bearer kurulumu başarısız        │               │
│                                                                                                                 │
│                                                                                                                 │
│   TEŞHİS ARAÇLARI:                                                                                             │
│   ────────────────                                                                                             │
│                                                                                                                 │
│   UE Tarafı:                                                                                                   │
│   • *#*#4636#*#* (Android) - Phone info, network status                                                        │
│   • Field Test Mode (*3001#12345#* iOS)                                                                        │
│   • Logcat (Android debug logs)                                                                                │
│                                                                                                                 │
│   Network Tarafı:                                                                                              │
│   • Trace (S1AP, NAS, GTP-C logs)                                                                              │
│   • CDR (Charging Data Records) analizi                                                                        │
│   • KPI dashboards (attach success rate, etc.)                                                                 │
│   • Protocol analyzers (Wireshark with 3GPP dissectors)                                                        │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## B. Performans Sorunları

### B.1 Düşük Throughput

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   THROUGHPUT DÜŞÜKLÜĞÜ TEŞHİS:                                                                                 │
│   ────────────────────────────                                                                                 │
│                                                                                                                 │
│   Beklenen vs Gerçek Throughput:                                                                               │
│                                                                                                                 │
│   │ Teknoloji  │ Teorik Max    │ Gerçekçi Beklenti │ Minimum Kabul │ Sorun Eşiği     │                         │
│   ├────────────┼───────────────┼───────────────────┼───────────────┼─────────────────┤                         │
│   │ LTE Cat 4  │ 150 Mbps      │ 30-50 Mbps        │ 10 Mbps       │ < 5 Mbps        │                         │
│   │ LTE Cat 6  │ 300 Mbps      │ 50-100 Mbps       │ 20 Mbps       │ < 10 Mbps       │                         │
│   │ LTE-A      │ 1 Gbps        │ 100-300 Mbps      │ 50 Mbps       │ < 25 Mbps       │                         │
│   │ 5G FR1     │ 2 Gbps        │ 200-500 Mbps      │ 100 Mbps      │ < 50 Mbps       │                         │
│   │ 5G FR2     │ 10+ Gbps      │ 1-3 Gbps          │ 500 Mbps      │ < 200 Mbps      │                         │
│                                                                                                                 │
│                                                                                                                 │
│   Throughput Düşük - Kontrol Listesi:                                                                          │
│   ───────────────────────────────────                                                                          │
│                                                                                                                 │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │ 1. RSRP/RSRQ kontrol                                                                                  │   │
│   │    └─ RSRP < -100 dBm veya RSRQ < -15 dB → Sinyal sorunu, kapsama iyileştirmesi                      │   │
│   │                                                                                                       │   │
│   │ 2. CQI değeri kontrol                                                                                 │   │
│   │    └─ CQI < 7 → Düşük modülasyon kullanılıyor (QPSK), kanal kalitesi düşük                           │   │
│   │                                                                                                       │   │
│   │ 3. PRB kullanımı kontrol                                                                              │   │
│   │    └─ Hücre PRB kullanımı > 80% → Hücre aşırı yüklü, load balancing gerekli                          │   │
│   │                                                                                                       │   │
│   │ 4. HARQ BLER kontrol                                                                                  │   │
│   │    └─ BLER > 10% → Aşırı retransmission, effective throughput düşük                                  │   │
│   │                                                                                                       │   │
│   │ 5. Carrier Aggregation aktif mi?                                                                      │   │
│   │    └─ CA destekleniyorsa ama tek band → CA konfigürasyonu kontrol                                    │   │
│   │                                                                                                       │   │
│   │ 6. Cihaz kategorisi                                                                                   │   │
│   │    └─ Eski cihaz (Cat 4) yüksek hız sağlayamaz → Cihaz sınırlaması                                   │   │
│   │                                                                                                       │   │
│   │ 7. Throttling uygulanıyor mu?                                                                         │   │
│   │    └─ FUP (Fair Usage Policy) veya data cap → Operatör politikası                                    │   │
│   │                                                                                                       │   │
│   │ 8. Server tarafı bottleneck                                                                           │   │
│   │    └─ Speedtest farklı sunuculara yap → Server hız sınırlaması olabilir                              │   │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                                 │
│                                                                                                                 │
│   Modülasyon ve Throughput İlişkisi:                                                                           │
│   ──────────────────────────────────                                                                           │
│                                                                                                                 │
│   │ CQI │ Modülasyon │ Code Rate │ Efficiency │ Beklenen Hız (20MHz) │                                         │
│   ├─────┼────────────┼───────────┼────────────┼──────────────────────┤                                         │
│   │ 1-3 │ QPSK       │ Low       │ ~0.3       │ < 10 Mbps            │                                         │
│   │ 4-6 │ QPSK/16QAM │ Medium    │ ~1.0       │ 10-30 Mbps           │                                         │
│   │ 7-9 │ 16QAM      │ Med-High  │ ~2.0       │ 30-60 Mbps           │                                         │
│   │10-12│ 64QAM      │ High      │ ~3.5       │ 60-100 Mbps          │                                         │
│   │13-15│ 64QAM      │ Very High │ ~5.0       │ 100+ Mbps            │                                         │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### B.2 Yüksek Gecikme (Latency)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   GECİKME BİLEŞENLERİ:                                                                                         │
│   ────────────────────                                                                                         │
│                                                                                                                 │
│   UE ──► gNB ──► UPF ──► Internet ──► Server                                                                   │
│      │       │       │             │                                                                           │
│      └─ A ───┴── B ──┴───── C ─────┴── D                                                                       │
│                                                                                                                 │
│   A: Air Interface Delay (1-10 ms 5G, 10-30 ms LTE)                                                            │
│   B: Backhaul Delay (1-5 ms fiber, 10-50 ms microwave)                                                         │
│   C: Core Network Delay (1-5 ms)                                                                               │
│   D: Internet/Server Delay (değişken)                                                                          │
│                                                                                                                 │
│                                                                                                                 │
│   BEKLENEN GECİKME DEĞERLERİ:                                                                                  │
│   ───────────────────────────                                                                                  │
│                                                                                                                 │
│   │ Senaryo                    │ Normal RTT    │ Uyarı Eşiği   │ Sorun Eşiği   │                               │
│   ├────────────────────────────┼───────────────┼───────────────┼───────────────┤                               │
│   │ LTE (IDLE → CONNECTED)     │ 50-100 ms     │ 150 ms        │ 300 ms        │                               │
│   │ LTE (CONNECTED state)      │ 20-50 ms      │ 80 ms         │ 150 ms        │                               │
│   │ 5G FR1 (CONNECTED)         │ 10-20 ms      │ 40 ms         │ 80 ms         │                               │
│   │ 5G FR2 (CONNECTED)         │ 5-10 ms       │ 20 ms         │ 40 ms         │                               │
│   │ 5G URLLC                   │ 1-5 ms        │ 10 ms         │ 20 ms         │                               │
│                                                                                                                 │
│                                                                                                                 │
│   YÜKSEK GECİKME NEDENLERİ VE ÇÖZÜMLER:                                                                        │
│   ─────────────────────────────────────                                                                        │
│                                                                                                                 │
│   │ Neden                          │ Teşhis                            │ Çözüm                        │        │
│   ├────────────────────────────────┼───────────────────────────────────┼──────────────────────────────┤        │
│   │ IDLE state transition          │ İlk paket gecikmesi yüksek        │ DRX parametreleri optimize   │        │
│   │ (C-DRX → Connected)            │ Sonrakiler normal                 │ Fast dormancy ayarları       │        │
│   ├────────────────────────────────┼───────────────────────────────────┼──────────────────────────────┤        │
│   │ Congestion (hücre yoğun)       │ Gün içi değişken gecikme          │ Load balancing, kapasite     │        │
│   │                                │ Peak saatlerde kötüleşiyor        │ artırma, yeni hücre          │        │
│   ├────────────────────────────────┼───────────────────────────────────┼──────────────────────────────┤        │
│   │ HARQ retransmissions           │ BLER yüksek, throughput da düşük  │ Sinyal kalitesi iyileştirme  │        │
│   │                                │                                   │ MCS ayarları                 │        │
│   ├────────────────────────────────┼───────────────────────────────────┼──────────────────────────────┤        │
│   │ Backhaul bottleneck            │ Air interface normal, core normal │ Backhaul kapasite artışı     │        │
│   │                                │ Ama toplam gecikme yüksek         │ Fiber yükseltme              │        │
│   ├────────────────────────────────┼───────────────────────────────────┼──────────────────────────────┤        │
│   │ Uzak UPF                       │ Tüm trafik merkezi UPF'den        │ Edge UPF deployment          │        │
│   │                                │ geçiyor                           │ Local breakout               │        │
│   ├────────────────────────────────┼───────────────────────────────────┼──────────────────────────────┤        │
│   │ DNS çözümleme yavaş            │ İlk bağlantı yavaş, sonrakiler ok │ DNS cache, local DNS         │        │
│   │                                │                                   │                              │        │
│                                                                                                                 │
│                                                                                                                 │
│   5G URLLC GECİKME OPTİMİZASYONU:                                                                              │
│   ───────────────────────────────                                                                              │
│                                                                                                                 │
│   • Mini-slot scheduling (0.125 ms slots)                                                                      │
│   • Preemptive scheduling (URLLC trafiği öncelikli)                                                            │
│   • Grant-free transmission (SR beklemeden gönder)                                                             │
│   • Edge computing (MEC - UPF yakınında işlem)                                                                 │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### B.3 Jitter ve Paket Kaybı

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   JITTER ve PAKET KAYBI - SES/VİDEO ETKİSİ:                                                                    │
│   ─────────────────────────────────────────                                                                    │
│                                                                                                                 │
│   │ Parametre     │ VoIP Kabul    │ Video Call    │ Streaming     │ Gaming        │                            │
│   ├───────────────┼───────────────┼───────────────┼───────────────┼───────────────┤                            │
│   │ Latency       │ < 150 ms      │ < 200 ms      │ < 500 ms      │ < 50 ms       │                            │
│   │ Jitter        │ < 30 ms       │ < 50 ms       │ < 100 ms      │ < 20 ms       │                            │
│   │ Packet Loss   │ < 1%          │ < 2%          │ < 5%          │ < 0.5%        │                            │
│                                                                                                                 │
│                                                                                                                 │
│   JİTTER NEDENLERİ:                                                                                            │
│   ─────────────────                                                                                            │
│                                                                                                                 │
│   1. Değişken scheduling                                                                                       │
│      • Hücre yükü değişiyor → Farklı paketler farklı zamanlamayla gönderiliyor                                 │
│      • Çözüm: QoS profili (GBR bearer/flow), priority scheduling                                               │
│                                                                                                                 │
│   2. Handover geçişleri                                                                                        │
│      • Handover sırasında paketler gecikebilir veya sıra değişebilir                                           │
│      • Çözüm: PDCP reordering, lossless handover                                                               │
│                                                                                                                 │
│   3. Retransmission                                                                                            │
│      • Bazı paketler HARQ retx gerektirir → Gecikme değişken                                                   │
│      • Çözüm: AM mode yerine UM mode (ses için), sinyal iyileştirme                                            │
│                                                                                                                 │
│   4. Backhaul congestion                                                                                       │
│      • Backhaul'da kuyruklanma → Değişken gecikme                                                              │
│      • Çözüm: QoS marking (DSCP), backhaul kapasite artışı                                                     │
│                                                                                                                 │
│                                                                                                                 │
│   PAKET KAYBI NEDENLERİ:                                                                                       │
│   ──────────────────────                                                                                       │
│                                                                                                                 │
│   │ Katman      │ Neden                         │ Teşhis                    │ Çözüm                    │       │
│   ├─────────────┼───────────────────────────────┼───────────────────────────┼──────────────────────────┤       │
│   │ PHY/MAC     │ HARQ max retx aşıldı          │ BLER > 10%, retx count    │ Sinyal iyileştirme       │       │
│   │ RLC         │ ARQ timeout, buffer overflow  │ RLC discard counter       │ Buffer boyutu, discard   │       │
│   │ PDCP        │ Reordering timeout            │ PDCP out-of-order         │ Timer ayarları           │       │
│   │ Backhaul    │ Link congestion, overflow     │ Interface packet drops    │ Kapasite, QoS            │       │
│   │ Core        │ UPF buffer, GTP tunnel issue  │ Core KPIs                 │ Scaling, redundancy      │       │
│                                                                                                                 │
│                                                                                                                 │
│   VoLTE/VoNR SES KALİTESİ SORUNLARI:                                                                           │
│   ──────────────────────────────────                                                                           │
│                                                                                                                 │
│   │ Sorun                  │ Olası Neden                     │ Çözüm                              │            │
│   ├────────────────────────┼─────────────────────────────────┼────────────────────────────────────┤            │
│   │ Ses kesik kesik        │ Paket kaybı, jitter yüksek      │ QCI 1 bearer, priority scheduling  │            │
│   │ Robotik ses            │ Codec sorunu, paket kaybı       │ Codec değişikliği (EVS → AMR-WB)   │            │
│   │ Tek taraflı ses        │ NAT traversal, firewall         │ SRTP port açma, NAT ayarları       │            │
│   │ Yankı                  │ AEC (Echo Cancel) yetersiz      │ Terminal AEC, network AEC          │            │
│   │ Gürültü                │ Mikrofon, codec, transmisyon    │ Noise suppression, sinyal kalitesi │            │
│   │ Ses gecikmesi          │ Yüksek latency, buffer          │ Jitter buffer optimize, gecikme    │            │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## C. Handover Sorunları

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   HANDOVER SORUNLARI TEŞHİS:                                                                                   │
│   ──────────────────────────                                                                                   │
│                                                                                                                 │
│   │ Sorun                     │ Belirtiler                        │ Olası Nedenler               │             │
│   ├───────────────────────────┼───────────────────────────────────┼──────────────────────────────┤             │
│   │ Too late HO               │ RLF (Radio Link Failure)          │ A3 offset çok yüksek         │             │
│   │ (Geç handover)            │ Call drop, data kesintisi         │ Hysteresis çok yüksek        │             │
│   │                           │ Source hücrede uzun kalıyor       │ TTT (Time to Trigger) uzun   │             │
│   ├───────────────────────────┼───────────────────────────────────┼──────────────────────────────┤             │
│   │ Too early HO              │ HO failure, hemen geri dönüş      │ A3 offset çok düşük          │             │
│   │ (Erken handover)          │ Kaynak kullanımı verimsiz         │ Hysteresis çok düşük         │             │
│   │                           │ Ping-pong                         │ TTT çok kısa                 │             │
│   ├───────────────────────────┼───────────────────────────────────┼──────────────────────────────┤             │
│   │ Wrong cell HO             │ HO failure, RLF                   │ Neighbor list eksik/yanlış   │             │
│   │ (Yanlış hücre)            │ Yanlış hücreye HO sonrası düşüş   │ PCI confusion                │             │
│   ├───────────────────────────┼───────────────────────────────────┼──────────────────────────────┤             │
│   │ Ping-pong HO              │ Sürekli ileri-geri HO             │ Hücre kenarı, overlapping    │             │
│   │                           │ Signaling yükü artışı             │ Parametre uyumsuzluğu        │             │
│   ├───────────────────────────┼───────────────────────────────────┼──────────────────────────────┤             │
│   │ HO failure                │ HO reject, RACH failure           │ Target hücre congestion      │             │
│   │                           │ RRC re-establishment              │ Resource allocation failure  │             │
│                                                                                                                 │
│                                                                                                                 │
│   HANDOVER PARAMETRELERİ:                                                                                      │
│   ───────────────────────                                                                                      │
│                                                                                                                 │
│   A3 Event (Inter-frequency handover trigger):                                                                 │
│   Neighbor > Serving + Offset + Hysteresis for TTT duration                                                    │
│                                                                                                                 │
│   │ Parametre   │ Tipik Değer  │ Etki                                                      │                   │
│   ├─────────────┼──────────────┼───────────────────────────────────────────────────────────┤                   │
│   │ A3 Offset   │ 2-4 dB       │ Düşük: Erken HO, Yüksek: Geç HO                           │                   │
│   │ Hysteresis  │ 1-3 dB       │ Ping-pong önleme, çok yüksek: geç HO                      │                   │
│   │ TTT         │ 160-480 ms   │ Kısa: Hızlı HO ama ping-pong riski, Uzun: Stabil ama geç  │                   │
│   │ Filter K    │ 4            │ Measurement averaging, yüksek: stabil ama yavaş tepki     │                   │
│                                                                                                                 │
│                                                                                                                 │
│   OPTİMİZASYON ÖNERİLERİ:                                                                                      │
│   ───────────────────────                                                                                      │
│                                                                                                                 │
│   Too Late HO çözümü:                                                                                          │
│   • A3 Offset azalt (4→2 dB)                                                                                   │
│   • TTT kısalt (480→320 ms)                                                                                    │
│   • Hysteresis azalt                                                                                           │
│                                                                                                                 │
│   Ping-Pong çözümü:                                                                                            │
│   • Hysteresis artır (1→3 dB)                                                                                  │
│   • TTT uzat (160→320 ms)                                                                                      │
│   • Cell Individual Offset (CIO) kullan                                                                        │
│                                                                                                                 │
│   High-speed (tren, HSR) optimizasyon:                                                                         │
│   • TTT kısa tut (64-128 ms)                                                                                   │
│   • Predictive handover                                                                                        │
│   • Conditional Handover (5G)                                                                                  │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## D. Yararlı Komutlar ve Araçlar

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│   ANDROID TEŞHİS KODLARI:                                                                                      │
│   ───────────────────────                                                                                      │
│                                                                                                                 │
│   *#*#4636#*#*     → Phone info, Battery, WiFi, Usage statistics                                               │
│   *#06#            → IMEI numarası                                                                             │
│   *#*#7378423#*#*  → Service menu (Sony)                                                                       │
│   *#0011#          → Service mode (Samsung)                                                                    │
│   ##4636##         → LTE/5G band info (bazı cihazlarda)                                                        │
│                                                                                                                 │
│                                                                                                                 │
│   iOS TEŞHİS:                                                                                                  │
│   ────────────                                                                                                 │
│                                                                                                                 │
│   *3001#12345#*    → Field Test Mode (RSRP, RSRQ, serving cell)                                                │
│   Settings → Cellular → Cellular Data Options → Voice & Data → LTE/5G info                                    │
│                                                                                                                 │
│                                                                                                                 │
│   NETWORK TRACE ARAÇLARI:                                                                                      │
│   ───────────────────────                                                                                      │
│                                                                                                                 │
│   │ Araç              │ Kullanım                              │ Platform         │                             │
│   ├───────────────────┼───────────────────────────────────────┼──────────────────┤                             │
│   │ Wireshark         │ Packet capture, protocol analysis     │ PC, Mac, Linux   │                             │
│   │ QXDM              │ Qualcomm UE diagnostics               │ Qualcomm chipset │                             │
│   │ Network Signal    │ Real-time signal monitoring           │ Android          │                             │
│   │ G-NetTrack        │ Drive test, coverage mapping          │ Android          │                             │
│   │ nPerf             │ Speed test, QoS measurement           │ iOS, Android     │                             │
│   │ iPerf3            │ Network throughput testing            │ All platforms    │                             │
│   │ MTR               │ Traceroute + ping combined            │ Linux, Mac       │                             │
│   │ tcpdump           │ Command-line packet capture           │ Linux, Android   │                             │
│                                                                                                                 │
│                                                                                                                 │
│   KPI FORMÜLLER:                                                                                               │
│   ──────────────                                                                                               │
│                                                                                                                 │
│   Attach Success Rate (%) = (Successful Attaches / Attach Attempts) × 100                                      │
│   Target: > 99%                                                                                                │
│                                                                                                                 │
│   Call Drop Rate (%) = (Dropped Calls / Total Calls) × 100                                                     │
│   Target: < 1%                                                                                                 │
│                                                                                                                 │
│   HO Success Rate (%) = (Successful HOs / HO Attempts) × 100                                                   │
│   Target: > 98%                                                                                                │
│                                                                                                                 │
│   RRC Setup Success (%) = (RRC Setup Complete / RRC Setup Request) × 100                                       │
│   Target: > 99%                                                                                                │
│                                                                                                                 │
│   E-RAB Setup Success (%) = (E-RAB Setup Success / E-RAB Setup Attempts) × 100                                 │
│   Target: > 99%                                                                                                │
│                                                                                                                 │
│   BLER (Block Error Rate) = (Failed Blocks / Total Blocks) × 100                                               │
│   Target: < 10% (initial), < 1% (after HARQ)                                                                   │
│                                                                                                                 │
│                                                                                                                 │
│   HIZLI KONTROL LİSTESİ:                                                                                       │
│   ──────────────────────                                                                                       │
│                                                                                                                 │
│   ☐ SIM durumu (aktif, bloke değil)                                                                            │
│   ☐ Sinyal seviyesi (RSRP > -100 dBm)                                                                          │
│   ☐ Sinyal kalitesi (RSRQ > -15 dB)                                                                            │
│   ☐ APN/DNN konfigürasyonu doğru                                                                               │
│   ☐ Uçak modu kapalı                                                                                           │
│   ☐ Roaming açık (yurtdışında)                                                                                 │
│   ☐ Data limit aşılmamış                                                                                       │
│   ☐ Cihaz yazılımı güncel                                                                                      │
│   ☐ Operatör tarafı sorun yok                                                                                  │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [Hızlı Referans Kartı](01-quick-reference.md) - Temel bilgiler
- [Hücre Seçimi ve Handover](../04-RADIO/03-cell-selection.md) - Handover detayları
- [Kimlik Doğrulama](../05-SECURITY/01-authentication.md) - Auth sorunları
- [LTE vs 5G](../07-COMPARISON/01-lte-vs-5g.md) - Teknoloji farkları

---

*Bu rehber yaygın sorunlar için genel yönergeler sunar. Spesifik sorunlar için operatör dokümantasyonu ve vendor rehberleri incelenmelidir.*
