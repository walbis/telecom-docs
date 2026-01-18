# Telekomünikasyon Dokümantasyonu

Bu dokümantasyon, mobil ağ teknolojileri (LTE/4G, 5G NR), kablolu ağlar (Ethernet, Fiber/GPON) ve ilgili protokol stack'leri hakkında kapsamlı bir referans kaynağıdır.

---

## Hızlı Başlangıç

| Hedefiniz | Başlangıç Noktası |
|-----------|-------------------|
| Bir terimin ne anlama geldiğini öğrenmek | [Sözlük (Glossary)](01-GLOSSARY.md) |
| LTE/4G mimarisini anlamak | [LTE Genel Bakış](02-ARCHITECTURE/01-lte-overview.md) |
| 5G'nin LTE'den farkını görmek | [LTE vs 5G Karşılaştırması](07-COMPARISON/01-lte-vs-5g.md) |
| Protokol katmanlarını öğrenmek | [Protokol Stack Genel Bakış](03-PROTOCOL-STACK/01-stack-overview.md) |
| Hızlı referansa ihtiyaç duymak | [Cheat Sheet](09-CHEATSHEETS/01-quick-reference.md) |

---

## Doküman Haritası

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              DOKÜMAN HİYERARŞİSİ                                │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────────┐                                                           │
│  │   00-INDEX      │◄─── Şu anda buradasınız                                   │
│  └────────┬────────┘                                                           │
│           │                                                                     │
│           ▼                                                                     │
│  ┌─────────────────┐                                                           │
│  │  01-GLOSSARY    │ ← Tüm terimler ve kısaltmalar                            │
│  └────────┬────────┘                                                           │
│           │                                                                     │
│     ┌─────┴─────┬───────────┬───────────┬───────────┬───────────┐             │
│     ▼           ▼           ▼           ▼           ▼           ▼             │
│ ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐             │
│ │  02   │  │  03   │  │  04   │  │  05   │  │  06   │  │  07   │             │
│ │ARCHIT.│  │PROTOCOL│ │ RADIO │  │SECURITY│ │TIMING │  │COMPARE│             │
│ └───┬───┘  └───┬───┘  └───┬───┘  └───┬───┘  └───────┘  └───┬───┘             │
│     │          │          │          │                      │                  │
│     ▼          ▼          ▼          ▼                      ▼                  │
│  Mimari     Protokol    Radyo    Güvenlik              Karşılştrm            │
│  Detaylar   Katmanlar   Teknik   Detaylar              Tabloları              │
│                                                                                 │
│           ┌─────────────────┐    ┌─────────────────┐                          │
│           │  08-DIAGRAMS    │    │ 09-CHEATSHEETS  │                          │
│           │  Görsel Şemalar │    │  Hızlı Referans │                          │
│           └─────────────────┘    └─────────────────┘                          │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## İçindekiler

### [01 - Sözlük (Glossary)](01-GLOSSARY.md)
Tüm teknik terimlerin ve kısaltmaların alfabetik listesi.
- 100+ terim
- Her terim için kısa açıklama
- İlgili dokümanlara referanslar

---

### 02 - Mimari (Architecture)

| Doküman | Açıklama |
|---------|----------|
| [01-lte-overview.md](02-ARCHITECTURE/01-lte-overview.md) | LTE/EPC ağ mimarisi genel bakış |
| [02-5g-overview.md](02-ARCHITECTURE/02-5g-overview.md) | 5G SA/NSA mimarisi |
| [03-core-network.md](02-ARCHITECTURE/03-core-network.md) | Çekirdek ağ bileşenleri (MME, HSS, SGW, PGW, AMF, SMF, UPF) |
| [04-ran.md](02-ARCHITECTURE/04-ran.md) | Radyo Erişim Ağı (eNodeB, gNB) |

---

### 03 - Protokol Stack

| Doküman | Açıklama |
|---------|----------|
| [01-stack-overview.md](03-PROTOCOL-STACK/01-stack-overview.md) | Tüm katmanların genel bakışı |
| [02-phy-layer.md](03-PROTOCOL-STACK/02-phy-layer.md) | Fiziksel katman (PHY) - Modülasyon, OFDMA |
| [03-mac-layer.md](03-PROTOCOL-STACK/03-mac-layer.md) | MAC katmanı - Scheduling, HARQ |
| [04-rlc-layer.md](03-PROTOCOL-STACK/04-rlc-layer.md) | RLC katmanı - Segmentation, ARQ |
| [05-pdcp-layer.md](03-PROTOCOL-STACK/05-pdcp-layer.md) | PDCP katmanı - Şifreleme, ROHC |
| [06-sdap-layer.md](03-PROTOCOL-STACK/06-sdap-layer.md) | SDAP katmanı (5G) - QoS Flow mapping |
| [07-ip-tcp-udp.md](03-PROTOCOL-STACK/07-ip-tcp-udp.md) | IP, TCP, UDP protokolleri |

---

### 04 - Radyo Teknikleri

| Doküman | Açıklama |
|---------|----------|
| [01-modulation.md](04-RADIO/01-modulation.md) | Modülasyon teknikleri (QAM, QPSK, OFDMA) |
| [02-power-control.md](04-RADIO/02-power-control.md) | Güç kontrolü (Open/Closed loop, TPC) |
| [03-cell-selection.md](04-RADIO/03-cell-selection.md) | Hücre seçimi ve Handover |
| [04-error-correction.md](04-RADIO/04-error-correction.md) | Hata düzeltme (FEC, HARQ, ARQ) |

---

### 05 - Güvenlik

| Doküman | Açıklama |
|---------|----------|
| [01-authentication.md](05-SECURITY/01-authentication.md) | Kimlik doğrulama (SIM, IMSI, AKA) |
| [02-encryption.md](05-SECURITY/02-encryption.md) | Şifreleme (AES, SNOW3G, ZUC) |

---

### 06 - Zaman Senkronizasyonu

| Doküman | Açıklama |
|---------|----------|
| [01-gps-ptp-synce.md](06-TIMING-SYNC/01-gps-ptp-synce.md) | GPS, PTP, SyncE senkronizasyon yöntemleri |

---

### 07 - Karşılaştırmalar

| Doküman | Açıklama |
|---------|----------|
| [01-lte-vs-5g.md](07-COMPARISON/01-lte-vs-5g.md) | LTE ve 5G NR karşılaştırması |
| [02-wireless-vs-wired.md](07-COMPARISON/02-wireless-vs-wired.md) | Kablosuz vs Kablolu iletişim |
| [03-ethernet-fiber-gpon.md](07-COMPARISON/03-ethernet-fiber-gpon.md) | Ethernet, Fiber, GPON detayları |

---

### 08 - Diyagramlar

| Doküman | Açıklama |
|---------|----------|
| [01-full-architecture.md](08-DIAGRAMS/01-full-architecture.md) | Tam mimari diyagramı |
| [02-protocol-comparison.md](08-DIAGRAMS/02-protocol-comparison.md) | Protokol karşılaştırma tablosu |
| [03-data-flow.md](08-DIAGRAMS/03-data-flow.md) | Veri akış diyagramları |

---

### 09 - Hızlı Referans (Cheat Sheets)

| Doküman | Açıklama |
|---------|----------|
| [01-quick-reference.md](09-CHEATSHEETS/01-quick-reference.md) | Tek sayfada tüm temel bilgiler |
| [02-troubleshooting.md](09-CHEATSHEETS/02-troubleshooting.md) | Sorun giderme rehberi |

---

## Önerilen Okuma Sırası

### Yeni Başlayanlar İçin
1. [Sözlük](01-GLOSSARY.md) - Terimlerle tanışın
2. [LTE Genel Bakış](02-ARCHITECTURE/01-lte-overview.md) - Büyük resmi görün
3. [Protokol Stack Genel Bakış](03-PROTOCOL-STACK/01-stack-overview.md) - Katmanları anlayın
4. [Hızlı Referans](09-CHEATSHEETS/01-quick-reference.md) - Özet bilgiler

### Derinlemesine Öğrenmek İsteyenler
1. Yukarıdaki sırayla başlayın
2. Her protokol katmanını sırasıyla okuyun (PHY → MAC → RLC → PDCP → SDAP)
3. Radyo teknikleri dokümanlarını inceleyin
4. Karşılaştırma tablolarını gözden geçirin

### 5G'ye Odaklanmak İsteyenler
1. [LTE Genel Bakış](02-ARCHITECTURE/01-lte-overview.md) - Temeli anlayın
2. [5G Genel Bakış](02-ARCHITECTURE/02-5g-overview.md) - 5G mimarisi
3. [LTE vs 5G](07-COMPARISON/01-lte-vs-5g.md) - Farkları görün
4. [SDAP Katmanı](03-PROTOCOL-STACK/06-sdap-layer.md) - 5G'ye özel katman

---

## Katkıda Bulunma

Bu dokümanlar sürekli güncellenebilir. Her dokümanda referans olarak 3GPP spesifikasyonları belirtilmiştir.

---

## Versiyon

| Tarih | Versiyon | Açıklama |
|-------|----------|----------|
| 2026-01-19 | 1.0 | İlk sürüm |

---

*Bu dokümantasyon, LTE/4G ve 5G mobil ağ teknolojilerini anlamak isteyen mühendisler, öğrenciler ve teknoloji meraklıları için hazırlanmıştır.*
