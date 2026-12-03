mutter_dep = []
libmutter_dep = []

vala_flags = []
c_flags =['-DCLUTTER_ENABLE_COMPOSITOR_API', '-DCLUTTER_ENABLE_EXPERIMENTAL_API',
		'-DCOGL_ENABLE_EXPERIMENTAL_API', '-DCOGL_ENABLE_EXPERIMENTAL_2_0_API']

mutter50_dep = dependency('libmutter-18', version: ['>= 50', '< 51'], required: false)
if mutter50_dep.found()
	libmutter_dep = dependency('libmutter-18', version: '>= 50')
	mutter_dep = [
		libmutter_dep,
		dependency('mutter-mtk-18'), dependency('mutter-cogl-18'),
		dependency('mutter-clutter-18')
	]
	vala_flags = ['--define', 'HAS_MUTTER50']
endif

mutter51_dep = dependency('libmutter-51', version: ['>= 51', '< 52'], required: false)
if mutter51_dep.found()
	libmutter_dep = dependency('libmutter-51', version: '>= 51')
	mutter_dep = [
		libmutter_dep,
		dependency('mutter-mtk-51'), dependency('mutter-cogl-51'),
		dependency('mutter-clutter-51')
	]
	vala_flags = ['--define', 'HAS_MUTTER50', '--define', 'HAS_MUTTER51']
endif

if mutter_dep.length() == 0
	error ('No supported mutter library found!')
endif

if vala.version().version_compare('>= 0.56.17')
    vala_flags += ['--define', 'VALA_0_56_17']
endif

mutter_typelib_dir = libmutter_dep.get_variable('typelibdir')

gala_dep = dependency('gala', version: '>= 8.3.0')
m_dep = meson.get_compiler('c').find_library('m', required: false)

shared_module(
    'wingpanel-interface',
    'Main.vala',
    'DBusServer.vala',
    'BackgroundManager.vala',
    'FocusManager.vala',
    'Utils.vala',
    dependencies: [gala_dep, granite_dep, mutter_dep, m_dep],
    vala_args: vala_flags,
    c_args: c_flags,
    install_rpath: mutter_typelib_dir,
    install: true,
    install_dir: join_paths(get_option('libdir'), 'gala', 'plugins'),
)
