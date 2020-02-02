# Zero-shot learning
"Как распознать панду, которую никогда не видел"

Нейронная сеть классифицирует фотографии если обучалась на тех же классах фотографий.

Пример: если обучить нейронную сеть на фотографиях зебр, медведей, тигров, то она распознает этих животных после обучения. Но если ей попадется фотография слона, то она не поймет что это.

Цель: обучить нейронную сеть видеть даже те классы, у которых выборка изображений отсутствует.

Пример: обучаем нейронную сеть на фотографиях змей, львов, орлов, она распознает этих животных, лам, верблюдов и скорпионов.

Особенность в том, что обучаем её, базируясь на описании известных классов. С помощью классов, извлеченных из описаний, классифицируем индивидуальности классов изображений.


## zero-shot с расстояния пары шагов

[Rethinking Zero-Shot Learning: A Conditional Visual Classification Perspective](https://arxiv.org/abs/1909.05995)

[Applications of Zero-Shot Learning](https://towardsdatascience.com/applications-of-zero-shot-learning-f65bb232963f)

## Инструкция по применению
- Чтобы выполнить тестовый запуск, выполните сценарий оболочки `run_example.sh`. Он запустит скрипт на тестовых данных, представленных в папке `example /`.

## Ознакомительные статьи
Проект базируется на этих статьях.
- https://arxiv.org/abs/1712.00981
- https://arxiv.org/abs/1812.01784
## Используемые репозитории
Проект состоит из комбинаций репозиториев:
- https://github.com/edgarschnfld/CADA-VAE-PyTorch
- https://github.com/chichilicious/Generalized-Zero-Shot-Learning-via-Aligned-Variational-Autoencoders
- https://github.com/Abhipanda4/Feature-Generating-Networks
- https://github.com/akku1506/Feature-Generating-Networks-for-ZSL

1.[Основы работы с git](https://git-scm.com/book/ru/v2/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git)

8.[Полезная статья, если интересно углубиться в ML и математику внутри нее.](https://habr.com/ru/post/432670/)