---
title: Broadcom Download Token ile vCenter Server Online Güncelleme
date: 2026-12-22T10:04:00
draft: false
tags:
  - VMware
  - vCenter
slug: vcenter-online-update
---
Broadcom’un VMware dağıtım ve lisanslama modelindeki değişikliklerinden sonra, vCenter Server’ı VAMI üzerinden online güncelleyebilmek için artık default repo yerine hesap bazlı Download Token kullanmamız gerekiyor.

## 1. Broadcom Support Portal’da Download Token Oluşturma

İlk adım olarak portal üzerinden ilgili entitlement ve site seçiliyken download token üretiyoruz.

My Dashboard ekranında sağ alt köşedeki **Quick Links** alanından **Generate Download Token** bağlantısına tıklıyoruz.

![Broadcom portalında Quick Links altındaki Generate Download Token bağlantısı](/images/broadcom-quick-links.png)

Açılan ekranda ilgili **Site / Entitlement** seçip **Generate Token** butonuna basıyoruz.

![Generate Download Token ekranı](/images/broadcom-download-token.png)

## 2. Token'ı vCenter VAMI Üzerinde Kullanma

VAMI’deki **Update Settings** penceresinde, **Specified** seçeneği altında oluşturduğumuz token ile bir link girmemiz gerekiyor. Oluşturacağımız linkin yapısı aşağıdaki gibidir.

```text
https://dl.broadcom.com/<TOKEN>/PROD/COMP/VCENTER/vmw/8d167796-34d5-4899-be0a-6daade4005a3/<VERSIYON>
```

- `<TOKEN>`: Broadcom portalından aldığınız Download Token değeri
- `<VERSIYON>`: Hedeflediğiniz sürüm numarası (örneğin `8.0.3.01300`)

Sürüm numarasını [VMware vCenter Server versions and build numbers](https://knowledge.broadcom.com/external/article?articleId=326316) sayfasındaki **Version** sütunundan edinebilirsiniz.

![vCenter Server 8.0 sürüm ve build numaraları tablosu](/images/vcenter-build-numbers.png)

## 3. VAMI Üzerinde Repository Tanımlama

Token’lı URL adresimizi hazırladıktan sonra vCenter Appliance Management’a bağlanıyoruz.

**Update** sekmesine geliyoruz. **Settings** butonuna tıklayıp **Repository Settings** altında **Specified** seçeneğini işaretliyoruz.

![VAMI Update Settings penceresinde Specified repository adresi](/images/vami-repository-url.png)

Hazırladığımız URL’yi yapıştırıyoruz; **User name** ve **Password** alanlarını boş bırakıyoruz. Kullanıcımız token üzerinden doğrulanacak. Kaydedip bu pencereden çıkıyoruz ve **Check Updates** yapıyoruz.

![VAMI Available updates listesinde yeni vCenter sürümü](/images/vami-available-updates.png)

Yeni vCenter sürümümüz artık yüklenebilir durumdadır.