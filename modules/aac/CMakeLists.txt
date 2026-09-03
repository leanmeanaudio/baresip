project(aac)

find_package(AAC)

if(NOT AAC_FOUND)
  return()
endif()

list(APPEND MODULES_DETECTED ${PROJECT_NAME})
set(MODULES_DETECTED ${MODULES_DETECTED} PARENT_SCOPE)

set(SRCS aac.c encode.c decode.c sdp.c)

if(STATIC)
    add_library(${PROJECT_NAME} OBJECT ${SRCS})
else()
    add_library(${PROJECT_NAME} MODULE ${SRCS})
endif()

target_include_directories(${PROJECT_NAME} PRIVATE ${AAC_INCLUDE_DIRS})
target_link_libraries(${PROJECT_NAME} PRIVATE ${AAC_LIBRARIES})
# cl rejects the GCC/Clang spelling outright (D8021: it parses /W + "no-unused-function"),
# so the suppression is gated the way modules/dshow gates its own compiler options.
if(NOT MSVC)
    target_compile_options(${PROJECT_NAME} PRIVATE -Wno-unused-function)
endif()
