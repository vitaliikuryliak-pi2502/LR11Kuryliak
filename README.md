# Аналіз код-рев'ю (LR11Kuryliak)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vitaliikuryliak-pi2502/LR11Kuryliak/blob/main/notebooks/lab_analysis.ipynb)

## Опис проєкту

Навчальний проєкт до лабораторної роботи «Gemini Notebook, Google Colab і GitHub: AI та хмарне програмування» (варіант 13). Аналіз набору даних про код-рев'ю засобами Python (pandas, matplotlib): навантаження рецензентів і частка відхилених змін.

## Структура репозиторію

- `notebooks/` — notebook з аналізом (`lab_analysis.ipynb`)
- `data/` — навчальний набір даних `code_review.csv`
- `docs/` — діаграми та документи (`chart.png`)

## Як запустити

1. Натисніть кнопку **Open in Colab** угорі.
2. Виконайте **Runtime -> Run all**.

## Дані

Набір вигаданий (синтетичний), 36 записів, без персональних даних. Поля: `reviewer`, `comments_count`, `duration_min`, `outcome`, `language`.

## Результати

![Діаграма](docs/chart.png)

- Найбільше навантаження в reviewer_2: у середньому 36,5 хв на рев'ю.
- Відхилено 5 із 36 змін (близько 13,9 %).

## Автор

Куриляк Віталій, група ПІ-25-02, ФКЕП

https://colab.research.google.com/github/vitaliikuryliak-pi2502/LR11Kuryliak/blob/main/notebooks/lab_analysis.ipynb
