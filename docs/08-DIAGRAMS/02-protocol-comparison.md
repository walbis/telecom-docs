# Protokol Karşılaştırma Tabloları

## Özet

Bu doküman LTE, 5G, Ethernet ve diğer teknolojilerin protokol stack'lerini yan yana karşılaştırır. Tablolar ve diyagramlar, teknolojiler arası benzerlik ve farkları görselleştirir.

---

## Protokol Stack Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                           PROTOKOL STACK KARŞILAŞTIRMASI                                                        │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│     OSI            │      LTE           │       5G NR        │    Ethernet      │      WiFi 6        │         │
│     Model          │                    │                    │    (802.3)       │     (802.11ax)     │         │
│   ──────────────────────────────────────────────────────────────────────────────────────────────────────────   │
│                    │                    │                    │                  │                    │         │
│   ┌─────────────┐  │  ┌─────────────┐   │  ┌─────────────┐   │  ┌────────────┐  │  ┌─────────────┐   │         │
│   │ Application │  │  │ Application │   │  │ Application │   │  │ Application│  │  │ Application │   │         │
│   │   Layer 7   │  │  │             │   │  │             │   │  │            │  │  │             │   │         │
│   ├─────────────┤  │  ├─────────────┤   │  ├─────────────┤   │  ├────────────┤  │  ├─────────────┤   │         │
│   │Presentation │  │  │             │   │  │             │   │  │            │  │  │             │   │         │
│   │   Layer 6   │  │  │             │   │  │             │   │  │            │  │  │             │   │         │
│   ├─────────────┤  │  │   HTTP/2    │   │  │   HTTP/3    │   │  │  HTTP/x    │  │  │   HTTP/x    │   │         │
│   │   Session   │  │  │   TLS 1.2   │   │  │   QUIC      │   │  │  TLS       │  │  │   TLS       │   │         │
│   │   Layer 5   │  │  │             │   │  │             │   │  │            │  │  │             │   │         │
│   ├─────────────┤  │  ├─────────────┤   │  ├─────────────┤   │  ├────────────┤  │  ├─────────────┤   │         │
│   │  Transport  │  │  │   TCP/UDP   │   │  │   TCP/UDP   │   │  │  TCP/UDP   │  │  │   TCP/UDP   │   │         │
│   │   Layer 4   │  │  │             │   │  │             │   │  │            │  │  │             │   │         │
│   ├─────────────┤  │  ├─────────────┤   │  ├─────────────┤   │  ├────────────┤  │  ├─────────────┤   │         │
│   │   Network   │  │  │     IP      │   │  │     IP      │   │  │    IP      │  │  │     IP      │   │         │
│   │   Layer 3   │  │  │  (v4/v6)    │   │  │  (v4/v6)    │   │  │  (v4/v6)   │  │  │   (v4/v6)   │   │         │
│   ├─────────────┤  │  ├─────────────┤   │  ├─────────────┤   │  ├────────────┤  │  ├─────────────┤   │         │
│   │             │  │  │    PDCP     │   │  │    SDAP     │   │  │            │  │  │             │   │         │
│   │             │  │  │  (Encrypt,  │   │  │  (QoS Flow) │   │  │            │  │  │             │   │         │
│   │             │  │  │   ROHC)     │   │  ├─────────────┤   │  │            │  │  │             │   │         │
│   │             │  │  │             │   │  │    PDCP     │   │  │            │  │  │             │   │         │
│   │  Data Link  │  │  ├─────────────┤   │  │  (Encrypt,  │   │  │            │  │  │             │   │         │
│   │   Layer 2   │  │  │    RLC      │   │  │   ROHC)     │   │  │   LLC      │  │  │    LLC      │   │         │
│   │             │  │  │  (Segment,  │   │  ├─────────────┤   │  │  (802.2)   │  │  │   (802.2)   │   │         │
│   │             │  │  │   ARQ)      │   │  │    RLC      │   │  ├────────────┤  │  ├─────────────┤   │         │
│   │             │  │  ├─────────────┤   │  │  (Segment,  │   │  │            │  │  │             │   │         │
│   │             │  │  │    MAC      │   │  │   ARQ)      │   │  │    MAC     │  │  │    MAC      │   │         │
│   │             │  │  │  (HARQ,     │   │  ├─────────────┤   │  │ (CSMA/CD   │  │  │  (OFDMA,    │   │         │
│   │             │  │  │ Scheduling) │   │  │    MAC      │   │  │  or FD)    │  │  │  CSMA/CA)   │   │         │
│   │             │  │  │             │   │  │  (HARQ,     │   │  │            │  │  │             │   │         │
│   │             │  │  │             │   │  │ Scheduling) │   │  │            │  │  │             │   │         │
│   ├─────────────┤  │  ├─────────────┤   │  ├─────────────┤   │  ├────────────┤  │  ├─────────────┤   │         │
│   │  Physical   │  │  │    PHY      │   │  │    PHY      │   │  │    PHY     │  │  │    PHY      │   │         │
│   │   Layer 1   │  │  │  (OFDMA,    │   │  │  (OFDM,     │   │  │ (PAM-4,    │  │  │  (OFDMA,    │   │         │
│   │             │  │  │  SC-FDMA)   │   │  │  CP-OFDM)   │   │  │  NRZ)      │  │  │  256-QAM)   │   │         │
│   └─────────────┘  │  └─────────────┘   │  └─────────────┘   │  └────────────┘  │  └─────────────┘   │         │
│                    │                    │                    │                  │                    │         │
│                    │                    │                    │                  │                    │         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## User Plane vs Control Plane Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                       USER PLANE vs CONTROL PLANE                                                               │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│                    LTE                                           5G NR                                          │
│                                                                                                                 │
│   User Plane:                Control Plane:      User Plane:                Control Plane:                     │
│   ───────────                ───────────────     ───────────                ───────────────                    │
│                                                                                                                 │
│   ┌───────────┐              ┌───────────┐       ┌───────────┐              ┌───────────┐                       │
│   │    IP     │              │    NAS    │       │    IP     │              │    NAS    │                       │
│   ├───────────┤              │  (ESM +   │       ├───────────┤              │  (5GMM +  │                       │
│   │           │              │   EMM)    │       │   SDAP    │              │   5GSM)   │                       │
│   │   PDCP    │              ├───────────┤       ├───────────┤              ├───────────┤                       │
│   │           │              │    RRC    │       │   PDCP    │              │    RRC    │                       │
│   ├───────────┤              ├───────────┤       ├───────────┤              ├───────────┤                       │
│   │    RLC    │              │   PDCP    │       │    RLC    │              │   PDCP    │                       │
│   ├───────────┤              ├───────────┤       ├───────────┤              ├───────────┤                       │
│   │    MAC    │              │    RLC    │       │    MAC    │              │    RLC    │                       │
│   ├───────────┤              ├───────────┤       ├───────────┤              ├───────────┤                       │
│   │    PHY    │              │    MAC    │       │    PHY    │              │    MAC    │                       │
│   └───────────┘              ├───────────┤       └───────────┘              ├───────────┤                       │
│                              │    PHY    │                                  │    PHY    │                       │
│                              └───────────┘                                  └───────────┘                       │
│                                                                                                                 │
│   Fark: 5G'de SDAP katmanı user plane'de QoS Flow mapping için eklendi                                         │
│                                                                                                                 │
│                                                                                                                 │
│   NAS Protokol Farkları:                                                                                       │
│   ──────────────────────                                                                                       │
│                                                                                                                 │
│   │ Fonksiyon           │ LTE (EPS)               │ 5G (5GS)                │                                  │
│   ├─────────────────────┼─────────────────────────┼─────────────────────────┤                                  │
│   │ Mobility Mgmt       │ EMM (EPS MM)            │ 5G-MM                   │                                  │
│   │ Session Mgmt        │ ESM (EPS SM)            │ 5G-SM                   │                                  │
│   │ Security            │ NAS Security (EIA/EEA)  │ NAS Security (NIA/NEA)  │                                  │
│   │ Identity            │ GUTI, IMSI              │ 5G-GUTI, SUPI/SUCI      │                                  │
│   │ Attach              │ Attach Procedure        │ Registration            │                                  │
│   │ Bearer/Session      │ Bearer (EPS Bearer)     │ PDU Session             │                                  │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Hata Düzeltme Mekanizmaları Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                    HATA DÜZELTME MEKANİZMALARI                                                                   │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│   Katman      │ Mekanizma │ LTE                  │ 5G NR                │ Ethernet    │ WiFi        │           │
│   ────────────┼───────────┼──────────────────────┼──────────────────────┼─────────────┼─────────────┤           │
│               │           │                      │                      │             │             │           │
│   PHY         │ FEC       │ Turbo Code           │ LDPC (data)          │ Yok (veya   │ LDPC        │           │
│   (Layer 1)   │           │ (Rate 1/3)           │ Polar (ctrl)         │ Reed-Solomon)│ BCC        │           │
│               │           │                      │                      │             │             │           │
│   ────────────┼───────────┼──────────────────────┼──────────────────────┼─────────────┼─────────────┤           │
│               │           │                      │                      │             │             │           │
│   MAC         │ HARQ      │ 8 process            │ 16 process           │ Yok         │ Yok         │           │
│   (Layer 2)   │           │ max 8 retx           │ Dynamic              │             │ (ACK only)  │           │
│               │           │ Chase/IR             │ Chase/IR/CC          │             │             │           │
│               │           │ Sync                 │ Async (TDD)          │             │             │           │
│               │           │                      │                      │             │             │           │
│   ────────────┼───────────┼──────────────────────┼──────────────────────┼─────────────┼─────────────┤           │
│               │           │                      │                      │             │             │           │
│   RLC         │ ARQ       │ AM mode              │ AM mode              │ Yok         │ Yok         │           │
│   (Layer 2)   │           │ Polling, Status PDU  │ Polling, Status PDU  │ (üst        │ (üst        │           │
│               │           │ Reordering           │ Reordering           │  katman)    │  katman)    │           │
│               │           │                      │                      │             │             │           │
│   ────────────┼───────────┼──────────────────────┼──────────────────────┼─────────────┼─────────────┤           │
│               │           │                      │                      │             │             │           │
│   Transport   │ TCP       │ TCP retransmission   │ TCP retransmission   │ TCP         │ TCP         │           │
│   (Layer 4)   │           │ (end-to-end)         │ (end-to-end)         │ retrans     │ retrans     │           │
│               │           │                      │                      │             │             │           │
│   ────────────┼───────────┼──────────────────────┼──────────────────────┼─────────────┼─────────────┤           │
│                                                                                                                 │
│                                                                                                                 │
│   Detay: HARQ vs ARQ                                                                                           │
│   ──────────────────                                                                                           │
│                                                                                                                 │
│   HARQ (Hybrid ARQ):                           ARQ (Automatic Repeat Request):                                 │
│   • MAC katmanında                             • RLC katmanında                                                │
│   • Soft combining (başarısız paketler         • Tam retransmission                                            │
│     birleştirilerek decode)                    • Daha yüksek gecikme                                           │
│   • Çok hızlı (1-8 ms)                         • Yüksek güvenilirlik                                           │
│   • FEC + ARQ kombinasyonu                     • Sıralama (reordering)                                         │
│                                                                                                                 │
│                                                                                                                 │
│   Hata Düzeltme Akışı (5G):                                                                                    │
│   ─────────────────────────                                                                                    │
│                                                                                                                 │
│   ┌─────────┐    LDPC/Polar    ┌─────────┐    HARQ      ┌─────────┐    ARQ       ┌─────────┐                   │
│   │   TX    │────────────────►│   PHY   │────────────►│   MAC   │────────────►│   RLC   │                    │
│   │         │    (FEC)         │         │  (soft comb) │         │  (if needed) │         │                   │
│   └─────────┘                  └─────────┘              └─────────┘              └─────────┘                   │
│                                                                                                                 │
│   PHY başarısız → HARQ retry (max 16x) → HARQ başarısız → RLC ARQ → RLC başarısız → TCP retrans              │
│                                                                                                                 │
│                                                                                                                 │
│   Tipik Hata Oranları:                                                                                         │
│   ────────────────────                                                                                         │
│   │ Katman │ Girdi BLER  │ Çıktı BLER   │ Açıklama                              │                              │
│   ├────────┼─────────────┼──────────────┼───────────────────────────────────────┤                              │
│   │ PHY    │ %10-30      │ %10          │ İlk transmisyon, FEC sonrası          │                              │
│   │ HARQ   │ %10         │ %0.1-1       │ Retransmission + soft combining       │                              │
│   │ RLC    │ %0.1-1      │ %0.0001      │ Nadiren kullanılır, son savunma       │                              │
│   │ TCP    │ %0.0001     │ %0           │ End-to-end güvenilirlik               │                              │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## QoS Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                              QoS MEKANİZMALARI KARŞILAŞTIRMASI                                                  │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│   Özellik          │ LTE (EPS Bearer)     │ 5G (QoS Flow)       │ Ethernet (802.1p)  │ DiffServ (IP)     │    │
│   ─────────────────┼──────────────────────┼─────────────────────┼────────────────────┼───────────────────┤    │
│   Birim            │ Bearer               │ QoS Flow            │ Frame              │ Packet            │    │
│   Tanımlayıcı      │ EBI (EPS Bearer ID)  │ QFI (QoS Flow ID)   │ PCP (0-7)          │ DSCP (0-63)       │    │
│   Profil           │ QCI (1-9+)           │ 5QI (1-90+)         │ CoS                │ PHB               │    │
│   Granülerlik      │ Kaba (per-bearer)    │ İnce (per-flow)     │ Frame bazlı        │ Packet bazlı      │    │
│   Güvenilirlik     │ GBR/Non-GBR          │ GBR/Non-GBR/Delay   │ Yok                │ Yok               │    │
│   Gecikme garantisi│ Dolaylı (QCI)        │ Açık (PDB)          │ Yok                │ Sınırlı           │    │
│                                                                                                                 │
│                                                                                                                 │
│   QCI vs 5QI Karşılaştırması:                                                                                  │
│   ───────────────────────────                                                                                  │
│                                                                                                                 │
│   │ Değer │ LTE QCI Kullanım        │ 5G 5QI Kullanım          │ PDB (ms)  │ PELR      │ Tip      │           │
│   ├───────┼─────────────────────────┼──────────────────────────┼───────────┼───────────┼──────────┤           │
│   │   1   │ Conversational voice    │ Conversational voice     │   100     │ 10^-2     │ GBR      │           │
│   │   2   │ Conversational video    │ Conversational video     │   150     │ 10^-3     │ GBR      │           │
│   │   3   │ Real-time gaming        │ Real-time gaming         │    50     │ 10^-3     │ GBR      │           │
│   │   4   │ Non-conv video (buffer) │ Non-conv video           │   300     │ 10^-6     │ GBR      │           │
│   │   5   │ IMS signaling           │ IMS signaling            │   100     │ 10^-6     │ Non-GBR  │           │
│   │   6   │ Video (buffered)        │ Video (TCP-based)        │   300     │ 10^-6     │ Non-GBR  │           │
│   │   7   │ Voice, video, gaming    │ Voice, video, gaming     │   100     │ 10^-3     │ Non-GBR  │           │
│   │   8   │ Video (TCP) premium     │ Video (TCP) premium      │   300     │ 10^-6     │ Non-GBR  │           │
│   │   9   │ Video (TCP) default     │ Video (TCP) default      │   300     │ 10^-6     │ Non-GBR  │           │
│   ├───────┼─────────────────────────┼──────────────────────────┼───────────┼───────────┼──────────┤           │
│   │  80   │ (Yok)                   │ Low latency eMBB         │    10     │ 10^-6     │ Non-GBR  │           │
│   │  82   │ (Yok)                   │ Discrete automation      │    10     │ 10^-4     │ Delay-C  │           │
│   │  83   │ (Yok)                   │ Discrete automation      │    10     │ 10^-4     │ Delay-C  │           │
│   │  84   │ (Yok)                   │ Intelligent transport    │    30     │ 10^-5     │ Delay-C  │           │
│   │  85   │ (Yok)                   │ Electricity distribution │     5     │ 10^-5     │ Delay-C  │           │
│                                                                                                                 │
│   PDB: Packet Delay Budget                                                                                     │
│   PELR: Packet Error Loss Rate                                                                                 │
│   GBR: Guaranteed Bit Rate                                                                                     │
│   Non-GBR: Best effort (no guarantee)                                                                          │
│   Delay-C: Delay Critical (5G new)                                                                             │
│                                                                                                                 │
│                                                                                                                 │
│   DSCP ↔ 5QI Mapping Örneği:                                                                                   │
│   ──────────────────────────                                                                                   │
│                                                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────────┐              │
│   │                                                                                             │              │
│   │   UE                    gNB                    UPF                    Server                │              │
│   │   │                      │                      │                      │                    │              │
│   │   │  App → 5QI=1         │                      │  5QI=1 → DSCP=46     │                    │              │
│   │   │  (VoIP packet)       │                      │  (EF - Expedited)    │                    │              │
│   │   │──────────────────────┼──────────────────────┼──────────────────────│                    │              │
│   │   │                      │                      │                      │                    │              │
│   │   │  App → 5QI=9         │                      │  5QI=9 → DSCP=0      │                    │              │
│   │   │  (Web browsing)      │                      │  (Best Effort)       │                    │              │
│   │   │──────────────────────┼──────────────────────┼──────────────────────│                    │              │
│   │   │                      │                      │                      │                    │              │
│   │                                                                                             │              │
│   └─────────────────────────────────────────────────────────────────────────────────────────────┘              │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Şifreleme ve Güvenlik Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                         ŞİFRELEME ve GÜVENLİK KARŞILAŞTIRMASI                                                   │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│   Özellik           │ LTE                      │ 5G                       │ WiFi (WPA3)    │ Ethernet     │    │
│   ──────────────────┼──────────────────────────┼──────────────────────────┼────────────────┼──────────────┤    │
│   Kimlik Doğrulama  │ AKA                      │ 5G-AKA, EAP-AKA'        │ SAE (Dragonfly)│ 802.1X (EAP) │    │
│   Şifreleme Algo    │ EEA1 (SNOW 3G)           │ NEA1 (SNOW 3G)           │ AES-GCMP-256   │ MACsec (AES) │    │
│                     │ EEA2 (AES)               │ NEA2 (AES)               │                │              │    │
│                     │ EEA3 (ZUC)               │ NEA3 (ZUC)               │                │              │    │
│   Bütünlük Algo     │ EIA1 (SNOW 3G)           │ NIA1 (SNOW 3G)           │ GMAC           │ GMAC         │    │
│                     │ EIA2 (AES)               │ NIA2 (AES)               │                │              │    │
│                     │ EIA3 (ZUC)               │ NIA3 (ZUC)               │                │              │    │
│   Kimlik Gizliliği  │ IMSI açık (risk)         │ SUCI (şifreli)           │ MAC random     │ N/A          │    │
│   Anahtar Uzunluğu  │ 128 bit                  │ 128/256 bit              │ 128/256 bit    │ 128/256 bit  │    │
│   Şifreleme Katmanı │ PDCP (AS)                │ PDCP (AS)                │ MAC            │ MAC          │    │
│                     │ NAS                      │ NAS                      │                │              │    │
│   Forward Secrecy   │ Sınırlı                  │ Var (ECIES)              │ Var (SAE)      │ N/A          │    │
│                                                                                                                 │
│                                                                                                                 │
│   Anahtar Hiyerarşisi Karşılaştırması:                                                                         │
│   ────────────────────────────────────                                                                         │
│                                                                                                                 │
│   LTE:                                         5G:                                                              │
│                                                                                                                 │
│        K (USIM)                                     K (USIM)                                                    │
│           │                                            │                                                        │
│           ▼                                            ▼                                                        │
│        CK, IK                                       CK, IK                                                      │
│           │                                            │                                                        │
│           ▼                                            ▼                                                        │
│        KASME                                        KAUSF                                                       │
│           │                                            │                                                        │
│     ┌─────┴─────┐                               ┌──────┴──────┐                                                 │
│     ▼           ▼                               ▼             ▼                                                 │
│   KNASenc    KeNB                            KSEAF          KAMF                                                │
│   KNASint      │                                │             │                                                 │
│           ┌────┴────┐                           │       ┌─────┴─────┐                                           │
│           ▼         ▼                           ▼       ▼           ▼                                           │
│         KUPenc    KRRCenc                     KgNB   KNASenc     KNASint                                        │
│         KUPint    KRRCint                       │                                                               │
│                                           ┌─────┴─────┐                                                         │
│                                           ▼           ▼                                                         │
│                                        KUPenc      KRRCenc                                                      │
│                                        KUPint      KRRCint                                                      │
│                                                                                                                 │
│   Fark: 5G'de anchor key (KSEAF) ve home network key (KAUSF) ayrılmış                                          │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Modülasyon Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                         MODÜLASYON TEKNİKLERİ KARŞILAŞTIRMASI                                                   │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│   Teknoloji    │ Erişim Yöntemi    │ Modülasyon (Max)  │ Subcarrier │ BW (Max)      │ Verimlilik      │        │
│   ─────────────┼───────────────────┼───────────────────┼────────────┼───────────────┼─────────────────┤        │
│   LTE          │ OFDMA (DL)        │ 64-QAM            │ 15 kHz     │ 20 MHz        │ ~5 bps/Hz       │        │
│                │ SC-FDMA (UL)      │ (256-QAM Cat 11+) │            │               │                 │        │
│   ─────────────┼───────────────────┼───────────────────┼────────────┼───────────────┼─────────────────┤        │
│   5G NR FR1    │ CP-OFDM (DL/UL)   │ 256-QAM           │ 15-60 kHz  │ 100 MHz       │ ~7 bps/Hz       │        │
│                │                   │ (1024-QAM opt)    │ (SCS)      │               │                 │        │
│   ─────────────┼───────────────────┼───────────────────┼────────────┼───────────────┼─────────────────┤        │
│   5G NR FR2    │ CP-OFDM           │ 256-QAM           │ 60-120 kHz │ 400 MHz       │ ~7 bps/Hz       │        │
│   (mmWave)     │                   │                   │ (SCS)      │ (CC)          │                 │        │
│   ─────────────┼───────────────────┼───────────────────┼────────────┼───────────────┼─────────────────┤        │
│   WiFi 6       │ OFDMA             │ 1024-QAM          │ 78.125 kHz │ 160 MHz       │ ~9 bps/Hz       │        │
│   (802.11ax)   │                   │                   │            │               │                 │        │
│   ─────────────┼───────────────────┼───────────────────┼────────────┼───────────────┼─────────────────┤        │
│   10G Ethernet │ PAM-4 (fiber)     │ PAM-4             │ N/A        │ N/A           │ 2 bit/symbol    │        │
│                │                   │                   │            │               │                 │        │
│                                                                                                                 │
│                                                                                                                 │
│   QAM Constellation Boyutları:                                                                                 │
│   ─────────────────────────────                                                                                │
│                                                                                                                 │
│   Modülasyon   │ Bit/Sembol │ Constellation │ SNR Gereksinimi │ Kullanım                          │            │
│   ─────────────┼────────────┼───────────────┼─────────────────┼───────────────────────────────────┤            │
│   BPSK         │ 1          │ 2 nokta       │ ~6 dB           │ Kontrol kanalları, zayıf sinyal   │            │
│   QPSK         │ 2          │ 4 nokta       │ ~10 dB          │ Standart, orta kalite             │            │
│   16-QAM       │ 4          │ 16 nokta      │ ~16 dB          │ İyi sinyal kalitesi               │            │
│   64-QAM       │ 6          │ 64 nokta      │ ~22 dB          │ Çok iyi sinyal, yakın hücre       │            │
│   256-QAM      │ 8          │ 256 nokta     │ ~28 dB          │ Mükemmel sinyal, yüksek hız       │            │
│   1024-QAM     │ 10         │ 1024 nokta    │ ~34 dB          │ Çok yakın, LoS, WiFi indoor       │            │
│                                                                                                                 │
│                                                                                                                 │
│   Frekans Bantları:                                                                                            │
│   ─────────────────                                                                                            │
│                                                                                                                 │
│   │ Band     │ Frekans               │ Kullanım         │ Özellik                              │               │
│   ├──────────┼───────────────────────┼──────────────────┼──────────────────────────────────────┤               │
│   │ LTE      │ 700-2600 MHz          │ Macro, rural     │ İyi penetrasyon, orta kapasite       │               │
│   │ 5G FR1   │ 450-6000 MHz          │ Macro, urban     │ LTE benzeri + daha geniş BW          │               │
│   │ 5G FR2   │ 24.25-52.6 GHz        │ Dense urban      │ Yüksek kapasite, kısa mesafe         │               │
│   │ WiFi 6   │ 2.4 GHz, 5 GHz        │ Indoor           │ Lisanssız, paylaşımlı                │               │
│   │ WiFi 6E  │ 6 GHz                 │ Indoor           │ Yeni lisanssız bant                  │               │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Tanımlayıcılar Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                                 │
│                         TANIMLAYICILAR (IDENTIFIERS) KARŞILAŞTIRMASI                                            │
│                                                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                                 │
│   Kategori       │ LTE                     │ 5G                       │ Açıklama                      │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│                  │                         │                          │                               │        │
│   Kalıcı Kimlik  │ IMSI                    │ SUPI                     │ Abone kalıcı kimliği          │        │
│                  │ (Açık gönderilir)       │ (Hiç açık gönderilmez)   │                               │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│   Gizli Kimlik   │ -                       │ SUCI                     │ SUPI'nin şifreli hali         │        │
│                  │                         │ (ECIES ile şifreli)      │                               │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│   Geçici Kimlik  │ GUTI                    │ 5G-GUTI                  │ Geçici global kimlik          │        │
│   (Global)       │ (PLMN + MME + M-TMSI)   │ (PLMN + AMF + 5G-TMSI)   │                               │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│   Geçici Kimlik  │ S-TMSI                  │ 5G-S-TMSI                │ Serving area geçici kimlik    │        │
│   (Local)        │ (MME Code + M-TMSI)     │ (AMF Set + AMF Ptr + ID) │                               │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│   Cihaz Kimliği  │ IMEI                    │ PEI                      │ Cihaz donanım kimliği         │        │
│                  │                         │ (IMEI veya MAC)          │                               │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│   Radyo Kimliği  │ C-RNTI                  │ C-RNTI                   │ Hücre içi UE tanımlayıcı      │        │
│                  │                         │                          │                               │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│   Bearer/Session │ EBI (EPS Bearer ID)     │ PDU Session ID           │ Oturum/bearer tanımlayıcı     │        │
│                  │                         │ QFI (QoS Flow ID)        │                               │        │
│   ───────────────┼─────────────────────────┼──────────────────────────┼───────────────────────────────┤        │
│   Tunnel ID      │ TEID (GTP Tunnel)       │ TEID (GTP Tunnel)        │ Tünel endpoint tanımlayıcı    │        │
│                  │                         │                          │                               │        │
│                                                                                                                 │
│                                                                                                                 │
│   IMSI vs SUPI/SUCI:                                                                                           │
│   ──────────────────                                                                                           │
│                                                                                                                 │
│   LTE (IMSI açık):                         5G (SUCI şifreli):                                                  │
│                                                                                                                 │
│   UE ─────── "IMSI: 310260..." ─────────►  UE ─────── "SUCI: {encrypted}" ─────────►                           │
│              ▲                                         │                                                        │
│              │                                         ▼                                                        │
│   IMSI catcher riski!                       Home Network SUCI → SUPI decrypt                                   │
│   Konum izleme mümkün                       IMSI catcher etkisiz                                               │
│                                                                                                                 │
│                                                                                                                 │
│   Ethernet/IP Tanımlayıcıları:                                                                                 │
│   ─────────────────────────────                                                                                │
│                                                                                                                 │
│   │ Katman │ Tanımlayıcı     │ Örnek                  │ Kapsam           │                                     │
│   ├────────┼─────────────────┼────────────────────────┼──────────────────┤                                     │
│   │ L2     │ MAC Address     │ AA:BB:CC:11:22:33      │ LAN (local)      │                                     │
│   │ L2     │ VLAN ID         │ 100                    │ LAN segment      │                                     │
│   │ L3     │ IP Address      │ 192.168.1.1            │ Network/Internet │                                     │
│   │ L4     │ Port Number     │ 443 (HTTPS)            │ Application      │                                     │
│                                                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [Tam Mimari Diyagramı](01-full-architecture.md) - Mimari görselleştirme
- [Veri Akış Diyagramları](03-data-flow.md) - Akış detayları
- [Protokol Stack Genel Bakış](../03-PROTOCOL-STACK/01-stack-overview.md) - Stack detayları
- [LTE vs 5G](../07-COMPARISON/01-lte-vs-5g.md) - Teknoloji karşılaştırması

---

*Bu tablolar protokolleri karşılaştırmak için referans görevi görür. Detaylı bilgi için ilgili dokümanlar incelenmelidir.*
