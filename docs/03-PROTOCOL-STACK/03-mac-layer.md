# MAC Katmanı (Medium Access Control)

## Özet

MAC katmanı, fiziksel katman ile RLC katmanı arasında yer alır. Radyo kaynaklarının zamanlaması (scheduling), HARQ ile hata kontrolü ve çoklu kullanıcı erişiminin yönetiminden sorumludur.

---

## İlgili Terimler

[MAC](../01-GLOSSARY.md#m), [HARQ](../01-GLOSSARY.md#h), [Scheduling](../01-GLOSSARY.md#s), [TTI](../01-GLOSSARY.md#t), [RNTI](../01-GLOSSARY.md#r), [BSR](../01-GLOSSARY.md#b), [PHR](../01-GLOSSARY.md#p)

---

## MAC Katmanının Görevleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        MAC KATMANI GÖREVLERİ                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │   1. Scheduling (Zamanlama)                                         │   │
│  │      ├── Hangi UE ne zaman iletim yapacak?                         │   │
│  │      ├── Hangi kaynak blokları atanacak?                           │   │
│  │      └── Hangi modülasyon/kodlama kullanılacak?                    │   │
│  │                                                                     │   │
│  │   2. HARQ (Hybrid ARQ)                                              │   │
│  │      ├── Hata tespiti ve yeniden iletim                            │   │
│  │      ├── Soft combining (yumuşak birleştirme)                      │   │
│  │      └── Stop-and-Wait protokolü                                   │   │
│  │                                                                     │   │
│  │   3. Multiplexing/Demultiplexing                                    │   │
│  │      ├── Logical channel'ları transport channel'a map etme         │   │
│  │      └── MAC PDU oluşturma                                         │   │
│  │                                                                     │   │
│  │   4. Random Access Procedure                                        │   │
│  │      └── İlk erişim ve senkronizasyon                              │   │
│  │                                                                     │   │
│  │   5. DRX (Discontinuous Reception)                                  │   │
│  │      └── Güç tasarrufu için periyodik uyku                         │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Scheduling (Zamanlama)

### Temel Kavram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SCHEDULING AKIŞI                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                         eNodeB/gNB (Scheduler)                              │
│                               │                                             │
│                               ▼                                             │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │                    SCHEDULING KARARLARI                          │     │
│   │                                                                  │     │
│   │   Girdiler:                        Çıktılar:                     │     │
│   │   ├── Buffer durumu (BSR)          ├── RB ataması               │     │
│   │   ├── Kanal kalitesi (CQI)         ├── MCS (Mod+Coding)         │     │
│   │   ├── QoS gereksinimleri           ├── HARQ process ID          │     │
│   │   ├── Güç durumu (PHR)             ├── TPC komutları            │     │
│   │   └── Geçmiş iletişim bilgisi      └── Timing advance           │     │
│   │                                                                  │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                               │                                             │
│           ┌───────────────────┼───────────────────┐                        │
│           ▼                   ▼                   ▼                        │
│       ┌──────┐           ┌──────┐           ┌──────┐                       │
│       │ UE 1 │           │ UE 2 │           │ UE 3 │                       │
│       └──────┘           └──────┘           └──────┘                       │
│                                                                             │
│   Not: Scheduling kararı eNodeB/gNB'de merkezi olarak alınır               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Scheduling Algoritmaları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SCHEDULING ALGORİTMALARI                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. Round Robin (RR)                                                       │
│      ├── Tüm kullanıcılara eşit kaynak                                     │
│      ├── Basit, adil ama verimsiz                                          │
│      └── Kanal durumunu dikkate almaz                                      │
│                                                                             │
│   2. Max C/I (Maximum Carrier to Interference)                              │
│      ├── En iyi kanala sahip UE öncelikli                                  │
│      ├── Maksimum throughput                                               │
│      └── Hücre kenarındaki kullanıcılar açlık çekebilir                    │
│                                                                             │
│   3. Proportional Fair (PF)                                                 │
│      ├── Formül: UE_priority = Instant_Rate / Average_Rate                 │
│      ├── Adalet ve verimlilik dengesi                                      │
│      └── En yaygın kullanılan algoritma                                    │
│                                                                             │
│   4. QoS-Aware Scheduling                                                   │
│      ├── QCI/5QI'ya göre önceliklendirme                                   │
│      ├── VoLTE: Düşük gecikme garantisi                                    │
│      └── Video: Yüksek throughput                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

Proportional Fair Örnek:
─────────────────────────────────────────────────────────────────────────────
│ UE   │ Anlık Hız  │ Ortalama Hız │ Öncelik (Anlık/Ort) │ Seçim │
├──────┼────────────┼──────────────┼─────────────────────┼───────┤
│ UE 1 │ 50 Mbps    │ 40 Mbps      │ 1.25                │       │
│ UE 2 │ 10 Mbps    │ 5 Mbps       │ 2.00                │ ✓     │ ← Seçildi
│ UE 3 │ 30 Mbps    │ 30 Mbps      │ 1.00                │       │
─────────────────────────────────────────────────────────────────────────────

UE 2 anlık hızı düşük olsa da, ortalamasına göre şu an iyi durumda
→ Ona şans verilir → Uzun vadede herkes adil paylaşır
```

---

## HARQ (Hybrid ARQ)

### Temel Prensip

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            HARQ MEKANİZMASI                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Hybrid = FEC (Forward Error Correction) + ARQ (Automatic Repeat reQuest) │
│                                                                             │
│   Geleneksel ARQ:                    Hybrid ARQ:                           │
│   ─────────────────                  ───────────────                       │
│   Hatalı paket → Atılır              Hatalı paket → Saklanır               │
│   Yeniden iletim iste                Yeniden iletim iste                   │
│   Yeni paket al → Decode             Eski + Yeni birleştir → Decode        │
│                                      (Soft Combining)                       │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Soft Combining Türleri:                                                  │
│                                                                             │
│   1. Chase Combining (CC):                                                 │
│      ├── Aynı veri tekrar gönderilir                                       │
│      └── Alıcı sinyalleri toplar (SNR artışı)                              │
│                                                                             │
│   2. Incremental Redundancy (IR):                                          │
│      ├── Her seferinde farklı parity bitleri gönderilir                    │
│      ├── Kod oranı etkili olarak düşer                                     │
│      └── Daha verimli ama daha karmaşık                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### HARQ Zamanlama (LTE)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      LTE HARQ ZAMANLAMASI (FDD)                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Subframe:    0    1    2    3    4    5    6    7    8    9    10   11   │
│               ─────────────────────────────────────────────────────────────│
│   eNodeB:    [TX1]              [ReTX1]                                    │
│   (PDSCH)      │                   ▲                                       │
│                │                   │                                       │
│                ▼      ┌────────────┘                                       │
│   UE:              [ACK/NACK]                                              │
│   (PUCCH)              │                                                   │
│                        │                                                   │
│                ┌───────┘                                                   │
│                │                                                           │
│   Zaman:    0 ms    4 ms    8 ms                                           │
│               │◄─────►│◄─────►│                                            │
│                  4ms     4ms                                               │
│                                                                           │
│   RTT (Round Trip Time) = 8 ms                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

LTE'de 8 HARQ Process:
─────────────────────────────────────────────────────────────────────────────
Subframe:  0    1    2    3    4    5    6    7    0    1    2    3    ...
Process:   P0   P1   P2   P3   P4   P5   P6   P7   P0   P1   P2   P3   ...
                                                    ↑
                                                    P0 için ACK/NACK geldi
                                                    Yeni TX veya ReTX

→ 8 ms beklerken bile sürekli iletim yapılabilir (pipeline)
```

### 5G NR HARQ Farkları

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **HARQ Process Sayısı** | 8 (DL), 8 (UL) | 16 (DL), 16 (UL) |
| **Minimum RTT** | 8 ms | 1-4 ms (SCS'e bağlı) |
| **Feedback Zamanlaması** | Sabit (4 ms) | Esnek (configurable) |
| **Asenkron HARQ** | Yok (UL) | Var (DL ve UL) |
| **CBG (Code Block Group)** | Yok | Var (kısmi retransmission) |

```
5G NR CBG (Code Block Group) Retransmission:
─────────────────────────────────────────────────────────────────────────────

LTE'de:
┌────────────────────────────────────────────────────────┐
│                    Transport Block                      │
│  [CB1][CB2][CB3][CB4][CB5][CB6][CB7][CB8]              │
└────────────────────────────────────────────────────────┘
       ↑                    ↑
    Hatalı               Hatalı

    → Tüm TB yeniden iletilmeli

5G NR'de:
┌────────────────────────────────────────────────────────┐
│                    Transport Block                      │
│  [CBG1    ][CBG2    ][CBG3    ][CBG4    ]              │
│  [CB1][CB2][CB3][CB4][CB5][CB6][CB7][CB8]              │
└────────────────────────────────────────────────────────┘
       ↑                    ↑
    CBG1 hatalı         CBG3 hatalı

    → Sadece CBG1 ve CBG3 yeniden iletilir
    → Bant genişliği tasarrufu
```

---

## MAC PDU Yapısı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           MAC PDU FORMATI                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────┬─────────┬─────────┬─────────┬─────────────────────┐          │
│   │MAC      │MAC      │MAC      │MAC      │                     │          │
│   │Subheader│Subheader│Subheader│Subheader│    MAC SDUs/CEs     │          │
│   │   1     │   2     │   3     │   n     │                     │          │
│   └─────────┴─────────┴─────────┴─────────┴─────────────────────┘          │
│                                                                             │
│   MAC Subheader (LTE):                                                     │
│   ┌─────┬─────┬───────┬────────────────────┐                               │
│   │  R  │  E  │ LCID  │   L (opsiyonel)    │                               │
│   │ 1b  │ 1b  │  5b   │   8/16 bit         │                               │
│   └─────┴─────┴───────┴────────────────────┘                               │
│                                                                             │
│   R    = Reserved                                                          │
│   E    = Extension (1=daha fazla subheader var)                            │
│   LCID = Logical Channel ID                                                │
│   L    = Length (SDU uzunluğu)                                             │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   MAC Control Elements (CE):                                               │
│   ├── BSR (Buffer Status Report) - UE buffer durumu                        │
│   ├── PHR (Power Headroom Report) - Güç rezervi                            │
│   ├── C-RNTI - Cell Radio Network Temporary Identifier                     │
│   ├── Timing Advance - Zamanlama düzeltmesi                                │
│   └── DRX Command - Uyku modu komutu                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Logical ve Transport Channels

### Channel Mapping

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LOGICAL → TRANSPORT CHANNEL MAPPING                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LOGICAL CHANNELS                    TRANSPORT CHANNELS                   │
│   (Ne taşınıyor?)                     (Nasıl taşınıyor?)                   │
│                                                                             │
│   ┌─────────────────────┐                                                  │
│   │ Control Channels    │                                                  │
│   ├─────────────────────┤             ┌───────────────┐                    │
│   │ BCCH (Broadcast)    │────────────►│ BCH           │ Sistem bilgisi     │
│   │ PCCH (Paging)       │────────────►│ PCH           │ Paging             │
│   │ CCCH (Common Ctrl)  │───┐         │               │                    │
│   │ DCCH (Dedicated Ctrl)│──┼────────►│ DL-SCH/UL-SCH │ Paylaşımlı         │
│   └─────────────────────┘   │         └───────────────┘                    │
│                             │                                              │
│   ┌─────────────────────┐   │                                              │
│   │ Traffic Channels    │   │                                              │
│   ├─────────────────────┤   │         ┌───────────────┐                    │
│   │ DTCH (Dedicated     │───┴────────►│ DL-SCH/UL-SCH │ Kullanıcı verisi   │
│   │       Traffic)      │             └───────────────┘                    │
│   └─────────────────────┘                                                  │
│                                                                             │
│                                       ┌───────────────┐                    │
│   Random Access ─────────────────────►│ RACH          │ İlk erişim         │
│                                       └───────────────┘                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Random Access Procedure

### Contention-Based Random Access (CBRA)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RANDOM ACCESS PROCEDURE (4-Step)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE                                                   eNodeB/gNB           │
│    │                                                        │               │
│    │  Msg1: Random Access Preamble                          │               │
│    │  (PRACH üzerinden, rastgele preamble seçimi)           │               │
│    │ ──────────────────────────────────────────────────────►│               │
│    │                                                        │               │
│    │  Msg2: Random Access Response (RAR)                    │               │
│    │  (Timing Advance, Temp C-RNTI, UL Grant)               │               │
│    │ ◄──────────────────────────────────────────────────────│               │
│    │                                                        │               │
│    │  Msg3: Scheduled Transmission                          │               │
│    │  (RRC Connection Request veya diğer)                   │               │
│    │ ──────────────────────────────────────────────────────►│               │
│    │                                                        │               │
│    │  Msg4: Contention Resolution                           │               │
│    │  (UE tanımlayıcısı ile onay)                           │               │
│    │ ◄──────────────────────────────────────────────────────│               │
│    │                                                        │               │
│    ▼                                                        ▼               │
│                                                                             │
│   Contention (Çakışma) Durumu:                                             │
│   ─────────────────────────────                                            │
│   İki UE aynı preamble'ı seçerse:                                          │
│   ├── İkisi de Msg2 alır                                                   │
│   ├── İkisi de Msg3 gönderir                                               │
│   ├── Msg4'te sadece biri onaylanır                                        │
│   └── Diğeri yeniden deneme yapar (backoff timer ile)                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5G NR: 2-Step RACH

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    5G NR 2-STEP RANDOM ACCESS                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE                                                   gNB                  │
│    │                                                    │                   │
│    │  MsgA = Preamble + PUSCH Payload                   │                   │
│    │  (Preamble ve veri birlikte)                       │                   │
│    │ ──────────────────────────────────────────────────►│                   │
│    │                                                    │                   │
│    │  MsgB = RAR + Contention Resolution                │                   │
│    │  (Birleştirilmiş yanıt)                            │                   │
│    │ ◄──────────────────────────────────────────────────│                   │
│    │                                                    │                   │
│    ▼                                                    ▼                   │
│                                                                             │
│   Avantaj: Düşük gecikme (URLLC için ideal)                                │
│   Dezavantaj: Daha fazla kaynak kullanımı                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## DRX (Discontinuous Reception)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DRX MEKANİZMASI                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Amaç: UE'nin sürekli PDCCH dinlemesini önleyerek pil tasarrufu           │
│                                                                             │
│   Zaman ──────────────────────────────────────────────────────────────────► │
│                                                                             │
│   ┌──────┐                ┌──────┐                ┌──────┐                 │
│   │Active│   Sleep        │Active│   Sleep        │Active│                 │
│   │      │                │      │                │      │                 │
│   └──────┘                └──────┘                └──────┘                 │
│   │◄────►│◄──────────────►│◄────►│◄──────────────►│◄────►│                 │
│    On     Off (DRX Cycle)  On     Off              On                      │
│   Duration                Duration                Duration                  │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   DRX Parametreleri:                                                       │
│   ├── onDurationTimer: Aktif süre                                          │
│   ├── drx-InactivityTimer: Son PDCCH'den sonra bekleme                     │
│   ├── shortDRX-Cycle: Kısa DRX periyodu                                    │
│   ├── longDRX-Cycle: Uzun DRX periyodu                                     │
│   └── drx-RetransmissionTimer: HARQ retx için aktif kalma                  │
│                                                                             │
│   Tipik Değerler:                                                          │
│   ├── onDuration: 1-200 ms                                                 │
│   ├── Short DRX: 10-640 ms                                                 │
│   └── Long DRX: 10-2560 ms                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Buffer Status Report (BSR)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BUFFER STATUS REPORT (BSR)                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE ──────► "Göndermem gereken X byte veri var" ──────► eNodeB/gNB        │
│                                                                             │
│   BSR Tipleri:                                                             │
│   ├── Short BSR: Tek bir LCG (Logical Channel Group) için                  │
│   ├── Long BSR: Tüm LCG'ler için                                           │
│   └── Truncated BSR: Kısaltılmış (alan yetersizliğinde)                    │
│                                                                             │
│   Logical Channel Groups (LCG):                                            │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │ LCG 0: En yüksek öncelik (SRB'ler, kontrol mesajları)          │      │
│   │ LCG 1: Yüksek öncelik (VoLTE gibi)                              │      │
│   │ LCG 2: Orta öncelik (Video streaming)                           │      │
│   │ LCG 3: Düşük öncelik (Best effort, web browsing)                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   BSR Trigger'ları:                                                        │
│   ├── Yeni veri geldiğinde (Regular BSR)                                   │
│   ├── Retransmission sırasında (Retx BSR)                                  │
│   └── Periyodik olarak (Periodic BSR)                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Scheduling Request (SR)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SCHEDULING REQUEST (SR)                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Senaryo: UE'nin göndereceği veri var ama UL grant yok                    │
│                                                                             │
│   UE                                                   eNodeB/gNB           │
│    │                                                        │               │
│    │  SR (Scheduling Request)                               │               │
│    │  (PUCCH üzerinden, 1 bit)                              │               │
│    │ ──────────────────────────────────────────────────────►│               │
│    │                                                        │               │
│    │  UL Grant (DCI Format 0/0_0)                           │               │
│    │  (PDCCH üzerinden, kaynak atama)                       │               │
│    │ ◄──────────────────────────────────────────────────────│               │
│    │                                                        │               │
│    │  Data + BSR                                            │               │
│    │  (PUSCH üzerinden)                                     │               │
│    │ ──────────────────────────────────────────────────────►│               │
│    │                                                        │               │
│                                                                             │
│   SR Configuration:                                                        │
│   ├── sr-PUCCH-ResourceIndex: SR için kullanılacak kaynak                  │
│   ├── sr-ConfigIndex: SR fırsatlarının zamanlaması                         │
│   └── sr-TransMax: Maksimum SR deneme sayısı                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G NR MAC Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Scheduling Granularity** | 1 ms (TTI) | 1 sembol - 1 slot (esnek) |
| **HARQ Process** | 8 DL / 8 UL | 16 DL / 16 UL |
| **HARQ Feedback** | Sabit timing | Esnek timing |
| **CBG Retransmission** | Yok | Var |
| **Beam Management** | Yok | MAC CE ile beam raporlama |
| **BWP Switching** | Yok | MAC CE ile BWP değişimi |
| **2-Step RACH** | Yok | Var (düşük gecikme) |
| **DRX** | Basit | Gelişmiş (secondary cell DRX) |

---

## İlgili Dokümanlar

- [PHY Katmanı](02-phy-layer.md) - Alt katman
- [RLC Katmanı](04-rlc-layer.md) - Üst katman
- [Hata Düzeltme](../04-RADIO/04-error-correction.md) - HARQ detayları
- [Stack Genel Bakış](01-stack-overview.md) - Tüm katmanlar

---

## Referanslar

- 3GPP TS 36.321: E-UTRA MAC protocol (LTE)
- 3GPP TS 38.321: NR MAC protocol (5G)
- 3GPP TS 36.213/38.213: Physical layer procedures

---

*MAC katmanı, radyo kaynaklarının verimli kullanımını sağlayan kritik bir katmandır. Scheduling ve HARQ mekanizmaları sayesinde hem spektral verimlilik hem de güvenilirlik artırılır.*
