---
title: vCenter HA ortamında root parolası sıfırlama
date: 2026-12-22T15:58:00
draft: true
tags:
  - VMware
  - vCenter
slug: vcenter-ha-root-parola-sifirlama
---
vCenter HA ortamında root parolasını sıfırladım ve işlemi Active, Passive ve Witness node’larında ayrı ayrı yaptım. Bu yazıda adımları ve karşıma çıkan “out of sync” uyarısını anlatıyorum.

**Önemli:** Broadcom’a göre vCHA açıkken parola değişikliği [Active node’da yapılır ve diğer node’lara kopyalanır](https://knowledge.broadcom.com/external/article/421099/how-to-change-the-vcenter-server-root-pa.html). Passive node’da sıfırlama denemek [kimlik doğrulama hatasına yol açabilir](https://knowledge.broadcom.com/external/article/399040/authentication-fails-after-resetting-the.html). Aşağıdaki, benim izlediğim yoldur; resmi öneri değildir.

## Başlangıç durumu

**Configure > Settings > vCenter HA** ekranında mod **Enabled**, durum **Healthy** ve üç node da **Up** olmalı.

![vCenter HA: Enabled, Healthy](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-1.png)

## 1. Maintenance Mode’a alma

İşleme başlamadan önce otomatik failover’ı kapattım.

1. vCenter HA ekranında **Edit**’e tıklayın.
2. **Maintenance Mode**’u seçip **OK** deyin.
3. Modun **Maintenance**, durumun **Healthy** olduğunu doğrulayın.

![Edit vCenter HA penceresinde Maintenance Mode](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-2.png)

![Maintenance modu, durum Healthy](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-3.png)

Bu modda replikasyon sürer, otomatik failover yapılmaz; manuel failover hâlâ mümkündür.

## 2. Node’larda root parolasını sıfırlama

Parolayı Active, Passive ve Witness node’larının her birinde ayrı ayrı sıfırladım.

Sıfırlama yöntemleri için Broadcom’un [root parolasını değiştirme veya sıfırlama makalesine](https://knowledge.broadcom.com/external/article/322247/resetting-root-password-in-vcenter-serve.html) bakın. Başlamadan önce yedek veya snapshot almanız önerilir.

## 3. “Appliance configuration is out of sync” uyarısı

Parola işleminden sonra durum **Degraded** oldu ve bu uyarı çıktı. Node’ların üçü de **Up** görünmeye devam etti.

![Degraded durumu ve out of sync uyarısı](/images/vcenter-ha-root-parola-sifirlama/vcenter-ha-root-parola-sifirlama-4.png)

HA’yı tekrar etkinleştirmeden önce durumun **Healthy**’ye dönmesini bekleyin. Ardından **Edit > Enable vCenter HA** seçin.
