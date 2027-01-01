[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Mimari ilkeler

**Yapay zekâ destekli makine çevirisidir. Henüz bağımsız dil ve teknik incelemeden geçmemiştir.** İnsanların hazırladığı nitelikli çevirileri ve düzeltmeleri pull request yoluyla iletebilirsiniz. Anlam uyuşmazlığı durumunda [İngilizce özgün metin](../../PRINCIPLES.md) esas alınır. Bu çeviri belirtimi değiştirmez.

1. Evrensellik yalnızca özel olarak öngörülen durumlarda değil, varsayılan olarak sağlanmalıdır.
2. İşletim sistemlerinden, masaüstü ortamlarından, pencere yöneticilerinden, girdi yöntemlerinden, cihazlardan ve iletişim protokollerinden bağımsızlık.
3. Konumdan bağımsızlık. Etkileşim yerel, uzaktan, sanallaştırılmış, dağıtık veya iç içe olabilir.
4. Kullanıcıların belirli duyusal veya fiziksel yetilere sahip olduğu varsayılmadan erişilebilirliğin ve ölçeklendirmenin varsayılan olarak sağlanması.
5. Teknik olarak mümkün olan her durumda kısayol ve girdi çakışmalarının çözümü kullanıcının denetiminde olmalı ve kullanıcı çözümü geri alabilmelidir.
6. Kullanıcının girmek istediği veriyi koruyun. Belirsizlik varsa kullanıcının niyetini sessizce geçersiz kılmak yerine açıklığa kavuşturun.
7. Hem tekil hatalara hem de birbirini etkileyen hatalara karşı varsayılan olarak dayanıklılık.
8. Erişilebilir güvenlik. Erişilebilirlik, güvenliğin zayıflatılmasını gerektirmemeli, güvenlik de erişilebilirlikten ödün verilmesini zorunlu kılmamalıdır.
9. Kimlik doğrulama cihazı varsayılan olarak hedef cihazdan bağımsız olmalıdır. Yeniden kullanılabilen gizli bilgileri aktarmak yerine kriptografik kanıt sunmayı tercih edin.
10. Güvenlik açıklarını saptamak için insanlar ve anayasal yapay zekâ sistemleri de dâhil olmak üzere çeşitli yapay zekâ sistemleri tarafından sürekli ve bağımsız testler yapılması. Başarısızlıkları, riskleri azaltmak için alınan önlemleri ve düzenli yeniden değerlendirmelerin sonuçlarını kaydedin. Testlerin her olasılığı kapsadığı iddia edilmemektedir.

11. Bağımsız etkileşim bileşenleri yalnızca özel olarak öngörülen durumlarda değil, varsayılan olarak birbirinden yalıtılmalıdır. Açıkça izin verildiğinde bu bileşenleri bilinçli olarak aynı anda etkinleştirmek mümkündür.

## Genel uygunluk ölçütü

Kullanıcıdan bilgi gizlemiş bir sistemin bu standardı desteklediği kabul edilmez.

İngilizce referans metni

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Dinamik uyum ilkesi

Yin ve yang düşüncesinden esinlenen bu ilkeye göre birbirine karşıt ama birbirini gerektiren ilkeler varsayılan olarak birbirini dışlamamalıdır. Bu ilkeler koşullara göre dinamik biçimde bağdaştırılmalıdır. Uyum, eşitlik veya zorunlu uzlaşma anlamına gelmez. Mümkün olduğunda her iki yönde de aynı anda iyileşme sağlamaya çalışın. Hakların veya güvenlik güvencelerinin keyfî biçimde ihlal edilmesini haklı göstermek için uyumu gerekçe olarak kullanmayın.

## Paragraf 23 — Beklenmeyeni bekleyin!

Hiçbir mimari veya test çerçevesi gelecekteki tüm koşulları ya da güvenlik açıklarını öngöremez. Yeni mekanizmalara, bağımsız eleştirilere ve gözden geçirmeye açık olun. Öngörülemeyen aksaklıklara hazırlıklı olun.

Bu ilkeler araştırma kapsamında üstlenilen taahhütlerdir. Lisansa ek kısıtlamalar getirmezler.
