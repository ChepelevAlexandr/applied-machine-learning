# ДЗ №3. Квантование векторов

## Данные

Используются три датасета по 3600 векторов размерности 100.

- Случайные векторы.
- Эмбеддинги текстов 20 Newsgroups, полученные с помощью all-MiniLM-L6-v2.
- Синтетические векторы из 20 кластеров с добавлением шума.

## Методы

- Product Quantization (PQ)
- Additive Quantization (AQ)
- Tree Quantization (TQ)

## Запуск

1. Открыть applied_machine_learning_hw3.ipynb в Google Colab.
2. Выбрать GPU в настройках среды выполнения.
3. Выполнить все ячейки последовательно.

## Результаты

Ошибка восстановления на тестовой выборке.

| Dataset | PQ | AQ | TQ |
|---|---:|---:|---:|
| Random | 0.7616 | 0.8471 | 0.7644 |
| Text | 0.5473 | 0.5212 | 0.5097 |
| Clustered | 0.0774 | 0.0740 | 0.0787 |

Графики, сравнение времени работы и выводы приведены в ноутбуке.

## Материалы

- [Additive Quantization](https://openaccess.thecvf.com/content_cvpr_2014/papers/Babenko_Additive_Quantization_for_2014_CVPR_paper.pdf)
- [Tree Quantization](https://openaccess.thecvf.com/content_cvpr_2015/papers/Babenko_Tree_Quantization_for_2015_CVPR_paper.pdf)
