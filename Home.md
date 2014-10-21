## Содержимое вики

 * [Code Conventions](https://github.com/it-workshop/caroline/wiki/CodeConventions) &mdash; описание стиля кодирования;
 * [Workflow](https://github.com/it-workshop/caroline/wiki/Workflow) &mdash; описание схемы работы с трекером и репозиторием;
 * [Sources](https://github.com/it-workshop/caroline/wiki/Sources) &mdash; описание содержимого репозитория;
 * [Build On Mac](https://github.com/it-workshop/caroline/wiki/BuildOnMac) &mdash; инструкция по сборке проекта на Mac OS X;
 * [Build On Windows](https://github.com/it-workshop/caroline/wiki/BuildOnWindows) &mdash; инструкция по сборке проекта на Windows;
 * [Build On Linux](https://github.com/it-workshop/caroline/wiki/BuildOnLinux) &mdash; инструкция по сборке проекта на Linux;
 * [GTest](https://github.com/it-workshop/caroline/wiki/GTest) &mdash; мини-гайд по юнит-тестам;
 * [Blender as python module](https://github.com/it-workshop/caroline/wiki/Blender-As-Python-Module) &mdash; гайд по сборке блендера в виде питонячего модуля.
 * [Third-party patches](https://github.com/it-workshop/caroline/wiki/ThirdPartyPatches) &mdash; Патчи в сторонние проекты, сделанные в рамках работы.
 * [Git](https://github.com/it-workshop/caroline/wiki/Git) &mdash; Шпаргалка по git.

# Текущее состояние дел

Планы на текущую неделю:

 * Вова (@VladimirGl) занимается базовыми компонентами 3D геометрии (ревью) а также придумывает метрику для оценки алгоритмов получения оптического потока.
 * Костя (@PilgrimViis) занимается загрузкой изображений (ревью).
 * Саша (@alex-ac) занимается генерацией тестовых данных и инфраструктурными задачами.

# Задача на первый этап

В качестве первого milestone возьмем задачу построения геометрии по двум рендерам.

На вход подаются:

 * Два изображения;
 * информация о камерах, использованных для рендера:
   * углы обзора;
   * радиус-вектор, кватернион второй камеры в системе координат, связанной с первой;
   * калибровочные изображения, на которых для каждой камеры произведен рендер заранее известного объекта в заранее известном месте.

На выходе необходимо получить геометрию видимой части видимых объектов.