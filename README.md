Bitirme Tezi – Kümeleme Algoritmaları
Genel Bakış

Bu repository, bitirme tezi kapsamında gerçekleştirilen kümeleme algoritmalarına yönelik karşılaştırmalı bir çalışmayı içermektedir. Çalışmada, K-Means ve DBSCAN algoritmalarının klasik ve optimize edilmiş sürümleri incelenmiş; özellikle DBSCAN algoritmasının performansının meta-sezgisel optimizasyon ile iyileştirilmesi hedeflenmiştir.

Çalışmanın Kapsamı

Kümeleme, gözetimsiz öğrenmenin temel tekniklerinden biridir ve etiketlenmemiş verilerde anlamlı yapılar ortaya çıkarmak amacıyla yaygın olarak kullanılmaktadır. K-Means algoritması hızlı çalışmasına rağmen düzensiz ve gürültülü veri kümelerinde sınırlı kalabilmektedir. DBSCAN algoritması ise gürültüye dayanıklı yapısı ve düzensiz şekilli kümeleri tespit edebilme yeteneği ile öne çıkmakta, ancak parametre seçimine yüksek derecede duyarlıdır.

Bu çalışma kapsamında:

DBSCAN algoritmasının epsilon (ε) ve minPts parametreleri Diferansiyel Evrim (DE) algoritması ile otomatik olarak optimize edilmiştir.

Klasik ve optimize edilmiş K-Means ve DBSCAN algoritmaları karşılaştırılmıştır.

Farklı veri kümeleri üzerinde performans analizi yapılmıştır.

Yöntemler

Kümeleme Algoritmaları: K-Means, DBSCAN

Optimizasyon Algoritmaları: Diferansiyel Evrim (DE), Parçacık Sürü Optimizasyonu (PSO)

Değerlendirme Metrikleri:

Doğruluk (Accuracy)

Ayarlanmış Rand İndeksi (ARI)

Hesaplama Süresi

İçerik

Bu repository rapor odaklıdır ve aşağıdaki dosyayı içermektedir:

tez.pdf : Bitirme tezinin nihai raporu

Kaynak kodlar ve veri setleri bu repository kapsamında paylaşılmamıştır.
