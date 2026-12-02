cmake_minimum_required(VERSION 3.22)
set(PROJECT_NAME xsens_streaming)
set(PROJECT_DESCRIPTION xsens_streaming)
set(PROJECT_VERSION 1.0.0)
set(PROJECT_URL https://github.com/jrl-umi3218/xsens_streaming)
set(PROJECT_DEBUG_POSTFIX "_d")
set(PROJECT_USE_CMAKE_EXPORT TRUE)
set(CXX_DISABLE_WERROR 1)
set(CMAKE_CXX_STANDARD 17)

# Check if the submodule cmake have been initialized
set(JRL_CMAKE_MODULES "${CMAKE_CURRENT_LIST_DIR}/cmake")
if(EXISTS "${JRL_CMAKE_MODULES}/base.cmake")
  message(STATUS "JRL cmakemodules found in 'cmake/' git submodule")
else()
  find_package(jrl-cmakemodules QUIET CONFIG)
  if(jrl-cmakemodules_FOUND)
    get_property(
      JRL_CMAKE_MODULES
      TARGET jrl-cmakemodules::jrl-cmakemodules
      PROPERTY INTERFACE_INCLUDE_DIRECTORIES
    )
    message(STATUS "JRL cmakemodules found on system at ${JRL_CMAKE_MODULES}")
  else()
    message(STATUS "JRL cmakemodules not found. Let's fetch it.")
    include(FetchContent)
    FetchContent_Declare(
      "jrl-cmakemodules"
      GIT_REPOSITORY "https://github.com/jrl-umi3218/jrl-cmakemodules.git"
      GIT_TAG c32298a98e736ac4d15a9540dcd1f22cd7f161db
    )
    FetchContent_MakeAvailable("jrl-cmakemodules")
    FetchContent_GetProperties("jrl-cmakemodules" SOURCE_DIR JRL_CMAKE_MODULES)
  endif()
endif()
include(${JRL_CMAKE_MODULES}/base.cmake)
if(PYTHON_BINDING)
  include(${JRL_CMAKE_MODULES}/cython/cython.cmake)
endif()

project(${PROJECT_NAME} 
  LANGUAGES C CXX
  VERSION ${PROJECT_VERSION}
  HOMEPAGE_URL "https://github.com/jrl-umi3218/xsens_streaming" 
)

find_package(Boost REQUIRED COMPONENTS program_options)

set(THREADS_PREFER_PTHREAD_FLAG ON)
add_project_dependency(Threads REQUIRED)

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${PROJECT_SOURCE_DIR}/CMakeModules)
set(MTSDK_PREFIX ${CMAKE_INSTALL_PREFIX}/mtsdk CACHE STRING "Path for MTSDK installation")
find_package(mtsdk REQUIRED COMPONENTS xstypes)
if(NOT ${mtsdk_FOUND})
  message(FATAL_ERROR "MTSDK not found. Please install it manually according to the instructions provided in the README: https://github.com/arntanguy/xsens_streaming")
endif()

add_subdirectory(src)
add_subdirectory(CMakeModules)

if(${PYTHON_BINDING})
    add_subdirectory(binding/python)
endif()
