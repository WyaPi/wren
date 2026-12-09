cmake_minimum_required(VERSION 3.24)

project(wren
        VERSION 0.4
        DESCRIPTION "Wren"
        LANGUAGES C CXX ASM
)

# always generate compile_commands.json
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

###################
# Wren options
###################
option(WREN_BUILD_LIB OFF)
option(WREN_BUILD_TEST_APP OFF)
option(WREN_BUILD_TESTS OFF)

###################
# Wren targets
###################
set(WREN_GEN wrenGen CACHE INTERNAL "")
set(WREN_LIB wrenLib CACHE INTERNAL "")
set(WREN_EXE wrenExe CACHE INTERNAL "")

###################
# Wren files
###################
set(WREN_SOURCES 
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_compiler.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_core.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_debug.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_primitive.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_utils.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_value.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_vm.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/optional/wren_opt_meta.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/optional/wren_opt_random.c
    CACHE INTERNAL ""
)

set(WREN_HEADERS 
    ${CMAKE_CURRENT_SOURCE_DIR}/src/include/wren.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_common.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_compiler.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_core.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_debug.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_math.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_opcodes.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_primitive.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_utils.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_value.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_vm.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/optional/wren_opt_meta.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/optional/wren_opt_random.h
    CACHE INTERNAL ""
)

set(WREN_TEST_SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/test/main.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/test.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/api_tests.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/benchmark.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/call_calls_foreign.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/call_wren_call_root.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/call.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/error.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/foreign_class.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/get_variable.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/handle.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/lists.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/maps.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/new_vm.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/reset_stack_after_call_abort.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/reset_stack_after_foreign_construct.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/resolution.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/slots.c
    ${CMAKE_CURRENT_SOURCE_DIR}/test/api/user_data.c
    CACHE INTERNAL ""
)

set(WREN_PRIVATE_INCLUDES
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm
    ${CMAKE_CURRENT_SOURCE_DIR}/src/optional
    CACHE INTERNAL ""
)
set(WREN_PUBLIC_INCLUDES
    ${CMAKE_CURRENT_SOURCE_DIR}/src/include
    CACHE INTERNAL ""
)
set(WREN_INCLUDES
    ${WREN_PRIVATE_INCLUDES}
    ${WREN_PUBLIC_INCLUDES}
    CACHE INTERNAL ""
)

###################
# Wren generated files
###################
set(WREN_GEN_SCRIPTS
    ${CMAKE_CURRENT_SOURCE_DIR}/src/vm/wren_core.wren
    ${CMAKE_CURRENT_SOURCE_DIR}/src/optional/wren_opt_random.wren
    ${CMAKE_CURRENT_SOURCE_DIR}/src/optional/wren_opt_meta.wren
)
function(generate_wren_include _source)
    get_filename_component(_path ${_source} DIRECTORY)
    get_filename_component(_name ${_source} NAME_WE)
    set(_output ${_path}/generated/${_name}.wren.inc)
    set(WREN_GEN_INCLUDES ${WREN_GEN_INCLUDES} ${_output} PARENT_SCOPE)
    add_custom_command(
        OUTPUT ${_output}
        COMMENT "Generating ${_output}"
        DEPENDS ${_source}
        COMMAND py ${CMAKE_CURRENT_SOURCE_DIR}/util/wren_to_c_string.py ${_output} ${_source}
        VERBATIM
    )
endfunction(generate_wren_include)
foreach(_script IN ITEMS ${WREN_GEN_SCRIPTS})
    generate_wren_include(${_script})
endforeach()
add_custom_target(${WREN_GEN} DEPENDS ${WREN_GEN_INCLUDES})

###################
# Wren static library
###################
if(WREN_BUILD_LIB OR WREN_BUILD_TEST_APP)
    add_library(${WREN_LIB} STATIC)

    target_compile_definitions(${WREN_LIB} PRIVATE
        $<$<CONFIG:Debug>:DEBUG>
    )

    target_compile_definitions(${WREN_LIB} PUBLIC
        ${WREN_NUMBER}
    )

    target_include_directories(${WREN_LIB} PUBLIC
        ${WREN_PUBLIC_INCLUDES}
    )

    target_include_directories(${WREN_LIB} PRIVATE
        ${WREN_PRIVATE_INCLUDES}
    )

    target_sources(${WREN_LIB} PRIVATE
        ${WREN_SOURCES}
    )

    add_dependencies(${WREN_LIB} ${WREN_GEN})
endif()

###################
# Wren test app
###################
if(WREN_BUILD_TEST_APP)
    add_executable(${WREN_EXE})
    target_sources(${WREN_EXE} PRIVATE
        ${WREN_TEST_SOURCES}
    )
    target_link_libraries(${WREN_EXE}
        ${WREN_LIB}
    )
endif()

###################
# Wren tests
###################
if(WREN_BUILD_TESTS AND WREN_BUILD_TEST_APP)
    set(CMAKE_SKIP_TEST_ALL_DEPENDENCY FALSE)
    include(CTest)
    add_custom_target(tests)
    add_dependencies(tests ${WREN_EXE})
    function(test_suite suite)
        if(WREN_NUMBER STREQUAL WREN_FLOAT32)
            add_test(NAME test-${suite}
                COMMAND ${CMAKE_SOURCE_DIR}/util/test.py --float32 --executable ${CMAKE_BINARY_DIR}/${WREN_EXE} ${suite}
                WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
            )
        else()
            add_test(NAME test-${suite}
                COMMAND ${CMAKE_SOURCE_DIR}/util/test.py --executable ${CMAKE_BINARY_DIR}/${WREN_EXE} ${suite}
                WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
            )
        endif()
    endfunction(test_suite)

    test_suite(api)

    test_suite(core/bool)
    test_suite(core/class)
    test_suite(core/fiber)
    test_suite(core/function)
    test_suite(core/list)
    test_suite(core/map)
    test_suite(core/map_entry)
    test_suite(core/null)
    test_suite(core/number)
    test_suite(core/object)
    test_suite(core/range)
    test_suite(core/sequence)
    test_suite(core/string)
    test_suite(core/string_byte_sequence)
    test_suite(core/string_code_point_sequence)
    test_suite(core/system)

    test_suite(language/assignment)
    test_suite(language/break)
    test_suite(language/class)
    test_suite(language/closure)
    test_suite(language/comments)
    test_suite(language/conditional)
    test_suite(language/constructor)
    test_suite(language/continue)
    test_suite(language/fiber)
    test_suite(language/field)
    test_suite(language/for)
    test_suite(language/foreign)
    test_suite(language/function)
    test_suite(language/if)
    test_suite(language/implicit_receiver)
    test_suite(language/inheritance)
    test_suite(language/interpolation)
    test_suite(language/list)
    test_suite(language/logical_operator)
    test_suite(language/map)
    test_suite(language/method)
    test_suite(language/misc)
    test_suite(language/module)
    test_suite(language/nonlocal)
    test_suite(language/null)
    test_suite(language/number)
    test_suite(language/return)
    test_suite(language/setter)
    test_suite(language/shebang)
    test_suite(language/static_field)
    test_suite(language/string)
    test_suite(language/super)
    test_suite(language/this)
    test_suite(language/variable)
    test_suite(language/while)

    test_suite(limit)
    test_suite(meta)
    test_suite(random)
    test_suite(regression)
endif()