project(
    'cz-protocols',
    version : run_command('head', '-n', '1', 'VERSION', check : false).stdout().strip(),
    meson_version : '>= 0.63.0')

# The Wayland protocols used by the Cuarzo projects, only as XML: each project makes its code of them
# with wayland-scanner. Where they are: the "pkgdatadir" variable (as in wayland-protocols)
#
#   cz_protocols_dep = dependency('cz-protocols', fallback : ['cz-protocols', 'cz_protocols_dep'])
#   protocols_dir    = cz_protocols_dep.get_variable('pkgdatadir')

install_subdir('protocols', install_dir : get_option('datadir') / 'cz-protocols', strip_directory : true)

import('pkgconfig').generate(
    name : 'cz-protocols',
    description : 'Wayland protocols used by the Cuarzo projects',
    install_dir : get_option('datadir') / 'pkgconfig',
    dataonly : true,
    variables : { 'pkgdatadir' : '${prefix}' / get_option('datadir') / 'cz-protocols' })

cz_protocols_dep = declare_dependency(
    variables : { 'pkgdatadir' : meson.current_source_dir() / 'protocols' })
