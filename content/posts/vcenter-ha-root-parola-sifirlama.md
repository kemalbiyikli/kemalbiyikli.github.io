---
title: vCenter HA Ortamında root Parolası Sıfırlama
date: 2026-12-22T15:58:00
draft: false
tags:
  - VMware
  - vCenter
slug: vcenter-ha-root-parola-sifirlama
---
vCenter HA ortamında root parolasını sıfırladım ve işlemi Active, Passive ve Witness node’larında ayrı ayrı yaptım. Bu yazıda adımları ve karşıma çıkan “out of sync” uyarısını anlatıyorum.

**Önemli:** Broadcom’a göre vCHA açıkken parola değişikliği [Active node’da yapılır ve diğer node’lara kopyalanır](https://knowledge.broadcom.com/external/article/421099/how-to-change-the-vcenter-server-root-pa.html). Şeklinde bir uyarıda bulunuyor; bu şekilde yapmama rağmen passive node üzerinde parola değişikliğinin gerçekleşmediğini gözlemledim. Bu nedenle sıralı olarak tüm node'larda resetleme işlemini gerçekleştirdi.

Bir diğer alternatif olarak da HA yapılandırmasını remove yapıp tek node üzrinde parola sıfırlama sonrası tekrar HA kurulumu da yapabilirdik. Benim yaptığım biraz deneysel bir çalışmaydı, bu nedenle **++uyguladığım yöntemi önermiyorum.++**

## Başlangıç

**Configure &gt; Settings &gt; vCenter HA** ekranında mod **Enabled**, durum **Healthy** ve üç node da **Up** olmalı.

![vCenter HA: Enabled, Healthy](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-1.png)

## 1. Maintenance Mode

İşleme başlamadan önce otomatik failover’ı kapattım. Aksi takdirde aktif node'u restart ettiğimizde failover tetiklenirdi.

1. vCenter HA ekranında **Edit**’e tıklayın.
2. **Maintenance Mode**’u seçip **OK** deyin.
3. Modun **Maintenance**, durumun **Healthy** olduğunu doğrulayın.

![Edit vCenter HA penceresinde Maintenance Mode](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-2.png)

![Maintenance modu, durum Healthy](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-3.png)

Bu modda replikasyon sürer, otomatik failover yapılmaz; manuel failover hâlâ mümkündür.

## 2. Node’larda root parolasını sıfırlama

Parolayı Broadcom KB’sindeki GRUB yöntemiyle, Active, Passive ve Witness node’larının her birinde ayrı ayrı sıfırladım.

Tüm node'larda sırasıyla aşağıdaki işlemleri yapıyoruz. 

1. Node’u yeniden başlatın ve Photon OS açılış ekranında **e** tuşuna basın.
2. `linux` ile başlayan satırın sonuna `rw init=/bin/bash` ekleyip **F10** ile devam edin.
3. Aşağıdaki komutları sırayla çalıştırın:

```bash
mount -o remount,rw /
# Hesap kilitlendiyse (8.0 U2 ve sonrası):
/usr/sbin/faillock --user root --reset
passwd
umount /
reboot -f
```

Ayrıntılar için: [Broadcom KB 322247](https://knowledge.broadcom.com/external/article/322247/resetting-root-password-in-vcenter-serve.html).

++Önemli: Yukarıda da belirttiğim gibi ilk olarak active node üstünde bu işlemi yaptım ve cluster'ın sync olmasını bekledim ancak sync görünmesine rağmen parola değişikliği diğer node'lara yansımadı. Bu nedenle tüm node'larda parola sıfırlama işlemini sırasıyla yaptım.++

## 3. “Appliance configuration is out of sync”

Parola sıfırlama işleminden sonra durum **Degraded** oldu ve bu uyarı çıktı. Node’ların üçü de **Up** görünmeye devam etti.

![Degraded durumu ve out of sync uyarısı](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-4.png)

Cluster’a sync için biraz zaman tanıyınca HA durumu normale döndü. Durum **Healthy** olduktan sonra manuel failover'ı test ettim ve bir sorun göremedim.

 **Edit &gt; Enable vCenter HA** ile HA’yı tekrar etkinleştirin.