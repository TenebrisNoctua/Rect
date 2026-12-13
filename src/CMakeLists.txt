add_library(Noctua.RectCore STATIC
    RectCore.h
    RectCore.cpp
)
target_include_directories(Noctua.RectCore
    PUBLIC ${RECT_ROOT}/src
    PRIVATE $<TARGET_PROPERTY:Luau.VM,INTERFACE_INCLUDE_DIRECTORIES>
)
target_compile_definitions(Noctua.RectCore PRIVATE $<TARGET_PROPERTY:Luau.VM,INTERFACE_COMPILE_DEFINITIONS>)

luwow_add_library(Noctua.RectLibrary
    NAME rect
    MODES SERIAL
    SOURCES
        Library.h
        Library.cpp
)
target_link_libraries(Noctua.RectLibrary PRIVATE Noctua.RectCore)
