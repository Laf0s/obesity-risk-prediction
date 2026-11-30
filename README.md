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
│   └── main_analysis.ipynb     # Основний ноутбук (Cleaning, EDA, Modeling, Storytelling)
├── src/                        # Допоміжні Python-скрипти (за потреби)
├── images/                     # Збережені графіки у високій якості для презентації
├── .gitignore                  # Ігнорування .venv, кешу, налаштувань IDE
├── requirements.txt            # Список необхідних Python-бібліотек
└── README.md                   # Опис проєкту та інструкція запуску
```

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
