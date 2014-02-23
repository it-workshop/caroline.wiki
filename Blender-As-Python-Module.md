Для генерации тестовых данных юзается питонячий скрипт, который использует [блендер](http://blender.org/) в качестве модуля, однако, чтобы сделать такой финт ушами, нужно сначала собрать его в таком виде. Эта небольшая инструкция расскажет, как это сделать. Инструкция актуальна для MacOS X 10.9.1, на других платформах могут быть нюансы.

Для начала надо создать отдельную директорию (на линуксе не обязательно). Дело в том, что на винде и маке требуется отдельно рядом с репозиторием положить директорию lib, в которую скачать дополнительные библиотеки.

    mkdir blender-build && cd blender-build

теперь склонируем блендер:

    git clone http://git.blender.org/blender.git

На Mac OS и windows также счекаутим библиотеки.

    mkdir lib && (cd lib && svn co ${url})

Где ```${url}``` в зависимости от способа сборки:

 * https://svn.blender.org/svnroot/bf-blender/trunk/lib/darwin-9.x.universal для Mac OS X;
 * https://svn.blender.org/svnroot/bf-blender/trunk/lib/windows для Windows с MSVC;
 * https://svn.blender.org/svnroot/bf-blender/trunk/lib/win64 для Windows с MSVC и amd64 сборки;
 * https://svn.blender.org/svnroot/bf-blender/trunk/lib/mingw32 для Windows с mingw;
 * https://svn.blender.org/svnroot/bf-blender/trunk/lib/mingw64 для Windows с mingw и amd64 сборки.

Теперь нужно создать директорию для сборки:

    mkdir build && cd build

Можно начинать конфигурировать сборку. Нас интересует опция ```-DWITH_PYTHON_MODULE=ON```, также, есть специальный готовый конфиг для сборки в виде модуля.

    cmake -DWITH_PYTHON_MODULE=ON -DWITH_PYTHON_INSTALL=OFF -G Ninja ../blender

или

    cmake -C../blender/build_files/cmake/config/bpy_module.cmake -G Ninja ../blender

```-G Ninja``` нужен для сборки с помощью ниндзи, можно указать свой генератор, если нужно, или просто оставить дефолт. На маке также потребуется указать ```-DWITH_LIBMV=OFF```, потому что эта штука крешится при старте, а также наложить вот такой патчик (я уже сделал пулл-реквест в блендер), иначе сборка будет падать на этапе линковки:

    diff --git a/intern/locale/CMakeLists.txt b/intern/locale/CMakeLists.txt
    index 1f14a0e..53d9914 100644
    --- a/intern/locale/CMakeLists.txt
    +++ b/intern/locale/CMakeLists.txt
    @@ -36,6 +36,14 @@ set(SRC
     	boost_locale_wrapper.h
     )
     
    +if(WITH_HEADLESS)
    +	add_definitions(-DWITH_HEADLESS)
    +endif()
    +
    +if(WITH_GHOST_SDL)
    +	add_definitions(-DWITH_GHOST_SDL)
    +endif()
    +
     if(WITH_INTERNATIONAL)
     	list(APPEND INC_SYS
     		${BOOST_INCLUDE_DIR}
    diff --git a/intern/locale/boost_locale_wrapper.cpp b/intern/locale/boost_locale_wrapper.cpp
    index 945d0bb..07582cf 100644
    --- a/intern/locale/boost_locale_wrapper.cpp
    +++ b/intern/locale/boost_locale_wrapper.cpp
    @@ -64,7 +64,7 @@ void bl_locale_set(const char *locale)
     			_locale = gen(locale);
     		}
     		else {
    -#ifdef __APPLE__
    +#if defined(__APPLE__) && !defined(WITH_HEADLESS) && !defined(WITH_GHOST_SDL)
     			extern char GHOST_user_locale[128]; // pulled from Ghost_SystemCocoa
     			std::string locale_osx = GHOST_user_locale + std::string(".UTF-8");
     			_locale = gen(locale_osx.c_str());

Отдельно стоит добавить, что можно указать ```-DCMAKE_INSTALL_PATH=/some/path/install/to```, чтобы итоговые файлы оказались в месте, отличном от директории сборки.

    make && make install

или

    ninja && ninja install

ну или что там у вас :)

Теперь мы получили все необходимое и можем использовать:

    export PYTHONPATH=/path/to/the/blender/build/directory/bin
    python3

В открывшейся питонячей консоли пробуем загрузить модуль:

    import bpy

Он должен загрузиться без ошибок, если все сделано правильно.