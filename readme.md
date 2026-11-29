# Statik Yönlendirme ve Dinamik Yönlendirme Protokollerinin (RIPv2 ve OSPF) Bağlantı Arızası Altında Karşılaştırmalı Performans Analizi

- **Öğrenci:** Nimet Durmuş
- **Üniversite / Bölüm:** İstanbul Esenyurt Üniversitesi, Bilgisayar Mühendisliği
- **Ders:** Veri Haberleşmesi ve Bilgisayar Ağları — Dönem Projesi

## 1. Araştırma Sorusu

> *"Bir ağda bağlantı arızası (topoloji değişimi) yaşandığında, statik yönlendirme ile dinamik yönlendirme protokollerinin (RIPv2 ve OSPF) yakınsama süresi ve veri iletim başarısı nasıl farklılaşır?"*

## 2. Teslim Dosyaları Yapısı

```text
Proje_Teslim/
├── ieee_bildiri_nimet.pdf                  # 6 sayfalık IEEE konferans formatında bilimsel bildiri
├── ieee_bildiri_nimet.docx                 # Düzenlenebilir Word sürümü
├── poster_50x70_nimet.pdf                  # Baskıya hazır 50 × 70 cm bilimsel bildiri özeti posteri
├── README.md                               # Kurulum ve deney tekrarlama yönergesi (bu dosya)
├── lab_dosyalari/                          # GNS3 proje dosyaları (.gns3)
├── pcapng_kayitlari/
│   ├── statik_test1.pcapng                 # Senaryo 1 (Statik) Wireshark paket kaydı
│   ├── rip_test2.pcapng                    # Senaryo 2 (RIPv2) Wireshark paket kaydı
│   └── ospf_test1.pcapng                   # Senaryo 3 (OSPF Area 0) Wireshark paket kaydı
└── veriler_ve_grafikler/
    ├── deney_ozet_metrikleri.csv           # Protokol bazlı özet ölçüm tablosu
    ├── paket_zaman_serisi.csv              # Paket bazlı zaman serisi, RTT ve TTL verileri
    ├── grafik1_yakinsama_ve_paket_kaybi.png
    ├── grafik2_zaman_serisi_iletim.png
    └── grafik3_kontrol_trafigi_ve_gecikme.png
```

## 3. Sistem ve Yazılım Gereksinimleri

Deneyin birebir yeniden gerçekleştirilebilmesi için aşağıdaki yazılımlar kurulmalıdır:

- **İşletim Sistemi:** Windows 10 / 11 (16 GB veya üzeri RAM önerilir)
- **Sanallaştırma:** Oracle VirtualBox
- **Ağ Emülatörü:** GNS3 + GNS3 VM (VirtualBox sürümü)
- **Yönlendirici Cihazı:** FRRouting (FRR v10.3) GNS3 appliance (3 adet: `R1`, `R2`, `R3`)
- **Uç Cihazlar:** VPCS (2 adet: `PC1` ve `Sunucu`)
- **Paket Yakalama ve Analiz:** Wireshark (`.pcapng` formatı)

## 4. Ağ Topolojisi ve IP Adresleme Planı

Üç yönlendiricili yedekli üçgen topoloji kurulur. `R1–R2` doğrudan bağlantısı **Ana Yol** (`TTL=62`), `R1–R3–R2` bağlantısı ise **Yedek Yol** (`TTL=61`) olarak yapılandırılır.

| Bağlantı | Port Eşleşmesi | Alt Ağ | Sol Uç IP | Sağ Uç IP |
| :--- | :--- | :--- | :--- | :--- |
| İstemci Ağı (PC1 – R1) | `Ethernet0 ↔ eth0` | `192.168.1.0/24` | `192.168.1.10` | `192.168.1.1` |
| Sunucu Ağı (R2 – Sunucu) | `eth0 ↔ Ethernet0` | `192.168.2.0/24` | `192.168.2.1` | `192.168.2.10` |
| Ana Yol (R1 – R2) | `eth1 ↔ eth1` | `10.0.12.0/30` | `10.0.12.1` | `10.0.12.2` |
| Yedek Yol Sol (R1 – R3) | `eth2 ↔ eth0` | `10.0.13.0/30` | `10.0.13.1` | `10.0.13.2` |
| Yedek Yol Sağ (R3 – R2) | `eth1 ↔ eth2` | `10.0.23.0/30` | `10.0.23.1` | `10.0.23.2` |

## 5. Adım Adım Kurulum ve Deneyin Yeniden Çalıştırılması

### Adım 1 — Uç Cihaz (VPCS) IP Yapılandırması

**PC1 Konsolu:**
```text
ip 192.168.1.10/24 192.168.1.1
save
```

**Sunucu Konsolu:**
```text
ip 192.168.2.10/24 192.168.2.1
save
```

### Adım 2 — Yönlendiricilerde (R1, R2, R3) FRR Servislerinin Açılması

Üç FRR yönlendiricisinin terminalinde (`root@R1:/#`, `root@R2:/#`, `root@R3:/#`) RIP ve OSPF arka plan servisleri etkinleştirilir:

```bash
sed -i 's/ripd=no/ripd=yes/g; s/ospfd=no/ospfd=yes/g' /etc/frr/daemons && /usr/lib/frr/frrinit.sh restart
```

### Adım 3 — Arayüz IP Adreslerinin Tanımlanması (`vtysh`)

**R1:**
```text
vtysh
configure terminal
interface eth0
 ip address 192.168.1.1/24
 no shutdown
exit
interface eth1
 ip address 10.0.12.1/30
 no shutdown
exit
interface eth2
 ip address 10.0.13.1/30
 no shutdown
exit
end
write memory
exit
```

**R2:**
```text
vtysh
configure terminal
interface eth0
 ip address 192.168.2.1/24
 no shutdown
exit
interface eth1
 ip address 10.0.12.2/30
 no shutdown
exit
interface eth2
 ip address 10.0.23.2/30
 no shutdown
exit
end
write memory
exit
```

**R3:**
```text
vtysh
configure terminal
interface eth0
 ip address 10.0.13.2/30
 no shutdown
exit
interface eth1
 ip address 10.0.23.1/30
 no shutdown
exit
end
write memory
exit
```

### Adım 4 — Üç Yönlendirme Senaryosunun Uygulanması

#### Senaryo 1: Statik Yönlendirme
- **R1 (`vtysh`):** `ip route 192.168.2.0/24 10.0.12.2`
- **R2 (`vtysh`):** `ip route 192.168.1.0/24 10.0.12.1`
- **R3:** Ek rota tanımlanmaz.

#### Senaryo 2: RIPv2
*(Önce statik rotalar `no ip route ...` ile kaldırılır ve `eth1` arayüzleri `no shutdown` ile açılır.)*
- **R1 (`vtysh`):** `router rip` → `version 2` → `network 192.168.1.0/24`, `network 10.0.12.0/30`, `network 10.0.13.0/30`
- **R2 (`vtysh`):** `router rip` → `version 2` → `network 192.168.2.0/24`, `network 10.0.12.0/30`, `network 10.0.23.0/30`
- **R3 (`vtysh`):** `router rip` → `version 2` → `network 10.0.13.0/30`, `network 10.0.23.0/30`

#### Senaryo 3: OSPF (Area 0)
*(Önce `no router rip` ile RIP kapatılır ve `eth1` arayüzleri `no shutdown` ile açılır.)*
- **R1 (`vtysh`):** `router ospf` → `ospf router-id 1.1.1.1` → `network 192.168.1.0/24 area 0`, `network 10.0.12.0/30 area 0`, `network 10.0.13.0/30 area 0`
- **R2 (`vtysh`):** `router ospf` → `ospf router-id 2.2.2.2` → `network 192.168.2.0/24 area 0`, `network 10.0.12.0/30 area 0`, `network 10.0.23.0/30 area 0`
- **R3 (`vtysh`):** `router ospf` → `ospf router-id 3.3.3.3` → `network 10.0.13.0/30 area 0`, `network 10.0.23.0/30 area 0`

### Adım 5 — Wireshark Kaydı ve Hat Koparma Testi

Her senaryoda aşağıdaki adımlar aynı şekilde tekrarlanır:

1. GNS3 üzerinde **PC1 – R1** bağlantısına sağ tıklanıp **Start capture** seçilerek Wireshark kaydı başlatılır.
2. **PC1** konsolunda sürekli ICMP ping trafiği başlatılır:
   ```text
   ping 192.168.2.10 -t
   ```
3. En az **30 saniye** boyunca Ana Yol (`TTL=62`) üzerinden kesintisiz akış gözlendikten sonra, gerçek kablo kopmasını benzetmek üzere hem **R1** hem **R2** üzerinde `eth1` arayüzü kapatılır:
   ```text
   vtysh
   configure terminal
   interface eth1
    shutdown
   end
   exit
   ```
4. Toparlanma veya kesinti süreci **30–60 saniye** izlenir; ardından PC1'de `Ctrl + C` ile ping durdurulur ve Wireshark kaydı `.pcapng` formatında kaydedilir.

## 6. Elde Edilen Deneysel Sonuçlar Özeti

| Protokol | Gönderilen / Başarılı | Kayıp Paket (%) | Yakınsama Süresi | Ort. RTT (Ana / Yedek) | Kontrol Trafiği (PC1–R1) | TTL Geçişi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Statik** | 101 / 66 | 35 (%34,65) | Yakınsama Yok (∞) | 0,79 ms / — | 0 paket (0 B) | `62 → Yok` |
| **RIPv2** | 74 / 67 | 7 (%9,46) | 10,02 sn | 0,91 ms / 1,21 ms | 7 paket (742 B) | `62 → 61` |
| **OSPF (Area 0)** | 105 / 105 | 0 (%0,00) | ≤ 1,00 sn | 0,97 ms / 0,99 ms | 16 paket (1248 B) | `62 → 61` |
