**ENG**

# Brain MRI Classification Using Classical Image Processing and Machine Learning

## Project goals

- Develop a consistent preprocessing pipeline for brain MRI scans.
- Train and compare machine learning models to classify brain tumors.
- Measure how much preprocessing improves classification accuracy.

## Datasets and preprocessing

- **Three-class dataset:** `glioma`, `meningioma`, `pituitary`
- **Four-class dataset:** the same three classes plus `notumor`
- **Preprocessing:** 5 × 5 Gaussian filtering, histogram equalization, and bicubic resizing to 32 × 32 pixels
- **Edge detection:** Sobel and Canny

## Results

I used five-fold cross-validation to compare models. The SVM achieved the highest accuracy on both preprocessed validation sets.

| Dataset | SVM validation accuracy |
| --- | ---: |
| Four classes | **94.4%** |
| Three classes | **93.9%** |

### Four-class SVM test results

| Accuracy | Macro F1 |
| ---: | ---: |
| **97.64%** | **97.49%** |

Confusion between gliomas and meningiomas accounted for **61% of all errors**. One possible explanation is that both can occur in various locations, while pituitary tumors arise in the pituitary region.

> [!IMPORTANT]
> The most clinically concerning errors were **six missed tumors**. The SVM classified one glioma and five meningiomas as `notumor`.

The SVM correctly classified every tumor-free MRI scan.

## Reference

Dénes-Fazakas, L., Kovács, L., Eigner, G., & Szilágyi, L. (2024). [Enhancing Brain Tumor Diagnosis with L-Net: A Novel Deep Learning Approach for MRI Image Segmentation and Classification](https://doi.org/10.3390/biomedicines12102388). *Biomedicines, 12*(10), 2388.

---

**HUN**

# Agyi MRI-felvételek osztályozása klasszikus képfeldolgozással és gépi tanulással

## A projekt céljai

- Egységes eljárás kialakítása az agyi MRI-felvételek előfeldolgozására.
- Gépi tanulási modellek betanítása és összehasonlítása az agydaganatok típusának felismerésére.
- Annak mérése, hogy az előfeldolgozás mennyivel javítja az osztályozás pontosságát.

## Adathalmazok és képfeldolgozás

A **háromosztályos adathalmaz** gliómát (`glioma`), meningeómát (`meningioma`) és hipofízisdaganatot (`pituitary`) ábrázoló felvételeket tartalmaz. A **négyosztályos adathalmazban** ezek mellett tumormentes felvételek (`notumor`) is szerepelnek.

Az előfeldolgozás során 5 × 5-ös Gauss-szűrőt és hisztogram-kiegyenlítést alkalmaztam, majd bikubikus interpolációval 32 × 32 képpontra méreteztem át a képeket. Az élkereséshez a Sobel- és a Canny-módszert is kipróbáltam.

## Eredmények

A modelleket ötszörös keresztvalidációval is összehasonlítottam. Az előfeldolgozott képeken mindkét feladatban a tartóvektor-gép (SVM) érte el a legjobb validációs pontosságot.

| Adathalmaz | Az SVM validációs pontossága |
| --- | ---: |
| Négyosztályos | **94,4%** |
| Háromosztályos | **93,9%** |

### Az SVM eredményei a négyosztályos teszthalmazon

| Pontosság (accuracy) | Makro-F1 |
| ---: | ---: |
| **97,64%** | **97,49%** |

Az SVM leggyakrabban a gliómát és a meningeómát tévesztette össze. Ez adta **az összes hiba 61%-át**. Az egyik lehetséges magyarázat, hogy mindkét daganattípus többféle helyen előfordulhat, míg a hipofízisdaganat az agyalapi mirigy térségéhez kötődik.

> [!IMPORTANT]
> A klinikai szempontból legaggasztóbb hiba az volt, hogy az SVM **1 gliómás és 5 meningeómás felvételt tumormentesnek** minősített.

A modell egyetlen tumormentes felvételen sem jelzett tévesen daganatot.

## A projekt alapjául szolgáló tanulmány

Dénes-Fazakas, L., Kovács, L., Eigner, G. és Szilágyi, L. (2024). [Enhancing Brain Tumor Diagnosis with L-Net: A Novel Deep Learning Approach for MRI Image Segmentation and Classification](https://doi.org/10.3390/biomedicines12102388). *Biomedicines, 12*(10), 2388.
