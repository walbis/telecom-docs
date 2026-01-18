# LTE vs 5G NR Karşılaştırması

## Özet

LTE (4G) ve 5G NR, 3GPP tarafından standartlaştırılmış mobil ağ teknolojileridir. 5G, LTE'ye göre daha yüksek hız, düşük gecikme ve daha fazla cihaz kapasitesi sunar.

---

## Temel Farklar

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        LTE vs 5G NR ÖZET                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   │ Özellik          │ LTE (4G)           │ 5G NR                 │        │
│   ├──────────────────┼────────────────────┼───────────────────────┤        │
│   │ Tepe Hız (DL)    │ 1 Gbps             │ 20 Gbps               │        │
│   │ Gecikme          │ 10-30 ms           │ 1-5 ms                │        │
│   │ Bağlantı Yoğun.  │ 100K cihaz/km²     │ 1M cihaz/km²          │        │
│   │ Frekans          │ <6 GHz             │ <6 GHz + 24-52 GHz    │        │
│   │ Bant Genişliği   │ Max 20 MHz/CC      │ Max 100/400 MHz       │        │
│   │ MIMO             │ 8×8                │ 256×256 (Massive)     │        │
│   │ Modülasyon       │ 256-QAM            │ 1024-QAM              │        │
│   │ Duplex           │ FDD, TDD           │ FDD, TDD, Dynamic     │        │
│   │ Kullanım         │ eMBB               │ eMBB + URLLC + mMTC   │        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Mimari Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        MİMARİ KARŞILAŞTIRMASI                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE (EPC):                           5G (5GC):                           │
│   ──────────                           ──────────                          │
│                                                                             │
│   ┌──────────────────────┐             ┌──────────────────────┐            │
│   │        MME           │      →      │  AMF        SMF      │            │
│   │  (Mobilite+Session)  │             │  (Mobilite) (Session)│            │
│   └──────────────────────┘             └──────────────────────┘            │
│                                                                             │
│   ┌──────────────────────┐             ┌──────────────────────┐            │
│   │        HSS           │      →      │  UDM    AUSF    UDR  │            │
│   │   (Abone + Auth)     │             │ (Abone) (Auth) (Data)│            │
│   └──────────────────────┘             └──────────────────────┘            │
│                                                                             │
│   ┌──────────────────────┐             ┌──────────────────────┐            │
│   │     SGW + PGW        │      →      │        UPF           │            │
│   │   (User Plane)       │             │   (User Plane)       │            │
│   └──────────────────────┘             └──────────────────────┘            │
│                                                                             │
│   ┌──────────────────────┐             ┌──────────────────────┐            │
│   │        PCRF          │      →      │        PCF           │            │
│   │     (Politika)       │             │     (Politika)       │            │
│   └──────────────────────┘             └──────────────────────┘            │
│                                                                             │
│   YENİ (5G'de):                                                            │
│   ┌──────────────────────┐                                                 │
│   │  NRF (Network Repository Function)                                     │
│   │  NSSF (Network Slice Selection Function)                               │
│   │  SEPP (Security Edge Protection Proxy)                                 │
│   └──────────────────────┘                                                 │
│                                                                             │
│   Temel Fark:                                                              │
│   • LTE: Geleneksel, monolitik NE'ler                                      │
│   • 5G: Service-Based Architecture (SBA), mikroservisler                   │
│   • 5G: Control/User Plane tam ayrımı (CUPS)                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Protokol Stack Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROTOKOL STACK KARŞILAŞTIRMASI                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   User Plane:                                                              │
│                                                                             │
│   LTE:                             5G NR:                                  │
│   ┌─────────────────────┐          ┌─────────────────────┐                 │
│   │        IP           │          │        IP           │                 │
│   ├─────────────────────┤          ├─────────────────────┤                 │
│   │                     │          │       SDAP          │ ← YENİ          │
│   │                     │          ├─────────────────────┤                 │
│   │       PDCP          │          │       PDCP          │                 │
│   ├─────────────────────┤          ├─────────────────────┤                 │
│   │        RLC          │          │        RLC          │                 │
│   ├─────────────────────┤          ├─────────────────────┤                 │
│   │        MAC          │          │        MAC          │                 │
│   ├─────────────────────┤          ├─────────────────────┤                 │
│   │        PHY          │          │        PHY          │                 │
│   └─────────────────────┘          └─────────────────────┘                 │
│                                                                             │
│   Katman Bazlı Farklar:                                                    │
│   ─────────────────────                                                    │
│   │ Katman │ LTE Özelliği       │ 5G NR Özelliği             │            │
│   ├────────┼────────────────────┼────────────────────────────┤            │
│   │ SDAP   │ Yok                │ QoS Flow ↔ DRB mapping     │            │
│   │ PDCP   │ 12-bit SN          │ 12/18-bit SN, duplication  │            │
│   │ RLC    │ 10-bit SN          │ 12/18-bit SN               │            │
│   │ MAC    │ 8 HARQ process     │ 16 HARQ process            │            │
│   │ PHY    │ Turbo codes        │ LDPC + Polar codes         │            │
│   │ PHY    │ 15 kHz SCS sabit   │ 15-240 kHz SCS esnek       │            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Fiziksel Katman Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Subcarrier Spacing** | 15 kHz (sabit) | 15/30/60/120/240 kHz |
| **FFT Size** | Max 2048 | Max 4096 |
| **Max Bandwidth/CC** | 20 MHz | 100 MHz (FR1), 400 MHz (FR2) |
| **Modülasyon (DL)** | QPSK - 256QAM | QPSK - 1024QAM |
| **Modülasyon (UL)** | QPSK - 64QAM | QPSK - 256QAM |
| **Kanal Kodlama (Data)** | Turbo | LDPC |
| **Kanal Kodlama (Ctrl)** | Convolutional | Polar |
| **MIMO (Max)** | 8×8 | 256×256 (Massive MIMO) |
| **Beamforming** | Temel | Gelişmiş 3D |
| **TTI** | 1 ms (sabit) | Mini-slot (0.125 ms+) |

---

## Frekans Bantları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        FREKANS BANTLARI                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Frekans ────────────────────────────────────────────────────────────────► │
│                                                                             │
│   LTE:                                                                     │
│   ├──────────────────────────────────────────────────────────►             │
│   │    450 MHz    900 MHz    1.8 GHz    2.6 GHz                            │
│   │      └────────────┴─────────────┴──────────┘                           │
│   │                    < 6 GHz                                              │
│   │                                                                        │
│   5G NR:                                                                   │
│   ├──────────────────────────────────────────────────────────────────────► │
│   │    600 MHz   3.5 GHz   6 GHz       28 GHz        52 GHz               │
│   │      └─────────┴─────────┘            └───────────┴───────┘            │
│   │         FR1 (Sub-6)                     FR2 (mmWave)                   │
│   │                                                                        │
│                                                                             │
│   FR1 (Frequency Range 1): 410 MHz - 7.125 GHz                             │
│   • Geniş kapsama                                                          │
│   • Mevcut LTE bantları + yeni bantlar                                     │
│   • n77, n78 (3.3-3.8 GHz) en yaygın 5G bantları                           │
│                                                                             │
│   FR2 (Frequency Range 2): 24.25 GHz - 52.6 GHz                            │
│   • mmWave (milimetre dalga)                                               │
│   • Çok yüksek kapasite                                                    │
│   • Kısa menzil (100-500 m)                                                │
│   • Dense urban için                                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Gecikme (Latency)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        GECİKME KARŞILAŞTIRMASI                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE Gecikme Bileşenleri:                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ UE Processing: 3 ms                                                 │  │
│   │ Air Interface: 4 ms (HARQ RTT)                                      │  │
│   │ eNB Processing: 2 ms                                                │  │
│   │ Backhaul: 1-5 ms                                                    │  │
│   │ Core Network: 2-5 ms                                                │  │
│   │ ───────────────────────                                             │  │
│   │ Toplam: 10-20 ms (tipik)                                            │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   5G NR Gecikme Bileşenleri:                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ UE Processing: 0.5 ms                                               │  │
│   │ Air Interface: 1 ms (mini-slot)                                     │  │
│   │ gNB Processing: 0.5 ms                                              │  │
│   │ Backhaul: 0.5 ms (edge computing)                                   │  │
│   │ Core Network: 0.5 ms (edge)                                         │  │
│   │ ───────────────────────                                             │  │
│   │ Toplam: 1-5 ms (URLLC: <1 ms)                                       │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   5G'de Düşük Gecikme Nasıl Sağlanır?                                      │
│   ───────────────────────────────────                                      │
│   • Mini-slot (2-7 sembol) scheduling                                      │
│   • Esnek SCS (120 kHz → 0.125 ms slot)                                    │
│   • Grant-free transmission (konfigüre edilmiş UL)                         │
│   • Preemption (URLLC trafiği eMBB'yi keser)                               │
│   • Edge Computing (MEC)                                                   │
│   • Simplified protocol (concatenation MAC'e taşındı)                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## QoS Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **QoS Birimi** | Bearer | QoS Flow |
| **Tanımlayıcı** | QCI (4-bit) | 5QI/QFI (6-bit) |
| **Max Değer** | 9 QCI | 64 QoS Flow |
| **Mapping** | 1 Bearer = 1 QoS | N Flow = 1 DRB |
| **Reflective QoS** | Yok | Var |
| **Katman** | PDCP | SDAP |
| **Network Slicing** | Temel | Gelişmiş |

---

## Güvenlik Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Abone ID** | IMSI (açık) | SUPI/SUCI (şifreli) |
| **Auth** | EPS-AKA | 5G-AKA, EAP-AKA' |
| **UP Integrity** | Opsiyonel (yok) | Desteklenir |
| **Home Network** | Zayıf kontrol | AUSF ile güçlü |
| **Roaming** | Temel | SEPP ile güvenli |
| **Null Cipher** | İzin var | Kısıtlı |

---

## Kullanım Senaryoları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        5G KULLANIM SENARYOLARI                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                              5G                                            │
│                               │                                            │
│          ┌────────────────────┼────────────────────┐                       │
│          ▼                    ▼                    ▼                       │
│   ┌─────────────┐      ┌─────────────┐      ┌─────────────┐                │
│   │    eMBB     │      │   URLLC     │      │    mMTC     │                │
│   │ Enhanced    │      │ Ultra       │      │ Massive     │                │
│   │ Mobile      │      │ Reliable    │      │ Machine     │                │
│   │ Broadband   │      │ Low Latency │      │ Type        │                │
│   └─────────────┘      └─────────────┘      └─────────────┘                │
│         │                    │                    │                        │
│         ▼                    ▼                    ▼                        │
│   ┌─────────────┐      ┌─────────────┐      ┌─────────────┐                │
│   │ • 4K/8K     │      │ • Otonom    │      │ • IoT       │                │
│   │   Video     │      │   Araçlar   │      │   Sensörler │                │
│   │ • VR/AR     │      │ • Uzaktan   │      │ • Smart     │                │
│   │ • Cloud     │      │   Cerrahi   │      │   City      │                │
│   │   Gaming    │      │ • Endüstri  │      │ • Tarım     │                │
│   │             │      │   4.0       │      │ • Sayaçlar  │                │
│   └─────────────┘      └─────────────┘      └─────────────┘                │
│                                                                             │
│   │ Senaryo │ Hız       │ Gecikme    │ Güvenilirlik │ Yoğunluk     │       │
│   ├─────────┼───────────┼────────────┼──────────────┼──────────────┤       │
│   │ eMBB    │ 20 Gbps   │ 4-10 ms    │ 99.9%        │ Orta         │       │
│   │ URLLC   │ ~Mbps     │ <1 ms      │ 99.9999%     │ Düşük        │       │
│   │ mMTC    │ ~kbps     │ ~saniye    │ 99%          │ 1M/km²       │       │
│                                                                             │
│   LTE sadece eMBB benzeri servis sunabilir                                 │
│   5G üç senaryoyu da aynı ağda destekler (Network Slicing)                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Deployment Modları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        5G DEPLOYMENT MODLARI                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Option 1: LTE Standalone                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │                          EPC                                      │    │
│   │                           │                                       │    │
│   │                        eNodeB                                     │    │
│   │                           │                                       │    │
│   │                          UE                                       │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│   (Mevcut LTE)                                                             │
│                                                                             │
│   Option 3/3x: EN-DC (E-UTRAN NR Dual Connectivity)                        │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │                          EPC                                      │    │
│   │                      ╱        ╲                                   │    │
│   │                 eNodeB ──────── gNB                               │    │
│   │                 (Master)     (Secondary)                          │    │
│   │                      ╲        ╱                                   │    │
│   │                          UE                                       │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│   (NSA - Non-Standalone, en yaygın geçiş)                                  │
│                                                                             │
│   Option 2: 5G Standalone (SA)                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │                          5GC                                      │    │
│   │                           │                                       │    │
│   │                          gNB                                      │    │
│   │                           │                                       │    │
│   │                          UE                                       │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│   (Tam 5G, tüm 5G özellikleri aktif)                                       │
│                                                                             │
│   Option 4: NE-DC (NR E-UTRAN Dual Connectivity)                           │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │                          5GC                                      │    │
│   │                      ╱        ╲                                   │    │
│   │                    gNB ──────── eNB                               │    │
│   │                 (Master)     (Secondary)                          │    │
│   │                      ╲        ╱                                   │    │
│   │                          UE                                       │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│   (5GC + LTE kapsama genişletme)                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [LTE Mimarisi](../02-ARCHITECTURE/01-lte-overview.md) - LTE detayları
- [5G Mimarisi](../02-ARCHITECTURE/02-5g-overview.md) - 5G detayları
- [Protokol Stack](../03-PROTOCOL-STACK/01-stack-overview.md) - Katman karşılaştırması
- [Wireless vs Wired](02-wireless-vs-wired.md) - Kablosuz vs Kablolu

---

## Referanslar

- 3GPP TS 38.300: NR Overall Description
- 3GPP TS 36.300: E-UTRAN Overall Description
- 3GPP TS 23.501: 5G System Architecture

---

*5G, LTE'nin evrimsel devamıdır. eMBB, URLLC ve mMTC senaryolarını tek bir ağda destekleyebilir.*
