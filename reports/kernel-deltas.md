## iOS 27.3 (24C69) - t8110 (A15, iPhone 14) - 2026-12-14

xnu: 13432.42.3~28 -> 13432.62.1~10
resolved: A=71  B=71   identical: 43   changed: 29   degraded: 0

CHANGED:
  kernelGadget.str_x8_x0: 0xfffffff00a209074 -> 0xfffffff00a23cfe8
  kernelStruct.proc.p_name: 0x0000000000000250 -> 0x00000000000004e0
  kernelSymbol.allproc: 0xfffffff00ad94640 -> 0xfffffff00add49c0
  kernelSymbol.arm_vm_init: 0xfffffff00a387054 -> 0xfffffff00a3be778
  kernelSymbol.cpu_ttep: 0xfffffff007bcda18 -> 0xfffffff007bdda10
  kernelSymbol.developer_mode_enabled: 0xfffffff007c14eb8 -> 0xfffffff007c254b8
  kernelSymbol.exception_return: 0xfffffff00a1cf84c -> 0xfffffff00a20384c
  kernelSymbol.fatal_error_fmt: 0xfffffff008ec6b60 -> 0xfffffff008ef4a54
  kernelSymbol.gPhysBase: 0xfffffff007c28080 -> 0xfffffff007c387c8
  kernelSymbol.gPhysSize: 0xfffffff007c28088 -> 0xfffffff007c387d0
  kernelSymbol.gVirtBase: 0xfffffff007bf0e18 -> 0xfffffff007c00e10
  kernelSymbol.kalloc_data_external: 0xfffffff008ee480c -> 0xfffffff008f12768
  kernelSymbol.kfree_data_external: 0xfffffff008ee486c -> 0xfffffff008f127c8
  kernelSymbol.load_static_trust_cache: 0xfffffff00a7630b0 -> 0xfffffff00a7a03d4
  kernelSymbol.phys_attribute_clear_with_flush_range: 0xfffffff00a379400 -> 0xfffffff00a3b01e0
  kernelSymbol.phystokv: 0xfffffff00aa4320c -> 0xfffffff00a3bff90
  kernelSymbol.pmap_bootstrap: 0xfffffff00a37512c -> 0xfffffff00a3abfe4
  kernelSymbol.pmap_enter_options_addr: 0xfffffff00a37023c -> 0xfffffff00a3a7188
  kernelSymbol.pmap_remove_options: 0xfffffff00a3779e0 -> 0xfffffff00a3ae820
  kernelSymbol.pp_attr_table: 0xfffffff007bf0010 -> 0xfffffff007c00018
  kernelSymbol.proc_get_syscall_filter_mask_size: 0xfffffff009fa9f6c -> 0xfffffff009fdf988
  kernelSymbol.ptov_table: 0xfffffff007c6b678 -> 0xfffffff00add8df0
  kernelSymbol.pv_head_table: 0xfffffff007bf0010 -> 0xfffffff007c00018
  kernelSymbol.task_collect_crash_info: 0xfffffff00a262d4c -> 0xfffffff00a297380
  kernelSymbol.task_crashinfo_release_ref: 0xfffffff00a2a9374 -> 0xfffffff00a2dd9a8
  kernelSymbol.trust_cache_rt: 0xfffffff007c14a30 -> 0xfffffff007c25030
  kernelSymbol.vm_first_phys: 0xfffffff007bf0df0 -> 0xfffffff007c01e20
  kernelSymbol.vm_last_phys: 0xfffffff007bf0df8 -> 0xfffffff007c01e28
  kernelSymbol.vn_kqfilter: 0xfffffff00a413b5c -> 0xfffffff00a44b83c

VERDICT: NO: offsets.m block '>= 26.0' does NOT cover 27.3: struct/constant items moved (kernelStruct.proc.p_name)

---

