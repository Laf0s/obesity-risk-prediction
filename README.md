# Multi-Class Prediction of Obesity Risk

Навчальний проєкт з аналізу даних та машинного навчання на основі змагання Kaggle **[Playground Series - Season 4, Episode 2: Multi-Class Prediction of Obesity Risk](https://www.kaggle.com/competitions/playground-series-s4e2)**.

- **Виконав:** Яцишин Андрій, студент групи ІПЗ-33
- **Мета проєкту:** Побудувати модель багатокласової класифікації для прогнозування рівня ризику ожиріння (`NObeyesdad`) на основі антропометричних даних, харчових звичок та способу життя.
- **Метрика оцінки (Kaggle):** `Accuracy` (точність багатокласової класифікації).

---

## Опис датасету

Дані згенеровані моделлю глибокого навчання на основі оригінального датасету *Obesity or CVD risk (Classify/Regressor/Cluster)* (UCI / Kaggle).

- `data/train.csv` — навчальна вибірка (**20 758** записів, **18** колонок: `id`, 16 ознак та цільова змінна `NObeyesdad`).
- `data/test.csv` — тестова вибірка (**13 840** записів, **17** колонок без цільової змінної).

### Основні ознаки

| Ознака | Опис |
| :--- | :--- |
| `Gender` | Стать (`Male`, `Female`) |
| `Age` | Вік (роки) |
| `Height` | Зріст (метри) |
| `Weight` | Вага (кг) |
| `family_history_with_overweight` | Наявність зайвої ваги у членів родини (`yes` / `no`) |
| `FAVC` | Часте вживання висококалорійної їжі (`yes` / `no`) |
| `FCVC` | Частота споживання овочів у раціоні (шкала 1–3) |
| `NCP` | Кількість основних прийомів їжі на день (шкала 1–4) |
| `CAEC` | Перекуси між основними прийомами їжі (`no`, `Sometimes`, `Frequently`, `Always`) |
| `SMOKE` | Куріння (`yes` / `no`) |
| `CH2O` | Щоденне споживання води (шкала 1–3) |
| `SCC` | Моніторинг спожитих калорій (`yes` / `no`) |
| `FAF` | Частота фізичної активності (шкала 0–3) |
| `TUE` | Час використання гаджетів щодня (шкала 0–2) |
| `CALC` | Частота вживання алкоголю (`no`, `Sometimes`, `Frequently`, `Always`) |
| `MTRANS` | Основний вид транспорту (`Automobile`, `Motorbike`, `Bike`, `Public_Transportation`, `Walking`) |

### Цільова змінна (`NObeyesdad`) — 7 класів

1. `Insufficient_Weight`
2. `Normal_Weight`
3. `Overweight_Level_I`
4. `Overweight_Level_II`
5. `Obesity_Type_I`
6. `Obesity_Type_II`
7. `Obesity_Type_III`

---

## Структура проєкту

```text
obesity-risk-prediction/
├── data/                       # Навчальний (train.csv) та тестовий (test.csv) датасети з Kaggle
├── notebooks/
│   └── main_analysis.ipynb     # Основний ноутбук (Cleaning, EDA, Modeling, Submission, Storytelling)
├── src/                        # Допоміжні Python-скрипти (за потреби)
├── images/                     # Збережені графіки у високій якості (300 dpi) для презентації
├── submission.csv              # Файл прогнозів для перевірки на Kaggle (Late Submission)
├── .gitignore                  # Ігнорування .venv, кешу, налаштувань IDE
├── requirements.txt            # Список необхідних Python-бібліотек
└── README.md                   # Опис проєкту, результати та інструкція запуску
```

---

## Результати моделювання

Порівняння 4 моделей на стратифікованому розбитті (80/20) та 5-fold Stratified Cross-Validation:

| Модель | 5-Fold CV Accuracy | CV Std | Val Accuracy | Val Macro F1 |
| :--- | :---: | :---: | :---: | :---: |
| **`HistGradientBoosting`** | **0.8985** | 0.0043 | **0.9027** | **0.8914** |
| `RandomForest` | 0.8968 | 0.0029 | 0.8955 | 0.8835 |
| `DecisionTree` (`max_depth=10`) | 0.8767 | 0.0042 | 0.8796 | 0.8667 |
| `LogisticRegression` (`StandardScaler`) | 0.8611 | 0.0047 | 0.8589 | 0.8423 |

### Ключові висновки

- Найкраща модель (`HistGradientBoostingClassifier`) досягає **90.27%** точності на валідації, при цьому групи найвищого ризику (`Obesity_Type_II` та `Obesity_Type_III`) розпізнаються з recall **97.1%–99.8%**.
- Основні драйвери прогнозу за Permutation Importance: `Weight`, `BMI`, `Gender`, `FCVC`, `Age`, а також фактори способу життя (`CALC`, `FAF`, `FAVC`, `CH2O`).
- Усі 7 презентаційних графіків збережено у папці `images/` (включно з Confusion Matrix, Permutation Importance та локальним «What-If» кейсом пацієнта), а фінальний прогноз для тестової вибірки — у `submission.csv`.

---

## Швидкий старт

1. Клонуйте репозиторій та перейдіть у папку проєкту:
   ```bash
   git clone git@github.com:Laf0s/obesity-risk-prediction.git
   cd obesity-risk-prediction
   ```
2. Створіть та активуйте віртуальне середовище:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
3. Встановіть залежності:
   ```bash
   pip install -r requirements.txt
   ```
4. Запустіть Jupyter Notebook та відкрийте `notebooks/main_analysis.ipynb`:
   ```bash
   jupyter notebook
   ```
