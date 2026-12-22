---
title: "vCenter 8.0 U3h güncellemesi: log diskini 50 GB’a büyütmek"
date: 2026-12-22T16:15:00
draft: true
tags:
  - VMware
  - vCenter
slug: vcenter-log-diski-50gb
---
vCenter’ı **8.0 U3g veya öncesinden 8.0 U3h veya sonrasına** güncellerken, log bölümü 50 GB’tan küçükse ön kontrol uyarı veriyor. Bu uyarı update'i başlatmamızı engelleyen bir durum değil, update normal bir şekilde ilerleyip tamamlanıyor. Birçok insanın da bu uyarıyı göz ardı edip ignore and continue yaparak devam etmesinden dolayı bu yazıyı yazmak istedim. 

![Güncelleme ön kontrolündeki uyarılar; log bölümü uyarısı en altta](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-1.png)

vCenter 8.0 U3h ile birlikte `/storage/log` için varsayılan boyut 50 GB oldu. Bu boyut yeni kurulumlarda, ve major yükseltmede varsayılan olarak geliyor. Daha önce kurulmuş appliance’larda bölüm küçük kaldığı için de uyarı çıkıyor ([KB 426783](https://knowledge.broadcom.com/external/article/426783), [KB 409413](https://knowledge.broadcom.com/external/article/409413)).

Uyarı metninin yönelendirdiği KB 40941'ye göre büyütmeyi  güncellemeden sonra yapmamız öneriliyor.  

**Update Süreci:** VAMI üzerinde yeni update için stage işlemini başlatın. Stage tamamlandıkltan sonra da vCenter'ın snapshot'ını alın ve update işlemini başlatın. Update başarılı bir şekilde tamamlandıktan sonra kontrolerinizi gerçekleştirin ve snapshot'ı silin. Snapshot'ın kalması halinde diski extend edemeyiz.

## Doğru diski bulmak

vCenter’da SSH ile `shell`’e geçip diskleri listeleyin:

```bash
lsblk -o NAME,HCTL,MOUNTPOINT,SIZE
```

`/storage/log`, 10 GB’lık `sde` üzerinde. HCTL değeri `2:0:4:0`, yani SCSI(0:4). Bu da VM ayarlarında **Hard disk 5**’e karşılık geliyor. ++Benim update yaptığım sunucularda hep bu şekildeydi ancak siz mutlaka doğrulayın.++

![Öncesi: sde ve /storage/log 10 GB](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-2.png)

vCenter VM’inde **Edit Settings** açın, Virtual Device Node değeri SCSI(0:4) olan diski 10 GB’tan 50 GB’a çıkarın ve kaydedin.

![Hard disk 5, SCSI(0:4): büyütülecek disk](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-3.png)

Sonra vCenter shell’inde `root` olarak aşağıdaki komutu çalıştırın: Komut extend ettiğimiz diski tarayıp LVM seviyesine kadar extend işlemini otomatik olarak gerçekleştirecektir.

```bash
/usr/lib/applmgmt/support/scripts/autogrow.sh
```

## Kontrol

Aynı `lsblk` komutunda diskimiz ve `log` dizinimiz artık 50 GB görünüyor. 

![Sonrası: sde ve /storage/log 50 GB](/images/vcenter-log-diski-50gb/vcenter-log-diski-50gb-4.png)

++Extend etmediğimizde de vCenter'ımız çalışmaya devam edecektir. Ancak bir sabah dolmuş bir log diski ve çalışmayan servislerle kaşılaşmamız olası.++