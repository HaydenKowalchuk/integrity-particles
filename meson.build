# Particles basic example
project(
  'integrity-particles',
  'c',
  version: '1.0.0',
  default_options: ['c_std=gnu17', 'b_staticpic=false', 'default_library=static'],
  meson_version: '>=0.65.0',
)

opt_platform = get_option('platform')
cc = meson.get_compiler('c')

engine_sub = subproject(
  'integrity',
  default_options: [
    'platform=' + opt_platform,
    'default_library=static',
    'cglm:default_library=static', # Forces cglm to notice 'static' before it configures
    'umka-lang:default_library=static', # Safe blanket for your other scripting/third-party deps
    'stb:default_library=static',
  ],
)

integrity_dep = engine_sub.get_variable('integrity_dep')

sources = ['particle_basic_scene.c', 'particle_system.c']

inc_dir = include_directories('.')

# Local test suite dependencies
#pthread_dep = cc.find_library('pthread', required: false)
#libsimple_physics_dep = dependency('simple_physics', fallback: ['simple_physics', 'libsimple_physics_dep'])

fs = import('fs')
asset_files = [
  'assets/ui_stuff.png',
  'assets/particle.png',
  'assets/input_sheet_half.png',
]

asset_targets = []
foreach f : asset_files
  asset_targets += fs.copyfile(f)
endforeach

particles_exe = executable(
  'particles',
  sources: sources,
  include_directories: inc_dir,
  dependencies: [
    integrity_dep,
    #pthread_dep,
  ],
  link_depends: [asset_targets],
  install: opt_platform != 'psp',
  install_tag: 'platformer',
)

# Only create the run target if we aren't cross-compiling,
# OR if an executor wrapper is explicitly available.
if not meson.is_cross_build() or meson.can_run_host_binaries()
  run_target('run_particles', command: [particles_exe])
endif

# Post-Processing (PSP, macOS, Dreamcast)

# PSP
if opt_platform == 'psp'
  mksfo = find_program('mksfo', required: true)
  psp_fixup = find_program('psp-fixup-imports', required: true)
  psp_strip_tool = find_program('psp-strip', required: true)
  pack_pbp = find_program('pack-pbp', required: true)

  exe_dir = meson.current_build_dir()
  custom_target(
    'particles_psp_pbp',
    output: 'EBOOT.PBP',
    command: [
      find_program('sh'),
      '-c', 'cd "'
      + exe_dir
      + '" && '
      + ' mksfo "Particles" PARAM.SFO && '
      + 'psp-fixup-imports particles && '
      + 'psp-prxgen platformer platformer.prx && '
      + 'yes | cp -i platformer.prx EBOOT.BIN && '
      + 'yes | cp -i platformer.prx BOOT.BIN && '
      + 'pack-pbp EBOOT.PBP PARAM.SFO NULL NULL NULL NULL NULL platformer.prx NULL',
    ],
    depends: particles_exe,
    install: true,
    install_tag: 'particles',
    install_dir: '.',
  )
endif

# Mac
if opt_platform == 'macos'
  meson.add_install_script('mkdir', '-p', meson.current_build_dir() + '/Contents/MacOS')
  meson.add_install_script('mkdir', '-p', meson.current_build_dir() + '/Contents/Resources')

  #install_data('platformer.sh', install_dir: 'Contents/MacOS', install_tag: 'platformer')
  #install_data('Info.plist', install_dir: 'Contents', install_tag: 'platformer')
  #install_data(asset_files, install_dir: 'Contents/Resources', install_tag: 'platformer')

  # Dreamcast
elif opt_platform == 'dreamcast'
  dreamcast_inputs = asset_targets
  custom_target(
    'dreamcast_assets',
    output: 'dc-assets.stamp',
    command: [
      find_program('sh'),
      '-c', 'mkdir -p assets && cp "$1" assets/ && cp "$2" assets/ && cp "$3" assets/ && touch "$0"',
      '@OUTPUT@',
      '@INPUT0@',
      '@INPUT1@',
      '@INPUT2@',
    ],
    input: dreamcast_inputs,
    build_by_default: true,
  )
else
  install_data(asset_files, install_tag: 'platformer')
endif

# Unit Test
if opt_platform in ['linux', 'macos', 'windows']
  #munit_dep = dependency('munit', fallback: ['munit', 'munit_dep'])
endif

# executable(
#   'particles_basic',
#   c_args: arg_c,
#   link_args: arg_linker,
#   sources: example_src,
#   include_directories: inc,
#   dependencies: dep,
#   link_with: gamejam_lib,
#   install: true,
# )

# # Copy assets to build directory
# run_command(
#   find_program('sh', required: true),
#   '-c', 'cd '
#   + meson.current_source_dir()
#   + ' && ./copy_assets.sh '
#   + join_paths(meson.current_build_dir(), ''),
#   check: true,
# )
