cmake_minimum_required(VERSION 3.16)
project(NotDefteri CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if(MSVC)
    add_compile_options(/utf-8)  # Türkçe karakterler için
endif()

file(GLOB KAYNAKLAR src/*.cpp)
list(FILTER KAYNAKLAR EXCLUDE REGEX "main\\.cpp$")

add_library(okul ${KAYNAKLAR})
target_include_directories(okul PUBLIC include)

add_executable(notdefteri src/main.cpp)
target_link_libraries(notdefteri okul)

add_executable(testler tests/testler.cpp)
target_link_libraries(testler okul)

enable_testing()
add_test(NAME testler COMMAND testler)
