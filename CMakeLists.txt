cmake_minimum_required(VERSION 3.18)
project(KotovAutomataPresentation LANGUAGES NONE)

find_program(LATEXMK_EXECUTABLE NAMES latexmk REQUIRED)

set(PDF_FILE "${CMAKE_CURRENT_BINARY_DIR}/main.pdf")
set(LATEX_AUX_DIR "${CMAKE_CURRENT_BINARY_DIR}/latex")

# latexmk tracks changes to included TeX files and images.
add_custom_target(presentation ALL
    COMMAND "${CMAKE_COMMAND}" -E make_directory "${LATEX_AUX_DIR}"
    COMMAND "${LATEXMK_EXECUTABLE}"
        -xelatex
        -interaction=nonstopmode
        -halt-on-error
        -file-line-error
        -emulate-aux-dir
        "-outdir=${CMAKE_CURRENT_BINARY_DIR}"
        "-auxdir=${LATEX_AUX_DIR}"
        main.tex
    BYPRODUCTS "${PDF_FILE}"
    WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
    COMMENT "Building main.pdf with XeLaTeX"
    VERBATIM
)

set_property(DIRECTORY APPEND PROPERTY ADDITIONAL_CLEAN_FILES "${LATEX_AUX_DIR}")
