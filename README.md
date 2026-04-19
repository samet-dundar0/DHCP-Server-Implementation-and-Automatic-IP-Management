# DHCP-Server-Implementation-and-Automatic-IP-Management
Bu laboratuvar çalışması, ölçeklenebilir ağ yapılarında karşılaşılan manuel IP yönetim zorluklarını ve IP çakışması (conflict) risklerini ortadan kaldırmak amacıyla kurgulanmıştır. Proje, merkezi bir sunucu üzerinden dinamik adres dağıtımı yaparak ağ yönetimini nasıl otomatize ettiğimi göstermektedir.

DHCP kullanımasının nedeni: Onlarca veya yüzlerce cihazın bulunduğu bir ağda her cihaza tek tek IP atamak hem zaman kaybıdır hem de insan hatasına çok müsaittir.Bu projede yapılandırılan DHCP sunucusu ile cihazların ağa dahil olduğu anda otomatik olarak doğru konfigürasyonu (IP, Subnet Mask, Gateway) alması sağlanmıştır.

-Server0 üzerinde statik bir IP tanımlanarak DHCP servisi aktif hale getirildi.Cihazlara dağıtılacak IP aralığı (Scope), Default Gateway ve DNS sunucu bilgileri havuz içerisinde belirlendi.Tüm uç cihazlar Cisco Catalyst Switch üzerinden sunucuya bağlandı ve broadcast trafiğinin sunucuya ulaşması sağlandı. Her bir uç cihazın statik moddan DHCP moduna geçişi yapıldı ve cihazların IP alması sağlandı.
