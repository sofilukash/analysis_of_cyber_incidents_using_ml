<div align="center">
 
# 🛡️ Аналіз кіберінцидентів методами машинного навчання
 
### Збірка лабораторних робіт №1–9
 
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-%D0%B2%D0%BB%D0%B0%D1%81%D0%BD%D1%96%20%D1%80%D0%B5%D0%B0%D0%BB%D1%96%D0%B7%D0%B0%D1%86%D1%96%D1%97-013243?logo=numpy&logoColor=white)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)
 
</div>
---
 
## 📚 Зміст
 
| № | Тема | Тип задачі | Датасет | |
|:-:|---|---|---|:-:|
| [1](#lab1) | 📈 Логістична регресія | класифікація | Malware Executable Detection | [ноутбук](./logistic_regression_malware_lab1.ipynb) |
| [2](#lab2) | 🌳 Дерево рішень і випадковий ліс | класифікація | Network Intrusion · Phishing · Credit Card | [ноутбук](./decision_trees_and_forests_of_decision_trees_lab2.ipynb) |
| [3](#lab3) | 🛰️ Метод опорних векторів (SVM) | класифікація | Network IoT Dataset | [ноутбук](./svm_iot_network_attacks_lab3.ipynb) |
| [4](#lab4) | ✉️ Наївний Байєс | спам-фільтр | SMS Spam Collection | [ноутбук](./naive_bayes_sms_spam_lab4.ipynb) |
| [5](#lab5) | 🕸️ k найближчих сусідів (kNN) | класифікація | Network Intrusion Detection Logs | [ноутбук](./knn_intrusion_detection_logs_lab5.ipynb) |
| [6](#lab6) | 🧩 k-середніх та ієрархічна кластеризація | кластеризація | Credit Card Fraud 2023 | [ноутбук](./kmeans_hierarchical_card_fraud_lab6.ipynb) |
| [7](#lab7) | 🖼️ LSH (хешування, чутливе до розташування) | пошук схожих, класифікація | AI vs Real Images | [ноутбук](./lsh_ai_vs_real_images_lab7.ipynb) |
| [8](#lab8) | 💳 DBSCAN та A/B-тестування | пошук аномалій, статистика | Credit Card Fraud (ULB) | [ноутбук](./dbscaab_testing_card_fraud_lab8.ipynb) |
| [9](#lab9) | 🧠 Нейронні мережі | багатокласова класифікація | MNIST | [ноутбук](./neural_network_mnist_digits_lab9.ipynb) |
 
> 📌 Усі числа в цьому файлі взято зі збережених виводів ноутбуків. Після повторного запуску вони можуть трохи відрізнятися через випадкові розбиття.
 
---
 
<a id="lab1"></a>
## 📈 Лабораторна робота №1 · Логістична регресія
 
- 🎯 **Завдання:** за допомогою логістичної регресії виконати бінарну класифікацію програмного забезпечення на **шкідливе** та **безпечне**; підібрати параметр `C` крос-валідацією, оцінити модель (метрики, ROC- і PR-криві, поріг відсікання) та інтерпретувати коефіцієнти через відношення шансів.
- 🗂️ **Датасет:** [Malware Executable Detection](https://www.kaggle.com/datasets/piyushrumao/malware-executable-detection) — 373 виконувані файли Windows, 531 бінарна ознака зі статичного аналізу; 301 шкідливий і 72 безпечні.
- 🏆 **Основний результат:**
  - відібрано 55 ознак, найкраще `C = 0,01` (CV F1 = 0,9956);
  - на тесті (94 файли) усі метрики дорівнюють 1,0, але безпечних там лише 18, тому надійніша повторна крос-валідація: **F1 = 0,9945 ± 0,0064**, **ROC-AUC = 0,9997**;
  - базова модель «усе шкідливе» дає accuracy 0,8085 при F1 0,8941.
- 📓 **Ноутбук:** [`logistic_regression_malware_lab1.ipynb`](./logistic_regression_malware_lab1.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/logistic_regression_malware_lab1.ipynb)
---
 
<a id="lab2"></a>
## 🌳 Лабораторна робота №2 · Дерево рішень і ліс дерев рішень
 
- 🎯 **Завдання:** застосувати дерево рішень і випадковий ліс до трьох датасетів із Kaggle, проаналізувати переваги й недоліки алгоритмів та показати, як якість залежить від особливостей даних.
- 🗂️ **Датасети:**
  - [Network Intrusion Detection](https://www.kaggle.com/datasets/sampadab17/network-intrusion-detection) — 25 192 мережеві з'єднання, класи збалансовані;
  - [Phishing Website Detector](https://www.kaggle.com/datasets/eswarchandt/phishing-website-detector) — 5 849 рядків після видалення 5 205 дублікатів, усі ознаки дискретні;
  - [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) — 60 000 транзакцій, з них 473 шахрайські (0,79 %).
- 🏆 **Основний результат** (середнє за 5 розбиттями 70/30):
  | Датасет | Повне дерево | Обрізане дерево | Ліс |
  |---|:-:|:-:|:-:|
  | Network Intrusion, F1 | 0,996 | — | 0,997 |
  | Phishing, F1 | 0,918 | 0,927 | **0,943** |
  | Credit Card, F1 | 0,786 | 0,871 | **0,885** |
  | Credit Card, PR-AUC | 0,621 | 0,782 | **0,871** |
  На простих збалансованих даних дерево й ліс майже не відрізняються. Там, де повне дерево перенавчається (Phishing: F1 0,993 на навчанні проти 0,918 на тесті) або є дисбаланс, виграють обрізання та ліс.
- 📓 **Ноутбук:** [`decision_trees_and_forests_of_decision_trees_lab2.ipynb`](./decision_trees_and_forests_of_decision_trees_lab2.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/decision_trees_and_forests_of_decision_trees_lab2.ipynb)
---
 
<a id="lab3"></a>
## 🛰️ Лабораторна робота №3 · Метод опорних векторів (SVM)
 
- 🎯 **Завдання:** реалізувати SVM для виявлення мережевих атак на IoT-пристрої, оцінити точність і дослідити, від чого вона залежить: масштабування, ядро, `C`, `gamma`, розмір вибірки, набір ознак, баланс класів.
- 🗂️ **Датасет:** [Network IoT Dataset](https://www.kaggle.com/datasets/amineipad/ioittt) — 211 043 записи, 44 ознаки; після видалення 20 569 дублікатів лишилось 190 474 записи й 34 ознаки. Атак 77,9 %.
- 🏆 **Основний результат:**
  - базова SVM (rbf, 10 тис. записів): accuracy **0,986**;
  - **без масштабування accuracy падає до 0,779**, тобто до рівня моделі «завжди атака»;
  - найкращі параметри `C = 1000`, `gamma = 0,01` (CV 0,992);
  - фінальна модель: accuracy **0,9937**, ROC-AUC **0,998**; на 38 095 тестових записах 81 пропущена атака та 158 хибних тривог.
- 📓 **Ноутбук:** [`svm_iot_network_attacks_lab3.ipynb`](./svm_iot_network_attacks_lab3.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/svm_iot_network_attacks_lab3.ipynb)
---
 
<a id="lab4"></a>
## ✉️ Лабораторна робота №4 · Наївний байєсівський класифікатор
 
- 🎯 **Завдання:** створити спам-фільтр на основі наївного Байєса та дослідити проблему нульової ймовірності й спосіб її усунення (згладжування Лапласа).
- 🗂️ **Датасет:** [SMS Spam Collection](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) — 5 572 англомовні SMS, після видалення 403 дублікатів 5 169; спаму 12,6 %.
- 🏆 **Основний результат:**
  - власна реалізація збігається зі `sklearn` у **100 %** прогнозів;
  - базовий фільтр (`alpha = 1`): F1 = 0,9449, recall = 0,9160;
  - **без згладжування (`alpha = 0`) F1 падає до 0,7349**, а recall до 0,6031: 84 % тестових повідомлень містять слово, якого немає в класі spam;
  - оптимальне `alpha = 0,1`: **F1 = 0,9462**, ROC-AUC = 0,9875.
- 📓 **Ноутбук:** [`naive_bayes_sms_spam_lab4.ipynb`](./naive_bayes_sms_spam_lab4.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/naive_bayes_sms_spam_lab4.ipynb)
---
 
<a id="lab5"></a>
## 🕸️ Лабораторна робота №5 · Метод k найближчих сусідів (kNN)
 
- 🎯 **Завдання:** реалізувати kNN для виявлення мережевих вторгнень, визначити переваги й недоліки методу та дослідити, як його точність залежить від особливостей датасету.
- 🗂️ **Датасет:** [Network Intrusion Detection Logs](https://www.kaggle.com/datasets/developerghost/intrusion-detection-logs-normal-bot-scan) — 8 846 записів журналів трафіку, з них 846 вторгнень (9,6 %). Дані синтетичні.
- 🏆 **Основний результат:**
  - власна kNN збігається зі `sklearn` у 100 % прогнозів;
  - базова модель (`k = 5`): accuracy 0,9740, але **F1 лише 0,8497**, бо 39 вторгнень зі 169 пропущено;
  - сильніше за все на F1 впливають **набір ознак** (розмах 0,98) і **шумові ознаки** (50 шумових знижують F1 до 0,27); вибір `k`, метрики й баланс класів змінюють його лише на 0,07–0,11;
  - підсумкова модель на відібраних ознаках дає на тесті 1,0 за всіма метриками. Це наслідок синтетичних даних, де клас визначає порт, а не ідеальність методу.
- 📓 **Ноутбук:** [`knn_intrusion_detection_logs_lab5.ipynb`](./knn_intrusion_detection_logs_lab5.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/knn_intrusion_detection_logs_lab5.ipynb)
---
 
<a id="lab6"></a>
## 🧩 Лабораторна робота №6 · Метод k-середніх та ієрархічна кластеризація
 
- 🎯 **Завдання:** реалізувати k-середніх та ієрархічну (агломеративну) кластеризацію на датасеті з розділу *security* і дослідити, як їхня «точність» залежить від параметрів даних. Мітка класу алгоритмам не передається, вона лише для оцінки (ARI).
- 🗂️ **Датасет:** [Credit Card Fraud Detection 2023](https://www.kaggle.com/datasets/nelgiriyewithana/credit-card-fraud-detection-dataset-2023) — 568 630 транзакцій, ознаки `V1`–`V28` та `Amount`, класи порівну.
- 🏆 **Основний результат:**
  - власні реалізації збігаються зі `sklearn` і `scipy`;
  - базові моделі на 5 000 транзакцій: **k-середніх ARI 0,560**, Ward лише 0,105; на 8 вибірках k-середніх стабільні (0,584 ± 0,020), Ward нестабільний (0,571 ± 0,217);
  - **без масштабування ARI ≈ 0**, бо `Amount` один визначає відстані;
  - на всьому наборі k-середніх дають ARI 0,585 приблизно за 5 с; найкращий ієрархічний варіант — average із косинусною відстанню (ARI 0,656);
  - ⚠️ колонка `id` упорядкована за класом: k-середніх лише за `id` дають ARI 0,983, це артефакт файлу, а не знайдене шахрайство.
- 📓 **Ноутбук:** [`kmeans_hierarchical_card_fraud_lab6.ipynb`](./kmeans_hierarchical_card_fraud_lab6.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/kmeans_hierarchical_card_fraud_lab6.ipynb)
---
 
<a id="lab7"></a>
## 🖼️ Лабораторна робота №7 · LSH — хешування, чутливе до розташування
 
- 🎯 **Завдання:** реалізувати LSH для пошуку схожих зображень та їх класифікації (реальне фото чи згенероване ШІ), порівняти з kNN і SVM, дослідити залежність точності та швидкості від параметрів LSH.
- 🗂️ **Датасет:** [AI vs Real Images](https://www.kaggle.com/datasets/rhythmghai/ai-vs-real-images-dataset) — 995 зображень (745 реальних і 250 згенерованих). Ознаки: вектори з 2048 чисел від попередньо навченої ResNet-50.
- 🏆 **Основний результат** (тест, 250 зображень):
  - власний LSH на випадкових гіперплощинах: 64 біти за відстанню Хеммінга дають 0,867, а **з перерахунком 50 кандидатів 0,921**, тобто не гірше за точний kNN (0,912);
  - після підбору параметрів kNN має 0,920, LSH 0,912–0,913; SVM (0,952) і логістична регресія (0,960) точніші приблизно на 4 пункти;
  - на базі зі 100 000 векторів LSH швидший у **×8** (Хеммінг) та **×16** (бакети);
  - для пошуку майже дублікатів (штучних копій) бакети знаходять 99,7 % справжніх пар, порівнюючи лише 1,1 % усіх пар;
  - ⚠️ лише метадані файлу (формат і розмір) дають точність 1,000: реальні фото були JPEG, згенеровані — PNG. Тому класифікатор частково розділяє два джерела, а не «розпізнає ШІ».
- 📓 **Ноутбук:** [`lsh_ai_vs_real_images_lab7.ipynb`](./lsh_ai_vs_real_images_lab7.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/lsh_ai_vs_real_images_lab7.ipynb)
---
 
<a id="lab8"></a>
## 💳 Лабораторна робота №8 · DBSCAN та A/B-тестування
 
- 🎯 **Завдання:** реалізувати DBSCAN і використати його як детектор аномалій для виявлення шахрайських транзакцій; дослідити залежність результату від параметрів і даних; провести A/B-тестування моделей класифікації зі статистичною перевіркою різниці.
- 🗂️ **Датасет:** [Credit Card Fraud (ULB)](https://www.kaggle.com/datasets/joebeachcapital/credit-card-fraud) — 284 807 транзакцій, з них 492 шахрайські (0,17 %); після видалення дублікатів 283 726 і 473. Для DBSCAN використано вибірку з 10 473 точок (4,5 % шахрайських).
- 🏆 **Основний результат:**
  - власна реалізація збігається зі `sklearn` (ARI = 1) і працює за 0,02 с проти 34 с методичної на 800 точках;
  - найкращий `ε = 5`: **recall 0,84, precision 0,50**, збагачення шахрайськими у шумі приблизно в 11 разів; за оцінкою шумовості ROC-AUC DBSCAN 0,947 проти 0,941 в Isolation Forest;
  - найсильніше впливає **метрика відстані**: косинусна дає ROC-AUC 0,135, тобто інвертоване ранжування;
  - A/B: за PR-AUC випадковий ліс (0,818) кращий за логістичну регресію (0,700), bootstrap-інтервал різниці [0,06; 0,21] не містить нуля, а 5×2cv дає p = 0,056, на межі;
  - при ≈ 76 шахрайських у групі потужність z-тесту лише 0,12, для 0,8 треба ≈ 775: перевагу лісу слід вважати **ймовірною, а не доведеною**.
- 📓 **Ноутбук:** [`dbscaab_testing_card_fraud_lab8.ipynb`](./dbscaab_testing_card_fraud_lab8.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/dbscaab_testing_card_fraud_lab8.ipynb)
---
 
<a id="lab9"></a>
## 🧠 Лабораторна робота №9 · Нейронні мережі
 
- 🎯 **Завдання:** створити нейронну мережу, яка розпізнає рукописні цифри MNIST: реалізувати багатошаровий перцептрон і зворотне поширення помилки, оцінити accuracy, recall та F1, провести перехресну перевірку і дослідити вплив архітектури, функцій активації, оптимізатора та регуляризації.
- 🗂️ **Датасет:** [MNIST](https://yann.lecun.com/exdb/mnist/) — 70 000 зображень цифр 28×28 пікселів: 50 000 навчальних, 10 000 валідаційних і 10 000 тестових.
- 🏆 **Основний результат:**
  - мережу написано на NumPy; градієнти збігаються з числовими (відносна різниця до 2,5·10⁻⁷), а точність співпадає зі `sklearn` (0,9759 проти 0,9758 на валідації);
  - базова мережа 784–128–10: accuracy **0,9778**, F1 0,9777, 222 помилки з 10 000;
  - після підбору параметрів **0,9802** (середнє за 3 seed 0,9811 ± 0,0008), ансамбль 0,9835; приріст над базовою +0,24 п. п. статистично не значущий (p = 0,060);
  - стійкість до змагальних прикладів: після атаки FGSM (ε = 0,1) accuracy падає з 0,9802 до 0,2615;
  - SVM на PCA-50 (0,9851) трохи точніший за нашу мережу.
- 📓 **Ноутбук:** [`neural_network_mnist_digits_lab9.ipynb`](./neural_network_mnist_digits_lab9.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofilukash/analysis_of_cyber_incidents_using_ml/blob/main/neural_network_mnist_digits_lab9.ipynb)
---

 
## 🚀 Як запустити
 
1. **Colab.** Натисніть значок *Open In Colab* біля потрібної лабораторної.
2. **Локально.** Потрібен Python 3 і Jupyter:
```bash
pip install numpy pandas scipy scikit-learn matplotlib kagglehub jupyter
# додатково для лабораторної №7:
pip install pillow scikit-image onnx onnxruntime
jupyter notebook
```
3. **Дані.** Ноутбуки Лаб. 1–8 самі завантажують датасети з Kaggle через `kagglehub`; якщо доступу немає, пропонується вручну завантажити файл. MNIST (Лаб. 9) береться з GitHub із запасним варіантом через OpenML. Модель ResNet-50 для Лаб. 7 завантажується у форматі ONNX автоматично.
---
 
<div align="center">
 
</div>
 
