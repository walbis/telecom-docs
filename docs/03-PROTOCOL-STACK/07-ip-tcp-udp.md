# Üst Katman Protokolleri (IP, TCP, UDP)

## Özet

Mobil ağlarda SDAP/PDCP katmanlarının üzerinde standart IP protokolleri çalışır. Bu katmanlar uçtan uca iletişimi sağlar ve mobil ağ altyapısından bağımsızdır. Uygulama verileri IP paketleri içinde taşınır.

---

## İlgili Terimler

[IP](../01-GLOSSARY.md#i), [TCP](../01-GLOSSARY.md#t), [UDP](../01-GLOSSARY.md#u), [GTP](../01-GLOSSARY.md#g), [PDN](../01-GLOSSARY.md#p), [APN](../01-GLOSSARY.md#a)

---

## Protokol Hiyerarşisi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MOBİL AĞDA PROTOKOL HİYERARŞİSİ                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Uygulama                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ HTTP/HTTPS │ QUIC │ SIP │ RTP │ DNS │ MQTT │ WebSocket │ ...       │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                             │                                              │
│   Transport Layer           ▼                                              │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │              TCP                │              UDP                 │   │
│   │   (Güvenilir, sıralı)           │   (Hızlı, best-effort)           │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                             │                                              │
│   Network Layer             ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                         IPv4 / IPv6                                 │  │
│   │              (Yönlendirme, adresleme)                               │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                             │                                              │
│                             ▼                                              │
│   ═══════════════════════════════════════════════════════════════════════  │
│                    MOBİL AĞ PROTOKOL STACK'İ                               │
│   ═══════════════════════════════════════════════════════════════════════  │
│                             │                                              │
│   5G:  SDAP → PDCP → RLC → MAC → PHY                                      │
│   LTE:        PDCP → RLC → MAC → PHY                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## IP (Internet Protocol)

### IPv4 vs IPv6 Mobil Ağlarda

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     MOBİL AĞLARDA IP ADRESLEMESİ                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   IPv4:                                                                    │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │ • 32-bit adres (4.3 milyar)                                        │   │
│   │ • NAT yaygın olarak kullanılır                                     │   │
│   │ • Özel IP alanları: 10.x.x.x, 172.16-31.x.x, 192.168.x.x           │   │
│   │ • Operatör genellikle özel IP verir, NAT ile internete çıkar       │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   Tipik IPv4 Senaryosu:                                                    │
│   UE (10.20.30.40) ──► NAT (PGW/UPF) ──► Internet (public IP ile)          │
│                                                                             │
│   IPv6:                                                                    │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │ • 128-bit adres (neredeyse sınırsız)                               │   │
│   │ • NAT'a gerek yok, her cihaz global IP alabilir                    │   │
│   │ • 5G'de tercih edilen                                              │   │
│   │ • IoT için önemli (milyarlarca cihaz)                              │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   IPv6 Senaryosu:                                                          │
│   UE (2001:db8::1234) ──► Direct ──► Internet (NAT yok)                    │
│                                                                             │
│   Dual Stack:                                                              │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │ • UE hem IPv4 hem IPv6 alabilir                                    │   │
│   │ • PDN Type: IPv4, IPv6, veya IPv4v6                                │   │
│   │ • Uygulama tercih edilen versiyonu seçer                           │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### IP Header

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         IPv4 HEADER (20+ byte)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    0                   1                   2                   3            │
│    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1         │
│   ├─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┤         │
│   │Version│  IHL  │    DSCP   │ECN│         Total Length          │         │
│   ├───────────────┼───────────────┼───────────────────────────────┤         │
│   │         Identification        │Flags│    Fragment Offset      │         │
│   ├───────────────┼───────────────┼───────────────────────────────┤         │
│   │  Time to Live │   Protocol    │        Header Checksum        │         │
│   ├───────────────────────────────────────────────────────────────┤         │
│   │                       Source Address                          │         │
│   ├───────────────────────────────────────────────────────────────┤         │
│   │                    Destination Address                        │         │
│   ├───────────────────────────────────────────────────────────────┤         │
│   │                    Options (if IHL > 5)                       │         │
│   └───────────────────────────────────────────────────────────────┘         │
│                                                                             │
│   Önemli Alanlar:                                                          │
│   • DSCP: QoS için (mobilde QCI/5QI ile map edilir)                        │
│   • Protocol: 6=TCP, 17=UDP, 1=ICMP                                        │
│   • TTL: Paket ömrü (her hop'ta azalır)                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## TCP (Transmission Control Protocol)

### TCP Özellikleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          TCP ÖZELLİKLERİ                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ✓ Güvenilir İletim (Reliable Delivery)                                   │
│     └── Kayıp paketler yeniden gönderilir                                  │
│                                                                             │
│   ✓ Sıralı Teslimat (Ordered Delivery)                                     │
│     └── Paketler sırayla uygulamaya teslim edilir                          │
│                                                                             │
│   ✓ Akış Kontrolü (Flow Control)                                           │
│     └── Alıcı kapasitesine göre gönderim hızı ayarlanır                    │
│                                                                             │
│   ✓ Tıkanıklık Kontrolü (Congestion Control)                               │
│     └── Ağ durumuna göre gönderim hızı ayarlanır                           │
│                                                                             │
│   ✓ Bağlantı Odaklı (Connection-Oriented)                                  │
│     └── 3-way handshake ile bağlantı kurulur                               │
│                                                                             │
│   Kullanım Alanları:                                                       │
│   • HTTP/HTTPS (web browsing)                                              │
│   • E-mail (SMTP, IMAP, POP3)                                              │
│   • Dosya transferi (FTP, SFTP)                                            │
│   • SSH, Telnet                                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### TCP 3-Way Handshake

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       TCP BAĞLANTI KURULUMU                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Client (UE)                                              Server           │
│       │                                                        │            │
│       │  SYN (seq=x)                                           │            │
│       │  ─────────────────────────────────────────────────────►│            │
│       │  "Bağlantı kurmak istiyorum"                           │            │
│       │                                                        │            │
│       │  SYN-ACK (seq=y, ack=x+1)                              │            │
│       │  ◄─────────────────────────────────────────────────────│            │
│       │  "Tamam, benim seq no y, seninkini aldım"              │            │
│       │                                                        │            │
│       │  ACK (ack=y+1)                                         │            │
│       │  ─────────────────────────────────────────────────────►│            │
│       │  "Aldım, bağlantı kuruldu"                             │            │
│       │                                                        │            │
│       │◄════════════ DATA TRANSFER ════════════►│              │            │
│       │                                                        │            │
│       │  FIN                                                   │            │
│       │  ─────────────────────────────────────────────────────►│            │
│       │                                                        │            │
│       │  FIN-ACK                                               │            │
│       │  ◄─────────────────────────────────────────────────────│            │
│       │                                                        │            │
│       │  ACK                                                   │            │
│       │  ─────────────────────────────────────────────────────►│            │
│       │                                                        │            │
│       ▼                                                        ▼            │
│   CLOSED                                                   CLOSED           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### TCP ve Mobil Ağ Etkileşimi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TCP MOBİL AĞDA PERFORMANS                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Mobil Ağ Zorlukları:                                                     │
│   ──────────────────────                                                   │
│   1. Yüksek RTT (Round Trip Time)                                          │
│      • LTE: 30-50 ms                                                       │
│      • 5G: 1-10 ms                                                         │
│      • Fiber: <5 ms                                                        │
│                                                                             │
│   2. Değişken Bant Genişliği                                               │
│      • Sinyal kalitesine göre değişir                                      │
│      • Handover sırasında dalgalanma                                       │
│                                                                             │
│   3. Paket Kaybı                                                           │
│      • Kablosuz ortamda daha sık                                           │
│      • TCP bunu tıkanıklık olarak algılayabilir (yanlış)                   │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Çözümler:                                                                │
│   ──────────                                                               │
│   1. TCP Fast Open (TFO)                                                   │
│      • İlk SYN ile veri gönderme                                           │
│      • Handshake gecikmesini azaltır                                       │
│                                                                             │
│   2. MPTCP (Multipath TCP)                                                 │
│      • Birden fazla bağlantı üzerinden veri                                │
│      • WiFi + Cellular aggregation                                         │
│                                                                             │
│   3. QUIC (UDP üzerinde)                                                   │
│      • 0-RTT bağlantı                                                      │
│      • Head-of-line blocking yok                                           │
│                                                                             │
│   4. Alt Katman Düzeltmesi                                                 │
│      • RLC ARQ: Paket kaybını gizler                                       │
│      • HARQ: Hızlı düzeltme                                                │
│      • TCP retransmission gerekmez                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

   TCP ve Alt Katman İlişkisi:
   ─────────────────────────────────────────────────────────────────────────

   Senaryo: Bir TCP segmenti kayboldu

   Alt Katman Tepkisi:                    TCP Tepkisi:
   ┌─────────────────────────────┐        ┌─────────────────────────────┐
   │ 1. HARQ: Retransmit (8 ms)  │        │ TCP: Bekle...               │
   │    Başarılı ise → TCP farkına│        │                             │
   │    varmaz, kayıp gizlendi   │        │                             │
   │                             │        │                             │
   │ 2. HARQ başarısız →         │        │                             │
   │    RLC ARQ devreye (40 ms)  │        │ TCP: Hala bekle...          │
   │    Başarılı ise → TCP       │        │                             │
   │    farkına varmaz           │        │                             │
   │                             │        │                             │
   │ 3. RLC de başarısız →       │        │ TCP: Timeout (~200 ms)      │
   │    Paket kayıp              │        │ TCP: Retransmit             │
   └─────────────────────────────┘        └─────────────────────────────┘

   Sonuç: Alt katman düzeltmesi genellikle TCP retransmit'i önler
```

---

## UDP (User Datagram Protocol)

### UDP Özellikleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          UDP ÖZELLİKLERİ                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ✓ Bağlantısız (Connectionless)                                           │
│     └── Handshake yok, direkt gönder                                       │
│                                                                             │
│   ✓ Hızlı (Low Latency)                                                    │
│     └── Minimum overhead                                                   │
│                                                                             │
│   ✓ Basit Header (8 byte)                                                  │
│     └── TCP: 20+ byte                                                      │
│                                                                             │
│   ✗ Güvenilirlik Yok                                                       │
│     └── Kayıp paketler için retransmission yok                             │
│                                                                             │
│   ✗ Sıralama Yok                                                           │
│     └── Paketler sırasız gelebilir                                         │
│                                                                             │
│   ✗ Akış/Tıkanıklık Kontrolü Yok                                           │
│     └── Uygulama kendisi yapmalı                                           │
│                                                                             │
│   Kullanım Alanları:                                                       │
│   • VoIP/VoLTE (gerçek zamanlı ses)                                        │
│   • Video streaming (bazı protokoller)                                     │
│   • Online gaming                                                          │
│   • DNS sorguları                                                          │
│   • QUIC (HTTP/3)                                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### UDP Header

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         UDP HEADER (8 byte)                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    0                   1                   2                   3            │
│    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1         │
│   ├─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┤         │
│   │          Source Port          │       Destination Port        │         │
│   ├───────────────────────────────┼───────────────────────────────┤         │
│   │            Length             │           Checksum            │         │
│   └───────────────────────────────┴───────────────────────────────┘         │
│                                                                             │
│   Sadece 8 byte! (TCP: minimum 20 byte)                                    │
│                                                                             │
│   Basitlik = Hız                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## QUIC Protokolü

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             QUIC PROTOKOLÜ                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   QUIC = Quick UDP Internet Connections                                    │
│   • Google tarafından geliştirildi                                         │
│   • HTTP/3'ün temelini oluşturur                                           │
│   • UDP üzerinde çalışır, TCP özelliklerini içerir                         │
│                                                                             │
│   TCP vs QUIC Karşılaştırması:                                             │
│   ──────────────────────────────────────────────────────────────────────── │
│                                                                             │
│   TCP + TLS Bağlantı:                                                      │
│   ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┐                              │
│   │ SYN │S-ACK│ ACK │ TLS │ TLS │ TLS │ DATA│  = 3 RTT                     │
│   └─────┴─────┴─────┴─────┴─────┴─────┴─────┘                              │
│     1       1     1     1     1     1                                      │
│                                                                             │
│   QUIC Bağlantı (ilk):                                                     │
│   ┌─────────────┬─────────────┬─────┐                                      │
│   │   Initial   │   Handshake │ DATA│  = 1 RTT                             │
│   └─────────────┴─────────────┴─────┘                                      │
│         1              1                                                   │
│                                                                             │
│   QUIC Bağlantı (tekrar, 0-RTT):                                           │
│   ┌─────────────────────────────────┐                                      │
│   │   0-RTT Data + Handshake        │  = 0 RTT!                            │
│   └─────────────────────────────────┘                                      │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   QUIC Avantajları:                                                        │
│   • 0-RTT bağlantı (tekrar bağlantılarda)                                  │
│   • Connection migration (IP değişince bile devam eder)                    │
│   • Multiplexed streams (head-of-line blocking yok)                        │
│   • Built-in encryption (TLS 1.3)                                          │
│   • User-space implementasyonu (kernel güncellemesi gerekmez)              │
│                                                                             │
│   Mobil Ağda Faydaları:                                                    │
│   • Hızlı bağlantı kurulumu (yüksek RTT ortamında önemli)                  │
│   • Handover sırasında bağlantı korunur (connection ID ile)                │
│   • WiFi ↔ Cellular geçişinde kesinti yok                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## GTP Tünelleme

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GTP (GPRS Tunneling Protocol)                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   IP paketleri mobil ağ içinde GTP tüneli ile taşınır                      │
│                                                                             │
│   UE                    eNodeB                    SGW/PGW                   │
│    │                       │                         │                      │
│    │   Orijinal IP Paketi  │                         │                      │
│    │   [IP][TCP][Data]     │                         │                      │
│    │ ─────────────────────►│                         │                      │
│    │                       │   GTP-U Encapsulated    │                      │
│    │                       │   [IP][UDP][GTP][IP][TCP][Data]                │
│    │                       │ ───────────────────────►│                      │
│    │                       │                         │                      │
│    │                       │                         │   [IP][TCP][Data]    │
│    │                       │                         │ ─────────► Internet  │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   GTP-U Header:                                                            │
│   ┌────┬────┬────┬────┬──────────────┬──────────────────────────────────┐  │
│   │Flags│Type│Length │     TEID      │        Sequence (opt)          │    │
│   │ 1B │ 1B │  2B  │      4B       │              4B                   │    │
│   └────┴────┴────┴────┴──────────────┴──────────────────────────────────┘  │
│                                                                             │
│   TEID (Tunnel Endpoint Identifier):                                       │
│   • Her bearer/PDU session için unique                                     │
│   • Paketi doğru hedefe yönlendirir                                        │
│                                                                             │
│   GTP Versiyonları:                                                        │
│   • GTP-U: User plane data (UDP port 2152)                                 │
│   • GTP-C: Control plane signaling (UDP port 2123)                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## TCP vs UDP Karşılaştırması

| Özellik | TCP | UDP |
|---------|-----|-----|
| **Bağlantı** | Connection-oriented | Connectionless |
| **Güvenilirlik** | Guaranteed delivery | Best-effort |
| **Sıralama** | Ordered | Unordered |
| **Header Boyutu** | 20+ byte | 8 byte |
| **Akış Kontrolü** | Var | Yok |
| **Tıkanıklık Kontrolü** | Var | Yok |
| **Hız** | Orta | Yüksek |
| **Overhead** | Yüksek | Düşük |
| **Mobil Uygulamalar** | Web, email, dosya | VoIP, gaming, video |

---

## VoLTE/VoNR Protokol Yapısı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    VoLTE/VoNR SES PAKETİ YAPISI                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Ses Verisi (kodlanmış):                                                  │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                   AMR/EVS Codec Frame (20-30 byte)                  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                 │                                          │
│                                 ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ RTP Header (12 byte) │              AMR/EVS Frame                   │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                 │                                          │
│                                 ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ UDP Header (8 byte) │                  RTP                          │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                 │                                          │
│                                 ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ IP Header (20 byte) │                UDP/RTP                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                 │                                          │
│                                 ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ PDCP │ RLC │ MAC │ PHY │            IP/UDP/RTP/AMR                  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ROHC ile:                                                                │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ ROHC (1-4 byte) │              AMR/EVS Frame                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Tasarruf: 40 byte → 1-4 byte = %90+ header sıkıştırma                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Uygulama Örnekleri

### Web Browsing (HTTPS)

```
Uygulama: Chrome browser
    │
    ▼
HTTP/2 veya HTTP/3 (QUIC)
    │
    ├── HTTP/2 → TLS → TCP → IP
    │
    └── HTTP/3 → QUIC → UDP → IP
            │
            ▼
        SDAP (5G) / PDCP
            │
            ▼
        RLC → MAC → PHY
            │
            ▼
        Radyo (hava arayüzü)
```

### Video Streaming (Netflix, YouTube)

```
Uygulama: Video player
    │
    ▼
DASH/HLS (adaptive streaming)
    │
    ▼
HTTPS (TCP) - Segment download
    │
    ▼
IP → PDCP (ROHC disabled - TCP)
    │
    ▼
Alt katmanlar...

Not: Video streaming genellikle TCP kullanır (adaptive bitrate)
     Buffer ile gecikme tolere edilir
```

### Online Gaming

```
Uygulama: Mobile game
    │
    ├── Game state sync → UDP (low latency)
    │       │
    │       ▼
    │   IP → PDCP → RLC (UM mode) → ...
    │
    └── Login, purchases → TCP (reliable)
            │
            ▼
        IP → PDCP → RLC (AM mode) → ...
```

---

## İlgili Dokümanlar

- [SDAP Katmanı](06-sdap-layer.md) - Alt katman (5G)
- [PDCP Katmanı](05-pdcp-layer.md) - Alt katman
- [Core Network](../02-ARCHITECTURE/03-core-network.md) - GTP, NAT
- [Stack Genel Bakış](01-stack-overview.md) - Tüm katmanlar

---

## Referanslar

- RFC 793: TCP
- RFC 768: UDP
- RFC 9000: QUIC
- 3GPP TS 29.060: GTP Protocol
- RFC 3095: ROHC

---

*Üst katman protokolleri (IP, TCP, UDP) mobil ağ altyapısından bağımsızdır. Mobil ağ bu paketleri şeffaf olarak taşır, sadece QoS ve güvenlik için müdahale eder.*
