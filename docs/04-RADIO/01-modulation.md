# Modülasyon Teknikleri

## Özet

Modülasyon, dijital verilerin radyo sinyallerine dönüştürülmesi işlemidir. Mobil iletişimde kullanılan modülasyon teknikleri, veri hızı ve güvenilirlik arasında denge kurar. Sinyal kalitesine göre farklı modülasyon seviyeleri dinamik olarak seçilir.

---

## İlgili Terimler

[QAM](../01-GLOSSARY.md#q), [QPSK](../01-GLOSSARY.md#q), [OFDM](../01-GLOSSARY.md#o), [CQI](../01-GLOSSARY.md#c), [AMC](../01-GLOSSARY.md#a), [MCS](../01-GLOSSARY.md#m)

---

## Modülasyon Temelleri

### Analog Sinyal Parametreleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TAŞIYICI SİNYAL PARAMETRELERİ                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Sinüzoidal Dalga: A × sin(2πft + φ)                                      │
│                                                                             │
│       ▲ Amplitude                                                          │
│       │      ┌───┐                                                         │
│     A─┼─────/     \─────/     \─────/     \─────                           │
│       │    /       \   /       \   /       \                               │
│       │───/─────────\─/─────────\─/─────────\───► Zaman                    │
│       │              V           V           V                             │
│    -A─┼                                                                    │
│       │                                                                    │
│       │◄──────── T (periyot) ────────►│                                    │
│                                                                             │
│   Modüle Edilebilir Parametreler:                                          │
│   ├── A (Amplitude): Sinyal genliği → AM (Amplitude Modulation)            │
│   ├── f (Frekans): Salınım hızı → FM (Frequency Modulation)                │
│   └── φ (Faz): Dalga konumu → PM (Phase Modulation)                        │
│                                                                             │
│   Dijital Modülasyonda (QAM):                                              │
│   • Hem Amplitude hem Phase modüle edilir                                  │
│   • Daha fazla bit/sembol taşınabilir                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## QAM (Quadrature Amplitude Modulation)

### Temel Prensip

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          QAM PRENSİBİ                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   QAM = Amplitude + Phase modülasyonu birlikte                             │
│                                                                             │
│   I-Q (In-phase/Quadrature) Gösterimi:                                     │
│                                                                             │
│                    Q (Quadrature)                                          │
│                         ▲                                                  │
│                         │                                                  │
│                         │    ● (I,Q)                                       │
│                         │   /                                              │
│                         │  / Amplitude = √(I² + Q²)                        │
│                         │ /                                                │
│                         │/ θ = Phase = arctan(Q/I)                         │
│   ─────────────────────┼────────────────────► I (In-phase)                 │
│                         │                                                  │
│                         │                                                  │
│                                                                             │
│   Her nokta (I,Q) = Bir sembol = Birkaç bit                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Modülasyon Seviyeleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MODÜLASYON SEVİYELERİ                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   BPSK (2 nokta)          QPSK (4 nokta)          16-QAM (16 nokta)        │
│   1 bit/sembol            2 bit/sembol            4 bit/sembol             │
│                                                                             │
│        Q                       Q                       Q                   │
│        ▲                       ▲                       ▲                   │
│        │                       │                       │ ● ● ● ●           │
│   ●────┼────●                  │  ●───●                │ ● ● ● ●           │
│        │                       │                       │ ● ● ● ●           │
│                           ─────┼─────                ──┼────────           │
│                                │                       │ ● ● ● ●           │
│                            ●───┼───●                                       │
│        I                       I                       I                   │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   64-QAM (64 nokta)           256-QAM (256 nokta)     1024-QAM (5G)        │
│   6 bit/sembol                8 bit/sembol            10 bit/sembol        │
│                                                                             │
│        Q                            Q                       Q              │
│        ▲                            ▲                       ▲              │
│        │ ●●●●●●●●                   │ 16×16 grid            │ 32×32 grid   │
│        │ ●●●●●●●●                   │ ●●●●●●●●●●●●●●●●      │              │
│        │ ●●●●●●●●                   │ ●●●●●●●●●●●●●●●●      │ (çok yoğun)  │
│        │ ●●●●●●●●                   │ ●●●●●●●●●●●●●●●●      │              │
│   ─────┼────────                ────┼────────────────  ─────┼─────         │
│        │ ●●●●●●●●                   │ ●●●●●●●●●●●●●●●●      │              │
│        │ ●●●●●●●●                   │ ●●●●●●●●●●●●●●●●      │              │
│        │ ●●●●●●●●                   │ ●●●●●●●●●●●●●●●●      │              │
│        I                            I                       I              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Modülasyon Karşılaştırması

| Modülasyon | Bit/Sembol | SNR Gereksinimi | Kullanım |
|------------|------------|-----------------|----------|
| **BPSK** | 1 | ~3 dB | Çok kötü sinyal (nadiren) |
| **QPSK** | 2 | ~6 dB | Kötü sinyal, hücre kenarı |
| **16-QAM** | 4 | ~12 dB | Orta sinyal |
| **64-QAM** | 6 | ~18 dB | İyi sinyal |
| **256-QAM** | 8 | ~24 dB | Çok iyi sinyal |
| **1024-QAM** | 10 | ~30 dB | Mükemmel sinyal (5G) |

---

## Sinyal-Gürültü Oranı ve Hata

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SNR VE BIT HATA ORANI (BER)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Düşük Modülasyon (QPSK):              Yüksek Modülasyon (64-QAM):         │
│                                                                             │
│        Q                                     Q                             │
│        ▲                                     ▲                             │
│        │   ┌───┐                             │ ●●●●●●●●  ← Noktalar yakın  │
│        │   │ ● │ ← Geniş karar               │ ●●●●●●●●    Küçük gürültü   │
│        │   │   │   bölgesi                   │ ●●●●●●●●    bile hata yapar │
│   ─────┼───┴───┴────                    ─────┼────────                     │
│        │                                     │ ●●●●●●●●                    │
│        │   │ ● │                             │ ●●●●●●●●                    │
│        │   └───┘                                                           │
│        I                                     I                             │
│                                                                             │
│   Gürültü eklenince:                                                       │
│                                                                             │
│   QPSK + Gürültü:                        64-QAM + Gürültü:                  │
│        Q                                     Q                             │
│        ▲                                     ▲                             │
│        │   ┌───┐                             │ ●●●●●●●●                    │
│        │ ╳ │ ● │ ← Hala doğru                │ ●●●╳●●●●  ← Yanlış karara  │
│        │   │   │   bölgede                   │ ●●●●●●●●    geçebilir      │
│   ─────┼───┴───┴────                    ─────┼────────                     │
│        │                                     │ ●●●●●●●●                    │
│                                                                             │
│   ╳ = Gürültülü sembol pozisyonu                                           │
│                                                                             │
│   Sonuç: Yüksek modülasyon = Yüksek hız ama düşük hata toleransı           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## AMC (Adaptive Modulation and Coding)

### Dinamik Modülasyon Seçimi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AMC (Adaptive Modulation and Coding)                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Sinyal kalitesi değiştikçe modülasyon otomatik ayarlanır                 │
│                                                                             │
│                      eNodeB/gNB                                            │
│                          ▲                                                 │
│                          │ CQI Raporu                                      │
│                          │ (Channel Quality Indicator)                     │
│                          │                                                 │
│   ┌──────────────────────┴──────────────────────┐                          │
│   │ UE sinyal kalitesini ölçer → CQI hesaplar   │                          │
│   │ CQI'yı eNodeB'ye raporlar                   │                          │
│   └─────────────────────────────────────────────┘                          │
│                          │                                                 │
│                          ▼                                                 │
│   ┌─────────────────────────────────────────────┐                          │
│   │ eNodeB CQI'ya göre MCS (Modulation and      │                          │
│   │ Coding Scheme) seçer                        │                          │
│   └─────────────────────────────────────────────┘                          │
│                          │                                                 │
│                          ▼                                                 │
│   ┌─────────────────────────────────────────────┐                          │
│   │ Seçilen MCS ile veri gönderilir             │                          │
│   │ Örn: CQI=12 → 64-QAM, code rate 0.75        │                          │
│   └─────────────────────────────────────────────┘                          │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CQI Tablosu (LTE/5G):                                                    │
│                                                                             │
│   │ CQI │ Modülasyon │ Code Rate │ Spektral Verimlilik │                   │
│   ├─────┼────────────┼───────────┼─────────────────────┤                   │
│   │  1  │ QPSK       │ ~0.08     │ 0.15 bps/Hz         │                   │
│   │  2  │ QPSK       │ ~0.12     │ 0.23 bps/Hz         │                   │
│   │  3  │ QPSK       │ ~0.19     │ 0.38 bps/Hz         │                   │
│   │  4  │ QPSK       │ ~0.30     │ 0.60 bps/Hz         │                   │
│   │  5  │ QPSK       │ ~0.44     │ 0.88 bps/Hz         │                   │
│   │  6  │ QPSK       │ ~0.59     │ 1.18 bps/Hz         │                   │
│   │  7  │ 16-QAM     │ ~0.37     │ 1.48 bps/Hz         │                   │
│   │  8  │ 16-QAM     │ ~0.48     │ 1.91 bps/Hz         │                   │
│   │  9  │ 16-QAM     │ ~0.60     │ 2.41 bps/Hz         │                   │
│   │ 10  │ 64-QAM     │ ~0.45     │ 2.73 bps/Hz         │                   │
│   │ 11  │ 64-QAM     │ ~0.55     │ 3.32 bps/Hz         │                   │
│   │ 12  │ 64-QAM     │ ~0.65     │ 3.90 bps/Hz         │                   │
│   │ 13  │ 64-QAM     │ ~0.75     │ 4.52 bps/Hz         │                   │
│   │ 14  │ 64-QAM     │ ~0.85     │ 5.12 bps/Hz         │                   │
│   │ 15  │ 64-QAM     │ ~0.93     │ 5.55 bps/Hz         │                   │
│                                                                             │
│   5G'de ek olarak 256-QAM ve 1024-QAM için daha yüksek CQI değerleri       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Gerçek Hayat Senaryosu

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AMC GERÇEK HAYAT ÖRNEĞİ                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Kullanıcı baz istasyonuna yaklaşıyor:                                    │
│                                                                             │
│   Konum 1: Hücre kenarı (2 km uzaklık)                                     │
│   ├── RSRP: -110 dBm                                                       │
│   ├── SINR: 5 dB                                                           │
│   ├── CQI: 4                                                               │
│   ├── Modülasyon: QPSK                                                     │
│   └── Hız: ~5 Mbps                                                         │
│                                                                             │
│            ●                                                               │
│            │                                                               │
│            │ Yaklaşıyor                                                    │
│            ▼                                                               │
│                                                                             │
│   Konum 2: Orta mesafe (500 m)                                             │
│   ├── RSRP: -90 dBm                                                        │
│   ├── SINR: 15 dB                                                          │
│   ├── CQI: 10                                                              │
│   ├── Modülasyon: 64-QAM                                                   │
│   └── Hız: ~50 Mbps                                                        │
│                                                                             │
│            │                                                               │
│            │ Daha da yaklaşıyor                                            │
│            ▼                                                               │
│                                                                             │
│   Konum 3: Baz istasyonu yakını (50 m)                                     │
│   ├── RSRP: -70 dBm                                                        │
│   ├── SINR: 25 dB                                                          │
│   ├── CQI: 15                                                              │
│   ├── Modülasyon: 256-QAM (5G)                                             │
│   └── Hız: ~150 Mbps                                                       │
│                                                                             │
│   AMC sayesinde: Her konumda maksimum mümkün hız sağlanır                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## OFDM (Orthogonal Frequency Division Multiplexing)

### Temel Konsept

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           OFDM KONSEPT                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Tek Taşıyıcı (Single Carrier):                                           │
│   ┌────────────────────────────────────────────────────────────────┐       │
│   │                    Geniş Bant Sinyali                          │       │
│   │         (Çok yollu yayılımdan etkilenir)                       │       │
│   └────────────────────────────────────────────────────────────────┘       │
│                              │                                             │
│   Problem: Frekans seçici sönümleme (fading) tüm sinyali bozar             │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   OFDM (Çoklu Dar Bant Taşıyıcılar):                                       │
│   ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐           │
│   │f1│f2│f3│f4│f5│f6│f7│f8│f9│..│..│..│..│..│..│..│..│..│..│fn│           │
│   └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘           │
│    ↑                    ↑                                    ↑             │
│   Subcarrier 1     Subcarrier 9                        Subcarrier n        │
│                                                                             │
│   Her subcarrier:                                                          │
│   • Dar bant (15 kHz LTE, 15-240 kHz 5G)                                   │
│   • Bağımsız olarak modüle edilir (QPSK, 16-QAM, vb.)                      │
│   • Birbirine dik (orthogonal) → Girişim yok                               │
│                                                                             │
│   Frekans seçici sönümleme durumunda:                                      │
│   ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐           │
│   │f1│f2│f3│╳ │f5│f6│╳ │f8│f9│..│..│..│..│..│..│..│..│..│..│fn│           │
│   └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘           │
│             ↑       ↑                                                      │
│         Etkilenen subcarrier'lar                                           │
│                                                                             │
│   Sadece bazı subcarrier'lar etkilenir, geri kalanı sağlam                 │
│   Kaybedilen veri → FEC ile kurtarılabilir                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### OFDM Sinyali Oluşturma

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    OFDM SİNYAL OLUŞTURMA (IFFT)                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Veri Bitleri                                                             │
│       │                                                                    │
│       ▼                                                                    │
│   ┌───────────────┐                                                        │
│   │  Modülasyon   │ → Her subcarrier için sembol (I,Q)                     │
│   │ (QAM/QPSK)    │                                                        │
│   └───────────────┘                                                        │
│       │                                                                    │
│       ▼                                                                    │
│   [S0, S1, S2, S3, ..., S_N-1]  (Frekans domeninde semboller)              │
│       │                                                                    │
│       ▼                                                                    │
│   ┌───────────────┐                                                        │
│   │     IFFT      │ → Frekans → Zaman dönüşümü                             │
│   │ (N-nokta)     │                                                        │
│   └───────────────┘                                                        │
│       │                                                                    │
│       ▼                                                                    │
│   [s0, s1, s2, s3, ..., s_N-1]  (Zaman domeninde örnekler)                 │
│       │                                                                    │
│       ▼                                                                    │
│   ┌───────────────┐                                                        │
│   │ Cyclic Prefix │ → Son kısmı başa kopyala                               │
│   │    Ekleme     │                                                        │
│   └───────────────┘                                                        │
│       │                                                                    │
│       ▼                                                                    │
│   [CP | s0, s1, s2, ..., s_N-1]  (İletilecek OFDM sembolü)                 │
│       │                                                                    │
│       ▼                                                                    │
│   ┌───────────────┐                                                        │
│   │    DAC &      │ → Dijital → Analog → RF                                │
│   │  RF Upconvert │                                                        │
│   └───────────────┘                                                        │
│       │                                                                    │
│       ▼                                                                    │
│   Radyo Sinyali (Havaya)                                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## OFDMA vs SC-FDMA

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    OFDMA vs SC-FDMA                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   OFDMA (Downlink - eNodeB → UE):                                          │
│   ─────────────────────────────────                                        │
│   • Her subcarrier bağımsız modüle edilir                                  │
│   • Yüksek PAPR (Peak-to-Average Power Ratio)                              │
│   • eNodeB'de güç amplifikatörü büyük, PAPR sorun değil                    │
│                                                                             │
│   Frekans ▲                                                                │
│           │ ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐                         │
│           │ │A │A │B │B │C │A │B │C │C │A │B │C │ ← Karışık atama         │
│           │ └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘                         │
│           └──────────────────────────────────────► Zaman                   │
│                                                                             │
│   SC-FDMA (Uplink - UE → eNodeB):                                          │
│   ────────────────────────────────                                         │
│   • Semboller önce DFT ile işlenir → "single carrier" özelliği             │
│   • Düşük PAPR                                                             │
│   • UE'de pil tasarrufu (verimli güç amplifikatörü)                        │
│                                                                             │
│   Frekans ▲                                                                │
│           │ ┌──────────────┬──────────────┬──────────────┐                 │
│           │ │      A       │      B       │      C       │ ← Ardışık       │
│           │ └──────────────┴──────────────┴──────────────┘   atama         │
│           └──────────────────────────────────────► Zaman                   │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   5G NR'de:                                                                │
│   • Hem DL hem UL'de CP-OFDM kullanılabilir                                │
│   • DFT-s-OFDM (SC-FDMA benzeri) UL'de opsiyonel                           │
│   • URLLC için düşük PAPR tercih edilebilir                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## MIMO ve Beamforming

### MIMO (Multiple Input Multiple Output)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           MIMO TEKNİĞİ                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SISO (Single Input Single Output):                                       │
│                                                                             │
│   [Tx] ─────────────────────────────────────────────── [Rx]                │
│    1 anten                                              1 anten            │
│                                                                             │
│   Kapasite: C = B × log₂(1 + SNR)                                          │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   MIMO (Multiple Input Multiple Output):                                   │
│                                                                             │
│   [Tx1] ═══╗       ╔═══════════════════════╗       ╔═══ [Rx1]              │
│   [Tx2] ═══╬═══════╬═══════════════════════╬═══════╬═══ [Rx2]              │
│   [Tx3] ═══╬═══════╬═══ Kanal Matrisi H ═══╬═══════╬═══ [Rx3]              │
│   [Tx4] ═══╝       ╚═══════════════════════╝       ╚═══ [Rx4]              │
│                                                                             │
│   Kapasite: C ≈ min(Ntx, Nrx) × B × log₂(1 + SNR)                          │
│             (Spatial multiplexing ile N kat artış)                         │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   MIMO Modları:                                                            │
│                                                                             │
│   1. Spatial Multiplexing:                                                 │
│      • Farklı veri stream'leri farklı antenlerden                          │
│      • Kapasite katlanır                                                   │
│      • İyi kanal koşulları gerekir                                         │
│                                                                             │
│   2. Transmit Diversity:                                                   │
│      • Aynı veri farklı antenlerden                                        │
│      • Güvenilirlik artar                                                  │
│      • Kötü kanal koşullarında kullanılır                                  │
│                                                                             │
│   3. Beamforming:                                                          │
│      • Sinyal belirli yöne odaklanır                                       │
│      • Kapsama ve SNR iyileşir                                             │
│      • 5G Massive MIMO'da kritik                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Massive MIMO (5G)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MASSIVE MIMO (5G)                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE MIMO:                          5G Massive MIMO:                       │
│   2×2, 4×4, 8×8                      64×64, 128×128, 256×256               │
│                                                                             │
│   ┌──────────┐                       ┌────────────────────────────┐        │
│   │ ● ● ● ● │                       │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│   │ ● ● ● ● │ 4×4 = 16 eleman       │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│   │ ● ● ● ● │                       │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│   │ ● ● ● ● │                       │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│   └──────────┘                       │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│                                      │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│                                      │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│                                      │ ●●●●●●●●●●●●●●●●●●●●●●●●●● │        │
│                                      └────────────────────────────┘        │
│                                       8×8 = 64 eleman                      │
│                                                                             │
│   Avantajlar:                                                              │
│   • Çok sayıda kullanıcıya aynı anda hizmet                                │
│   • Yüksek spektral verimlilik                                             │
│   • Keskin beam'ler (beamforming)                                          │
│   • Girişim azaltma                                                        │
│                                                                             │
│   Beamforming örneği:                                                      │
│                                                                             │
│          gNB Anten Dizisi                                                  │
│          ┌────────────────┐                                                │
│          │ ●●●●●●●●●●●●●● │                                                │
│          │ ●●●●●●●●●●●●●● │                                                │
│          └────────────────┘                                                │
│               /    \                                                       │
│              /      \   Beam'ler                                           │
│             /        \                                                     │
│            ▼          ▼                                                    │
│          [UE1]      [UE2]                                                  │
│                                                                             │
│   Her UE'ye ayrı beam → Spatial multiplexing                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G Modülasyon Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Max Modülasyon** | 256-QAM | 1024-QAM |
| **OFDM Downlink** | Var | Var |
| **SC-FDMA Uplink** | Var | Opsiyonel |
| **CP-OFDM Uplink** | Yok | Var |
| **Subcarrier Spacing** | 15 kHz sabit | 15-240 kHz esnek |
| **MIMO** | 8×8 max | 256×256 (Massive) |
| **Beamforming** | Temel | Gelişmiş 3D |
| **Max Rank** | 8 | 8 (per CC) |

---

## İlgili Dokümanlar

- [PHY Katmanı](../03-PROTOCOL-STACK/02-phy-layer.md) - Fiziksel katman detayları
- [Güç Kontrolü](02-power-control.md) - Güç yönetimi
- [Hata Düzeltme](04-error-correction.md) - FEC, HARQ
- [LTE vs 5G](../07-COMPARISON/01-lte-vs-5g.md) - Karşılaştırma

---

## Referanslar

- 3GPP TS 36.211: E-UTRA Physical channels and modulation
- 3GPP TS 38.211: NR Physical channels and modulation
- 3GPP TS 36.213: Physical layer procedures

---

*Modülasyon, kablosuz iletişimin temelini oluşturur. AMC sayesinde sinyal koşullarına göre en uygun modülasyon otomatik seçilir.*
