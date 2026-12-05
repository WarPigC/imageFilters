
# creates NAME_img for each test (fresh copy per test)
function(create_image NAME)
    set(DEST_IMG ${CMAKE_CURRENT_BINARY_DIR}/${NAME}.png)

    add_test(NAME ${NAME}_copy
        COMMAND ${CMAKE_COMMAND} -E copy
        ${CMAKE_CURRENT_SOURCE_DIR}/data/image.jpg 
        ${DEST_IMG}
    )

    # required for new copy
    set_tests_properties( ${NAME}_copy PROPERTIES FIXTURES_SETUP ${NAME}_fx)
    set( ${NAME}_img ${DEST_IMG} PARENT_SCOPE)
endfunction()


create_image(gray)
add_test(NAME gray COMMAND ImageFilters ${gray_img} -g)
set_tests_properties(gray PROPERTIES FIXTURES_REQUIRED gray_fx)


#TODO: write 'create_image' for each test no way around. (This would be helpful for every test other than smoke tests)
#TODO: write all smoke tests. Once that's complete move on.
