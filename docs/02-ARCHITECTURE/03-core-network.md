# Çekirdek Ağ Bileşenleri

## Özet
Çekirdek ağ (Core Network), mobil ağın "beyni"dir. Kullanıcı kimlik doğrulama, oturum yönetimi, veri yönlendirme ve politika uygulama gibi kritik fonksiyonları gerçekleştirir.

## İlgili Terimler
[MME](../01-GLOSSARY.md#mme), [HSS](../01-GLOSSARY.md#hss), [SGW](../01-GLOSSARY.md#sgw-s-gw), [PGW](../01-GLOSSARY.md#pgw-p-gw), [PCRF](../01-GLOSSARY.md#pcrf), [EIR](../01-GLOSSARY.md#eir), [AMF](../01-GLOSSARY.md#amf), [SMF](../01-GLOSSARY.md#smf), [UPF](../01-GLOSSARY.md#upf)

---

## LTE EPC Bileşenleri

### MME (Mobility Management Entity)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              MME                                                        │
│                                  (Mobility Management Entity)                                           │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   GÖREVLER:                                                                                             │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │  1. NAS Sinyalizasyonu                                                                            │ │
│   │     • Attach/Detach prosedürleri                                                                  │ │
│   │     • Authentication (AKA)                                                                        │ │
│   │     • NAS güvenlik (şifreleme, bütünlük)                                                         │ │
│   │                                                                                                   │ │
│   │  2. Mobilite Yönetimi                                                                             │ │
│   │     • Tracking Area yönetimi                                                                      │ │
│   │     • Handover koordinasyonu (S1, X2)                                                             │ │
│   │     • Idle mode paging                                                                            │ │
│   │                                                                                                   │ │
│   │  3. Bearer Yönetimi                                                                               │ │
│   │     • Default/Dedicated bearer kurulumu                                                           │ │
│   │     • QoS parametreleri                                                                           │ │
│   │     • Bearer modifikasyonu/silme                                                                  │ │
│   │                                                                                                   │ │
│   │  4. UE Bağlam Yönetimi                                                                            │ │
│   │     • UE durumu (idle/connected)                                                                  │ │
│   │     • Güvenlik bağlamı                                                                            │ │
│   │     • Bearer bağlamı                                                                              │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
│   ARAYÜZLER:                                                                                            │
│                                                                                                         │
│        eNodeB                                                                                           │
│           │                                                                                             │
│           │ S1-MME (S1AP/SCTP)                                                                         │
│           ▼                                                                                             │
│      ┌─────────┐                                                                                       │
│      │         │───── S6a (Diameter) ────► HSS                                                        │
│      │   MME   │                                                                                       │
│      │         │───── S11 (GTP-C) ────────► SGW                                                       │
│      │         │                                                                                       │
│      │         │───── S10 (GTP-C) ────────► Diğer MME (handover)                                      │
│      │         │                                                                                       │
│      │         │───── S13 (Diameter) ─────► EIR                                                       │
│      └─────────┘                                                                                       │
│                                                                                                         │
│   ÖNEMLİ:                                                                                               │
│   • Sadece kontrol düzlemi - kullanıcı verisi geçmez                                                   │
│   • Pool (havuz) olarak deploy edilebilir (yedeklilik)                                                 │
│   • Her UE bir MME'ye atanır                                                                           │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### HSS (Home Subscriber Server)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              HSS                                                        │
│                                   (Home Subscriber Server)                                              │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   GÖREVLER:                                                                                             │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │  1. Abone Veritabanı                                                                              │ │
│   │     • IMSI → Profil eşlemesi                                                                      │ │
│   │     • Abone QoS profilleri                                                                        │ │
│   │     • APN yapılandırması                                                                          │ │
│   │     • Roaming izinleri                                                                            │ │
│   │                                                                                                   │ │
│   │  2. Kimlik Doğrulama                                                                              │ │
│   │     • Authentication vectors üretimi                                                               │ │
│   │     • Ki anahtarı saklama                                                                         │ │
│   │     • OPc değeri                                                                                  │ │
│   │                                                                                                   │ │
│   │  3. Lokasyon Yönetimi                                                                             │ │
│   │     • UE'nin hangi MME'de olduğu                                                                  │ │
│   │     • Roaming durumu                                                                              │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
│   VERİTABANI YAPISI:                                                                                    │
│                                                                                                         │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │                              ABONE KAYDI                                                          │ │
│   │                                                                                                   │ │
│   │   IMSI            : 286011234567890                                                               │ │
│   │   MSISDN          : +905551234567                                                                 │ │
│   │   Ki              : 0x4A3B2C1D... (128-bit, gizli)                                               │ │
│   │   OPc             : 0x8F7E6D5C... (128-bit)                                                       │ │
│   │   AMF             : 0x8000 (Authentication Management Field)                                      │ │
│   │                                                                                                   │ │
│   │   Subscribed APN  : internet                                                                      │ │
│   │   Default QCI     : 9 (best effort)                                                               │ │
│   │   Max DL Bitrate  : 150 Mbps                                                                      │ │
│   │   Max UL Bitrate  : 50 Mbps                                                                       │ │
│   │                                                                                                   │ │
│   │   Serving MME     : mme01.operator.com                                                            │ │
│   │   Roaming Status  : Home                                                                          │ │
│   │                                                                                                   │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### SGW (Serving Gateway)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              SGW                                                        │
│                                      (Serving Gateway)                                                  │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   GÖREVLER:                                                                                             │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │  1. Veri Yönlendirme                                                                              │ │
│   │     • eNodeB ↔ PGW arası paket iletimi                                                            │ │
│   │     • GTP-U tünelleri yönetimi                                                                    │ │
│   │                                                                                                   │ │
│   │  2. Mobilite Anchor                                                                               │ │
│   │     • Handover sırasında yerel anchor                                                             │ │
│   │     • Inter-eNodeB handover için paket buffering                                                  │ │
│   │     • Downlink veri bildirimi                                                                     │ │
│   │                                                                                                   │ │
│   │  3. Lawful Intercept                                                                              │ │
│   │     • Yasal dinleme noktası                                                                       │ │
│   │                                                                                                   │ │
│   │  4. Charging                                                                                      │ │
│   │     • Veri kullanımı sayacı                                                                       │ │
│   │     • CDR (Call Detail Record) üretimi                                                            │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
│   VERİ AKIŞI:                                                                                           │
│                                                                                                         │
│      eNodeB                           SGW                            PGW                               │
│         │                              │                              │                                │
│         │      S1-U (GTP-U)           │       S5/S8 (GTP-U)          │                                │
│         │◄────────────────────────────►│◄────────────────────────────►│                                │
│         │                              │                              │                                │
│         │   ┌─────────────────────┐   │   ┌─────────────────────┐   │                                │
│         │   │ GTP Header          │   │   │ GTP Header          │   │                                │
│         │   │ TEID: 0x12345678    │   │   │ TEID: 0x87654321    │   │                                │
│         │   ├─────────────────────┤   │   ├─────────────────────┤   │                                │
│         │   │ Inner IP (User)     │   │   │ Inner IP (User)     │   │                                │
│         │   │ Src: 10.0.0.1       │   │   │ Src: 10.0.0.1       │   │                                │
│         │   │ Dst: 8.8.8.8        │   │   │ Dst: 8.8.8.8        │   │                                │
│         │   ├─────────────────────┤   │   ├─────────────────────┤   │                                │
│         │   │ User Data           │   │   │ User Data           │   │                                │
│         │   └─────────────────────┘   │   └─────────────────────┘   │                                │
│         │                              │                              │                                │
│                                                                                                         │
│   HANDOVER SIRASINDA:                                                                                   │
│                                                                                                         │
│      Source eNB ──────► SGW ──────► Target eNB                                                         │
│                          │                                                                              │
│                     Buffer paketleri                                                                   │
│                     (kayıp önleme)                                                                     │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### PGW (PDN Gateway)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              PGW                                                        │
│                                       (PDN Gateway)                                                     │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   GÖREVLER:                                                                                             │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │  1. IP Adresi Atama                                                                               │ │
│   │     • DHCP veya statik                                                                            │ │
│   │     • IPv4 ve/veya IPv6                                                                           │ │
│   │     • IP havuzu yönetimi                                                                          │ │
│   │                                                                                                   │ │
│   │  2. Politika Uygulama                                                                             │ │
│   │     • QoS enforcement (PCRF'den gelen kurallar)                                                   │ │
│   │     • Hız limitleri                                                                               │ │
│   │     • Fair usage policy                                                                           │ │
│   │                                                                                                   │ │
│   │  3. Ücretlendirme                                                                                 │ │
│   │     • Online charging (ön ödemeli)                                                                │ │
│   │     • Offline charging (faturalı)                                                                 │ │
│   │     • Kota yönetimi                                                                               │ │
│   │                                                                                                   │ │
│   │  4. NAT ve Güvenlik                                                                               │ │
│   │     • NAT (özel→genel IP)                                                                         │ │
│   │     • Firewall                                                                                    │ │
│   │     • DPI (Deep Packet Inspection)                                                                │ │
│   │                                                                                                   │ │
│   │  5. İnternet Çıkışı                                                                               │ │
│   │     • SGi arayüzü üzerinden                                                                       │ │
│   │     • Routing                                                                                     │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
│   ARAYÜZLER:                                                                                            │
│                                                                                                         │
│                SGW                                                                                      │
│                 │                                                                                       │
│                 │ S5/S8 (GTP-U)                                                                        │
│                 ▼                                                                                       │
│            ┌─────────┐                                                                                 │
│    PCRF ───│         │──── SGi ────► İnternet                                                         │
│       Gx   │   PGW   │                                                                                 │
│            │         │──── Gy ────► OCS (Online Charging)                                             │
│            │         │                                                                                 │
│            │         │──── Gz ────► OFCS (Offline Charging)                                           │
│            └─────────┘                                                                                 │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### PCRF (Policy and Charging Rules Function)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              PCRF                                                       │
│                          (Policy and Charging Rules Function)                                           │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   GÖREVLER:                                                                                             │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │  • Politika kuralları yönetimi                                                                    │ │
│   │  • QoS karar verme                                                                                │ │
│   │  • Ücretlendirme kuralları                                                                        │ │
│   │  • Bearer yetkilendirme                                                                           │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
│   ÖRNEK POLİTİKA KURALLARI:                                                                             │
│                                                                                                         │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │  Kural: "Video_Streaming_Limit"                                                                   │ │
│   │                                                                                                   │ │
│   │  Koşul:                                                                                           │ │
│   │    - Uygulama: YouTube, Netflix                                                                   │ │
│   │    - Zaman: 18:00-23:00 (yoğun saat)                                                              │ │
│   │                                                                                                   │ │
│   │  Aksiyon:                                                                                         │ │
│   │    - Max DL Bitrate: 5 Mbps                                                                       │ │
│   │    - QCI: 8 (düşük öncelik)                                                                       │ │
│   │                                                                                                   │ │
│   ├───────────────────────────────────────────────────────────────────────────────────────────────────┤ │
│   │  Kural: "VoLTE_Priority"                                                                          │ │
│   │                                                                                                   │ │
│   │  Koşul:                                                                                           │ │
│   │    - Servis: VoLTE                                                                                │ │
│   │                                                                                                   │ │
│   │  Aksiyon:                                                                                         │ │
│   │    - QCI: 1 (en yüksek öncelik)                                                                   │ │
│   │    - GBR: 64 kbps                                                                                 │ │
│   │    - Preemption: Enabled                                                                          │ │
│   │                                                                                                   │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### EIR (Equipment Identity Register)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              EIR                                                        │
│                              (Equipment Identity Register)                                              │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   GÖREV: IMEI kontrolü ile çalıntı/yasaklı cihazları tespit etmek                                      │
│                                                                                                         │
│   LİSTELER:                                                                                             │
│   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┐ │
│   │                                                                                                   │ │
│   │   WHITE LIST (Beyaz Liste)                                                                        │ │
│   │   ────────────────────────                                                                        │ │
│   │   • Geçerli, onaylı cihazlar                                                                      │ │
│   │   • Tam erişim izni                                                                               │ │
│   │                                                                                                   │ │
│   │   GREY LIST (Gri Liste)                                                                           │ │
│   │   ─────────────────────                                                                           │ │
│   │   • İzleme altındaki cihazlar                                                                     │ │
│   │   • Erişim izni var ama loglanıyor                                                                │ │
│   │                                                                                                   │ │
│   │   BLACK LIST (Kara Liste)                                                                         │ │
│   │   ────────────────────────                                                                        │ │
│   │   • Çalıntı bildirilen cihazlar                                                                   │ │
│   │   • Yasaklı/sahte cihazlar                                                                        │ │
│   │   • Erişim REDDEDILIR                                                                             │ │
│   │                                                                                                   │ │
│   └───────────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                         │
│   KONTROL AKIŞI:                                                                                        │
│                                                                                                         │
│      UE ──────► eNodeB ──────► MME ──────► EIR                                                         │
│      (IMEI)                            (S13)  │                                                        │
│                                               │                                                        │
│                                               ▼                                                        │
│                                        ┌─────────────┐                                                 │
│                                        │ IMEI kontrol│                                                 │
│                                        │             │                                                 │
│                                        │ White? ──► Kabul                                             │
│                                        │ Grey?  ──► Kabul + Log                                       │
│                                        │ Black? ──► Red                                               │
│                                        └─────────────┘                                                 │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G Çekirdek Ağ Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                 ÇEKIRDEK AĞ KARŞILAŞTIRMASI                                             │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                         │
│   ┌─────────────────────────────────────┐      ┌─────────────────────────────────────┐                 │
│   │           LTE EPC                   │      │            5G Core                   │                 │
│   │                                     │      │                                     │                 │
│   │   ┌─────────┐                       │      │   ┌─────────┐   ┌─────────┐        │                 │
│   │   │   MME   │ ─────────────────────►│──────│──►│   AMF   │ + │  SMF    │        │                 │
│   │   └─────────┘                       │      │   └─────────┘   └─────────┘        │                 │
│   │   (Mobilite + Session)              │      │   (Ayrıldı)                         │                 │
│   │                                     │      │                                     │                 │
│   │   ┌─────────┐                       │      │   ┌─────────┐   ┌─────────┐        │                 │
│   │   │   HSS   │ ─────────────────────►│──────│──►│   UDM   │ + │  AUSF   │        │                 │
│   │   └─────────┘                       │      │   └─────────┘   └─────────┘        │                 │
│   │   (Data + Auth)                     │      │   (Ayrıldı)                         │                 │
│   │                                     │      │                                     │                 │
│   │   ┌─────────┐   ┌─────────┐         │      │         ┌─────────┐                │                 │
│   │   │   SGW   │ + │   PGW   │ ───────►│──────│────────►│   UPF   │                │                 │
│   │   └─────────┘   └─────────┘         │      │         └─────────┘                │                 │
│   │   (2 bileşen)                       │      │         (Birleşti)                  │                 │
│   │                                     │      │                                     │                 │
│   │   ┌─────────┐                       │      │   ┌─────────┐                       │                 │
│   │   │  PCRF   │ ─────────────────────►│──────│──►│   PCF   │                       │                 │
│   │   └─────────┘                       │      │   └─────────┘                       │                 │
│   │                                     │      │                                     │                 │
│   │   Protokoller:                      │      │   Protokoller:                      │                 │
│   │   • GTP-C (kontrol)                 │      │   • HTTP/2 (SBA)                    │                 │
│   │   • Diameter (sinyalizasyon)        │      │   • RESTful API                     │                 │
│   │   • GTP-U (veri)                    │      │   • GTP-U (veri - aynı)             │                 │
│   │                                     │      │                                     │                 │
│   └─────────────────────────────────────┘      └─────────────────────────────────────┘                 │
│                                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Karşılaştırma Tablosu

| LTE (EPC) | 5G (5GC) | Değişiklik |
|-----------|----------|------------|
| MME | AMF + SMF | Kontrol ve session ayrıldı |
| HSS | UDM + AUSF + UDR | Fonksiyonlar ayrıldı |
| SGW + PGW | UPF | Birleştirildi |
| PCRF | PCF | İsim değişti, benzer fonksiyon |
| - | NRF | Yeni: Servis keşfi |
| - | NSSF | Yeni: Network slicing |
| - | NEF | Yeni: API gateway |
| GTP-C + Diameter | HTTP/2 + REST | Protokol değişti (SBA) |

---

## Gerçek Hayat Senaryosu

**Senaryo:** Ön ödemeli kullanıcı internet kullanıyor

```
1. Kullanıcı web sitesi açar
   └─► UE → eNodeB → SGW → PGW → İnternet

2. PGW her paketi sayar
   └─► Gy arayüzü ile OCS'e bildirir
   └─► Bakiye: 50 MB kaldı

3. PCRF kuralları kontrol eder
   └─► "Kalan bakiye < 100 MB ise hız düşür"
   └─► PGW'ye yeni kural gönderir

4. PGW hız limitini uygular
   └─► Max DL: 1 Mbps'e düşer
   └─► Kullanıcı yavaşlama hisseder

5. Bakiye bittiğinde
   └─► OCS → PCRF → PGW: "Bağlantıyı kes"
   └─► Kullanıcı "TL yükle" sayfasına yönlendirilir
```

---

## İlgili Dokümanlar

- [LTE Mimarisi](01-lte-overview.md) - Genel bakış
- [5G Mimarisi](02-5g-overview.md) - 5G core detayları
- [Kimlik Doğrulama](../05-SECURITY/01-authentication.md) - HSS ve AKA
- [RAN](04-ran.md) - Radyo erişim ağı

---

## Referanslar

- 3GPP TS 23.401 - GPRS enhancements for E-UTRAN access
- 3GPP TS 23.501 - System architecture for 5G System
- 3GPP TS 29.274 - GTPv2-C
- 3GPP TS 29.212 - Policy and Charging Control (PCC)
