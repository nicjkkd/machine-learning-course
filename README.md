# Машинне навчання

Лабораторні роботи з курсу «Машинне навчання». Кожна робота є Jupyter Notebook із кодом, графіками, поясненнями та збереженими результатами.

## Лабораторні роботи

| № | Тема | Датасет |
|---|---|---|
| [1](lab1/lab1.ipynb) | Лінійна регресія, оптимізація та статистичний аналіз | House Prices |
| [2](lab2/lab2.ipynb) | Логістична регресія та федеративне навчання (FedAvg) | Dry Bean |
| [3](lab3/lab3.ipynb) | TF-IDF-зважені ембеддинги FastText для детекції текстів, згенерованих LLM | AI vs Human Text Classification Dataset 2026 |
| [4](lab4/lab4.ipynb) | Дерева рішень та ансамблі за наявності пропущених значень | Annealing |
| [5-6](lab5/lab5.ipynb) | Нейронна мережа з нуля на NumPy і регуляризація | FashionMNIST |

## Структура

У папці кожної роботи є ноутбук, `requirements.txt` із версіями бібліотек і папка `data/` з датасетом. У `lab5/` також лежить файл `mlp_baseline.npz` зі збереженими вагами мережі.

## Запуск

Ноутбуки перевірено з Python 3.12. Команди для macOS і Linux:

```bash
git clone https://github.com/nicjkkd/machine-learning-course.git
cd machine-learning-course

python3.12 -m venv .venv
source .venv/bin/activate
pip install -r lab1/requirements.txt -r lab2/requirements.txt -r lab3/requirements.txt -r lab4/requirements.txt -r lab5/requirements.txt

jupyter lab
```

У Windows замість `python3.12` можна використати `py -3.12`, а середовище активувати командою `.venv\Scripts\activate`.

Ноутбуки читають дані з папки `data/` поруч із собою, тому структуру папок змінювати не треба. Щоб XGBoost у роботі 4 працював на macOS, може знадобитися `brew install libomp`.

Роботи 1–3 виконуються приблизно до хвилини кожна, робота 5-6 близько 5 хвилин, а робота 4 приблизно 10–15 хвилин. Час залежить від комп'ютера.
