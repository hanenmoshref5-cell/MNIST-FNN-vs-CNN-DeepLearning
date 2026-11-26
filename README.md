# MNIST — FNN vs CNN (Deep Learning Project) 🔢

مشروع تعلم عميق (Deep Learning) لتصنيف الأرقام المكتوبة بخط اليد (Handwritten Digit Classification) باستخدام بيانات **MNIST**، مع بناء ومقارنة عدة معماريات شبكات عصبية بالتدريج وصولًا لأفضل نموذج.

## نظرة عامة

- **Dataset**: [MNIST Handwritten Digits](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/mnist) — 70,000 صورة رمادية بحجم 28×28 بكسل لأرقام من 0 إلى 9.
- **تقسيم البيانات**: 70% تدريب (49,000 صورة) / 15% تحقق (10,500) / 15% اختبار (10,500).
- **النتيجة النهائية**: نموذج **Final Improved CNN** حقق أفضل أداء بدقة **99.181%** على بيانات الاختبار وأقل خطأ (Test Loss = 0.0285).

## خطوات العمل (Pipeline)

1. **تحميل ومعالجة البيانات**: تطبيع قيم البكسل إلى [0,1] وإضافة بعد القناة (channel) للصور.
2. **استكشاف البيانات**: عرض عينات، وفحص توازن الفئات (Class Balance).
3. **بناء خطوط إدخال (tf.data pipelines)**: Shuffling, Batching, Prefetching لتسريع التدريب.
4. **بناء ومقارنة عدة نماذج بالتدريج**:
   - **Part A** — شبكة عصبية بسيطة (FNN) كخط أساس (Baseline).
   - **Part B** — شبكة التفافية أساسية (Basic CNN).
   - **Part C** — CNN مع Dropout لتقليل الـ Overfitting.
   - **Part D** — CNN مع Batch Normalization (مع وبدون Dropout).
   - **Part E/F/G** — CNN مع Global Average Pooling (بتركيبات مختلفة مع/بدون BatchNorm و Dropout).
   - **Part F (Final)** — **Final Improved CNN**: يجمع بين Data Augmentation (تدوير، إزاحة، تكبير) و Batch Normalization و Dropout و Callbacks (Early Stopping) لأفضل أداء.
5. **تقييم كل نموذج**: Confusion Matrix, Classification Report, Test Accuracy/Loss، مع رسم بياني لمقارنة دقة كل النماذج مع بعضها.
6. **اختبار المتانة (Robustness Test)**: تجربة النموذج على صور مُزاحة (Shifted Images) لقياس ثباته.
7. **اختبار خارجي (External Testing)**: توليد أرقام مكتوبة بخط اليد صناعيًا (باستخدام مكتبة Pillow) غير موجودة أصلًا بالداتا سيت، لاختبار قدرة النموذج النهائي على التعميم على بيانات غير مرئية.

## التقنيات والمكتبات المستخدمة

- Python, Jupyter Notebook
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib, Seaborn
- Pillow (لتوليد عينات الاختبار الخارجية)
- Scikit-learn (للتقييم: Confusion Matrix, Classification Report)

## محتويات المشروع

| الملف | الوصف |
|---|---|
| `nn_project_by_HanenMushref.ipynb` | النوتبوك الرئيسي: كل خطوات المشروع من تحميل البيانات حتى النموذج النهائي |
| `Final_Improved_CNN.keras` | النموذج النهائي المدرّب والمحفوظ |
| `Dataset_Info.txt` | وصف بيانات MNIST المستخدمة |
| `External_Test_Samples_Info.txt` | شرح طريقة توليد عينات الاختبار الخارجية |
| `References.txt` | المراجع المستخدمة بالمشروع |

## طريقة التشغيل

1. تثبيت المتطلبات: `TensorFlow`, `NumPy`, `Matplotlib`, `Pandas`, `Pillow`.
2. فتح النوتبوك الرئيسي وتشغيل كل الخلايا بالترتيب من الأعلى للأسفل.
3. النوتبوك بيدرّب كل النماذج، يقيّمها، ويعرض النتائج والمقارنات.
