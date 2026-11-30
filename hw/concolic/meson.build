if not fs.is_file(meson.project_source_root() / 'hooks/meson.build')
  error('Missing firmware hooks, or hooks too old. Run: git submodule update --init hooks')
endif

specific_ss.add(when: ['CONFIG_CONCOLIC_MACHINE', 'TARGET_ARM'], if_true: [files(
  'utils/mem.c',
  'configurable_machine.c',
  'hook_port.c',
  'arm/interrupt_firing.c',
  '../../hooks/core.c',
  '../../hooks/arm/abi.c',
), cc.find_library('dl', required: false)])   # core.c loads firmware-hooks.so
