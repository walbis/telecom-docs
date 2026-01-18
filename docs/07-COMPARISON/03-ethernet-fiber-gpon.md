# Ethernet, Fiber ve GPON

## Özet

Bu doküman kablolu ağ teknolojilerini (Ethernet, Fiber, GPON) detaylı olarak karşılaştırır. Her teknolojinin çalışma prensipleri, kullanım alanları ve avantajları ele alınır.

---

## Teknoloji Karşılaştırma Tablosu

| Özellik | Ethernet (Bakır) | Fiber (Point-to-Point) | GPON (PON) |
|---------|------------------|------------------------|------------|
| **Ortam** | Cat5e/Cat6/Cat7 UTP | SMF/MMF Fiber | SMF Fiber |
| **Mesafe** | 100m (Cat6) | 10-80 km | 20 km (max) |
| **Hız** | 1-10 Gbps | 10-400 Gbps | 2.5/10 Gbps |
| **Topoloji** | Star/Bus | Point-to-Point | Point-to-Multipoint |
| **Maliyet** | Düşük | Yüksek | Orta |
| **Paylaşım** | Switch bazlı | Dedicated | 1:32/1:64 split |
| **Kullanım** | LAN, Enterprise | Backbone, DC | FTTH, Access |

---

## Ethernet (IEEE 802.3)

### Temel Özellikler

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ETHERNET STANDARTLARI                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Standard          │ Hız        │ Ortam              │ Mesafe              │
│   ──────────────────┼────────────┼────────────────────┼──────────────────── │
│   10BASE-T          │ 10 Mbps    │ Cat3 UTP           │ 100m                │
│   100BASE-TX        │ 100 Mbps   │ Cat5 UTP           │ 100m                │
│   1000BASE-T (GbE)  │ 1 Gbps     │ Cat5e/Cat6 UTP     │ 100m                │
│   2.5GBASE-T        │ 2.5 Gbps   │ Cat5e UTP          │ 100m                │
│   5GBASE-T          │ 5 Gbps     │ Cat6 UTP           │ 100m                │
│   10GBASE-T         │ 10 Gbps    │ Cat6a/Cat7 UTP     │ 100m                │
│   25GBASE-T         │ 25 Gbps    │ Cat8 UTP           │ 30m                 │
│   40GBASE-T         │ 40 Gbps    │ Cat8 UTP           │ 30m                 │
│                                                                             │
│   Fiber Versiyonlar:                                                        │
│   ──────────────────┼────────────┼────────────────────┼──────────────────── │
│   1000BASE-SX       │ 1 Gbps     │ MMF 850nm          │ 550m                │
│   1000BASE-LX       │ 1 Gbps     │ SMF 1310nm         │ 10km                │
│   10GBASE-SR        │ 10 Gbps    │ MMF 850nm          │ 300m                │
│   10GBASE-LR        │ 10 Gbps    │ SMF 1310nm         │ 10km                │
│   100GBASE-SR4      │ 100 Gbps   │ MMF (4x25G)        │ 100m                │
│   100GBASE-LR4      │ 100 Gbps   │ SMF (4x25G WDM)    │ 10km                │
│   400GBASE-SR8      │ 400 Gbps   │ MMF (8x50G)        │ 100m                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Ethernet Frame Formatı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ETHERNET FRAME (IEEE 802.3)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────┬─────────┬──────────┬──────────┬──────┬─────────┬─────────┐  │
│   │ Preamble │   SFD   │ Dest MAC │ Src MAC  │ Type │ Payload │   FCS   │  │
│   │  7 byte  │ 1 byte  │  6 byte  │  6 byte  │2 byte│46-1500B │ 4 byte  │  │
│   └──────────┴─────────┴──────────┴──────────┴──────┴─────────┴─────────┘  │
│                                                                             │
│   Preamble: 10101010... (senkronizasyon)                                   │
│   SFD: Start Frame Delimiter (10101011)                                    │
│   Dest MAC: Hedef MAC adresi                                               │
│   Src MAC: Kaynak MAC adresi                                               │
│   EtherType: Protokol tipi (0x0800 = IPv4, 0x86DD = IPv6)                  │
│   Payload: Veri (46-1500 byte, MTU)                                        │
│   FCS: Frame Check Sequence (CRC-32)                                       │
│                                                                             │
│   Toplam Frame Boyutu: 64 - 1518 byte (VLAN tag ile 1522)                  │
│   Jumbo Frame: 9000 byte MTU (bazı switch'lerde)                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Modülasyon Teknikleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ETHERNET MODÜLASYON TEKNİKLERİ                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Bakır Kablo Modülasyonları:                                              │
│   ─────────────────────────────                                            │
│                                                                             │
│   10BASE-T:    Manchester Encoding                                         │
│                Her bit için bir geçiş                                      │
│                ┌──┐  ┌──┐     ┌──┐                                         │
│                │  │  │  │     │  │   1 = Low→High                          │
│             ───┘  └──┘  └─────┘  └── 0 = High→Low                          │
│                                                                             │
│   100BASE-TX:  4B/5B + MLT-3                                               │
│                4 bit → 5 bit kodlama                                       │
│                3-seviyeli sinyal (-1, 0, +1)                               │
│                                                                             │
│   1000BASE-T:  PAM-5 (Pulse Amplitude Modulation)                          │
│                5 seviye: -2, -1, 0, +1, +2                                 │
│                4 çift kablo, tam dupleks                                   │
│                Her çiftte 250 Mbps                                         │
│                                                                             │
│   10GBASE-T:   PAM-16 veya DSQ-128                                         │
│                16 seviye, ileri hata düzeltme (LDPC)                       │
│                Echo/NEXT cancellation gerekli                              │
│                                                                             │
│   Fiber Modülasyonları:                                                    │
│   ─────────────────────                                                    │
│                                                                             │
│   NRZ (Non-Return to Zero):                                                │
│                1 = Işık var                                                │
│                0 = Işık yok                                                │
│                Basit, düşük hız                                            │
│                                                                             │
│   PAM-4:       4 seviye (00, 01, 10, 11)                                   │
│                2 bit/sembol                                                │
│                100G/400G Ethernet                                          │
│                                                                             │
│   Coherent:    QPSK, 16-QAM                                                │
│                Faz ve genlik modülasyonu                                   │
│                400G+ uzun mesafe                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Switching ve VLAN

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      ETHERNET SWITCHING                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                         ┌─────────────┐                                     │
│                         │   Switch    │                                     │
│                         │  ┌───────┐  │                                     │
│                         │  │ MAC   │  │                                     │
│                         │  │ Table │  │                                     │
│                         │  └───────┘  │                                     │
│                         └──┬──┬──┬──┬─┘                                     │
│                            │  │  │  │                                       │
│                   Port 1 ──┘  │  │  └── Port 4                              │
│                      Port 2 ──┘  └── Port 3                                 │
│                                                                             │
│   MAC Address Table:                                                        │
│   ┌──────────────────┬──────┬──────────┐                                   │
│   │ MAC Address      │ Port │ VLAN     │                                   │
│   ├──────────────────┼──────┼──────────┤                                   │
│   │ AA:BB:CC:11:22:33│  1   │ 10       │                                   │
│   │ AA:BB:CC:44:55:66│  2   │ 10       │                                   │
│   │ AA:BB:CC:77:88:99│  3   │ 20       │                                   │
│   └──────────────────┴──────┴──────────┘                                   │
│                                                                             │
│   VLAN Tag (802.1Q):                                                       │
│   ┌──────┬──────┬───────┬──────────────────────────────┐                   │
│   │ TPID │ PCP  │ DEI   │        VLAN ID (12 bit)      │                   │
│   │0x8100│3 bit │1 bit  │         0-4095               │                   │
│   └──────┴──────┴───────┴──────────────────────────────┘                   │
│                                                                             │
│   PCP (Priority Code Point): QoS için 0-7 öncelik                          │
│   DEI (Drop Eligible Indicator): Tıkanıklıkta düşürülebilir                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Fiber Optik İletişim

### Fiber Tipleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         FİBER TİPLERİ                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Single Mode Fiber (SMF):                                                  │
│   ─────────────────────────                                                │
│   • Core çapı: 8-10 µm                                                     │
│   • Cladding: 125 µm                                                       │
│   • Dalga boyu: 1310nm, 1550nm                                             │
│   • Mesafe: 10-100+ km                                                     │
│   • Dispersiyon: Düşük                                                     │
│   • Kullanım: Telekom, WAN, Backbone                                       │
│                                                                             │
│        ┌─────────────────────────────────────────┐                         │
│        │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│ Cladding 125µm          │
│        │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓█████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│ Core 9µm                │
│        │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│                         │
│        └─────────────────────────────────────────┘                         │
│        ════════════════════►  Tek mod yayılım                              │
│                                                                             │
│   Multi Mode Fiber (MMF):                                                   │
│   ────────────────────────                                                 │
│   • Core çapı: 50 µm veya 62.5 µm                                          │
│   • Cladding: 125 µm                                                       │
│   • Dalga boyu: 850nm, 1300nm                                              │
│   • Mesafe: 100m - 2km                                                     │
│   • Dispersiyon: Yüksek (modal dispersion)                                 │
│   • Kullanım: Data center, LAN                                             │
│                                                                             │
│        ┌─────────────────────────────────────────┐                         │
│        │▓▓▓▓▓▓▓▓▓████████████████████▓▓▓▓▓▓▓▓▓▓│ Cladding 125µm          │
│        │▓▓▓▓▓▓▓▓▓████████████████████▓▓▓▓▓▓▓▓▓▓│ Core 50µm               │
│        │▓▓▓▓▓▓▓▓▓████████████████████▓▓▓▓▓▓▓▓▓▓│                         │
│        └─────────────────────────────────────────┘                         │
│        ═══╲═══╱═══╲═══╱═══╲═══╱═══►  Çoklu mod yayılım                    │
│                                                                             │
│   MMF Tipleri (OM):                                                        │
│   OM1: 62.5µm, 100m@1Gbps, 33m@10Gbps (turuncu)                           │
│   OM2: 50µm, 100m@1Gbps, 82m@10Gbps (turuncu)                             │
│   OM3: 50µm, 300m@10Gbps, laser optimized (aqua)                          │
│   OM4: 50µm, 400m@10Gbps, 150m@40Gbps (aqua)                              │
│   OM5: 50µm, SWDM destekli, 400m@10Gbps (lime green)                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Dalga Boyu Bölümleme (WDM)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    WAVELENGTH DIVISION MULTIPLEXING (WDM)                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WDM: Tek fiber üzerinde birden fazla dalga boyu                          │
│                                                                             │
│   CWDM (Coarse WDM):                                                        │
│   ─────────────────                                                        │
│   • 18 kanal (1270nm - 1610nm)                                             │
│   • Kanal aralığı: 20nm                                                    │
│   • Mesafe: ~80km                                                          │
│   • Maliyet: Düşük                                                         │
│   • Sıcaklık kontrolü gerekmez                                             │
│                                                                             │
│   DWDM (Dense WDM):                                                         │
│   ────────────────                                                         │
│   • 40-96+ kanal (C-band: 1530-1565nm)                                     │
│   • Kanal aralığı: 0.4nm (50GHz) veya 0.8nm (100GHz)                       │
│   • Mesafe: 100+ km (amplifier ile 1000+ km)                               │
│   • Maliyet: Yüksek                                                        │
│   • Sıcaklık kontrolü gerekli                                              │
│                                                                             │
│   Örnek DWDM Sistemi:                                                       │
│                                                                             │
│   λ1 ──┐                                    ┌── λ1                          │
│   λ2 ──┼──┐   ┌───────────────────┐   ┌──┼── λ2                           │
│   λ3 ──┼──┼───│     Fiber         │───┼──┼── λ3                           │
│   λ4 ──┼──┘   └───────────────────┘   └──┼── λ4                           │
│   λn ──┘      MUX              DEMUX      └── λn                           │
│                                                                             │
│   Kapasite örneği:                                                         │
│   96 kanal × 400 Gbps/kanal = 38.4 Tbps tek fiber çifti                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Optik Amplifier ve Mesafe

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    OPTİK AMPLİFİER SİSTEMLERİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   EDFA (Erbium-Doped Fiber Amplifier):                                      │
│   ─────────────────────────────────────                                    │
│   • C-band (1530-1565nm) için ideal                                        │
│   • 20-30 dB kazanç                                                        │
│   • Her 80-100 km'de bir                                                   │
│                                                                             │
│   Span Layout:                                                              │
│                                                                             │
│   TX ──►[80km Fiber]──►[EDFA]──►[80km Fiber]──►[EDFA]──►...──► RX          │
│                          ▲                        ▲                         │
│                       Amplifier               Amplifier                     │
│                       Site 1                  Site 2                        │
│                                                                             │
│   Kayıp Hesabı:                                                            │
│   ─────────────                                                            │
│   Fiber attenuation: ~0.2 dB/km (1550nm)                                   │
│   80 km span: 80 × 0.2 = 16 dB kayıp                                       │
│   Connector kayıpları: ~0.5 dB × splice sayısı                             │
│   EDFA kazancı: ~17-20 dB                                                  │
│                                                                             │
│   Link Budget Örneği:                                                       │
│   TX Power:           0 dBm                                                │
│   Fiber loss (80km): -16 dB                                                │
│   Connector loss:     -2 dB                                                │
│   EDFA gain:         +20 dB                                                │
│   Fiber loss (80km): -16 dB                                                │
│   RX sensitivity:    -20 dBm                                               │
│   Margin:            -14 dBm (OK, > -20 dBm)                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## GPON (Gigabit Passive Optical Network)

### Mimari

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         GPON MİMARİSİ                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                                                                             │
│   ┌───────────┐                                      ┌─────────┐           │
│   │           │                                  ┌───│  ONT 1  │ Ev 1      │
│   │    OLT    │      Feeder       ┌────────┐    │   └─────────┘           │
│   │           │      Fiber        │Splitter│────┼───┌─────────┐           │
│   │  (Central │──────────────────►│ 1:32   │    │   │  ONT 2  │ Ev 2      │
│   │   Office) │      ~20km        │        │────┼───└─────────┘           │
│   │           │                   └────────┘    │   ┌─────────┐           │
│   │           │                                 └───│  ONT 32 │ Ev 32     │
│   └───────────┘                                     └─────────┘           │
│                                                                             │
│   OLT: Optical Line Terminal (Santral tarafı)                              │
│   ONT: Optical Network Terminal (Müşteri tarafı) = ONU                     │
│   Splitter: Pasif optik dağıtıcı (güç gerektirmez)                         │
│                                                                             │
│   Dalga Boyları:                                                           │
│   ─────────────                                                            │
│   Downstream: 1490nm (OLT → ONT)                                           │
│   Upstream:   1310nm (ONT → OLT)                                           │
│   Video:      1550nm (RF overlay, opsiyonel)                               │
│                                                                             │
│   Split Oranları:                                                          │
│   ───────────────                                                          │
│   1:32 (tipik), 1:64 (maksimum)                                            │
│   Her split 3dB kayıp: 1:32 = 15dB, 1:64 = 18dB                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### GPON vs XG-PON vs XGS-PON

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PON TEKNOLOJİ KARŞILAŞTIRMASI                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   │ Özellik      │ GPON      │ XG-PON    │ XGS-PON   │ NG-PON2   │         │
│   ├──────────────┼───────────┼───────────┼───────────┼───────────┤         │
│   │ Downstream   │ 2.5 Gbps  │ 10 Gbps   │ 10 Gbps   │ 40 Gbps   │         │
│   │ Upstream     │ 1.25 Gbps │ 2.5 Gbps  │ 10 Gbps   │ 10 Gbps   │         │
│   │ λ Down       │ 1490nm    │ 1577nm    │ 1577nm    │ TWDM      │         │
│   │ λ Up         │ 1310nm    │ 1270nm    │ 1270nm    │ TWDM      │         │
│   │ Split        │ 1:64      │ 1:64      │ 1:64      │ 1:256     │         │
│   │ Mesafe       │ 20km      │ 20km      │ 20km      │ 40km      │         │
│   │ Standard     │ G.984     │ G.987     │ G.9807    │ G.989     │         │
│                                                                             │
│   GPON: Mevcut dağıtımların çoğu                                           │
│   XG-PON: Asimetrik 10G (iş müşterileri)                                   │
│   XGS-PON: Simetrik 10G (gelecek standart)                                 │
│   NG-PON2: 40G, TWDM, çoklu dalga boyu                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### GPON Frame Yapısı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GPON FRAME YAPISI                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Downstream Frame (125µs):                                                 │
│   ─────────────────────────                                                │
│   ┌─────────────────┬───────────────────────────────────────────────┐      │
│   │   PCBd Header   │              GEM Frames                       │      │
│   │   (overhead)    │   (Encapsulated Ethernet frames)              │      │
│   └─────────────────┴───────────────────────────────────────────────┘      │
│                                                                             │
│   PCBd (Physical Control Block downstream):                                │
│   • Psync: Frame senkronizasyonu                                           │
│   • Ident: Superframe counter                                              │
│   • PLOAMd: OAM mesajları                                                  │
│   • BIP: Bit Interleaved Parity (hata tespiti)                             │
│   • BWmap: Upstream bandwidth haritası (hangi ONT ne zaman gönderebilir)   │
│                                                                             │
│   GEM (GPON Encapsulation Method):                                          │
│   ─────────────────────────────────                                        │
│   ┌───────┬─────────────┬─────────┬─────────────────────────┐              │
│   │ PLI   │ Port-ID     │ PTI     │       Payload           │              │
│   │12 bit │ 12 bit      │ 3 bit   │    (Ethernet frame)     │              │
│   └───────┴─────────────┴─────────┴─────────────────────────┘              │
│                                                                             │
│   PLI: Payload Length Indicator                                            │
│   Port-ID: Hangi ONT/servis (4096 port)                                    │
│   PTI: Payload Type Indicator                                              │
│                                                                             │
│   Upstream Frame (125µs):                                                   │
│   ───────────────────────                                                  │
│   TDMA bazlı - Her ONT'ye zaman dilimi atanır                              │
│                                                                             │
│   ┌─────────┬─────────┬─────────┬─────────┬─────────┐                      │
│   │  ONT 1  │  ONT 2  │  ONT 5  │ ONT 12  │  Boş    │  ...                 │
│   │ Burst   │ Burst   │ Burst   │ Burst   │         │                      │
│   └─────────┴─────────┴─────────┴─────────┴─────────┘                      │
│                                                                             │
│   DBA (Dynamic Bandwidth Allocation):                                       │
│   ONT'ler trafik durumuna göre dinamik bant genişliği alır                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Ranging ve Senkronizasyon

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GPON RANGING                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Problem: ONT'ler farklı mesafelerde                                       │
│   ─────────────────────────────────────                                    │
│                                                                             │
│   OLT                                                                       │
│    │                                                                        │
│    ├──────── 5km ──────── ONT A                                            │
│    │                                                                        │
│    └──────────────── 15km ──────────────── ONT B                           │
│                                                                             │
│   Işık hızı fiber'de: ~200,000 km/s                                        │
│   5km gecikme: 25 µs (tek yön) = 50 µs RTT                                 │
│   15km gecikme: 75 µs (tek yön) = 150 µs RTT                               │
│                                                                             │
│   Ranging Prosedürü:                                                        │
│   ──────────────────                                                       │
│   1. OLT "Ranging Window" açar                                             │
│   2. Yeni ONT Serial Number gönderir                                       │
│   3. OLT RTT (Round Trip Time) ölçer                                       │
│   4. OLT, ONT'ye "Equalization Delay" atar                                 │
│   5. ONT bu gecikmeyi ekler → Tüm ONT'ler "aynı mesafede" görünür          │
│                                                                             │
│   Equalization Delay Örneği:                                               │
│   ───────────────────────────                                              │
│   Max mesafe: 20km = 200 µs RTT                                            │
│   ONT A (5km, 50µs RTT): Delay = 200 - 50 = 150 µs bekle                   │
│   ONT B (15km, 150µs RTT): Delay = 200 - 150 = 50 µs bekle                 │
│                                                                             │
│   Sonuç: Her iki ONT'nin sinyali OLT'ye aynı anda ulaşır                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Kullanım Senaryoları Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    KULLANIM SENARYOLARI                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Ethernet (Bakır):                                                         │
│   ─────────────────                                                        │
│   ✓ Ofis LAN                                                               │
│   ✓ Masa üstü bilgisayarlar                                                │
│   ✓ IP telefonlar                                                          │
│   ✓ Güvenlik kameraları                                                    │
│   ✓ PoE cihazlar (Access Point, kameralar)                                 │
│   ✗ Uzun mesafe (>100m)                                                    │
│                                                                             │
│   Point-to-Point Fiber:                                                     │
│   ─────────────────────                                                    │
│   ✓ Data center interconnect                                               │
│   ✓ Backbone bağlantıları                                                  │
│   ✓ Bina-bina bağlantı (kampüs)                                            │
│   ✓ Yüksek güvenlik gerektiren bağlantılar                                 │
│   ✓ Metro Ethernet servisleri                                              │
│   ✗ Son kullanıcı erişimi (maliyet)                                        │
│                                                                             │
│   GPON:                                                                     │
│   ─────                                                                    │
│   ✓ FTTH (Fiber To The Home)                                               │
│   ✓ Apartman/site dağıtımı                                                 │
│   ✓ Triple-play (Internet + TV + Telefon)                                  │
│   ✓ MDU (Multi-Dwelling Unit)                                              │
│   ✓ Rural broadband                                                        │
│   ✗ Simetrik yüksek bant genişliği (GPON için)                             │
│   ✗ Ultra düşük gecikme (<1ms)                                             │
│                                                                             │
│   Maliyet Karşılaştırması (örnek):                                         │
│   ─────────────────────────────────                                        │
│   │ Senaryo: 32 müşteri, 10km mesafe                                       │
│   │                                                                         │
│   │ P2P Fiber:                                                              │
│   │   32 × fiber çifti × 10km = 640 km fiber                               │
│   │   32 × SFP modül (her iki uç) = 64 transceiver                         │
│   │   Maliyet: $$$$$                                                       │
│   │                                                                         │
│   │ GPON:                                                                   │
│   │   1 × feeder fiber × 10km = 10 km fiber                                │
│   │   1 × splitter (1:32)                                                  │
│   │   32 × drop fiber (kısa)                                               │
│   │   Maliyet: $$                                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## QoS ve Trafik Yönetimi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    QoS KARŞILAŞTIRMASI                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Ethernet (802.1p/Q):                                                      │
│   ────────────────────                                                     │
│   • PCP (Priority Code Point): 0-7                                         │
│   • 8 kuyruk (queue)                                                       │
│   • DSCP mapping (L3)                                                      │
│   • Scheduling: WRR, SP, WFQ                                               │
│                                                                             │
│   │ PCP │ Öncelik      │ Tipik Kullanım          │                         │
│   ├─────┼──────────────┼─────────────────────────┤                         │
│   │  7  │ Network Ctrl │ Routing protokolleri    │                         │
│   │  6  │ Voice        │ VoIP                    │                         │
│   │  5  │ Video        │ Video konferans         │                         │
│   │  4  │ Controlled   │ Streaming               │                         │
│   │  3  │ Excellent    │ Business critical       │                         │
│   │  2  │ Best Effort  │ Normal trafik           │                         │
│   │  1  │ Background   │ Bulk transfer           │                         │
│   │  0  │ Default      │ Untagged                │                         │
│                                                                             │
│   GPON T-CONT (Transmission Container):                                     │
│   ─────────────────────────────────────                                    │
│   • Her ONT'ye birden fazla T-CONT atanabilir                              │
│   • 5 tip bant genişliği tahsisi:                                          │
│                                                                             │
│   │ Tip │ Adı                │ Açıklama                       │            │
│   ├─────┼────────────────────┼────────────────────────────────┤            │
│   │ 1   │ Fixed              │ Sabit bant genişliği (CBR)     │            │
│   │ 2   │ Assured            │ Garantili minimum              │            │
│   │ 3   │ Assured + excess   │ Garantili + burst              │            │
│   │ 4   │ Best Effort        │ Boşta kalan kapasiteyi kullan  │            │
│   │ 5   │ BE + preemption    │ Düşük öncelikli BE             │            │
│                                                                             │
│   Örnek ONT Konfigürasyonu:                                                 │
│   T-CONT 1 (Tip 1): VoIP - 1 Mbps fixed                                    │
│   T-CONT 2 (Tip 2): IPTV - 20 Mbps assured                                 │
│   T-CONT 3 (Tip 3): Internet - 50 Mbps assured + burst to 200 Mbps         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [Kablosuz vs Kablolu](02-wireless-vs-wired.md) - Genel karşılaştırma
- [Fiziksel Katman](../03-PROTOCOL-STACK/02-phy-layer.md) - PHY detayları
- [Modülasyon Teknikleri](../04-RADIO/01-modulation.md) - Modülasyon genel bakış

---

*Ethernet, Fiber ve GPON farklı kullanım senaryoları için optimize edilmiştir. Doğru teknoloji seçimi, mesafe, hız, maliyet ve ölçeklenebilirlik gereksinimlerine bağlıdır.*
