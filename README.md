# Mission:Hire — семантичний підбір вакансій і RAG-помічник для ветеранів

Код і дані до бакалаврської кваліфікаційної роботи «Проєктування та реалізація платформи працевлаштування ветеранів з використанням штучного інтелекту на основі RAG та семантичного пошуку» (Олеся Янків, ШІ-43, НУ «Львівська політехніка», 2026).

## Склад репозиторію

| Шлях | Що це | Розділ БКР |
|---|---|---|
| `notebooks/Data_Generator_MH.ipynb` | Генерація синтетичних анкет (10 000), вакансій (1 500) та еталона релевантності | п. 2.4 |
| `notebooks/llm_text.py` | Модуль LLM-переписування вільних текстів (створюється генератором) | п. 2.4.5 |
| `notebooks/Data_Preprocessing_MH.ipynb` | Знеособлення, очищення, поділ dev/test, фільтр F, фрагменти анкет | п. 2.5 |
| `notebooks/Semantic_Search_MH.ipynb` | Експеримент 1: «Ветеран+», BM25, dense, гібрид | п. 3.1–3.5 |
| `notebooks/RAG_Experiment_MH.ipynb` | Експеримент 2: RAG-помічник (конфігурації A, B, C) | п. 3.6 |
| `notebooks/PGVector_Latency_MH.ipynb` | Експеримент 3: затримка pgvector (HNSW, IVFFlat) | п. 3.7 |
| `data/mission_hire_synthetic.zip` | Згенерований набір даних | п. 2.4.1 |
| `data/processed.zip` | Опрацьовані дані (splits, filter_F, qrels, kb_chunks) | п. 2.5 |
| `data/llm_cache.sqlite` | Кеш відповідей LLM для відтворення без API-ключа | п. 2.8.4 |
| `results/exp1_results.zip`, `results/exp2_results.zip` | Результати Експериментів 1 і 2 | розд. 3 |
| `mission_hire_mvp/` | MVP на Streamlit | розд. 4 |

## Дані

Через обмеження GitHub на розмір файлів повний набір даних (`data.zip`, 49 МБ) винесено в розділ **Releases**: [Releases → v1.0](../../releases/tag/v1.0).
Щоб відтворити експерименти, завантаж `data.zip`, розпакуй його в папку `data/` у корені репозиторію і запусти ноутбуки з папки `notebooks/` по черзі.

## Відтворення

Ноутбуки розраховані на Google Colab (GPU T4). Запускайте в порядку: Data_Generator → Data_Preprocessing → Semantic_Search → RAG_Experiment_fixed → PGVector_Latency. Усі випадкові процедури використовують seed = 42.

Для LLM-переписування і RAG-експерименту потрібен ключ Gemini API, доданий у Colab Secrets під назвою `GEMINIAPI`. Без ключа RAG-експеримент повторюється з кешу `data/llm_cache.sqlite`.

## Запуск MVP

```
cd mission_hire_mvp
pip install -r requirements.txt
streamlit run app.py
```

Застосунок відкриється на http://localhost:8501. Для RAG-консультанта введіть ключ Gemini API на бічній панелі.

## Обмеження

Дані синтетичні, еталон релевантності автоматичний; експертна розмітка підготовлена, але ще не проведена. Результати порівнюють системи між собою й не переносяться на реальний ринок праці без перевірки на реальних анкетах.
