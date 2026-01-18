# SDAP Katmanı (Service Data Adaptation Protocol)

## Özet

SDAP katmanı, **sadece 5G NR**'de bulunan yeni bir protokol katmanıdır. PDCP katmanının üzerinde yer alır ve QoS Flow'ları ile Data Radio Bearer (DRB) arasındaki eşlemeyi yönetir. 5G'nin esnek QoS mimarisinin temel taşıdır.

---

## İlgili Terimler

[SDAP](../01-GLOSSARY.md#s), [QoS](../01-GLOSSARY.md#q), [QFI](../01-GLOSSARY.md#q), [DRB](../01-GLOSSARY.md#d), [5QI](../01-GLOSSARY.md#5), [PDU Session](../01-GLOSSARY.md#p)

---

## Neden SDAP Gerekli?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      LTE vs 5G QoS MİMARİSİ                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE'de (SDAP yok):                                                       │
│   ─────────────────────                                                    │
│   • 1 Bearer = 1 QoS seviyesi                                              │
│   • Farklı QoS için farklı bearer gerekli                                  │
│   • Yeni QoS = Yeni bearer setup (signaling overhead)                      │
│                                                                             │
│   ┌──────────┐     ┌──────────┐     ┌──────────┐                           │
│   │ Bearer 1 │     │ Bearer 2 │     │ Bearer 3 │                           │
│   │ QCI=1    │     │ QCI=5    │     │ QCI=9    │                           │
│   │ (VoLTE)  │     │ (IMS Sig)│     │ (Web)    │                           │
│   └──────────┘     └──────────┘     └──────────┘                           │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   5G'de (SDAP ile):                                                        │
│   ─────────────────                                                        │
│   • 1 DRB = Birden fazla QoS Flow taşıyabilir                              │
│   • QoS Flow ID (QFI) ile dinamik eşleme                                   │
│   • Yeni QoS = Sadece mapping değişikliği (düşük overhead)                 │
│                                                                             │
│   ┌────────────────────────────────────────────────────────────┐           │
│   │                         DRB 1                              │           │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │           │
│   │  │ QFI=1    │  │ QFI=5    │  │ QFI=9    │                  │           │
│   │  │ (Voice)  │  │(Signaling│  │ (Video)  │                  │           │
│   │  └──────────┘  └──────────┘  └──────────┘                  │           │
│   └────────────────────────────────────────────────────────────┘           │
│                                                                             │
│   Avantaj: Daha az signaling, daha esnek QoS yönetimi                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## SDAP Katmanının Görevleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SDAP KATMANI GÖREVLERİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. QoS Flow ↔ DRB Mapping                                                │
│      ├── Downlink: QoS Flow → Uygun DRB seçimi                             │
│      └── Uplink: IP paketi → QoS Flow → DRB                                │
│                                                                             │
│   2. QFI (QoS Flow Identifier) Marking                                     │
│      ├── Downlink: SDAP header'a QFI yazma                                 │
│      └── Uplink: Reflective QoS için QFI okuma                             │
│                                                                             │
│   3. Reflective QoS (RQoS) Desteği                                         │
│      ├── DL trafiğine bakarak UL QoS'u belirleme                           │
│      └── Signaling olmadan dinamik QoS                                     │
│                                                                             │
│   4. Header Ekleme/Çıkarma                                                 │
│      └── 1-2 byte SDAP header                                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Protokol Stack'teki Yeri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    5G NR USER PLANE STACK                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                      ┌────────────────┐                                    │
│   Uygulama    ─────► │     IP         │ ◄───── Uygulama                    │
│                      └────────────────┘                                    │
│                             │                                              │
│                             ▼                                              │
│                      ┌────────────────┐                                    │
│   QoS Flow   ─────►  │     SDAP       │  ◄───── 5G'de YENİ                 │
│   Yönetimi           │ (QFI Marking)  │                                    │
│                      └────────────────┘                                    │
│                             │                                              │
│                             ▼                                              │
│                      ┌────────────────┐                                    │
│   Şifreleme  ─────►  │     PDCP       │                                    │
│   Sıkıştırma         │ (Ciphering,    │                                    │
│                      │  ROHC)         │                                    │
│                      └────────────────┘                                    │
│                             │                                              │
│                             ▼                                              │
│                      ┌────────────────┐                                    │
│   Segmentasyon ────► │     RLC        │                                    │
│   ARQ                │ (Segmentation) │                                    │
│                      └────────────────┘                                    │
│                             │                                              │
│                             ▼                                              │
│                      ┌────────────────┐                                    │
│   Scheduling  ─────► │     MAC        │                                    │
│   HARQ               │ (Multiplexing) │                                    │
│                      └────────────────┘                                    │
│                             │                                              │
│                             ▼                                              │
│                      ┌────────────────┐                                    │
│   Modülasyon  ─────► │     PHY        │                                    │
│                      └────────────────┘                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## QoS Flow ve DRB İlişkisi

### Mapping Kuralları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     QoS FLOW → DRB MAPPING                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PDU Session                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                     │  │
│   │   QoS Flow 1 (QFI=1, 5QI=1)  ──────┐                               │  │
│   │   Voice (GBR, düşük gecikme)       │                               │  │
│   │                                    ├───────► DRB 1                 │  │
│   │   QoS Flow 2 (QFI=2, 5QI=5)  ──────┘          (GBR bearer)         │  │
│   │   IMS Signaling (GBR)                                              │  │
│   │                                                                     │  │
│   │   QoS Flow 3 (QFI=3, 5QI=9)  ──────────────► DRB 2                 │  │
│   │   Video (Non-GBR)                             (Non-GBR bearer)     │  │
│   │                                                                     │  │
│   │   QoS Flow 4 (QFI=4, 5QI=8)  ──────┐                               │  │
│   │   Best Effort                      ├───────► DRB 3                 │  │
│   │                                    │          (Non-GBR bearer)     │  │
│   │   QoS Flow 5 (QFI=5, 5QI=9)  ──────┘                               │  │
│   │   Background                                                        │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Mapping Kriterleri:                                                      │
│   • Aynı 5QI → Aynı DRB'de taşınabilir                                     │
│   • Farklı gecikme gereksinimleri → Farklı DRB                             │
│   • GBR ve Non-GBR → Farklı DRB (genellikle)                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5QI Değerleri (Standardized)

| 5QI | Kaynak Tipi | Öncelik | Gecikme | Örnek Kullanım |
|-----|-------------|---------|---------|----------------|
| 1 | GBR | 20 | 100 ms | Conversational Voice |
| 2 | GBR | 40 | 150 ms | Conversational Video |
| 3 | GBR | 30 | 50 ms | Real-Time Gaming |
| 4 | GBR | 50 | 300 ms | Non-conv. Video |
| 5 | Non-GBR | 10 | 100 ms | IMS Signaling |
| 6 | Non-GBR | 60 | 300 ms | Video (buffered) |
| 7 | Non-GBR | 70 | 100 ms | Voice, Video Gaming |
| 8 | Non-GBR | 80 | 300 ms | Video (TCP) |
| 9 | Non-GBR | 90 | 300 ms | Default (Best Effort) |
| 65 | GBR | 7 | 75 ms | Mission Critical Push-to-Talk |
| 66 | GBR | 20 | 100 ms | Non-Mission Critical PTT |
| 69 | Non-GBR | 5 | 60 ms | Mission Critical Data |
| 70 | Non-GBR | 55 | 200 ms | MC Data |
| 79 | Non-GBR | 65 | 50 ms | V2X Messages |
| 80 | Non-GBR | 68 | 10 ms | Low Latency eMBB |
| 82 | GBR | 19 | 10 ms | Discrete Automation (URLLC) |
| 83 | GBR | 22 | 10 ms | Discrete Automation |
| 84 | GBR | 24 | 30 ms | Intelligent Transport (URLLC) |
| 85 | GBR | 21 | 5 ms | Electricity Distribution (URLLC) |

---

## SDAP PDU Formatı

### SDAP Header

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SDAP PDU FORMATI                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Downlink SDAP Data PDU:                                                  │
│   ┌──────┬──────┬────────────┬──────────────────────────────────────────┐  │
│   │  D/C │ RDI  │   RQI      │              QFI                         │  │
│   │  1b  │  1b  │   1b       │              6b                          │  │
│   ├──────┴──────┴────────────┴──────────────────────────────────────────┤  │
│   │                           Data                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   D/C = Data/Control (1 = Data PDU)                                        │
│   RDI = Reflective QoS to DRB mapping Indication                           │
│   RQI = Reflective QoS flow to RQoS rule mapping Indication                │
│   QFI = QoS Flow Identifier (0-63)                                         │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Uplink SDAP Data PDU (with header):                                      │
│   ┌──────┬───────────────────┬──────────────────────────────────────────┐  │
│   │  D/C │     Reserved      │              QFI                         │  │
│   │  1b  │        1b         │              6b                          │  │
│   ├──────┴───────────────────┴──────────────────────────────────────────┤  │
│   │                           Data                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Uplink SDAP Data PDU (without header):                                   │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                           Data                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Not: UL'de header opsiyoneldir (konfigürasyona bağlı)                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### SDAP Control PDU

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SDAP CONTROL PDU (End-Marker)                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────┬───────────────────┬──────────────────────────────────────────┐  │
│   │ D/C=0│     Reserved      │              QFI                         │  │
│   │  1b  │        1b         │              6b                          │  │
│   └──────┴───────────────────┴──────────────────────────────────────────┘  │
│                                                                             │
│   End-Marker kullanımı:                                                    │
│   • QoS Flow → DRB mapping değiştiğinde                                    │
│   • Eski DRB'deki son paketi işaretler                                     │
│   • Alıcı taraf sıralama için kullanır                                     │
│                                                                             │
│   Örnek Senaryo:                                                           │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ QFI=5 başlangıçta DRB 1'de                                        │    │
│   │                                                                   │    │
│   │ DRB 1: [Pkt1][Pkt2][Pkt3][End-Marker QFI=5]                       │    │
│   │                                         ↑                         │    │
│   │                              "QFI=5 DRB 2'ye taşındı"             │    │
│   │                                                                   │    │
│   │ DRB 2: [Pkt4][Pkt5]...                                            │    │
│   │         ↑                                                         │    │
│   │    QFI=5 artık burada                                             │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Reflective QoS (RQoS)

### Kavram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        REFLECTIVE QoS                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Geleneksel QoS:                                                          │
│   ───────────────                                                          │
│   Network ─► SMF ─► QoS Rules ─► UE                                        │
│                  (NAS signaling)                                           │
│   UE bu kurallara göre UL trafiği sınıflandırır                            │
│                                                                             │
│   Reflective QoS:                                                          │
│   ───────────────                                                          │
│   Network ─► DL paket (QFI=X) ─► UE                                        │
│                    ↓                                                       │
│   UE: "Bu IP akışı için DL'de QFI=X kullanıldı"                           │
│       "O zaman UL'de de aynı akış için QFI=X kullanayım"                   │
│                                                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │                                                                   │    │
│   │   Server (Internet)                                               │    │
│   │        │                                                          │    │
│   │        │ DL: dst=UE_IP, src=Server_IP, QFI=5                     │    │
│   │        ▼                                                          │    │
│   │   ┌─────────┐                                                     │    │
│   │   │   UPF   │                                                     │    │
│   │   └─────────┘                                                     │    │
│   │        │                                                          │    │
│   │        ▼                                                          │    │
│   │   ┌─────────┐                                                     │    │
│   │   │   gNB   │                                                     │    │
│   │   └─────────┘                                                     │    │
│   │        │                                                          │    │
│   │        │ SDAP: RQI=1, QFI=5                                       │    │
│   │        ▼                                                          │    │
│   │   ┌─────────┐                                                     │    │
│   │   │   UE    │  → RQoS Rule oluştur:                              │    │
│   │   └─────────┘    src=Server_IP, dst=UE_IP → QFI=5                │    │
│   │        │                                                          │    │
│   │        │ UL: src=UE_IP, dst=Server_IP, QFI=5                     │    │
│   │        │ (Aynı QFI kullanılır, signaling olmadan)                │    │
│   │        ▼                                                          │    │
│   │   (Network'e geri)                                                │    │
│   │                                                                   │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   Avantajlar:                                                              │
│   • Signaling azaltılır                                                    │
│   • Daha hızlı QoS adaptasyonu                                             │
│   • IoT cihazları için basit implementasyon                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### RQI ve RDI Bitleri

| Bit | Değer | Anlam |
|-----|-------|-------|
| **RQI=0** | Disabled | Bu paket için RQoS rule oluşturma |
| **RQI=1** | Enabled | Bu DL QFI'ya göre UL QFI belirle |
| **RDI=0** | Disabled | DRB mapping değişmedi |
| **RDI=1** | Enabled | Bu QFI için DRB mapping güncelle |

---

## SDAP İşleme Akışı

### Downlink (Network → UE)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      DOWNLINK SDAP İŞLEME                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UPF'den gelen IP paketi (N3 tünelinde QFI bilgisi var)                   │
│                    │                                                       │
│                    ▼                                                       │
│   gNB SDAP Entity                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                 │      │
│   │  1. QFI'ya bak (GTP-U header'dan)                              │      │
│   │                    │                                            │      │
│   │                    ▼                                            │      │
│   │  2. QFI → DRB mapping tablosuna bak                            │      │
│   │     ┌────────────────────────────────────┐                     │      │
│   │     │ QFI=1 → DRB 1                      │                     │      │
│   │     │ QFI=5 → DRB 2                      │                     │      │
│   │     │ QFI=9 → DRB 3                      │                     │      │
│   │     └────────────────────────────────────┘                     │      │
│   │                    │                                            │      │
│   │                    ▼                                            │      │
│   │  3. SDAP header ekle (D/C=1, RDI, RQI, QFI)                    │      │
│   │                    │                                            │      │
│   │                    ▼                                            │      │
│   │  4. İlgili DRB'nin PDCP entity'sine ver                        │      │
│   │                                                                 │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                    │                                                       │
│                    ▼                                                       │
│   PDCP → RLC → MAC → PHY → Radyo                                           │
│                    │                                                       │
│                    ▼                                                       │
│   UE SDAP Entity                                                           │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  1. SDAP header oku                                            │      │
│   │  2. RQI=1 ise, RQoS rule oluştur                               │      │
│   │  3. Header'ı çıkar                                             │      │
│   │  4. IP paketini üst katmana ver                                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Uplink (UE → Network)

```
   Uygulamadan gelen IP paketi
                    │
                    ▼
   UE SDAP Entity
   ┌─────────────────────────────────────────────────────────────────┐
   │                                                                 │
   │  1. IP paketine bak (src/dst IP, port, protocol)               │
   │                    │                                            │
   │                    ▼                                            │
   │  2. QoS Rule'lara bak (RQoS veya network tarafından sağlanan)  │
   │     ┌────────────────────────────────────────────────────────┐  │
   │     │ Rule 1: dst=Server1_IP, port=443 → QFI=5              │  │
   │     │ Rule 2: dst=Video_IP, port=* → QFI=2                  │  │
   │     │ Default: QFI=9                                         │  │
   │     └────────────────────────────────────────────────────────┘  │
   │                    │                                            │
   │                    ▼                                            │
   │  3. QFI belirlendi (örn: QFI=5)                                │
   │                    │                                            │
   │                    ▼                                            │
   │  4. QFI → DRB mapping tablosuna bak → DRB 2                    │
   │                    │                                            │
   │                    ▼                                            │
   │  5. SDAP header ekle (opsiyonel, konfigürasyona bağlı)         │
   │                    │                                            │
   │                    ▼                                            │
   │  6. DRB 2'nin PDCP entity'sine ver                             │
   │                                                                 │
   └─────────────────────────────────────────────────────────────────┘
```

---

## SDAP Konfigürasyonu

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SDAP KONFİGÜRASYONU (RRC)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   RRCReconfiguration mesajı ile SDAP konfigürasyonu:                       │
│                                                                             │
│   SDAP-Config ::= SEQUENCE {                                               │
│       pdu-Session                  PDU-SessionID,                          │
│       sdap-HeaderDL               ENUMERATED {present, absent},            │
│       sdap-HeaderUL               ENUMERATED {present, absent},            │
│       defaultDRB                  BOOLEAN,                                 │
│       mappedQoS-FlowsToAdd        SEQUENCE OF QFI (0..63),                 │
│       mappedQoS-FlowsToRelease    SEQUENCE OF QFI (0..63)                  │
│   }                                                                        │
│                                                                             │
│   Örnek:                                                                   │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │ pdu-Session = 1                                                  │     │
│   │ sdap-HeaderDL = present                                          │     │
│   │ sdap-HeaderUL = absent   (UL'de header yok, sadece data)         │     │
│   │ defaultDRB = true        (Bu DRB, default QoS Flow için)         │     │
│   │ mappedQoS-FlowsToAdd = {1, 5, 9}                                 │     │
│   │                          (QFI 1, 5, 9 bu DRB'ye map edildi)      │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G QoS Karşılaştırması

| Özellik | LTE (EPC) | 5G (5GC) |
|---------|-----------|----------|
| **QoS Birimi** | Bearer (EPS Bearer) | QoS Flow |
| **QoS Tanımlayıcı** | QCI (4 bit) | 5QI/QFI (6 bit) |
| **Maksimum Sayı** | 11 QCI | 64 QoS Flow |
| **Mapping Katmanı** | Yok (bearer = QoS) | SDAP |
| **Reflective QoS** | Yok | Var |
| **DRB Kullanımı** | 1 Bearer = 1 DRB | N QoS Flow = 1 DRB |
| **Esneklik** | Düşük | Yüksek |
| **Signaling** | Her QoS için bearer setup | Mapping değişikliği yeterli |

---

## Gerçek Hayat Senaryosu

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   VIDEO KONFERANS SENARYOSU                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Zoom/Teams görüşmesi:                                                    │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                       PDU Session                               │      │
│   │                                                                 │      │
│   │   ┌──────────────┐                                              │      │
│   │   │ Audio Stream │                                              │      │
│   │   │ QFI=1 (5QI=1)│ ─────────────────┐                          │      │
│   │   │ GBR, 100ms   │                  │                          │      │
│   │   └──────────────┘                  │                          │      │
│   │                                     ├──────► DRB 1 (GBR)       │      │
│   │   ┌──────────────┐                  │        Öncelikli         │      │
│   │   │ Video Stream │                  │                          │      │
│   │   │ QFI=2 (5QI=2)│ ─────────────────┘                          │      │
│   │   │ GBR, 150ms   │                                              │      │
│   │   └──────────────┘                                              │      │
│   │                                                                 │      │
│   │   ┌──────────────┐                                              │      │
│   │   │ Screen Share │                                              │      │
│   │   │ QFI=6 (5QI=6)│ ─────────────────────────► DRB 2 (Non-GBR)  │      │
│   │   │ Non-GBR      │                                              │      │
│   │   └──────────────┘                                              │      │
│   │                                                                 │      │
│   │   ┌──────────────┐                                              │      │
│   │   │ Chat/File    │                                              │      │
│   │   │ QFI=9 (5QI=9)│ ─────────────────────────► DRB 3 (Best Eff) │      │
│   │   │ Best Effort  │                                              │      │
│   │   └──────────────┘                                              │      │
│   │                                                                 │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SDAP'ın Rolü:                                                            │
│   • Her paket türü için doğru QFI atama                                    │
│   • GBR trafik (ses/video) için DRB 1'e yönlendirme                        │
│   • Bant genişliği daraldığında chat/file etkilenir, ses/video korunur     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [PDCP Katmanı](05-pdcp-layer.md) - Alt katman
- [IP/TCP/UDP](07-ip-tcp-udp.md) - Üst katman
- [5G Mimarisi](../02-ARCHITECTURE/02-5g-overview.md) - Genel 5G yapısı
- [Stack Genel Bakış](01-stack-overview.md) - Tüm katmanlar

---

## Referanslar

- 3GPP TS 37.324: Service Data Adaptation Protocol (SDAP)
- 3GPP TS 23.501: 5G System Architecture (QoS Framework)
- 3GPP TS 23.503: Policy and Charging Control (5QI definitions)

---

*SDAP katmanı, 5G'nin esnek QoS mimarisinin temel taşıdır. QoS Flow konsepti sayesinde tek bir DRB üzerinden birden fazla QoS seviyesi taşınabilir.*
