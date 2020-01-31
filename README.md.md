# Zero-shot learning
"Как распознать панду, которую никогда не видел"

Нейронная сеть умеет классифицировать фотографии если обучалась на тех же классах фотографий.

Пример: если обучить нейронную сеть на фотографиях зебр, панд, тигров, то она распознает этих животных после обучения. Но если ей попадется фотография слона, то она не поймет что это.

Стоит задача: обучить нейронную сеть видеть даже те классы, у которых очень маленькая выборка изображений.

## Установка окружения
0. На устройстве операционная система
 - Windows 7, 10
 - linux
 - Mac OS X
 - другие платформы которые надо проверять есть ли на сайте [Переходим на сайт python](https://www.python.org/)
 - Python 3.8.1 cannot be used on Windows XP or earlier!
1. Устанавливаем python
   1. [Переходим на сайт python](https://www.python.org/)
   2. Находим вкладку "downloads" . Выбираем ОС, которая стоит на устройстве.
   3. !!! Далее выбираем наиболее подходящую версию !!!
   4. После того как скачалась, устанавливаем
   5. Установите флажок на «Add Python X.Y to PATH» в мастере настройке. Без него у вас будут проблемы с доступом инсталлятора Python к командной стоке. Нажмите «Установить» для начала установки. Установка должна пройти быстро, после чего Python будет готов к запуску. К следующему шагу надо убедиться, что python установился правильно.
2. Проверим установку
   1. запустим командную строку (cmd)
   2. Вводим С:\Users\...имя пользователя...>pip
   3. Если все правильно, то в командой строке увидим:

    Commands:

    - ...

    General options:

    - ...

## Сокращения и термины в документах
 * ML  - machine learning	
 * CNN - сверточная нейронная сеть
 * RNN - рекуррентная нейронная сеть
 * VAE - вариационный автоэнкодер
 * GAN - генеративно-состязательная нейронная сеть
 
## Рекомендуемые навыки
1. Английский язык для чтения технической литературы
2. Понимать работу нейронных сетей
 * CNN
 * RNN
 * VAE
 * GAN
3. Знание основ языка python

## Материалы и курсы по машинному обучению, и python
1.[Базовый курс по  ML](https://www.coursera.org/learn/machine-learning)

2.[Метрики точности в ML](https://habr.com/ru/company/ods/blog/328372/)

3.[Углубленное знакомство с машинным обучением за 15 часов экспертных видеороликов](http://www.dataschool.io/15-hours-of-expert-machine-learning-videos/)

4.[Keras доступен на официальном сайте](https://keras.io/getting-started/sequential-model-guide/)

5.[PyTorch – обучение монастыря с нуля](https://coderlessons.com/tutorials/python-technologies/uznaite-pytorch/pytorch-kratkoe-rukovodstvo)

6.[Книги](https://drive.google.com/drive/folders/1ngisRbvktPKkRaX4pzQs9a6o_WIUubDi?usp=sharing)

	1. Python и машинное обучение (ru),
	2. Библиотека Keras - инструмент глубокого обучения,
	3. Простой Python (ru)) 

7.Канал в телеграмме с подборками книг: https://t.me/python_textbooks

8.[Полезная статья, если интересно углубиться в ML](https://habr.com/ru/post/432670/)

## Ознакомительные статьи
Проект держится на этих статьях.
- https://arxiv.org/abs/1712.00981
- https://arxiv.org/abs/1812.01784

## Используемые репозитории
Здесь реализация разных нейронных сетей на базе статей.
- https://github.com/edgarschnfld/CADA-VAE-PyTorch
- https://github.com/chichilicious/Generalized-Zero-Shot-Learning-via-Aligned-Variational-Autoencoders
- https://github.com/Abhipanda4/Feature-Generating-Networks
- https://github.com/akku1506/Feature-Generating-Networks-for-ZSL
