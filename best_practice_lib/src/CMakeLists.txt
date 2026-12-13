# Test for ext_modules
# say_yes is included inside nested scopes, but can be used
# here, since functions, macros, targets have global visibility
say_yes()

add_subdirectory(multi)
add_subdirectory(divide)
add_subdirectory(caculator)
add_subdirectory(computer)

# Install MULTI_COMP_MATH export. Note that MULTI_COMP_MATH is a multi target export
# divide also use this export name, cmake will group these two targets into
# one export set. CMake generates its main import file and per-configuration fragments.
# COMPONENT appears in two places:
# 1. In the install(...) command. COMPONENT works like a label to group different
#   install sets. When installing, user can specify which components to install
#   like: cmake --install build --component MATH, in which every install content
#   that are belong to MATH will be installed. If not specified, all components
#   will be installed.
# 2. In find_package(...) command. COMPONENTS lists the features requested from
#   the package. In Config mode, CMake finds <pkg_name>Config.cmake and passes
#   the requested names to it. How the package handles each component is defined
#   in the Config.cmake.in file by developer. This file will be write into the package
#   as <pkg_name>Config.cmake, where <pkg_name> is the name that should pass to
#   find_package command. Inside this file any number of components can be
#   handled according to the COMPONENTS parameter. The package can include the
#   generated files for whichever export sets each component needs.

# Summary:
# 1. COMPONENT in install command is just a label to group different install content
# 2. COMPONENTS in find_package is used to request features defined by the package
# 3. One export can contain multiple targets
# 4. Package -> component -> export set -> targets (Math branch shown)
#    bp (package)
#    └── Math (component)
#        └── MULTI_COMP_MATH (export set)
#            ├── Math::multi  (imported target)
#            └── Math::divide (imported target)
#
#    The developer defines the package and its components in Config.cmake.in.
#    A component can load multiple export sets, and components can share a set.
#    The developer groups targets with install(TARGETS ... EXPORT ...).
#    CMake generates the targets file and its per-configuration fragments with
#    install(EXPORT ...). Including the main targets file imports the entire set.

# MULTI_COMP_MATH is installed here since multi and divide target both belongs to it
install(EXPORT MULTI_COMP_MATH
    # The developer chooses the export location. bpConfig.cmake includes the
    # same relative path. Keeping exports together lets components share them.
    DESTINATION "${bp_config_dir}/${bp_exports_subdir}"
    FILE MathTargets.cmake
    # This determines the namespace used by consumers of targets that are inside
    # this export, for example we have divide and multi targets, they can be used
    # as Math::divide and Math::multi. Note even though this namespace is unrelated
    # with the ALIAS name and namespace inside current build tree, it normally
    # should be the same with the alias namespace. It has the benifit that the consumer
    # project can both use add_subdirectory(...) and find_pakcage(...) to use this
    # pakcage without need to change the target names.

    # Besides, the target name after the NAMESPACE is by default the same both for build time
    # and for at the user side. For example Math::divide, the 'divide' target name
    # is decided when using command add_library(..), this name is used across build
    # AND end usage. At the end usage, the user should use it with NAMESPACE prefixed:
    # aka: Math::divide. Use the EXPORT_NAME target property to override the exported name.
    NAMESPACE Math::
    # COMPONENT labels this install rule. --component MATH installs the export
    # files. Separate install rules place the libraries in MULTI and DIVIDE.
    # The generated export references both libraries, so consumers need both.
    COMPONENT MATH
)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

# This will create version config file, 
write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/bpConfigVersion.cmake"
 # If not specified, VERSION in project command will be used instead
  VERSION 2.1.0
  COMPATIBILITY AnyNewerVersion
)

# This generate package level <pkg>Config.cmake file
configure_package_config_file(
    Config.cmake.in 
    bpConfig.cmake
    INSTALL_DESTINATION "${bp_config_dir}"
    # Those are macros that will be generated for us for path and required-component checks
    # Since the template does its own checks, those we do not need anymore
    NO_SET_AND_CHECK_MACRO
    NO_CHECK_REQUIRED_COMPONENTS_MACRO)

# Above command only generate bpConfig.cmake/bpConfigVersion.cmake file, but does not install it physically
# It needs to be installed explicitly
install(
    FILES 
        ${CMAKE_CURRENT_BINARY_DIR}/bpConfig.cmake 
        ${CMAKE_CURRENT_BINARY_DIR}/bpConfigVersion.cmake
    DESTINATION "${bp_config_dir}"
    COMPONENT PKG
    )

