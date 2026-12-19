find_package(flatbuffers CONFIG REQUIRED)

set(_flatc flatbuffers::flatc)
if(DEFINED ENV{FLATC_PATH})
  set(_flatc "$ENV{FLATC_PATH}")
endif()

set(_fbs_file ../greeter.fbs)
set(_fbs_cpp_files 
  ${CMAKE_CURRENT_BINARY_DIR}/greeter_generated.h 
  ${CMAKE_CURRENT_BINARY_DIR}/greeter.grpc.fb.cc
  ${CMAKE_CURRENT_BINARY_DIR}/greeter.grpc.fb.h)
add_custom_command(
  OUTPUT ${_fbs_cpp_files}
  COMMAND "${_flatc}" --grpc --cpp -o "${CMAKE_CURRENT_BINARY_DIR}" "${CMAKE_CURRENT_SOURCE_DIR}/${_fbs_file}"
  DEPENDS "${_flatc}" "${CMAKE_CURRENT_SOURCE_DIR}/${_fbs_file}"
  VERBATIM
)
add_custom_target(fbs_greeter_generate DEPENDS ${_fbs_cpp_files})

add_executable(fbs_greeter_server
  server.cpp
  ${_fbs_cpp_files}
)
add_dependencies(fbs_greeter_server fbs_greeter_generate)

target_include_directories(
  fbs_greeter_server
  PRIVATE ${CMAKE_CURRENT_BINARY_DIR}
)

target_link_libraries(fbs_greeter_server
 PRIVATE flatbuffers::flatbuffers gRPC::grpc++_reflection
)

add_executable(fbs_greeter_client
  client.cpp
  ${_fbs_cpp_files}
)
add_dependencies(fbs_greeter_client fbs_greeter_generate)
target_include_directories(
  fbs_greeter_client
  PRIVATE ${CMAKE_CURRENT_BINARY_DIR}
)

target_link_libraries(fbs_greeter_client
  PRIVATE flatbuffers::flatbuffers gRPC::grpc++_reflection
)