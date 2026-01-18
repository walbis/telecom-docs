# LTE/4G Ağ Mimarisi Genel Bakış

## Özet
LTE (Long Term Evolution), 3GPP tarafından standartlaştırılan 4. nesil (4G) mobil iletişim teknolojisidir. Tamamen IP tabanlı bir mimari sunar ve yüksek hız, düşük gecikme hedefler.

## İlgili Terimler
[LTE](../01-GLOSSARY.md#lte), [EPC](../01-GLOSSARY.md#epc), [EPS](../01-GLOSSARY.md#eps), [eNodeB](../01-GLOSSARY.md#enodeb-enb), [UE](../01-GLOSSARY.md#ue)

---

## Genel Mimari Diyagramı

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                         LTE/EPS MİMARİSİ                                                │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐  │
│   │                                    E-UTRAN (Radyo Erişim Ağı)                                    │  │
│   │                                                                                                  │  │
│   │     ┌──────────┐         ┌──────────┐         ┌──────────┐         ┌──────────┐                │  │
│   │     │    UE    │         │    UE    │         │    UE    │         │    UE    │                │  │
│   │     │ (Telefon)│         │ (Tablet) │         │ (Modem)  │         │(Telefon) │                │  │
│   │     └────┬─────┘         └────┬─────┘         └────┬─────┘         └────┬─────┘                │  │
│   │          │ Uu                 │ Uu                 │ Uu                 │ Uu                   │  │
│   │          │ (Hava)             │                    │                    │                      │  │
│   │          ▼                    ▼                    ▼                    ▼                      │  │
│   │     ┌─────────────────────────────────────────────────────────────────────────┐                │  │
│   │     │                           eNodeB Cluster                                 │                │  │
│   │     │   ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐          │                │  │
│   │     │   │ eNodeB  │◄───►│ eNodeB  │◄───►│ eNodeB  │◄───►│ eNodeB  │          │                │  │
│   │     │   │  (Baz)  │ X2  │  (Baz)  │ X2  │  (Baz)  │ X2  │  (Baz)  │          │                │  │
│   │     │   └────┬────┘     └────┬────┘     └────┬────┘     └────┬────┘          │                │  │
│   │     │        │               │               │               │               │                │  │
│   │     └────────│───────────────│───────────────│───────────────│───────────────┘                │  │
│   │              │               │               │               │                                 │  │
│   └──────────────│───────────────│───────────────│───────────────│─────────────────────────────────┘  │
│                  │ S1-MME        │ S1-U          │               │                                    │
│                  │ (Kontrol)     │ (Veri)        │               │                                    │
│                  ▼               ▼               ▼               ▼                                    │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐  │
│   │                                      EPC (Çekirdek Ağ)                                           │  │
│   │                                                                                                  │  │
│   │   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │  │
│   │   │                              Kontrol Düzlemi (Control Plane)                             │   │  │
│   │   │                                                                                          │   │  │
│   │   │     ┌─────────┐          ┌─────────┐          ┌─────────┐          ┌─────────┐          │   │  │
│   │   │     │   MME   │◄────────►│   HSS   │          │  PCRF   │          │   EIR   │          │   │  │
│   │   │     │         │   S6a    │         │          │         │          │         │          │   │  │
│   │   │     │Mobilite │          │ Abone   │          │Politika │          │ Cihaz   │          │   │  │
│   │   │     │Yönetimi │          │   DB    │          │ Kurallar│          │Kontrolü │          │   │  │
│   │   │     └────┬────┘          └─────────┘          └────┬────┘          └─────────┘          │   │  │
│   │   │          │                                         │                                     │   │  │
│   │   └──────────│─────────────────────────────────────────│─────────────────────────────────────┘   │  │
│   │              │ S11                                     │ Gx                                      │  │
│   │              ▼                                         ▼                                         │  │
│   │   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │  │
│   │   │                              Kullanıcı Düzlemi (User Plane)                              │   │  │
│   │   │                                                                                          │   │  │
│   │   │     ┌─────────┐                               ┌─────────┐          ┌─────────┐          │   │  │
│   │   │     │   SGW   │◄─────────────────────────────►│   PGW   │◄────────►│   NAT   │          │   │  │
│   │   │     │         │           S5/S8               │         │          │         │          │   │  │
│   │   │     │ Serving │                               │   PDN   │          │         │          │   │  │
│   │   │     │ Gateway │                               │ Gateway │          │         │          │   │  │
│   │   │     └─────────┘                               └────┬────┘          └────┬────┘          │   │  │
│   │   │                                                    │ SGi                │               │   │  │
│   │   └────────────────────────────────────────────────────│────────────────────│───────────────┘   │  │
│   │                                                        │                    │                    │  │
│   └────────────────────────────────────────────────────────│────────────────────│────────────────────┘  │
│                                                            ▼                    ▼                       │
│                                                   ┌─────────────────────────────────┐                   │
│                                                   │         İNTERNET / IMS          │                   │
│                                                   │    (Dış Ağlar / Ses Servisleri) │                   │
│                                                   └─────────────────────────────────┘                   │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Ana Bileşenler

### E-UTRAN (Evolved UMTS Terrestrial Radio Access Network)

| Bileşen | Açıklama |
|---------|----------|
| **UE** | Kullanıcı cihazı (telefon, tablet, modem) |
| **eNodeB** | Baz istasyonu - radyo kaynakları yönetimi, scheduling, HARQ |

### EPC (Evolved Packet Core)

| Bileşen | Görev | Arayüzler |
|---------|-------|-----------|
| **MME** | Kontrol düzlemi yönetimi, kimlik doğrulama, handover | S1-MME, S6a, S11 |
| **HSS** | Abone veritabanı, kimlik bilgileri, QoS profilleri | S6a |
| **SGW** | Veri yönlendirme, handover anchor, lawful intercept | S1-U, S5/S8, S11 |
| **PGW** | İnternet çıkışı, IP adresi atama, NAT, tarife uygulama | S5/S8, SGi, Gx |
| **PCRF** | Politika kuralları, QoS yönetimi, tarife entegrasyonu | Gx, Gy |
| **EIR** | IMEI kontrolü, çalıntı cihaz tespiti | S13 |

---

## Arayüzler ve Protokoller

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ARAYÜZ HARİTASI                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE ◄──── Uu ────► eNodeB ◄──── X2 ────► eNodeB                           │
│                        │                                                    │
│                        │                                                    │
│              ┌─────────┴─────────┐                                          │
│              │                   │                                          │
│           S1-MME              S1-U                                          │
│           (SCTP)             (GTP-U)                                        │
│              │                   │                                          │
│              ▼                   ▼                                          │
│            MME                 SGW                                          │
│              │                   │                                          │
│           S6a                 S5/S8                                         │
│         (Diameter)           (GTP-U)                                        │
│              │                   │                                          │
│              ▼                   ▼                                          │
│            HSS                 PGW ◄──── Gx ────► PCRF                     │
│                                  │     (Diameter)                           │
│                                SGi                                          │
│                                  │                                          │
│                                  ▼                                          │
│                              İnternet                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Arayüz Detayları

| Arayüz | Uç Noktalar | Protokol | Görev |
|--------|-------------|----------|-------|
| **Uu** | UE ↔ eNodeB | LTE-Uu (radyo) | Hava arayüzü |
| **X2** | eNodeB ↔ eNodeB | X2AP/SCTP | Handover, interference yönetimi |
| **S1-MME** | eNodeB ↔ MME | S1AP/SCTP | Kontrol mesajları |
| **S1-U** | eNodeB ↔ SGW | GTP-U/UDP | Kullanıcı verisi |
| **S5/S8** | SGW ↔ PGW | GTP-U/UDP | Kullanıcı verisi (operatör içi/arası) |
| **S6a** | MME ↔ HSS | Diameter | Abone bilgisi, kimlik doğrulama |
| **S11** | MME ↔ SGW | GTP-C | Bearer yönetimi |
| **Gx** | PGW ↔ PCRF | Diameter | Politika kuralları |
| **SGi** | PGW ↔ İnternet | IP | Dış ağ bağlantısı |

---

## Kontrol ve Kullanıcı Düzlemi Ayrımı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   KONTROL DÜZLEMİ (Control Plane)                                          │
│   ─────────────────────────────────                                         │
│   • Sinyalizasyon mesajları                                                │
│   • Attach/Detach prosedürleri                                             │
│   • Kimlik doğrulama                                                       │
│   • Bearer yönetimi                                                        │
│   • Handover koordinasyonu                                                 │
│   • Paging                                                                  │
│                                                                             │
│   UE ◄────► eNodeB ◄────► MME ◄────► HSS                                  │
│       RRC     S1-AP      S6a                                               │
│       NAS (şeffaf geçiş)                                                   │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   KULLANICI DÜZLEMİ (User Plane)                                           │
│   ───────────────────────────────                                           │
│   • Kullanıcı verisi (IP paketleri)                                        │
│   • Web trafiği, video, ses                                                │
│   • QoS uygulaması                                                         │
│                                                                             │
│   UE ◄────► eNodeB ◄────► SGW ◄────► PGW ◄────► İnternet                  │
│       PDCP     GTP-U      GTP-U      IP                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Bearer Kavramı

LTE'de veri akışları **bearer** üzerinden taşınır:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EPS BEARER MİMARİSİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                        EPS Bearer                                    │  │
│   │                                                                      │  │
│   │   UE ◄──────────────────────────────────────────────────────► PGW   │  │
│   │                                                                      │  │
│   │   ┌───────────────────────────┐  ┌───────────────────────────┐      │  │
│   │   │      Radio Bearer         │  │       S5 Bearer           │      │  │
│   │   │   (UE ↔ eNodeB)          │  │   (SGW ↔ PGW)             │      │  │
│   │   └───────────────────────────┘  └───────────────────────────┘      │  │
│   │                                                                      │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │                   S1 Bearer (eNodeB ↔ SGW)                   │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Bearer Türleri:                                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  GBR (Guaranteed Bit Rate)     │  Non-GBR                          │  │
│   │  ─────────────────────────────  │  ────────                         │  │
│   │  • VoLTE (QCI 1)               │  • Internet (QCI 9)               │  │
│   │  • Video call (QCI 2)          │  • Best effort                    │  │
│   │  • Garantili bant genişliği    │  • Garanti yok                    │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE Bağlantı Kurulumu (Attach)

```
┌────────┐         ┌────────┐         ┌────────┐         ┌────────┐         ┌────────┐
│   UE   │         │ eNodeB │         │  MME   │         │  HSS   │         │SGW/PGW │
└───┬────┘         └───┬────┘         └───┬────┘         └───┬────┘         └───┬────┘
    │                  │                  │                  │                  │
    │ 1. RRC Connection│                  │                  │                  │
    │     Request      │                  │                  │                  │
    │─────────────────►│                  │                  │                  │
    │                  │                  │                  │                  │
    │◄─────────────────│                  │                  │                  │
    │  RRC Connection  │                  │                  │                  │
    │     Setup        │                  │                  │                  │
    │                  │                  │                  │                  │
    │ 2. Attach Request│                  │                  │                  │
    │   (IMSI, ...)    │                  │                  │                  │
    │─────────────────►│─────────────────►│                  │                  │
    │                  │    S1-AP         │                  │                  │
    │                  │                  │                  │                  │
    │                  │                  │ 3. Auth Request  │                  │
    │                  │                  │─────────────────►│                  │
    │                  │                  │                  │                  │
    │                  │                  │◄─────────────────│                  │
    │                  │                  │  Auth Response   │                  │
    │                  │                  │  (RAND, AUTN,    │                  │
    │                  │                  │   XRES, KASME)   │                  │
    │                  │                  │                  │                  │
    │◄─────────────────│◄─────────────────│ 4. Auth Challenge│                  │
    │                  │                  │                  │                  │
    │─────────────────►│─────────────────►│ 5. Auth Response │                  │
    │      (RES)       │                  │    (RES)         │                  │
    │                  │                  │                  │                  │
    │                  │                  │══════════════════│                  │
    │                  │                  │  RES == XRES?    │                  │
    │                  │                  │     ✓ OK         │                  │
    │                  │                  │══════════════════│                  │
    │                  │                  │                  │                  │
    │                  │                  │ 6. Create Session│                  │
    │                  │                  │     Request      │                  │
    │                  │                  │─────────────────────────────────────►
    │                  │                  │                  │                  │
    │                  │                  │◄─────────────────────────────────────
    │                  │                  │  Create Session  │                  │
    │                  │                  │    Response      │                  │
    │                  │                  │  (IP adresi)     │                  │
    │                  │                  │                  │                  │
    │◄─────────────────│◄─────────────────│ 7. Attach Accept │                  │
    │                  │  Initial Context │                  │                  │
    │                  │     Setup        │                  │                  │
    │                  │                  │                  │                  │
    │─────────────────►│─────────────────►│ 8. Attach Complete                 │
    │                  │                  │                  │                  │
    │                  │                  │                  │                  │
    ════════════════════════════════════════════════════════════════════════════
                                BAĞLANTI KURULDU
                           UE artık internete erişebilir
```

---

## Teknik Özellikler

| Parametre | Değer |
|-----------|-------|
| Pik hız (DL) | 300 Mbps (Cat 6), 1 Gbps (Cat 16+) |
| Pik hız (UL) | 75 Mbps (Cat 6) |
| Gecikme (RTT) | 10-20 ms |
| Bant genişliği | 1.4, 3, 5, 10, 15, 20 MHz |
| Dupleks | FDD veya TDD |
| Modülasyon | QPSK, 16-QAM, 64-QAM, 256-QAM |
| Çoklu erişim | DL: OFDMA, UL: SC-FDMA |

---

## Gerçek Hayat Senaryosu

**Senaryo:** Telefon açıldı, YouTube videosu izleniyor

```
1. Telefon açılır
   └─► Frekans bantlarını tarar
   └─► En güçlü eNodeB'yi bulur
   └─► RRC bağlantısı kurar

2. Attach prosedürü
   └─► IMSI gönderilir
   └─► HSS'ten kimlik doğrulaması
   └─► IP adresi alınır (PGW'den)
   └─► Default bearer kurulur (QCI 9)

3. YouTube uygulaması açılır
   └─► DNS sorgusu (PGW üzerinden)
   └─► TCP bağlantısı (Google sunucularına)
   └─► Video akışı başlar

4. Video akışı sırasında
   └─► Downlink: eNodeB sürekli scheduling yapar
   └─► UE CQI raporları gönderir
   └─► Adaptif modülasyon (sinyal kalitesine göre)
   └─► Handover (hareket halindeyse)
```

---

## İlgili Dokümanlar

- [5G Mimarisi](02-5g-overview.md) - 5G ile karşılaştırma
- [Çekirdek Ağ Detayları](03-core-network.md) - MME, HSS, SGW, PGW detayları
- [RAN Detayları](04-ran.md) - eNodeB detayları
- [Protokol Stack](../03-PROTOCOL-STACK/01-stack-overview.md) - Protokol katmanları

---

## Referanslar

- 3GPP TS 23.401 - GPRS enhancements for E-UTRAN access
- 3GPP TS 36.300 - E-UTRA and E-UTRAN Overall description
- 3GPP TS 36.401 - E-UTRAN Architecture description
