# Hata Düzeltme Mekanizmaları

## Özet

Kablosuz iletişimde veri bütünlüğünü sağlamak için çok katmanlı hata düzeltme mekanizmaları kullanılır. Bu mekanizmalar FEC (Forward Error Correction), HARQ (Hybrid ARQ) ve ARQ (Automatic Repeat Request) olmak üzere üç ana kategoride incelenebilir.

---

## İlgili Terimler

[FEC](../01-GLOSSARY.md#f), [HARQ](../01-GLOSSARY.md#h), [ARQ](../01-GLOSSARY.md#a), [Turbo Code](../01-GLOSSARY.md#t), [LDPC](../01-GLOSSARY.md#l), [Polar Code](../01-GLOSSARY.md#p), [CRC](../01-GLOSSARY.md#c)

---

## Hata Düzeltme Hiyerarşisi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HATA DÜZELTME HİYERARŞİSİ                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Katman      Mekanizma       Gecikme       Etkinlik      Enerji           │
│   ──────      ─────────       ───────       ────────      ──────           │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │ PHY       FEC             0 ms          %99.9+        Düşük     │      │
│   │           (Forward EC)    (anında)      hataları      (hesaplama)│     │
│   │           Turbo/LDPC/                   düzeltir                │      │
│   │           Polar                                                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                              │ Başarısız ise                               │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │ MAC       HARQ            8 ms (LTE)    Soft         Orta       │      │
│   │           (Hybrid ARQ)    1-4 ms (5G)   combining    (retx)     │      │
│   │           Retransmission                ile ~%100                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                              │ HARQ max retx aşılırsa                      │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │ RLC       ARQ             40-100 ms     %100         Yüksek     │      │
│   │           (AM mode)       (STATUS PDU   güvenilirlik  (segment   │      │
│   │           Retransmission  bekleme)                   retx)      │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                              │ RLC de başarısız ise                        │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │ TCP       Retransmission  200 ms+       %100         Çok Yüksek │      │
│   │           (End-to-end)    (RTT+timeout) (uygulama    (e2e retx) │      │
│   │                                         görmez)                 │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   Normal durumda: PHY FEC çoğu hatayı düzeltir                             │
│   FEC yetersiz: HARQ devreye girer (~%10 durumlarda)                       │
│   HARQ başarısız: RLC ARQ (~%1 durumlarda)                                 │
│   RLC başarısız: TCP retransmit (~%0.01 durumlarda)                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## FEC (Forward Error Correction)

### Temel Prensip

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FEC (Forward Error Correction)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Gönderici:                                                               │
│   ──────────                                                               │
│   ┌─────────────┐     ┌─────────────┐     ┌─────────────────────────────┐  │
│   │ Veri        │────►│ FEC         │────►│ Veri + Redundancy (Parity) │  │
│   │ (k bit)     │     │ Encoder     │     │ (n bit, n > k)              │  │
│   └─────────────┘     └─────────────┘     └─────────────────────────────┘  │
│                                                                             │
│   Code Rate = k/n (örn: 1/3 = her 1 bit için 3 bit gönderilir)             │
│                                                                             │
│   Alıcı:                                                                   │
│   ───────                                                                  │
│   ┌─────────────────────────────┐     ┌─────────────┐     ┌─────────────┐  │
│   │ Veri + Hata + Redundancy   │────►│ FEC         │────►│ Düzeltilmiş │  │
│   │ (bozuk sinyal)              │     │ Decoder     │     │ Veri        │  │
│   └─────────────────────────────┘     └─────────────┘     └─────────────┘  │
│                                                                             │
│   Avantaj: Yeniden iletim gerekmez (gecikme yok)                           │
│   Dezavantaj: Ek bant genişliği kullanılır (redundancy)                    │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Örnek (Basit Repetition Code):                                           │
│   ───────────────────────────────                                          │
│   Veri: 1                                                                  │
│   Kodlanmış (3x tekrar): 111                                               │
│                                                                             │
│   İletim sonrası alınan: 101 (ortadaki bit bozulmuş)                       │
│   Decoder: Çoğunluk oyu → 1 (2 tane 1, 1 tane 0 → sonuç 1)                 │
│   Düzeltilmiş: 1 ✓                                                         │
│                                                                             │
│   Gerçekte: Turbo, LDPC, Polar gibi çok daha sofistike kodlar kullanılır   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Turbo Kodlar (LTE)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         TURBO KODLAR (LTE)                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Yapı: İki adet RSC (Recursive Systematic Convolutional) encoder          │
│         + Interleaver                                                       │
│                                                                             │
│                    ┌─────────────────┐                                     │
│   Veri ───────────►│ RSC Encoder 1   │────────► Parity 1                   │
│          │         └─────────────────┘                                     │
│          │                                                                 │
│          ├─────────────────────────────────────► Systematic (orijinal)     │
│          │                                                                 │
│          │         ┌─────────────────┐                                     │
│          └────────►│   Interleaver   │                                     │
│                    └────────┬────────┘                                     │
│                             │                                              │
│                             ▼                                              │
│                    ┌─────────────────┐                                     │
│                    │ RSC Encoder 2   │────────► Parity 2                   │
│                    └─────────────────┘                                     │
│                                                                             │
│   Çıktı = [Systematic | Parity 1 | Parity 2]                               │
│   Base Code Rate = 1/3                                                     │
│                                                                             │
│   Decoding: Iterative (turbo) decoding                                     │
│   • Decoder 1 ve Decoder 2 bilgi paylaşır                                  │
│   • Her iterasyonda güvenilirlik artar                                     │
│   • Tipik 6-8 iterasyon                                                    │
│                                                                             │
│   Performans:                                                              │
│   • Shannon limit'e 0.5-1 dB yaklaşır                                      │
│   • Karmaşık decoding (yüksek gecikme)                                     │
│   • LTE veri kanalları için kullanılır                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### LDPC Kodlar (5G NR)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         LDPC KODLAR (5G NR)                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LDPC = Low-Density Parity-Check                                          │
│                                                                             │
│   Yapı: Sparse (seyrek) parity-check matrix H                              │
│                                                                             │
│   Parity-Check Matrix H (örnek):                                           │
│   ┌─────────────────────────────────┐                                      │
│   │ 1 0 1 1 0 0 1 0 0 0 0 0 0 0 │                                          │
│   │ 0 1 1 0 1 0 0 1 0 0 0 0 0 0 │                                          │
│   │ 0 0 0 1 1 1 0 0 1 0 0 0 0 0 │                                          │
│   │ 0 0 0 0 0 1 1 1 0 1 0 0 0 0 │   ← Çoğu eleman 0 (sparse)              │
│   │ 0 0 0 0 0 0 0 1 1 1 1 0 0 0 │                                          │
│   │ 0 0 0 0 0 0 0 0 0 0 1 1 1 1 │                                          │
│   └─────────────────────────────────┘                                      │
│                                                                             │
│   H × c^T = 0 (valid codeword)                                             │
│                                                                             │
│   Decoding: Belief Propagation (Message Passing)                           │
│   ┌─────────┐     ┌─────────┐                                              │
│   │Variable │◄───►│ Check   │  Mesajlar iteratif olarak geçer             │
│   │ Nodes   │     │ Nodes   │                                              │
│   └─────────┘     └─────────┘                                              │
│                                                                             │
│   Avantajları:                                                             │
│   • Paralel decoding mümkün (yüksek throughput)                            │
│   • Turbo'ya göre ~10x daha hızlı                                          │
│   • Düşük gecikme                                                          │
│   • Shannon limit'e çok yakın                                              │
│                                                                             │
│   5G NR'de:                                                                │
│   • Data channels (PDSCH, PUSCH) için                                      │
│   • İki base graph: BG1 (büyük blok), BG2 (küçük blok)                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Polar Kodlar (5G NR)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        POLAR KODLAR (5G NR)                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Polar kodlar: Kanal kapasitesine ulaşan ilk pratik kodlar                │
│   (Erdal Arıkan, 2009 - Türk bilim insanı!)                                │
│                                                                             │
│   Temel fikir: Channel Polarization                                        │
│   • N kanal → Bazıları "iyi" (hatasız), bazıları "kötü" (hatalı)           │
│   • Veri sadece "iyi" kanallara yerleştirilir                              │
│   • "Kötü" kanallar bilinen (frozen) bitlerle doldurulur                   │
│                                                                             │
│   Polarization:                                                            │
│   ┌───────┐        ┌───────────────────────────────────────┐               │
│   │Channel│        │ Çok iyi kanallar (veri burada)        │               │
│   │   1   │────►   ├───────────────────────────────────────┤               │
│   ├───────┤        │ Orta kanallar                         │               │
│   │Channel│────►   ├───────────────────────────────────────┤               │
│   │   2   │        │ Kötü kanallar (frozen, bilinen bit)   │               │
│   ├───────┤────►   └───────────────────────────────────────┘               │
│   │  ...  │                                                                │
│   └───────┘        N → ∞ için: Tamamen polarize olur                       │
│                                                                             │
│   Decoding: Successive Cancellation (SC) veya SC List                      │
│                                                                             │
│   5G NR'de:                                                                │
│   • Control channels (PDCCH, PUCCH) için                                   │
│   • Kısa blok boyutlarında LDPC'den üstün                                  │
│   • Düşük karmaşıklık                                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## HARQ (Hybrid ARQ)

### HARQ Çalışma Prensibi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         HARQ MEKANİZMASI                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   HARQ = FEC + ARQ kombinasyonu                                            │
│                                                                             │
│   Saf ARQ:                              Hybrid ARQ:                         │
│   ─────────                             ───────────                         │
│   Hatalı → Atılır                       Hatalı → Saklanır                  │
│   Retx → Yeni deneme                    Retx → Eski ile birleştir          │
│                                         (Soft Combining)                   │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                    SOFT COMBINING                                   │  │
│   │                                                                     │  │
│   │   1. İletim: [███████░░░░░░░] → Decode başarısız                    │  │
│   │              (SNR yetersiz)                                         │  │
│   │                                                                     │  │
│   │   2. İletim: [███████░░░░░░░] → İlk ile birleştir                   │  │
│   │                                                                     │  │
│   │   Birleşik: [██████████████] → Decode başarılı! ✓                   │  │
│   │             (SNR iki katına çıktı)                                  │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Soft Combining Türleri:                                                  │
│   ───────────────────────                                                  │
│   1. Chase Combining (CC):                                                 │
│      • Aynı veri tekrar gönderilir                                         │
│      • LLR (Log-Likelihood Ratio) değerleri toplanır                       │
│      • SNR kazancı: ~3 dB per retx                                         │
│                                                                             │
│   2. Incremental Redundancy (IR):                                          │
│      • Farklı parity bitleri gönderilir                                    │
│      • Etkili kod oranı düşer (daha güçlü kod)                             │
│      • CC'den daha verimli                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### HARQ Süreçleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      HARQ PROCESS PIPELINE                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE'de 8 HARQ Process (DL ve UL için ayrı):                              │
│                                                                             │
│   Subframe: 0   1   2   3   4   5   6   7   8   9   10  11  12  ...       │
│            ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───           │
│   Process: │P0 │P1 │P2 │P3 │P4 │P5 │P6 │P7 │P0 │P1 │P2 │P3 │P4 ...       │
│            └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───           │
│             │                               │                              │
│             │◄──────────── 8 ms ───────────►│                              │
│             │                               │                              │
│             TX                            ACK/NACK                         │
│                                           veya ReTX                        │
│                                                                             │
│   Neden birden fazla process?                                              │
│   • 8 ms beklerken diğer process'lerle iletim devam eder                   │
│   • Stop-and-Wait olmadan sürekli akış                                     │
│                                                                             │
│   5G NR'de:                                                                │
│   • 16 HARQ Process (DL ve UL)                                             │
│   • Esnek timing (8 ms sabit değil)                                        │
│   • Mini-slot ile daha hızlı feedback                                      │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   HARQ Feedback (ACK/NACK):                                                │
│                                                                             │
│   eNodeB ────► PDSCH (veri) ────────────► UE                               │
│                                             │                              │
│                                             │ CRC kontrol                  │
│                                             ▼                              │
│   eNodeB ◄──── PUCCH/PUSCH (ACK/NACK) ◄─── UE                              │
│                                                                             │
│   ACK: "Aldım, CRC OK"  → Yeni veri gönder                                 │
│   NACK: "Hatalı aldım"  → Retransmit (soft buffer'da birleştir)            │
│   DTX: "Hiç almadım"    → Retransmit (ilk iletim gibi)                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Code Block Group (5G NR)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CODE BLOCK GROUP (CBG) - 5G NR                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE'de:                                                                  │
│   ─────────                                                                │
│   Transport Block (TB) → Code Blocks (CB) → İletim                         │
│                                                                             │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │              Transport Block                                     │     │
│   │ [CB1][CB2][CB3][CB4][CB5][CB6][CB7][CB8]                        │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│         ↑                          ↑                                       │
│      Hatalı                     Hatalı                                     │
│                                                                             │
│   LTE: Tüm TB yeniden iletilmeli (verimsiz)                                │
│                                                                             │
│   5G NR'de CBG:                                                            │
│   ─────────────                                                            │
│   TB → CBG'lere bölünür (2, 4, 6 veya 8 CBG)                               │
│                                                                             │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │              Transport Block                                     │     │
│   │ [  CBG1   ][  CBG2   ][  CBG3   ][  CBG4   ]                    │     │
│   │ [CB1][CB2 ][CB3][CB4 ][CB5][CB6 ][CB7][CB8 ]                    │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│      ↑                          ↑                                          │
│   Hatalı                     Hatalı                                        │
│                                                                             │
│   5G NR: Sadece hatalı CBG'ler yeniden iletilir                            │
│                                                                             │
│   HARQ-ACK: [ACK, NACK, ACK, NACK]                                         │
│   ReTx: Sadece CBG2 ve CBG4                                                │
│                                                                             │
│   Kazanç: Büyük TB'lerde önemli bant genişliği tasarrufu                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## ARQ (RLC Katmanında)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         RLC ARQ (AM Mode)                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   HARQ başarısız olursa → RLC ARQ devreye girer                            │
│                                                                             │
│   Transmitter                                            Receiver          │
│       │                                                      │             │
│       │  RLC PDU SN=0                                        │             │
│       │ ─────────────────────────────────────────────────► │ ✓           │
│       │                                                      │             │
│       │  RLC PDU SN=1                                        │             │
│       │ ─────────────────────────────────────────────────► │ ✓           │
│       │                                                      │             │
│       │  RLC PDU SN=2                   ╳                    │             │
│       │ ───────────────────────────── X (HARQ max retx)      │             │
│       │                                                      │ SN=2 yok   │
│       │  RLC PDU SN=3                                        │             │
│       │ ─────────────────────────────────────────────────► │ ✓           │
│       │                                                      │             │
│       │  RLC PDU SN=4 (P=1, polling)                         │             │
│       │ ─────────────────────────────────────────────────► │             │
│       │                                                      │             │
│       │                        STATUS PDU                    │             │
│       │ ◄─────────────────────────────────────────────────── │             │
│       │  (ACK_SN=5, NACK_SN=2)                               │             │
│       │                                                      │             │
│       │  RLC PDU SN=2 (Retransmit)                           │             │
│       │ ─────────────────────────────────────────────────► │ ✓           │
│       │                                                      │ SDU teslim │
│       │                                                      │             │
│                                                                             │
│   RLC ARQ özellikleri:                                                     │
│   • Segment bazlı retransmission mümkün                                    │
│   • Reordering buffer ile sıralı teslim                                    │
│   • STATUS PDU ile seçici ACK/NACK                                         │
│   • t-Reordering timer ile eksik tespit                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## CRC (Cyclic Redundancy Check)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                               CRC                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CRC: Hata tespit mekanizması (düzeltme değil)                            │
│                                                                             │
│   Gönderici:                                                               │
│   ┌─────────────────────┐     ┌─────────────────────────────────────────┐  │
│   │ Veri                │────►│ Veri + CRC (16/24 bit)                  │  │
│   └─────────────────────┘     └─────────────────────────────────────────┘  │
│                                                                             │
│   Alıcı:                                                                   │
│   ┌─────────────────────────────────────────┐                              │
│   │ Alınan Veri + CRC                       │                              │
│   └────────────────────┬────────────────────┘                              │
│                        │                                                   │
│                        ▼                                                   │
│              ┌─────────────────────┐                                       │
│              │ CRC Hesapla         │                                       │
│              └─────────────────────┘                                       │
│                        │                                                   │
│           ┌────────────┴────────────┐                                      │
│           ▼                         ▼                                      │
│   Hesaplanan CRC              Hesaplanan CRC                               │
│   = Alınan CRC                ≠ Alınan CRC                                 │
│        ↓                           ↓                                       │
│      [OK]                       [HATA!]                                    │
│   ACK gönder                  NACK gönder                                  │
│                                                                             │
│   LTE/5G'de CRC Kullanımı:                                                 │
│   • Transport Block CRC: 24 bit (TB bütünlüğü)                             │
│   • Code Block CRC: 24 bit (CB bütünlüğü)                                  │
│   • DCI/UCI CRC: 16/24 bit (kontrol bilgisi)                               │
│                                                                             │
│   CRC-24A/CRC-24B/CRC-16:                                                  │
│   • Farklı generator polynomial'lar                                        │
│   • Farklı hata tespit kapasiteleri                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G Hata Düzeltme Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Veri Kanalı FEC** | Turbo Codes | LDPC |
| **Kontrol Kanalı FEC** | Convolutional | Polar |
| **HARQ Process** | 8 DL / 8 UL | 16 DL / 16 UL |
| **HARQ RTT** | 8 ms (FDD) | 1-4 ms (esnek) |
| **CBG Retx** | Yok | Var |
| **Soft Buffer** | TB bazlı | CBG bazlı |
| **Decode Hızı** | Orta | Yüksek |
| **Shannon Yakınlığı** | ~0.5 dB | ~0.1 dB |

---

## Performans Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FEC PERFORMANS KARŞILAŞTIRMASI                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   BLER (Block Error Rate) vs SNR:                                          │
│                                                                             │
│   BLER ▲                                                                   │
│     1  │ ╲                                                                 │
│        │  ╲  Convolutional                                                 │
│   10⁻¹ │   ╲    ╲                                                          │
│        │    ╲    ╲  Turbo                                                  │
│   10⁻² │     ╲    ╲    ╲                                                   │
│        │      ╲    ╲    ╲  LDPC                                            │
│   10⁻³ │       ╲    ╲    ╲    ╲                                            │
│        │        ╲    ╲    ╲    ╲  Polar                                    │
│   10⁻⁴ │         ╲    ╲    ╲    ╲                                          │
│        │          ╲    ╲    ╲    ╲ │                                       │
│   10⁻⁵ │           ╲    ╲    ╲    │Shannon                                 │
│        └────────────────────────────────────────────────────► SNR (dB)     │
│              0     2     4     6     8    10                               │
│                                                                             │
│   Shannon Limit: Teorik maksimum                                           │
│   Polar/LDPC: Shannon'a çok yakın (~0.1 dB)                                │
│   Turbo: Yakın (~0.5 dB)                                                   │
│   Convolutional: Uzak (~2-3 dB)                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [PHY Katmanı](../03-PROTOCOL-STACK/02-phy-layer.md) - FEC implementasyonu
- [MAC Katmanı](../03-PROTOCOL-STACK/03-mac-layer.md) - HARQ detayları
- [RLC Katmanı](../03-PROTOCOL-STACK/04-rlc-layer.md) - ARQ detayları
- [Modülasyon](01-modulation.md) - Hata ve SNR ilişkisi

---

## Referanslar

- 3GPP TS 36.212: E-UTRA Multiplexing and channel coding
- 3GPP TS 38.212: NR Multiplexing and channel coding
- 3GPP TS 36.321/38.321: MAC specification (HARQ)
- 3GPP TS 36.322/38.322: RLC specification (ARQ)

---

*Hata düzeltme mekanizmaları, kablosuz iletişimin güvenilirliğini sağlayan temel taşlardır. Çok katmanlı yaklaşım ile farklı hata senaryolarına karşı koruma sağlanır.*
