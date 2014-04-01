Здесь перечислены наши патчи в сторонние проекты. Перечисляем в формате:

    #n
    Автор патча
    Проект (ссылка)
    Состояние (предложен/принят (ветка, дата)/отклонен)
    diff
    ссылка

## #0

Александр Дербенев

Blender (http://blender.org/)

Принят (master, 02.04.2014)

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

https://developer.blender.org/rBdc5fe5d25fbf5e19c06aed1c6b55a8997e30e305

