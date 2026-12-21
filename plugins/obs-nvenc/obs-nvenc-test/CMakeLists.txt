cmake_minimum_required(VERSION 3.28...3.30)

add_executable(obs-nvenc-test)

target_sources(obs-nvenc-test PRIVATE obs-nvenc-test.cpp)
target_link_libraries(obs-nvenc-test nvenc-sdk)

set_target_properties_obs(obs-nvenc-test PROPERTIES FOLDER plugins/obs-nvenc)
