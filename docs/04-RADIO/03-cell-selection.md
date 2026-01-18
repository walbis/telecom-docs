# Hücre Seçimi ve Handover

## Özet

Hücre seçimi, mobil cihazın hangi baz istasyonuna bağlanacağını belirleme sürecidir. Handover (devir) ise bağlantıyı bir hücreden diğerine aktarma işlemidir. Bu mekanizmalar kesintisiz mobilite sağlar.

---

## İlgili Terimler

[Handover](../01-GLOSSARY.md#h), [RSRP](../01-GLOSSARY.md#r), [RSRQ](../01-GLOSSARY.md#r), [SINR](../01-GLOSSARY.md#s), [Cell Reselection](../01-GLOSSARY.md#c), [Measurement Report](../01-GLOSSARY.md#m)

---

## Hücre Seçimi Süreci

### İlk Hücre Seçimi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    İLK HÜCRE SEÇİMİ (Initial Cell Selection)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE açıldığında veya kapsama kaybından sonra:                             │
│                                                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ ADIM 1: Frekans Tarama                                            │    │
│   │         UE desteklediği frekans bantlarını tarar                  │    │
│   │         (SIM'de kayıtlı operatör frekansları öncelikli)           │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                              │                                             │
│                              ▼                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ ADIM 2: Senkronizasyon Sinyali Arama                              │    │
│   │         PSS/SSS (LTE) veya SS/PBCH Block (5G NR) arar             │    │
│   │         Cell ID ve zamanlama bilgisi alır                         │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                              │                                             │
│                              ▼                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ ADIM 3: Sinyal Ölçümü                                             │    │
│   │         Her bulunan hücre için:                                   │    │
│   │         • RSRP (Reference Signal Received Power)                  │    │
│   │         • RSRQ (Reference Signal Received Quality)                │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                              │                                             │
│                              ▼                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ ADIM 4: Hücre Seçimi                                              │    │
│   │         S kriterleri kontrol edilir:                              │    │
│   │         Srxlev = RSRP - Qrxlevmin - Pcompensation                 │    │
│   │         Squal = RSRQ - Qqualmin                                   │    │
│   │         Srxlev > 0 AND Squal > 0 ise hücre uygun                  │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                              │                                             │
│                              ▼                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ ADIM 5: Sistem Bilgisi Okuma                                      │    │
│   │         MIB (Master Information Block)                            │    │
│   │         SIB1, SIB2... (System Information Blocks)                 │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                              │                                             │
│                              ▼                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ ADIM 6: Hücreye Kamp                                              │    │
│   │         UE seçilen hücrede "camped" durumuna geçer                │    │
│   │         Paging dinlemeye başlar                                   │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Sinyal Ölçüm Parametreleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SİNYAL ÖLÇÜM PARAMETRELERİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   RSRP (Reference Signal Received Power):                                  │
│   ─────────────────────────────────────────                                │
│   • Referans sinyalin alınan gücü                                          │
│   • dBm cinsinden (genellikle -44 ile -140 arası)                          │
│   • Hücre kapsamı ve path loss göstergesi                                  │
│                                                                             │
│   │ RSRP (dBm)  │ Kalite    │ Tipik Konum        │                         │
│   ├─────────────┼───────────┼────────────────────┤                         │
│   │ > -80       │ Mükemmel  │ Baz istasyonu yakını│                        │
│   │ -80 ile -90 │ İyi       │ Normal iç mekan    │                         │
│   │ -90 ile -100│ Orta      │ Bina derinliği     │                         │
│   │ -100 ile-110│ Zayıf     │ Hücre kenarı       │                         │
│   │ < -110      │ Çok zayıf │ Kapsama sınırı     │                         │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   RSRQ (Reference Signal Received Quality):                                │
│   ─────────────────────────────────────────                                │
│   • Sinyal kalitesi (girişim dahil)                                        │
│   • RSRQ = N × RSRP / RSSI                                                 │
│   • dB cinsinden (genellikle -3 ile -20 arası)                             │
│                                                                             │
│   │ RSRQ (dB)   │ Kalite    │ Girişim Durumu     │                         │
│   ├─────────────┼───────────┼────────────────────┤                         │
│   │ > -10       │ Mükemmel  │ Düşük girişim      │                         │
│   │ -10 ile -15 │ İyi/Orta  │ Normal             │                         │
│   │ -15 ile -20 │ Zayıf     │ Yüksek girişim     │                         │
│   │ < -20       │ Çok zayıf │ Çok yüksek girişim │                         │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SINR (Signal to Interference plus Noise Ratio):                          │
│   ─────────────────────────────────────────────                            │
│   • Sinyal / (Girişim + Gürültü)                                           │
│   • dB cinsinden                                                           │
│   • MCS seçiminde kullanılır                                               │
│                                                                             │
│   │ SINR (dB)   │ Beklenen Performans                  │                   │
│   ├─────────────┼──────────────────────────────────────┤                   │
│   │ > 20        │ 256-QAM, yüksek throughput           │                   │
│   │ 13-20       │ 64-QAM, iyi throughput               │                   │
│   │ 6-13        │ 16-QAM, orta throughput              │                   │
│   │ 0-6         │ QPSK, düşük throughput               │                   │
│   │ < 0         │ Bağlantı zor, edge of coverage       │                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hücre Yeniden Seçimi (Cell Reselection)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HÜCRE YENİDEN SEÇİMİ (Idle Mode)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE IDLE modda iken (bağlantı yok, sadece paging dinliyor):               │
│                                                                             │
│                    Serving Cell (mevcut)                                   │
│                          │                                                 │
│                          │ RSRP düşüyor                                    │
│                          ▼                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ Ölçüm Başlatma (Triggering)                                       │    │
│   │                                                                   │    │
│   │ Serving cell RSRP < s-IntraSearchP → Intra-freq ölçüm başla       │    │
│   │ Serving cell RSRP < s-NonIntraSearchP → Inter-freq ölçüm başla    │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                          │                                                 │
│                          ▼                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ Komşu Hücre Sıralaması (Ranking)                                  │    │
│   │                                                                   │    │
│   │ Rs = RSRP_serving + Qhyst                                         │    │
│   │ Rn = RSRP_neighbor - Qoffset                                      │    │
│   │                                                                   │    │
│   │ Qhyst: Hysteresis (ping-pong önleme)                              │    │
│   │ Qoffset: Komşu hücre offset'i                                     │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                          │                                                 │
│                          ▼                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ Yeniden Seçim Kararı                                              │    │
│   │                                                                   │    │
│   │ IF Rn > Rs ve T_reselection süresi doldu:                         │    │
│   │    → Yeni hücreye geç                                             │    │
│   │ ELSE:                                                             │    │
│   │    → Mevcut hücrede kal                                           │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   T_reselection: Tipik 0-7 saniye (ping-pong önleme için)                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

   Örnek Senaryo:
   ─────────────────────────────────────────────────────────────────────────
   Serving Cell RSRP: -100 dBm
   Neighbor Cell RSRP: -95 dBm
   Qhyst: 3 dB
   Qoffset: 0 dB

   Rs = -100 + 3 = -97 dBm
   Rn = -95 - 0 = -95 dBm

   Rn (-95) > Rs (-97) → Komşu hücre daha iyi
   T_reselection (2 sn) boyunca bu durum devam ederse → Reselection yapılır
```

---

## Handover (Connected Mode)

### Handover Tipleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         HANDOVER TİPLERİ                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. INTRA-FREQUENCY HANDOVER                                              │
│      • Aynı frekansta farklı hücreye                                       │
│      • En yaygın tip                                                       │
│      • Ölçüm sürekli yapılır                                               │
│                                                                             │
│      [UE] ─────────────────────────────────────────────────────            │
│            f1: Cell A ──────────► f1: Cell B                               │
│                                                                             │
│   2. INTER-FREQUENCY HANDOVER                                              │
│      • Farklı frekansta hücreye                                            │
│      • Gap ile ölçüm gerekebilir                                           │
│                                                                             │
│      [UE] ─────────────────────────────────────────────────────            │
│            f1: Cell A ──────────► f2: Cell B                               │
│                                                                             │
│   3. INTER-RAT HANDOVER                                                    │
│      • Farklı teknolojiye (LTE ↔ 5G, LTE ↔ 3G)                            │
│      • En karmaşık tip                                                     │
│                                                                             │
│      [UE] ─────────────────────────────────────────────────────            │
│            LTE: Cell A ─────────► 5G NR: Cell B                            │
│                                                                             │
│   4. CONDITIONAL HANDOVER (5G NR)                                          │
│      • UE'ye birden fazla hedef hücre konfigüre edilir                     │
│      • UE koşullar sağlandığında otomatik handover yapar                   │
│      • Gecikme azaltılır                                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Handover Prosedürü

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LTE/5G HANDOVER PROSEDÜRÜ                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE              Source eNB/gNB    Target eNB/gNB        MME/AMF           │
│    │                    │                │                   │              │
│    │ Measurement Config │                │                   │              │
│    │ ◄──────────────────│                │                   │              │
│    │ (Hangi hücreleri   │                │                   │              │
│    │  ölçeceğini söyler)│                │                   │              │
│    │                    │                │                   │              │
│    │ Measurement Report │                │                   │              │
│    │ ────────────────► │                │                   │              │
│    │ (Komşu hücre       │                │                   │              │
│    │  RSRP/RSRQ)        │                │                   │              │
│    │                    │                │                   │              │
│    │                    │ Handover Request                   │              │
│    │                    │ ──────────────►│                   │              │
│    │                    │                │                   │              │
│    │                    │ Handover Ack   │                   │              │
│    │                    │ ◄──────────────│                   │              │
│    │                    │ (Target cell   │                   │              │
│    │                    │  hazırlandı)   │                   │              │
│    │                    │                │                   │              │
│    │ RRC Reconfiguration│                │                   │              │
│    │ ◄──────────────────│                │                   │              │
│    │ (Handover komutu)  │                │                   │              │
│    │                    │                │                   │              │
│    │═══════════════════ HANDOVER EXECUTION ═══════════════════│              │
│    │                    │                │                   │              │
│    │ Random Access      │                │                   │              │
│    │ ────────────────────────────────────►│                   │              │
│    │                    │                │                   │              │
│    │ Random Access Response               │                   │              │
│    │ ◄────────────────────────────────────│                   │              │
│    │                    │                │                   │              │
│    │ RRC Reconfig Complete               │                   │              │
│    │ ────────────────────────────────────►│                   │              │
│    │                    │                │                   │              │
│    │                    │                │ Path Switch       │              │
│    │                    │                │ ─────────────────►│              │
│    │                    │                │                   │              │
│    │                    │                │ Path Switch Ack   │              │
│    │                    │                │ ◄─────────────────│              │
│    │                    │                │                   │              │
│    │                    │ Context Release│                   │              │
│    │                    │ ◄──────────────│                   │              │
│    │                    │                │                   │              │
│    ▼                    ▼                ▼                   ▼              │
│                                                                             │
│   Tipik handover süresi: 20-50 ms                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Measurement Configuration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ÖLÇÜM KONFİGÜRASYONU                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Measurement Report Tetikleme (Event-based):                              │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ Event A1: Serving cell belirli eşiğin üstünde                       │  │
│   │           Kullanım: Ölçümü durdurmak için                           │  │
│   │                                                                     │  │
│   │ Event A2: Serving cell belirli eşiğin altında                       │  │
│   │           Kullanım: Komşu hücre ölçümü başlatmak                    │  │
│   │                                                                     │  │
│   │ Event A3: Neighbor > Serving + offset                               │  │
│   │           Kullanım: Standart handover kararı ✓                      │  │
│   │                                                                     │  │
│   │ Event A4: Neighbor > absolute threshold                             │  │
│   │           Kullanım: Belirli hücreye yönlendirme                     │  │
│   │                                                                     │  │
│   │ Event A5: Serving < threshold1 AND Neighbor > threshold2            │  │
│   │           Kullanım: Inter-frequency/RAT handover                    │  │
│   │                                                                     │  │
│   │ Event A6: Neighbor > SCell + offset (5G NR)                         │  │
│   │           Kullanım: Secondary cell değişimi                         │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Event A3 Detay:                                                          │
│   ───────────────                                                          │
│                                                                             │
│   RSRP ▲                                                                   │
│   (dBm)│                                                                   │
│        │      Neighbor Cell                                                │
│    -85─┼────────────────────────╱──────────────────────                    │
│        │                      ╱                                            │
│        │                    ╱                                              │
│    -90─┼──────────────────╱────────────────────────────                    │
│        │                ╱   Offset = 3 dB                                  │
│        │              ╱                                                    │
│    -95─┼────────────╱──────────────────────────────────                    │
│        │          ╱  Serving Cell                                          │
│        │        ╱                                                          │
│   -100─┼──────────────────────────────────────────────                     │
│        │                                                                   │
│        └────────────────────────────────────────────────► Zaman            │
│                   │◄──TTT──►│                                              │
│                   │         │                                              │
│                Entry    Report                                             │
│              Condition  Gönderilir                                         │
│                                                                             │
│   TTT (Time to Trigger): 0 - 5120 ms                                       │
│   Offset: -24 dB ile +24 dB arası (0.5 dB adımlar)                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Handover Başarısızlıkları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HANDOVER BAŞARISIZLIKLARI                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. Too Late Handover (Geç Handover):                                     │
│   ─────────────────────────────────────                                    │
│   • UE handover komutu almadan önce serving cell kaybı                     │
│   • Radyo link failure (RLF) oluşur                                        │
│   • Çözüm: Daha erken tetikleme (offset azalt, TTT azalt)                  │
│                                                                             │
│   RSRP ▲                                                                   │
│        │     ╲                                                             │
│        │      ╲ Serving                                                    │
│        │       ╲                                                           │
│        │        ╲       ┌───────────────────────────                       │
│        │         ╲      │ Neighbor                                         │
│        │          ╳ ← RLF burada (bağlantı koptu)                          │
│        │           ╲    │ Handover komutu                                  │
│        │            ╲   │ ALAMADI                                          │
│        └────────────────┴─────────────────────────────► Zaman              │
│                                                                             │
│   2. Too Early Handover (Erken Handover):                                  │
│   ──────────────────────────────────────                                   │
│   • UE target cell'de bağlantı kuramadan RLF                               │
│   • Genellikle ping-pong durumunda                                         │
│   • Çözüm: Daha geç tetikleme (offset artır, TTT artır)                    │
│                                                                             │
│   3. Handover to Wrong Cell:                                               │
│   ──────────────────────────                                               │
│   • Yanlış hücreye handover → Hemen başka hücreye handover/RLF             │
│   • Neighbor list eksik veya yanlış                                        │
│   • Çözüm: ANR (Automatic Neighbor Relation) iyileştirmesi                 │
│                                                                             │
│   4. Ping-Pong Handover:                                                   │
│   ──────────────────────                                                   │
│   • Cell A → Cell B → Cell A → Cell B...                                   │
│   • Hücre sınırında sürekli gidip gelme                                    │
│   • Signaling overhead yüksek                                              │
│   • Çözüm: Hysteresis ve TTT artırma                                       │
│                                                                             │
│   RSRP ▲                                                                   │
│        │     ╱╲    ╱╲    ╱╲                                                │
│        │    ╱  ╲  ╱  ╲  ╱  ╲  Cell A                                       │
│        │   ╱    ╲╱    ╲╱    ╲                                              │
│        │  ╱      ╲      ╲     ╲ Cell B                                     │
│        │ ╱        ╲      ╲     ╲                                           │
│        │╱          ╲      ╲     ╲                                          │
│        └───────────────────────────────────────────────► Zaman             │
│            HO  HO  HO  HO  (çok fazla handover!)                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5G NR Handover Özellikleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    5G NR HANDOVER ÖZELLİKLERİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. Conditional Handover (CHO):                                           │
│   ─────────────────────────────                                            │
│   • Birden fazla hedef hücre önceden konfigüre edilir                      │
│   • UE koşullar sağlandığında otomatik geçiş yapar                         │
│   • Network'e rapor beklenmez → Düşük gecikme                              │
│                                                                             │
│      Network → UE: "Cell B veya C'ye geç,                                  │
│                     hangisi önce A3 event'i tetiklerse"                    │
│                                                                             │
│      UE → Cell B: (A3 tetiklendi, koşul sağlandı)                          │
│                   Random Access + Handover Complete                        │
│                                                                             │
│   2. DAPS (Dual Active Protocol Stack):                                    │
│   ─────────────────────────────────────                                    │
│   • Handover sırasında hem source hem target ile bağlantı                  │
│   • Make-before-break                                                      │
│   • Veri kaybı minimize edilir                                             │
│                                                                             │
│      Source eNB ══════╗                                                    │
│                       ╠══════ UE (iki bağlantı aktif)                      │
│      Target gNB ══════╝                                                    │
│                                                                             │
│   3. Beam-based Mobility:                                                  │
│   ───────────────────────                                                  │
│   • mmWave'de beam değişimi                                                │
│   • Intra-cell beam switching (handover olmadan)                           │
│   • Inter-cell beam handover                                               │
│                                                                             │
│      gNB                                                                   │
│      ┌────────────────┐                                                    │
│      │ ●●●●●●●●●●●●●● │                                                    │
│      └────────────────┘                                                    │
│           │    │    │                                                      │
│       Beam1 Beam2 Beam3                                                    │
│           │    │    │                                                      │
│           │    ▼    │                                                      │
│           │   [UE]  │                                                      │
│           │         │                                                      │
│           └────────►│ Beam switching (intra-cell)                          │
│                 [UE]                                                       │
│                                                                             │
│   4. L1/L2 Mobility (Layer 1/Layer 2 based):                               │
│   ──────────────────────────────────────────                               │
│   • Düşük katmanda (PHY/MAC) hızlı beam/cell switching                     │
│   • RRC signaling olmadan                                                  │
│   • Ultra-low latency (URLLC) için                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G Hücre Seçimi/Handover

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Handover Tipi** | Hard handover | Hard + DAPS |
| **Conditional HO** | Yok | Var |
| **Beam Mobility** | N/A | Var (Massive MIMO) |
| **L1/L2 Mobility** | Yok | Var |
| **Handover Gecikmesi** | 30-50 ms | 10-30 ms |
| **Inter-RAT** | LTE ↔ 3G | 5G ↔ LTE (EN-DC) |
| **Measurement Gap** | Gerekli | Azaltılmış |

---

## İlgili Dokümanlar

- [Güç Kontrolü](02-power-control.md) - RSRP, path loss
- [RAN Mimarisi](../02-ARCHITECTURE/04-ran.md) - eNodeB, gNB
- [Hata Düzeltme](04-error-correction.md) - RLF recovery
- [LTE vs 5G](../07-COMPARISON/01-lte-vs-5g.md) - Mobilite karşılaştırması

---

## Referanslar

- 3GPP TS 36.331: E-UTRA RRC Protocol
- 3GPP TS 38.331: NR RRC Protocol
- 3GPP TS 36.304: User Equipment procedures in idle mode
- 3GPP TS 38.304: NR UE procedures in idle mode

---

*Hücre seçimi ve handover, kesintisiz mobil deneyimin temelini oluşturur. Doğru parametrelendirme ile optimum performans sağlanır.*
