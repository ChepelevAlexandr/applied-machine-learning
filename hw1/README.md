# ДЗ №1. Классификация изображений

## Датасет

Oxford-IIIT Pet: 7349 изображений, 37 пород кошек и собак.

## Модели

- EfficientNet-B0
- ConvNeXt-Tiny

## Запуск

1. Открыть `applied_machine_learning_hw1.ipynb` в Google Colab.
2. Выбрать GPU в настройках среды выполнения.
3. Выполнить все ячейки последовательно.

Датасет загружается автоматически. Версии библиотек указаны в `requirements.txt`.

## Результаты

Лучшая модель по валидации — ConvNeXt-Tiny с псевдоразметкой.

- Test Accuracy: 93.08%
- Test Macro-F1: 93.01%

[Ноутбук с экспериментами](./applied_machine_learning_hw1.ipynb)
