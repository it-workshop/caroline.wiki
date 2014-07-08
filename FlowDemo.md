##Демонстрация работы алгоритмов получения оптического потока

Изображения берутся с камеры.

_Считаем, что директория сборки `out`_

1. Создаем конфиг `config.json` в директории `out`:

> {
>     "optical-flow" : {
>         "algorithm": "lucas-kanade"
>     }
> }

Будет использоваться алгоритм lucas-kanade. Можно также использовать farneback. Опции алгоритма смотри в файлах `core/*_optical_flow_processor.cc`. Опции программы смотри в `demo/flowdemo/flowdemo.cc`.

2. Запуск

`out$ bin/demo_flowdemo --config config.json`