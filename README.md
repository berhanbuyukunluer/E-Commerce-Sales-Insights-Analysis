End-to-End E-Commerce Data Analytics
Bu depo, bir perakende işletmesinin satış verilerini kullanarak müşteri bağlılığını ve stratejik büyüme senaryolarını analiz eden iki kapsamlı projeyi içermektedir.

Proje Genel Bakış:
Veri seti üzerinden hem operasyonel (satış) hem de davranışsal (müşteri) perspektiften analizler yapılmıştır.Veri seti 9800+ satırdan oluşuyor.

 Customer Segmentation (RFM Analysis):
Müşterilerin satın alma davranışlarını matematiksel bir temele oturtmak için RFM skorlaması uyguladım:
- Metodoloji: Her müşteriye Recency (Güncellik), Frequency (Sıklık) ve Monetary (Harcama) değerlerine göre 1 ile 5 arasında puanlar atandı.
- Analiz: Bu skorlar birleştirilerek toplam bir "RFM Score" elde edildi. 
- Kazanım: Şirketin en değerli müşteri kitlesi ile "uyandırılması gereken" düşük skorlu kitleler veriyle görünür hale getirildi.

Satış Trendleri ve Risk Analizi (What-if Simulation):
Geçmiş satış verileri üzerinden mevsimsellik ve kategori bazlı performans analizi yapılmıştır.
- Kazanım: "Teknoloji" kategorisindeki satışların %20 düşmesi durumunda toplam kârlılığın nasıl değişeceği Python ile simüle edilmiştir.
- Görselleştirme: Satışlardaki mevsimsel dalgalanmalar ve bölge bazlı performanslar Matplotlib/Seaborn ile görselleştirilmiştir.

Kullanılan Teknolojiler:
Dil: Python
Kütüphaneler: Pandas, NumPy, Matplotlib, Seaborn
Analiz Teknikleri:RFM Scoring, Data Cleaning, Scenario Simulation