---
title: "vCenter 8.0 U3h güncellemesi: log diskini 50 GB’a büyütmek"
date: 2026-12-22T16:15:00
draft: true
tags:
  - VMware
  - vCenter
slug: vcenter-log-diski-50gb
---
vCenter’ı **8.0 U3g veya öncesinden 8.0 U3h veya sonrasına** güncellerken, log bölümü 50 GB’tan küçükse ön kontrol uyarı veriyor. Bende `/storage/log` 10 GB’tı; diski 50 GB’a çıkarıp `autogrow.sh` ile genişlettim.

![Güncelleme ön kontrolündeki uyarılar; log bölümü uyarısı en altta](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-1.png)

**Neden:** 8.0 U3h ile birlikte `/storage/log` için varsayılan boyut 50 GB oldu. Bu boyut yeni kurulumlarda, 7.x’ten 8.x’e yükseltmede ve RDU (Reduced Downtime Upgrade) ile yamalamada geliyor. Daha önce kurulmuş appliance’larda bölüm küçük kaldığı için uyarı çıkıyor ([KB 426783](https://knowledge.broadcom.com/external/article/426783), [KB 409413](https://knowledge.broadcom.com/external/article/409413)).

**Ne zaman:** Uyarı metni ve KB 409413 büyütmeyi başarılı güncellemeden sonraya bırakıyor. KB 426783 ise yerinde (in-place) güncellemeden önce yapılmasını öneriyor. Ekrandaki diğer iki uyarı (file-based backup ve Lifecycle Manager dosyaları) ayrı konular.

**Başlamadan önce:** vCenter’ın file-based backup’ını alın ve VM üzerinde snapshot olmadığından emin olun. Snapshot varsa disk büyütme alanı pasif kalabilir.

## Doğru diski bulmak

vCenter’da SSH ile `shell`’e geçip diskleri listeleyin:

```bash
lsblk -o NAME,HCTL,MOUNTPOINT,SIZE
```

`/storage/log`, 10 GB’lık `sde` üzerinde. HCTL değeri `2:0:4:0`, yani SCSI(0:4). Bu da VM ayarlarında **Hard disk 5**’e karşılık geliyor. Disk numarasını varsaymayın, HCTL üzerinden doğrulayın.

![Öncesi: sde ve /storage/log 10 GB](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-2.png)

## Diski büyütmek

vCenter VM’inde **Edit Settings** açın, Virtual Device Node değeri SCSI(0:4) olan diski 10 GB’tan 50 GB’a çıkarın ve kaydedin.

![Hard disk 5, SCSI(0:4): büyütülecek disk](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-3.png)

Sonra vCenter shell’inde `root` olarak çalıştırın:

```bash
/usr/lib/applmgmt/support/scripts/autogrow.sh
```

Script, altındaki diski büyümüş olan LVM bölümlerini genişletiyor.

## Kontrol

Aynı `lsblk` komutunda `sde` ve `log_vg-log` artık 50 GB görünüyor. Dosya sistemi tarafını `df -h /storage/log` ile de doğrulayabilirsiniz.

![Sonrası: sde ve /storage/log 50 GB](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-4.png)
