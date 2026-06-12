# 🛡️ Gerçek Zamanlı Makine Öğrenmesi Destekli IDS ve SOC Paneli

Bu proje, makine öğrenmesi algoritmalarını kullanarak ağ trafiğindeki anormal aktiviteleri ve siber saldırıları tespit etmeyi amaçlayan web tabanlı bir İhlal Tespit Sistemi (Intrusion Detection System - IDS) ve Güvenlik Operasyon Merkezi (SOC) arayüzüdür. Streamlit kullanılarak geliştirilmiş olup, hem geçmiş veri setleri üzerinde toplu analiz yapılmasına hem de canlı ağ trafiğinin izlenmesine olanak tanır.

## 🚀 Öne Çıkan Özellikler

* **Çoklu Model Desteği:** Random Forest, SVM, K-Nearest Neighbors (KNN) ve Ensemble (Voting/Stacking Classifier) modelleri entegre edilmiştir.
* **Toplu Veri Analizi:** IDS2018 veri setleri ile yüksek hacimli ağ trafiği analizi ve modeller arası performans karşılaştırması (Accuracy, ROC-AUC, Karmaşıklık Matrisi).
* **Yerel Trafik İncelemesi:** Kullanıcıların kendi ağlarından kaydettikleri (ör. Wireshark üzerinden) `.csv` formatındaki pcap/flow verilerini yükleyerek analiz edebilmesi.
* **Manuel Ağ Trafiği Analizi:** Protokol tipi (TCP/UDP), port bilgileri, bayraklar (flags) ve byte boyutları manuel olarak girilerek anlık risk tahmini yapabilme.
* **Canlı SOC Paneli:** Aktif ağ üzerinde yakalanan paketlerin canlı olarak izlendiği, saldırı dağılımlarının (DDoS, PortScan, Brute-Force vb.) grafiksel olarak sunulduğu ve anlık tehdit riskinin hesaplandığı dashboard.

## 🛠️ Kullanılan Teknolojiler ve Araçlar

* **Arayüz:** Streamlit (Python)
* **Makine Öğrenmesi:** Scikit-Learn, Pandas, NumPy
* **Veri Görselleştirme:** Matplotlib, Plotly / Altair
* **Veri Seti:** CSE-CIC-IDS2018 (Toplu analizler için)

# Çalışma Video Link: https://www.youtube.com/watch?v=AQj1hKBwN7o
