# Fiziksel Katman (PHY - Physical Layer)

## Özet

Fiziksel katman, protokol yığınının en alt katmanıdır ve dijital verilerin radyo sinyallerine dönüştürülmesinden sorumludur. Modülasyon, kodlama ve RF (Radyo Frekansı) işlemleri bu katmanda gerçekleşir.

---

## İlgili Terimler

[PHY](../01-GLOSSARY.md#p), [OFDM](../01-GLOSSARY.md#o), [OFDMA](../01-GLOSSARY.md#o), [SC-FDMA](../01-GLOSSARY.md#s), [QAM](../01-GLOSSARY.md#q), [QPSK](../01-GLOSSARY.md#q), [MIMO](../01-GLOSSARY.md#m), [Resource Block](../01-GLOSSARY.md#r)

---

## Temel Görevler

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     FİZİKSEL KATMAN GÖREVLERİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. Modülasyon/Demodülasyon                                                │
│     └── Dijital veriyi analog sinyale dönüştürme (ve tersi)                │
│                                                                             │
│  2. Kanal Kodlama (Channel Coding)                                         │
│     └── Hata düzeltme kodları ekleme (FEC)                                 │
│                                                                             │
│  3. Çoğullama (Multiplexing)                                               │
│     └── Birden fazla kullanıcıyı aynı kaynakta taşıma                      │
│                                                                             │
│  4. MIMO İşleme                                                            │
│     └── Çoklu anten tekniklerini uygulama                                  │
│                                                                             │
│  5. Güç Kontrolü                                                           │
│     └── İletim gücünü ayarlama                                             │
│                                                                             │
│  6. Senkronizasyon                                                         │
│     └── Zaman ve frekans senkronizasyonu                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## OFDM (Orthogonal Frequency Division Multiplexing)

### Temel Prensip

OFDM, geniş bant spektrumu birçok dar bant alt taşıyıcıya (subcarrier) böler:

```
Geleneksel FDM:
┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
│     │  │     │  │     │  │     │  → Koruma bantları gerekli (boşluk)
└─────┘  └─────┘  └─────┘  └─────┘
   f1       f2       f3       f4

OFDM (Orthogonal):
┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
│  │  │  │  │  │  │  │  │  │  │  │  │  → Alt taşıyıcılar örtüşür
└──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘     ama ortogonal olduğu için
  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑     girişim yok
  Subcarrier'lar (her biri bağımsız veri taşır)
```

### Neden OFDM?

| Avantaj | Açıklama |
|---------|----------|
| **Spektral Verimlilik** | Alt taşıyıcılar örtüşerek daha fazla veri taşır |
| **Çok Yollu Dayanıklılık** | Cyclic Prefix ile ISI (Inter-Symbol Interference) önlenir |
| **Esnek Kaynak Atama** | Alt taşıyıcılar kullanıcılara dinamik atanabilir |
| **Basit Eşitleme** | Frekans domeninde tek-adımlı eşitleme |

### Cyclic Prefix (CP)

```
         ┌─────────────────────────────────────────┐
         │              OFDM Sembolü               │
         └─────────────────────────────────────────┘
                                        ↓
         Sembolün son kısmını başa kopyala
                                        ↓
┌────────┬─────────────────────────────────────────┐
│   CP   │              OFDM Sembolü               │
└────────┴─────────────────────────────────────────┘
    ↑
    Çok yollu yayılımdan kaynaklanan
    gecikmeyi absorbe eder
```

---

## LTE Fiziksel Katman Parametreleri

### Temel Parametreler

| Parametre | Değer | Açıklama |
|-----------|-------|----------|
| **Subcarrier Spacing** | 15 kHz | Alt taşıyıcılar arası mesafe |
| **OFDM Sembolleri/Slot** | 7 (Normal CP) | Bir slot'taki sembol sayısı |
| **Slot Süresi** | 0.5 ms | Bir slot'un süresi |
| **Subframe Süresi** | 1 ms | 2 slot = 1 subframe |
| **Frame Süresi** | 10 ms | 10 subframe = 1 frame |
| **TTI (Transmission Time Interval)** | 1 ms | Minimum scheduling birimi |

### Resource Block (RB)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         RESOURCE BLOCK (RB)                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Frekans                                                                   │
│      ▲                                                                      │
│      │  ┌────┬────┬────┬────┬────┬────┬────┐                               │
│      │  │ RE │ RE │ RE │ RE │ RE │ RE │ RE │  ← 1 Subcarrier               │
│      │  ├────┼────┼────┼────┼────┼────┼────┤                               │
│      │  │ RE │ RE │ RE │ RE │ RE │ RE │ RE │                               │
│      │  ├────┼────┼────┼────┼────┼────┼────┤                               │
│      │  │ RE │ RE │ RE │ RE │ RE │ RE │ RE │                               │
│  12  │  ├────┼────┼────┼────┼────┼────┼────┤   1 Resource Block =         │
│  Sub │  │ RE │ RE │ RE │ RE │ RE │ RE │ RE │   12 subcarrier x 7 sembol   │
│  car │  ├────┼────┼────┼────┼────┼────┼────┤   = 84 Resource Element      │
│  rier│  │ RE │ RE │ RE │ RE │ RE │ RE │ RE │                               │
│      │  ├────┼────┼────┼────┼────┼────┼────┤                               │
│      │  │ RE │ RE │ RE │ RE │ RE │ RE │ RE │                               │
│      │  ├────┼────┼────┼────┼────┼────┼────┤                               │
│      │  │ RE │ RE │ RE │ RE │ RE │ RE │ RE │                               │
│      │  └────┴────┴────┴────┴────┴────┴────┘                               │
│      └──────────────────────────────────────► Zaman                        │
│                    1 Slot (0.5 ms)                                         │
│                    7 OFDM Sembolü                                          │
│                                                                             │
│   RE = Resource Element (en küçük kaynak birimi)                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Bant Genişliği ve RB Sayısı

| Bant Genişliği | RB Sayısı | Kullanılabilir Subcarrier |
|----------------|-----------|---------------------------|
| 1.4 MHz | 6 | 72 |
| 3 MHz | 15 | 180 |
| 5 MHz | 25 | 300 |
| 10 MHz | 50 | 600 |
| 15 MHz | 75 | 900 |
| 20 MHz | 100 | 1200 |

---

## Downlink vs Uplink

### LTE Farkları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DOWNLINK (eNodeB → UE)                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Teknik: OFDMA (Orthogonal Frequency Division Multiple Access)            │
│                                                                             │
│   Frekans ▲                                                                 │
│           │  ┌──────┐┌──────┐┌──────┐┌──────┐                              │
│           │  │ UE 1 ││ UE 2 ││ UE 3 ││ UE 1 │  ← Farklı RB'ler farklı     │
│           │  ├──────┤├──────┤├──────┤├──────┤    kullanıcılara atanır     │
│           │  │ UE 2 ││ UE 1 ││ UE 2 ││ UE 3 │                              │
│           │  ├──────┤├──────┤├──────┤├──────┤                              │
│           │  │ UE 3 ││ UE 3 ││ UE 1 ││ UE 2 │                              │
│           └──┴──────┴┴──────┴┴──────┴┴──────┴──► Zaman                     │
│                                                                             │
│   Avantaj: Yüksek tepe güç, eNodeB bunu kaldırabilir                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                     UPLINK (UE → eNodeB)                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Teknik: SC-FDMA (Single Carrier Frequency Division Multiple Access)      │
│                                                                             │
│   Frekans ▲                                                                 │
│           │  ┌──────┐┌──────┐┌──────┐┌──────┐                              │
│           │  │      ││      ││      ││      │                              │
│           │  │ UE 1 ││ UE 2 ││ UE 3 ││ UE 1 │  ← Her UE ardışık RB'ler    │
│           │  │      ││      ││      ││      │    kullanır                  │
│           │  └──────┘└──────┘└──────┘└──────┘                              │
│           └──────────────────────────────────► Zaman                       │
│                                                                             │
│   Avantaj: Düşük PAPR (Peak-to-Average Power Ratio)                        │
│            Telefonun pil ömrünü uzatır                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### PAPR Problemi

```
OFDM'de PAPR:
                    ▲ Güç
                    │
        Tepe  ─────►├────────────────┐
                    │                │
                    │     ████       │
                    │    █    █      │
        Ortalama ──►├───█──────█─────┤  PAPR = Tepe/Ortalama
                    │  █        █    │
                    │ █          █   │
                    └─────────────────► Zaman

Yüksek PAPR = Güç amplifikatörü verimsiz çalışır = Pil çabuk biter

SC-FDMA'da PAPR:
                    ▲ Güç
                    │
        Tepe  ─────►├────────────────┐
                    │ ██████████████ │
        Ortalama ──►├────────────────┤  PAPR ≈ 1 (düşük)
                    │                │
                    └─────────────────► Zaman

Düşük PAPR = Verimli = Uzun pil ömrü
```

---

## Modülasyon Teknikleri

### QAM (Quadrature Amplitude Modulation)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      MODÜLASYON KONSTELASYONLARI                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   QPSK (4-QAM)              16-QAM                    64-QAM               │
│   2 bit/sembol              4 bit/sembol              6 bit/sembol         │
│                                                                             │
│       Q                         Q                         Q                │
│       ▲                         ▲                         ▲                │
│       │                         │ ● ● ● ●                 │ ● ● ● ● ● ● ● ●│
│   ●   │   ●                     │ ● ● ● ●                 │ ● ● ● ● ● ● ● ●│
│       │                         │ ● ● ● ●                 │ ● ● ● ● ● ● ● ●│
│  ─────┼─────► I            ─────┼────────► I         ─────┼────────────► I │
│       │                         │ ● ● ● ●                 │ ● ● ● ● ● ● ● ●│
│   ●   │   ●                     │ ● ● ● ●                 │ ● ● ● ● ● ● ● ●│
│       │                         │                         │ ● ● ● ● ● ● ● ●│
│                                                           │ ● ● ● ● ● ● ● ●│
│                                                           │ ● ● ● ● ● ● ● ●│
│                                                                             │
│   Düşük SNR                 Orta SNR                  Yüksek SNR           │
│   Güvenilir                 Dengeli                   Yüksek hız           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Modülasyon Seçimi (AMC - Adaptive Modulation and Coding)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SİNYAL KALİTESİNE GÖRE MODÜLASYON                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Sinyal Kalitesi (CQI)    Modülasyon      Kodlama Oranı    Verimlilik     │
│   ─────────────────────    ──────────      ─────────────    ──────────     │
│   CQI 1-3 (kötü)           QPSK            1/3 - 1/2        Düşük          │
│   CQI 4-6 (zayıf)          QPSK            2/3 - 3/4        Düşük-Orta     │
│   CQI 7-9 (orta)           16-QAM          1/2 - 3/4        Orta           │
│   CQI 10-12 (iyi)          64-QAM          2/3 - 3/4        Yüksek         │
│   CQI 13-15 (mükemmel)     64-QAM          >3/4             Çok Yüksek     │
│                                                                             │
│   5G'de ek olarak:                                                         │
│   256-QAM (8 bit/sembol)   Çok iyi sinyal                                  │
│   1024-QAM (10 bit/sembol) Mükemmel sinyal (5G Advanced)                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Kanal Kodlama (Channel Coding)

### LTE: Turbo Kodlar

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TURBO ENCODER                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Veri bitleri ──────────────┬──────────────────────► Sistematik bitler    │
│                              │                                              │
│                              ├─────► Encoder 1 ─────► Parity 1             │
│                              │                                              │
│                              │     ┌───────────┐                           │
│                              └────►│ Interleave├───► Encoder 2 ──► Parity 2│
│                                    └───────────┘                           │
│                                                                             │
│   Çıkış = [Sistematik | Parity 1 | Parity 2]                               │
│   Kodlama Oranı: 1/3 (her 1 bit için 3 bit gönderilir)                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5G NR: LDPC ve Polar Kodlar

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    5G KANAL KODLAMA SEÇİMİ                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Kanal Tipi          Kodlama         Neden?                               │
│   ──────────          ───────         ─────                                │
│   Veri Kanalları      LDPC            Yüksek verimlilik, paralel decode    │
│   (PDSCH, PUSCH)                      Düşük gecikme                        │
│                                                                             │
│   Kontrol Kanalları   Polar           Kısa bloklar için optimal            │
│   (PDCCH, PUCCH)                      Shannon sınırına yakın               │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LDPC Avantajları:                                                        │
│   ├── Paralel donanım implementasyonu                                      │
│   ├── Turbo'ya göre 10x daha hızlı decode                                  │
│   └── Düşük gecikme (URLLC için kritik)                                    │
│                                                                             │
│   Polar Avantajları:                                                       │
│   ├── Teorik olarak optimal (Shannon capacity)                             │
│   ├── Kısa blok boyutlarında üstün                                         │
│   └── Düşük karmaşıklık                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5G NR Fiziksel Katman Farkları

### Esnek Numerology

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    5G NR NUMEROLOGY (SCS Options)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   μ │ SCS      │ Sembol   │ Slot     │ Slots/  │ Kullanım                  │
│     │ (kHz)    │ Süresi   │ Süresi   │ Subframe│                           │
│   ──┼──────────┼──────────┼──────────┼─────────┼───────────────────────────│
│   0 │ 15 kHz   │ 66.67 μs │ 1 ms     │ 1       │ LTE uyumu, geniş hücre    │
│   1 │ 30 kHz   │ 33.33 μs │ 0.5 ms   │ 2       │ Sub-6 GHz (tipik)         │
│   2 │ 60 kHz   │ 16.67 μs │ 0.25 ms  │ 4       │ Sub-6 / mmWave geçiş      │
│   3 │ 120 kHz  │ 8.33 μs  │ 0.125 ms │ 8       │ mmWave (tipik)            │
│   4 │ 240 kHz  │ 4.17 μs  │ 0.0625ms │ 16      │ mmWave (özel durumlar)    │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Neden Esnek SCS?                                                         │
│                                                                             │
│   Düşük Frekans (700 MHz):          Yüksek Frekans (28 GHz):               │
│   ├── Geniş hücre yarıçapı          ├── Küçük hücre yarıçapı               │
│   ├── Uzun gecikme toleransı        ├── Düşük gecikme gereksinimi          │
│   ├── SCS = 15 kHz yeterli          ├── SCS = 120 kHz gerekli              │
│   └── Doppler toleransı düşük       └── Yüksek Doppler toleransı           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Mini-Slot (5G NR)

```
LTE'de:
┌────────────────────────────────────────────────────────────────┐
│                    1 Subframe = 14 Sembol                      │
│  Her iletim minimum 1 subframe (1 ms) beklemeli                │
└────────────────────────────────────────────────────────────────┘

5G NR'de Mini-Slot:
┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
│  1   │  2   │  3   │  4   │  5   │  6   │  7   │  8   │  9   │ 10   │ 11   │ 12   │ 13   │ 14   │
└──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
│◄──────────────────────────────── 1 Slot ────────────────────────────────►│

│◄ 2 ►│  ← Mini-slot: 2 sembol (URLLC için anında iletim)
      │◄─── 4 ───►│  ← Mini-slot: 4 sembol
                  │◄────── 7 ──────►│  ← Mini-slot: 7 sembol

URLLC trafiği eMBB trafiğini "kesebilir" (preemption)
```

---

## Fiziksel Kanallar

### Downlink Kanalları

| Kanal | Adı | Görevi |
|-------|-----|--------|
| **PDSCH** | Physical Downlink Shared Channel | Kullanıcı verisi |
| **PDCCH** | Physical Downlink Control Channel | Scheduling bilgisi (DCI) |
| **PBCH** | Physical Broadcast Channel | Sistem bilgisi (MIB) |
| **PCFICH** | Physical Control Format Indicator | Kontrol bölgesi boyutu (LTE) |
| **PHICH** | Physical HARQ Indicator | HARQ ACK/NACK (LTE) |

### Uplink Kanalları

| Kanal | Adı | Görevi |
|-------|-----|--------|
| **PUSCH** | Physical Uplink Shared Channel | Kullanıcı verisi |
| **PUCCH** | Physical Uplink Control Channel | Kontrol bilgisi (UCI) |
| **PRACH** | Physical Random Access Channel | Initial access |

---

## Referans Sinyalleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    REFERANS SİNYALLERİ (Reference Signals)                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Downlink:                                                                 │
│   ├── CRS (Cell-specific RS) - LTE: Tüm hücre için ortak                   │
│   ├── CSI-RS - Kanal durum bilgisi için                                    │
│   ├── DMRS - Demodülasyon için (veri ile birlikte)                         │
│   └── PT-RS - Faz izleme (yüksek frekansta önemli)                         │
│                                                                             │
│   Uplink:                                                                   │
│   ├── SRS (Sounding RS) - Uplink kanal ölçümü                              │
│   └── DMRS - Demodülasyon için                                             │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Resource Grid'de RS Yerleşimi (örnek):                                   │
│                                                                             │
│   ▲ Frekans                                                                │
│   │  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐            │
│   │  │ R │   │   │   │ R │   │   │   │ R │   │   │   │ R │   │            │
│   │  ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤            │
│   │  │   │   │   │ R │   │   │   │ R │   │   │   │ R │   │   │            │
│   │  ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤            │
│   │  │ R │   │   │   │ R │   │   │   │ R │   │   │   │ R │   │            │
│   │  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘            │
│   └──────────────────────────────────────────────────────────► Zaman       │
│                                                                             │
│   R = Reference Signal (bilinen sembol)                                    │
│   Boş = Veri veya diğer sinyaller                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G NR Fiziksel Katman Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Subcarrier Spacing** | 15 kHz sabit | 15/30/60/120/240 kHz esnek |
| **Kanal Kodlama (Veri)** | Turbo | LDPC |
| **Kanal Kodlama (Kontrol)** | Convolutional | Polar |
| **Max Modülasyon** | 256-QAM | 1024-QAM |
| **Minimum Scheduling** | 1 ms (TTI) | 1-14 sembol (mini-slot) |
| **Bandwidth** | Max 20 MHz/carrier | Max 100 MHz (sub-6), 400 MHz (mmWave) |
| **MIMO** | 8x8 | 256x256 (Massive MIMO) |
| **Frekans Aralığı** | <6 GHz | <6 GHz + 24-52 GHz (FR2) |

---

## İlgili Dokümanlar

- [Stack Genel Bakış](01-stack-overview.md) - Tüm katmanlar
- [MAC Katmanı](03-mac-layer.md) - Üst katman
- [Modülasyon Detayları](../04-RADIO/01-modulation.md) - Modülasyon teknikleri
- [Hata Düzeltme](../04-RADIO/04-error-correction.md) - HARQ, ARQ, FEC

---

## Referanslar

- 3GPP TS 36.211: E-UTRA Physical channels and modulation (LTE)
- 3GPP TS 38.211: NR Physical channels and modulation (5G)
- 3GPP TS 36.212/38.212: Multiplexing and channel coding

---

*Fiziksel katman, tüm kablosuz iletişimin temelidir. Dijital veriyi elektromanyetik dalgalara dönüştürür ve tersini yapar.*
