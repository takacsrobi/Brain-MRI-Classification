Agyi MRI-Felvételek Osztályozása Klasszikus Képfeldolgozással és ML-lel

A projekt célja agyi MRI felvételek előfeldolgozása és gépi tanulási modellekkel történő daganat osztályozása.
Cél: 
Egységes képi előfeldolgozási folyamat kialakítása, 
Gépi tanulási osztályozók betanítása és összehasonlítása az agydaganat-típusok felismerésére, 
Az előfeldolgozás pontosságnövelő hatása

Erre alapszik a projektem: Dénes-Fazakas, L.; Kovács, L.; Eigner, G.; Szilágyi, L. Enhancing Brain Tumor Diagnosis with L-Net: A Novel Deep Learning Approach for MRI Image Segmentation and Classification. Biomedicines 2024, 12, 2388. https://doi.org/10.3390/biomedicines12102388

Adathalmaz: 3 és 4 osztályos adathalmaz

Osztályok: glioma, meningioma, pituitary, notumor

Előfeldolgozás: bikubikus 32x32 interpoláció, 5x5 Gauss szűrő, Hisztogram kiegyenlítés, Élkeresés ( Sobel, Canny )

Nyers adatok legjobb predikció az 5-szörös keresztvalidáció után: 

4 osztályoson előfeldolgozással: SVM - 94,4 %
3 osztályoson előfeldolgozással: SVM - 93,9 %


Leggyakoribb hiba: glioma és meningioma összekeverése mivel az agykérgen belül akárhol elhelyezkedhet, míg a Hipofízis daganat (agyalapi mirigy danagat) -nak fix helye van, ez a felcserélés 61%-a az SVM hibáinak

A félrerakott tesztadatokon az SVM eredménye: 
Accuracy: 97,64%
Macro F1: 97,49%

Legkritikusabb szám: 1 glioma és 5 meningioma notumor-nak lett prediktálva => KLINIKAILEG EZ A LEGVESZÉLYESEBB HIBA
1 notumor MRI képre sem prediktált daganatot
