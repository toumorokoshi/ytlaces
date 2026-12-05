# Design Decision Log

## 2026-12-05 — Sway wrapper `LD_LIBRARY_PATH` for ROCm / Mesa `libdrm_amdgpu` conflict

- **Decision:** Prepend `/usr/lib/x86_64-linux-gnu` to `LD_LIBRARY_PATH` in `configs/standard/files/opt/ytlaces/bin/sway` instead of modifying `/etc/ld.so.conf.d/20-amdgpu.conf`.
- **Context:** ROCm's `libdrm2-amdgpu` (`2.4.125`) places `/opt/amdgpu/lib/x86_64-linux-gnu` ahead of `/usr/lib/x86_64-linux-gnu` in the dynamic linker cache. Mesa `26.2.4` requires `libdrm_amdgpu` `2.4.134` (`amdgpu_sw_info_address_prt_wa_control_bit`) to initialize EGL/Vulkan for Sway.
- **Rationale:** Scoping the override to the Sway launcher keeps ROCm's system-wide library configuration intact while ensuring Sway and GUI applications launched under it resolve the system `libdrm_amdgpu`.
