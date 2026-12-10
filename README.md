# StegoBenchmark

512×512 gri tonlamalı görüntülere **0.4 bpp (104.858 bit)** mesaj gömen 4 geleneksel ve 11 öğrenmeli steganografi yöntemini aynı koşullarda karşılaştıran ve SRNet ile steganaliz yapan benchmark.

| Grup | Yöntemler | Mesaj formatı |
|---|---|---|
| Geleneksel (QIM) | DWT, DCT, Gaussian-residual (Curvelet-like), Box-residual (NSCT-like) | Katsayı / residual üzerinde QIM |
| CNN | Baluja, StegNET | 162×162, 4-bit secret image (118 bit SHAKE128 dolgusu) |
| GAN | ISGAN | 162×162, 4-bit secret image |
| GAN | SteganoGAN, SGAN, GSN | 512×512 spatial bit haritası |
| Diffusion | DiffStega, CRoSS (Adapted Variant) | Spatial bit haritası |
| Latent Diffusion | Stable Signature (StableSig) | Spatial bit haritası |
| Recurrent | RNN Stego | Spatial bit haritası |
| INN | HC Stego | [-1, 1] ölçekli spatial harita, çıkarımda sıfır `z_noise` |

Tüm stego görüntüler [0, 1] aralığına kırpılır.

## Notebook'lar

| Notebook | Ortam | Ne yapar | Ürettiği tablo |
|---|---|---|---|
| `Finetuning_training_guncel.ipynb` | Colab | 11 öğrenmeli yöntemi 0.4 bpp ile eğitir. CRoSS, StableSig ve diğerleri sıfırdan eğitilir; DiffStega Phase 1 ağırlığından fine-tune edilir. | Tablo 3 (eğitim rejimi) |
| `SRNET_train_guncel.ipynb` | Colab | S-UNIWARD stego'larını üretir ve her yöntem için ayrı bir SRNet dedektörü eğitir (5 epok, 900/100 eğitim/doğrulama). | Tablo 8, Tablo 10 |
| `Experiment_1_guncel.ipynb` | Colab | BOWS2 test kümesinde PSNR, SSIM, BER, CPU/GPU kullanımı ve SRNet Accuracy/AUC değerlerini ölçer. | Tablo 4 |
| `Kaggle_PhaseB_guncel.ipynb` | Kaggle | BOSSBase, BOWS2, Android ve iOS üzerinde SRNet değerlendirmesi yapar: Val AUC (%95 güven aralığı), Stego Recall, Cover FPR, P_E, TPR@%5FPR. | Tablo 5, 6, 7, 9, 11, 12 |

### Makale tabloları

| Tablo | İçerik | Kaynak |
|---|---|---|
| Tablo 1 | Veri kaynağı başına görüntü bölümleri (SRNet havuzu 900/100, Phase 2 eğitim, değerlendirme) | Notebook'lardaki veri hazırlama hücreleri (`first*_1000_images*` klasörleri, Kaggle `[1900:]`, `[71:371]`, `[48:248]` dilimleri) |
| Tablo 2 | Değerlendirilen yöntemler, faz ve veri setleri | Tüm notebook'lardaki yöntem sınıfları |
| Tablo 3 | Her yöntemin mesaj formatının 0.4 bpp'ye uyarlanması ve eğitim rejimi | Ortak bileşenler hücresi ve yöntem sınıfları; eğitim: `Finetuning_training_guncel.ipynb` |
| Tablo 4 | Phase 1 (fine-tuning olmadan) PSNR, SSIM, BER, Recall | `Experiment_1_guncel.ipynb`; `DCTSteganography(phase=1)`, `DIFFSTEGA_PHASE = 1` ve pretrained ağırlıklarla; notebook yalnızca BOWS2'yi okur, BOSSBase ve Android için dataloader değiştirilerek tekrar çalıştırılır |
| Tablo 5 | Phase 2 yöntem ortalamaları (4 veri seti) | `Kaggle_PhaseB_guncel.ipynb` → `alldataset_srnet_b3_metrics.csv`, veri setleri üzerinden ortalama |
| Tablo 6 | Phase 2 veri seti başına PSNR, SSIM, BER, Recall | `Kaggle_PhaseB_guncel.ipynb` → `alldataset_srnet_b3_metrics.csv` |
| Tablo 7 | Phase 2 kaynak başına geleneksel / öğrenmeli grup ortalamaları | `alldataset_srnet_b3_metrics.csv` gruplanarak |
| Tablo 8 | SRNet Val AUC (900/100), 4 veri seti | `SRNET_train_guncel.ipynb`; her veri seti için `dataset_path` / `dataset_name` değiştirilerek, son epoktaki Val AUC |
| Tablo 9 | BOSSBase ablasyonu: 3 seed (42, 123, 2026), float32 / uint8 | `Kaggle_PhaseB_guncel.ipynb`; `quantize_mode`, `compute_steganalysis_metrics`, `bootstrap_ci_95` |
| Tablo 10 | Eğitim bütçesi ölçekleme (5–100 epok, S-UNIWARD 200) | `SRNET_train_guncel.ipynb`; `SRNET_EPOCHS` değiştirilerek, S-UNIWARD bölümü |
| Tablo 11 | En kötü PSNR / BER ve 16 noktalı eşik geçerliliği | `alldataset_srnet_b3_metrics.csv` üzerinden |
| Tablo 12 | Geçerli 5 yöntem için Final Score S | Tablo 11 sonuçları üzerinden |

Notlar:

- **HiDDeN:** Tablo 4'te yer alıyor, ama bu notebook'lardan çıkarıldığı için Tablo 4'ün HiDDeN satırı yeniden üretilemez.
- **Tablo 9 ve 10:** Çok seed'li ve çok epoklu Phase B eğitim döngüsü bu notebook'larda yok. `Kaggle_PhaseB_guncel.ipynb` önceki Phase B sonuçlarını (`phaseB_master_results.csv`) yalnızca okur.
- **Tablo 7, 11 ve 12:** CSV'den hesaplanır; bu hesapları yapan ayrı bir kod hücresi yoktur.

### Çalıştırma sırası

1. `Finetuning_training_guncel.ipynb` → `StegoBenchmark/weights/*_trained_image_mode*.pth`
2. `SRNET_train_guncel.ipynb` → `StegoBenchmark/weights/<VeriSeti>/srnet_trained_*_04bpp.pth`
3. `Experiment_1_guncel.ipynb` ve `Kaggle_PhaseB_guncel.ipynb` → `StegoBenchmark/results/*.csv`

Öğrenmeli yöntemlerin ağırlıkları yoksa modeller rastgele ağırlıkla başlar ve uyarı verir. Bu durumda BER ≈ 0.5 olur.

### Çıktı dosyaları

| Notebook | Dosya | İçerik |
|---|---|---|
| Fine-tune | `weights/<yöntem>_trained_image_mode.pth` | Encoder/decoder ağırlıkları (Baluja: `prep/hiding/reveal`, HC Stego: `inn_state_dict`) |
| SRNet | `weights/<VeriSeti>/srnet_trained_<yöntem>_04bpp.pth` | SRNet ağırlıkları (`model.` öneki olmadan); doğrulama AUC'si epok başına ekrana yazılır |
| Experiment | `results/<yöntem>_0p4bpp_per_image_metrics.csv` | Görüntü başına PSNR, SSIM, BER, CPU %, GPU MB |
| Experiment | `results/<yöntem>_0p4bpp_detection_scores.csv` | Cover/stego için SRNet skoru ve tahmini |
| Kaggle | `phaseB_results/alldataset_srnet_b3_metrics.csv` | Veri seti × yöntem için PSNR, SSIM, BER, Val AUC ve %95 GA, Recall, FPR, P_E, TPR@%5FPR |

## Kurulum

### Colab

1. GPU çalışma zamanı seçin.
2. Aşağıdaki klasör yapısını Colab'e kopyalayın ya da Drive'ı bağlayıp yolları gösterin.
3. Bağımlılıkları kurun:

```bash
pip install -r requirements.txt
```

4. Kullandığınız SRNet PyTorch uygulamasını `StegoBenchmark/data/SRNet_PyTorch` altına koyun. İçinde `model/model.py` (`Srnet` sınıfı) bulunmalıdır.

### Kaggle

1. **Settings → Accelerator: GPU T4**. Drive linkleri kullanılacaksa **Internet: On** yapın.
2. Veri setlerini ve ağırlıkları Input olarak ekleyin (aşağıdaki Kaggle yapısı).
3. 2. hücredeki `KAGGLE_INPUTS` veya `LINKS` sözlüğünü doldurun. İkisi de boşsa dosyalar `/kaggle/input` içinde otomatik aranır.

### Yerel

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Notebook'lardaki `/content/...` yollarını kendi dizinlerinize göre değiştirin. `!cp`, `!unzip`, `!tar` hücreleri Linux kabuk komutlarıdır.

## Klasör yapısı

### Ham veri (`/content/datasets`)

```
/content/datasets
├── boss.zip                          BOSSBase 1.01 (10.000 .pgm)
├── BOWS2.zip                         BOWS2 (.pgm)
├── iPhoneX1.zip, iPhoneX2.zip        iOS (iPhoneX-1/originals, iPhoneX-2/originals)
├── iPhone6-*.zip, iPhone7-*.zip,     yalnızca SRNET_train
│   iPhone8-*.zip
├── Pixel11.zip ... Pixel24.zip       Android, yalnızca SRNET_train
├── android_photos_part1.zip          Android fotoğrafları (1. parça)
├── android_photos_part2.zip          Android fotoğrafları (2. parça)
└── S-UNIWARD_linux_make_v10.tar.gz   S-UNIWARD çalıştırılabilir paketi
```

### Proje (`/content/StegoBenchmark`)

```
/content/StegoBenchmark
├── data
│   └── SRNet_PyTorch
│       └── model
│           └── model.py
├── weights
│   ├── baluja_trained_image_mode.pth
│   ├── stegnet_trained_image_mode.pth
│   ├── isgan_trained_image_mode_fixed.pth
│   ├── steganogan_trained_image_mode.pth
│   ├── sgan_trained_image_mode.pth
│   ├── gsen_trained_image_mode.pth
│   ├── diffstega_pretrained.pth          DiffStega Phase 1
│   ├── diffsteg_trained_image_mode.pth   DiffStega Phase 2
│   ├── cross_trained_image_mode.pth
│   ├── stablesig_trained_image_mode.pth
│   ├── rnnstego_trained_image_mode.pth
│   ├── hcstego_trained_image_mode.pth
│   ├── Bows2
│   │   └── srnet_trained_<yöntem>_04bpp.pth
│   ├── BossBase
│   │   └── srnet_trained_<yöntem>_04bpp.pth
│   ├── Android
│   │   └── ...
│   ├── ios
│   │   └── ...
│   └── SuniwardDCT
│       └── S_UNIWARD
│           └── srnet_trained_S_UNIWARD_04bpnzAC.pth
└── results
    └── <yöntem>_0p4bpp_*.csv
```

SRNet dosya adlarındaki `<yöntem>` değerleri: `DWT`, `DCt`, `curvelet`, `NCST`, `baluja`, `stegnet`, `ISGAN`, `steganogan`, `sgan`, `gsen`, `diffsteg`, `cross`, `StableSignature`, `RNNStego`, `Hcstego`.

### Notebook'ların çalışırken oluşturduğu klasörler

```
/content
├── local_data
│   ├── BOSSbase_1.01            boss.zip açılır
│   └── BOWS2                    BOWS2.zip açılır
├── foto                         Android fotoğrafları açılır
├── ios
│   └── dataset                  iPhone originals birleştirilir
├── first_1000_images3           test: BOWS2 sıralı [1900:]                     (Experiment)
├── first_1000_images1           eğitim: BOSS [1000:1900] + BOWS2 [1000:1900]
│                                + iOS + Android                               (Experiment)
├── first_1000_images            eğitim: aynı seçim                             (Fine-tune)
├── first1_1000_images           SRNet: veri setinin ilk 1000 görüntüsü → 900/100 (SRNET_train)
└── uniw
    └── S-UNIWARD_linux_make_v10
        └── bossbase_1000
            ├── cover            BOSSBase ilk 1000 görüntü
            └── stego            S-UNIWARD 0.4 bpp çıktıları
```

### Kaggle (`/kaggle/input`)

```
/kaggle/input
├── stegobenchmark-srnet-weights
│   ├── data
│   │   └── SRNet_PyTorch
│   └── weights                  /content/StegoBenchmark/weights ile aynı yapı
│                                (iOS için <yöntem>_ios_scratch.pth)
└── stegobenchmark-eval-datasets
    ├── boss
    │   └── BOSSbase_1.01        *.pgm, değerlendirme: sıralı [1900:]
    ├── BOWS2                    *.pgm, değerlendirme: sıralı [1900:]
    ├── android_photos_part1     alt klasörlerde .jpg/.png, değerlendirme: [71:371]
    ├── android_photos_part2
    ├── iPhoneX1
    │   └── iPhoneX-1
    │       └── originals        değerlendirme: [48:248]
    └── iPhoneX2
        └── iPhoneX-2
            └── originals
```

Kaggle çıktıları `/kaggle/working/phaseB_results` altına yazılır. Geçici veriler `/tmp/stego_data` altında tutulur.

## Notlar

- Payload uzunluğu `round(512 × 512 × 0.4) = 104.858` bittir. SHAKE128 dolgu bitleri BER hesabına katılmaz.
- SRNet ağırlıkları `model.` önekli ya da öneksiz olabilir; yükleyici ikisini de tanır ve `strict=True` ile yükler.
- iOS `.heic` dosyalarını okumak için `pillow-heif` gerekir; `requirements.txt` içinde yoktur.
