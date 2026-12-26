<div align="center">
  <h1>📡 Xiaomi MBN Turkcell_TR Otomatik Kilit</h1>
  <p><strong>Xiaomi 17 Pro Max (<code>popsicle</code> • Çin ROM) için olay tabanlı, sıfır pil tüketimli KernelSU MBN kilit modülü</strong></p>
  <p>
    <img src="https://img.shields.io/badge/S%C3%BCr%C3%BCm-v5.2-FF6900?style=for-the-badge&logo=xiaomi&logoColor=white" alt="Sürüm" />
    <img src="https://img.shields.io/badge/KernelSU-Metamodule_Gerekli-2E7D32?style=for-the-badge&logo=android&logoColor=white" alt="KernelSU" />
    <img src="https://img.shields.io/badge/HyperOS-OS4.0.8_%7C_OS4.0.10-1565C0?style=for-the-badge" alt="HyperOS" />
    <img src="https://img.shields.io/badge/MBN-Turkcell__TR_0x0A01F016-FFC107?style=for-the-badge" alt="MBN" />
    <img src="https://img.shields.io/badge/Pil_Etkisi-S%C4%B1f%C4%B1r_D%C3%B6ng%C3%BC-00C853?style=for-the-badge" alt="Pil Etkisi" />
    <img src="https://img.shields.io/badge/Lisans-MIT-7B1FA2?style=for-the-badge" alt="Lisans" />
  </p>
</div>

---

> [!IMPORTANT]
> **Gereksinim:** `/vendor/lib64/libxiaomi_qcril.so` yamasının aktif olabilmesi için KernelSU üzerinde bir **metamodule** (`meta-overlayfs`, `NoMount` vb.) kurulu ve aktif olmalıdır.

### ✨ Öne Çıkan Özellikler

- 🔒 **Kalıcı `Turkcell_TR` Kilidi:** Soğuk açılışta ve modem sıfırlamalarında `NV#71546`'nın `7`'ye dönmesini engeller; **SIM 1 (`SUB0`)** ve **SIM 2 (`SUB1`)** için `NV#71546=0;Turkcell_TR(0x0A01F016)` profilini otomatik korur.
- 📦 **Çift Sürüm Desteği:** Tek pakette hem **`OS4.0.8.0.XPBCN*`** hem **`OS4.0.10.0.XPBCN*`** için ayrı yamalı ikililer bulunur; kurulumda cihaz, sürüm, profil ve SHA-256 bütünlüğü otomatik doğrulanır.
- 🔋 **Sıfır Arka Plan Pil Tüketimi:** Sürekli çalışan servis, zamanlayıcı veya `watchdog` döngüsü yoktur. Yalnızca modem olayı tetiklendiğinde çalışır, en fazla **3 deneme** yapar ve geçici `Inactive` geçişlerinde hattı düşürmez.
- 🛡️ **Otomatik OTA Koruması:** HyperOS güncellendiğinde veya profil dosyası bulunamadığında `post-fs-data.sh` modülü açılışta kendini otomatik devre dışı (`disable`) bırakır.
- 📊 **Tek Dokunuşla Teşhis Raporu:** KernelSU Manager → **Eylem / Action (▶)** butonu hiçbir ayarı değiştirmeden aktif MBN durumunu gösterir ve `/sdcard/Download/` içine telefon numaraları maskelenmiş radyo/kilit raporu yazar.

### 🚀 Kurulum

1. **Releases** bölümünden `xiaomi_mbn_turkcell_v5.2_ksu.zip` dosyasını indirin.
2. KernelSU'da bir **metamodule** kurulu olduğundan emin olun.
3. **KernelSU Manager → Modüller → Yükle** üzerinden ZIP'i kurun.
4. Cihazı yeniden başlatın.

> [!TIP]
> Yeniden başlatmadan ~20 saniye sonra KernelSU Manager'dan **Action (▶)** butonuna basarak her iki hattın `NV#71546=0;Turkcell_TR(0x0A01F016)` olduğunu tek dokunuşla doğrulayabilirsiniz.

### 🔐 SHA-256 Doğrulama

| HyperOS Sürümü | Dosya | SHA-256 |
| :---: | :--- | :--- |
| 🟦 `OS4.0.8` | `lib/OS4.0.8.so` | `89915be3b2cb731e1e94207539896a9ce4efded7f5fb952e890286f9ea90703f` |
| 🟩 `OS4.0.10` | `system/vendor/lib64/libxiaomi_qcril.so` | `976d4b3cd009131a65ef37562b0b3e9ee8ffbe33a80a9934f7a58b01fa2966d9` |

> [!WARNING]
> Modül `/vendor` bölümüne kalıcı yazma yapmaz (KernelSU overlay üzerinden çalışır). Yine de root ve modem yapılandırma değişiklikleri kullanıcının kendi sorumluluğundadır.

<p align="center">Geliştirici: <strong>serukanu</strong> • MIT Lisansı</p>
