# Dossiê Técnico — shadPS4 + inFAMOUS First Light (CUSA00575) na RX 590 GME

**Data/hora de fechamento deste dossiê:** 2026-11-29 10:39 (BRT)  
**Status geral:** Emulador inicializa de forma estável, jogo em português (PT-BR), neon funcionando, explosão branca nos cabelos da Fetch e moicano do Brent corrigida, geometria/buracos pretos no asfalto corrigidos. **Problema ativo em investigação:** piscada preta rápida e frequente na tela inteira ao transicionar no jogo de **noite para dia**.

---

## 1. Ambiente, Hardware e Driver de Vídeo AMD

Dados observados diretamente em `C:\Users\FernandoPC\AppData\Roaming\shadps4\log\shad_log.txt`:

- **Sistema Operacional:** Microsoft Windows 11 Pro
- **CPU / RAM:** AMD Ryzen 5 5500 (6 núcleos físicos / 12 lógicos), 16 GB RAM
- **GPU:** AMD Radeon RX590 GME (arquitetura Polaris)
- **Driver Vulkan:** `AMD proprietary driver 2.0.279` (`amdvlk64.dll`), Vulkan API `1.3.260`
- **Parâmetros Vulkan críticos desse driver/hardware:**
  - `Physical device subgroup size`: `64`
  - `StorageMinAlignment()`: `4` bytes (diferente de GPUs NVIDIA/Intel com alinhamento > 4)
  - `Queues in the graphics family`: `1`, `second queue for compute rings: false`
  - **Extensões ausentes no `amdvlk64.dll 2.0.279`:** `VK_KHR_maintenance5`, `VK_KHR_maintenance8`, `VK_EXT_attachment_feedback_loop_dynamic_state`, `VK_EXT_vertex_input_dynamic_state`, `VK_NV_framebuffer_mixed_samples`, `VK_EXT_shader_atomic_float2`, `VK_EXT_image_2d_view_of_3d`
  - **Formatos sem suporte completo no driver:** `A2B10G10R10SnormPack32`, `A2B10G10R10SintPack32`, `R32G32B32Uint`, `R32G32B32Sint`, `R32G32B32Sfloat`
- **Tela / Janela:** Monitor `2560x1080 @ 60.00 Hz`, janela `1280x720` (`internal_screen_width: 1280`, `internal_screen_height: 720`)
- **Emulador base:** `shadps4 v0.19.1 WIP`, revisão `cbc9a016420eb18142fd0b102beca4f12b42c4cc` (`cbc9a01-dirty`), branch `claude/dazzling-cori-h1dhwi`, remoto `https://github.com/rayhlancaner-png/shadPS4-Infamous-FixBuild.git`
- **Jogo:** `CUSA00575` — *inFAMOUS First Light™*, `App Version: 01.04`, `Fw: 0x2700000`, `eboot SDK: 0x4008061`

---

## 2. Mapa Completo de Pastas e Arquivos Importantes

- **Pasta do jogo e executável ativo:** `C:\Users\FernandoPC\Documents\infamous\`
  - `C:\Users\FernandoPC\Documents\infamous\eboot.bin` — executável do jogo
  - `C:\Users\FernandoPC\Documents\infamous\shadPS4_mod.exe` — binário compilado usado atualmente
  - `C:\Users\FernandoPC\Documents\infamous\iniciar_jogo.bat` — script principal de inicialização (desativa `DISABLE_LAYER_AMD_SWITCHABLE_GRAPHICS_1=1` e `DISABLE_VULKAN_OBS_CAPTURE=1`, prioriza `shadPS4_mod.exe` com `-p "%APPDATA%\shadps4\patches\InfamousFirstLight.xml" -g eboot.bin`)
- **Código-fonte e build do shadPS4:** `C:\Users\FernandoPC\Documents\shadps4_source\`
  - Código-fonte: `C:\Users\FernandoPC\Documents\shadps4_source\src\`
  - Pasta de build Ninja/CMake: `C:\Users\FernandoPC\Documents\shadps4_source\build\` (gera `shadps4.exe`, que precisa ser copiado para `C:\Users\FernandoPC\Documents\infamous\shadPS4_mod.exe` após compilar)
- **Ferramentas de compilação:** `C:\Users\FernandoPC\Documents\build_tools\`
  - `C:\Users\FernandoPC\Documents\build_tools\run_link.bat` — inicializa `vcvars64.bat` (VS 2022 BuildTools), coloca `build_tools` no `PATH` e roda `ninja -v shadps4.exe` em `shadps4_source\build`
  - `clang-cl.bat`, `ninja.exe`, `cmake-3.31.5-windows-x86_64\`
- **Configuração, patches, logs e cache (AppData):** `C:\Users\FernandoPC\AppData\Roaming\shadps4\`
  - Configuração global: `C:\Users\FernandoPC\AppData\Roaming\shadps4\config.json`
  - Patches do jogo: `C:\Users\FernandoPC\AppData\Roaming\shadps4\patches\InfamousFirstLight.xml`
    - Ativos (`isEnabled="true"`): *Skip intro movie*, *Render resolution 1280x720*, *Disable motion blur*, *Disable depth of field*, *Disable depth blur*
  - Cache de shaders/pipelines: `C:\Users\FernandoPC\AppData\Roaming\shadps4\cache\CUSA00575\` *(sempre limpar após alterar `shader_recompiler` ou `specialization.h`)*
  - Log completo da última execução: `C:\Users\FernandoPC\AppData\Roaming\shadps4\log\shad_log.txt`
  - Screenshots internos e dumps de shader: `C:\Users\FernandoPC\AppData\Roaming\shadps4\screenshots\` e `C:\Users\FernandoPC\AppData\Roaming\shadps4\shader\dumps\`
- **Capturas visuais de referência e diagnóstico:**
  - `C:\Users\FernandoPC\Documents\ShareX\Screenshots\2026-11\msedge_TbpRZ78rMX.png` — referência real do PS4 (tela título correta)
  - `C:\Users\FernandoPC\Documents\ShareX\Screenshots\2026-11\shadPS4_mod_uGZFfNmYrs.png` e `shadPS4_mod_4S6Q97aPSQ.png` — problema antigo de clarão branco/rosa nos cabelos
  - `C:\Users\FernandoPC\Documents\ShareX\Screenshots\2026-11\Taskmgr_xv1cQd4tjU.png` — triângulos pretos temporários na rua (já corrigidos)
  - `C:\Users\FernandoPC\.gemini\antigravity-cli\brain\6f4cae97-6838-4d2d-9d98-2dbf8dd4372e\scratch\test_final_clean.png` — captura limpa da tela título já corrigida

---

## 3. Linha do Tempo do Código e Contornos para o Driver AMD (17 arquivos modificados)

Estado atual verificado via `git -C C:\Users\FernandoPC\Documents\shadps4_source diff`:

### A. Estabilidade de Memória, Sinais e Crash no Boot / Driver AMD
1. **`externals/CMakeLists.txt`**: desativa `imgui_demo.cpp` (`IMGUI_DISABLE_DEMO_WINDOWS`).
2. **`src/core/memory.h`, `src/core/memory.cpp`, `src/core/address_space.cpp`**:
   - Adicionada `GetInitialDirectMemSize()` para dimensionar `BackingSize` de acordo com `IsNeo()` / `IsDevKit()` em vez de reservar sempre `ORBIS_KERNEL_TOTAL_MEM_DEV_PRO`.
   - Em `ClampRangeSize()`, substituído `ASSERT_MSG` ao acessar endereço inválido/não mapeado (como o crash antigo em `0x892`) por `LOG_ERROR` retornando `0`.
3. **`src/core/signals.cpp`**:
   - Exceções C++ (`0xe06d7363`) retornam `EXCEPTION_CONTINUE_SEARCH` para desenrolar `try/catch` normalmente.
   - `LogHostFaultBacktrace()` registra módulo+offset no log.
   - `TrySkipInstruction()` (Zydis) permite recuperação suave (`SHAD_HOST_SOFT_RECOVERY=1`, máx. 8 hits no mesmo RIP / 512 por thread) quando ocorrem `EXCEPTION_ACCESS_VIOLATION` no código do host/driver (ex.: `amdvlk64.dll`).
4. **`src/video_core/amdgpu/liverpool.h`, `src/video_core/amdgpu/liverpool.cpp`**:
   - `GfxReservedSize` ampliado de `2_MB >> 2` para `32_MB >> 2`; `CopyCmdBuffers()` chama `WaitGpuIdle()` e reinicia/cresce `dcb_buffer`/`ccb_buffer` se faltar espaço.

### B. Contornos de Vulkan para Polaris (`amdvlk64.dll 2.0.279`)
5. **`src/video_core/renderer_vulkan/vk_command_recorder.h`**:
   - Converte `pipelineBarrier2()` (`VK_KHR_synchronization2`) para `vkCmdPipelineBarrier()` (Vulkan 1.0) via `StageFlags2To1()` / `AccessFlags2To1()`, filtrando barreiras com `buffer == VK_NULL_HANDLE` ou `image == VK_NULL_HANDLE`. Motivo: bug de ponteiro nulo no `amdvlk64.dll 2.0.279` ao traduzir muitos `VkImageMemoryBarrier2`.
6. **`src/video_core/renderer_vulkan/vk_graphics_pipeline.cpp`, `vk_pipeline_common.h`, `vk_pipeline_cache.cpp`**:
   - Se `createGraphicsPipelineUnique` falhar no driver, registra erro e pula em vez de abortar (`ASSERT_MSG`); `IsValid()` + verificação em `ReadyGraphicsPipeline()`.
   - Na `vk_rasterizer.cpp`, `BindVertexBuffers()` trata `size == 0` retornando `VK_NULL_HANDLE`, e `BindBuffers()` trata `vsharp.base_address < 0x10000` como buffer nulo (`VK_WHOLE_SIZE`).

### C. Correção do Neon Preto (`R11G11B10_FLOAT`)
7. **`src/shader_recompiler/backend/spirv/spirv_emit_context.cpp` (`DefineFloat32ToUfloatM5`)**:
   - **Bug original:** usava `OpBitFieldSExtract(raw_value, 23, 8)` sem subtrair o bias `127`. Qualquer float `>= 2.0f` tinha o bit 7 do expoente enviesado ligado (`>= 128`), virando negativo no extract com sinal e caindo em `is_denorm`, esmagando valores HDR brilhantes (`>= 2.0f`) para quase preto (~`0.00006`), além de não saturar expoente `>= 31`.
   - **Correção:** alterado para `OpBitFieldUExtract - 127` e saturação de overflow para `max_finite`. Neon colorido em gameplay corrigido.

### D. Correção do Clarão Branco nos Cabelos/Moicano (`0x7e39e9d8` / `0x618b4274` / `0xc8e247c8`) e Desempenho
8. **Isolamento:** busca binária e logs isolaram o defeito no fragment shader `0x7e39e9d8` lendo `img[0]` (`1280x720 RGBA16F`), cujos *vertex shaders* (`0x618b4274` e escritores com `0xc8e247c8`) faziam leituras de *storage buffer* desalinhadas (`stride=20`, `adjust=2`).
9. **Bug original no shadPS4:** na RX 590 (`StorageMinAlignment() == 4`), `vk_pipeline_cache.cpp` definia `.needs_buffer_offsets = false`, ignorando `adjust=2`. Mesmo com `true`, `DefineBufferProperties()` fazia `buf_offset >> 2`, descartando os 2 bits baixos (`adjust & 3`).
10. **Tentativas intermediárias descartadas:**
    - Ligar `needs_buffer_offsets = true` globalmente com `if/else` em todos os `LoadBuffer` e `ReadConstBuffer` corrigiu a imagem (`test_final_clean.png`), mas derrubou o desempenho e travou a GPU em 100% (além de ~42 mil gravações síncronas de `LOG_WARNING` no disco).
    - Especializar estaticamente por `vsharp.base_address & 3` (`align_rem`) reduziu GPU para `6.6 ms/frame`, mas causou triângulos pretos na rua (`Taskmgr_xv1cQd4tjU.png`) porque `BufferCache::ObtainBuffer` copia buffers pequenos/reescritos para o `stream_buffer` já alinhado (`adjust == 0`), enquanto o shader assumia `adjust == 2`.
11. **Correção atual em vigor (`spirv_emit_context.cpp`, `emit_spirv_context_get_set.cpp`, `vk_rasterizer.cpp`, `vk_pipeline_cache.cpp`):**
    - `vk_pipeline_cache.cpp`: mantém `.needs_buffer_offsets = instance.StorageMinAlignment() > 4` (`false` na RX 590).
    - `spirv_emit_context.cpp`: habilita `DefineBufferProperties()` e `Alias(PointerType::U32)` (também para `F32`) **apenas quando `profile.needs_buffer_offsets || sw_stage == SwStage::Vertex`** (deixando fragment e compute shaders 100% no caminho rápido).
    - `emit_spirv_context_get_set.cpp`: em `EmitLoadBufferB32xN` para `SwStage::Vertex`, usa `byte_offset` em tempo de execução (`PushData::buf_offsets`) para combinar 2 dwords adjacentes quando `(byte_offset & 3) != 0`; `EmitReadConstBuffer` ficou no caminho rápido escalar; MRTs float zeram `NaN` e saturam apenas `Format16*` em `±65504.0f` (sem o teto temporário `SHADPS4_HDR_CEILING=8.0`).
    - `vk_rasterizer.cpp`: alinha `aligned_range = std::min(AlignUp(size + adjust, 4ULL), buffer->SizeBytes() - offset_aligned)` para `robustBufferAccess2` não zerar os últimos bytes, e moveu o aviso repetitivo `isn't dword aligned` para `LOG_DEBUG`.
    - **Resultado confirmado:** buracos pretos no chão sumiram e cabelos/moicano permanecem limpos.

### E. Sanitização em `EmitImageWrite` (adicionada em sessão anterior)
12. **`src/shader_recompiler/backend/spirv/emit_spirv_image.cpp` (linhas 369-384)**: zera `NaN` e satura todo componente fora de `[-65504.0, +65504.0]` em **qualquer** `OpImageWrite` não inteiro (inclusive imagens `R32f`/`RG32f`).

---

## 4. Problema Atual em Aberto (2026-11-29 08:50–10:39)

**Sintoma relatado:** ao mudar no jogo de **noite para dia**, começa uma **piscada preta rápida e frequente na tela inteira** (incluindo o HUD).

**Evidências observadas no `shad_log.txt` da execução diurna (16.176 linhas):**
- `0` erros de `Swapchain`, `Skipping frame!`, `OutOfDateKHR`, `Flip queue` ou `Graphics pipeline compilation failed`.
- **Diferença noite vs dia no perfilador (`perf_profiler.cpp:368`):**
  - À noite: ~`28–30.6 fps`, `host GPU busy ~28–31 ms/frame`, `draws ~2.7–3.7 us/draw`.
  - Ao mudar para o dia: queda para **`11.7 fps`**, **`host GPU busy 79.7 ms a frame`** (`gpu thread 97%–100% busy`), `draws` saltando para **`19.53 us a draw`** (`66.4 ms` em draws + `23.3 ms` em dispatches), **`gpu wait 7274.3 ms`** e **`readback wait 10350.7 ms`** em janela de 10 s (`Game:Main` gastando até 83–86% do tempo bloqueado em `page faults` / `readbacks`).
- **Configuração atual em `config.json`:** `"present_mode": "Fifo"`, `"readbacks_mode": 2`, `"direct_memory_access_enabled": true`, `"async_shader_compile": false`, `"rcas_enabled": true`.

### Hipóteses principais a testar na retomada
1. **Shader diurno `cs` (Compute) ou `fs` (Fragment) com buffer desalinhado (`adjust % 4 != 0`):** como a correção atual só ativa `DefineBufferProperties()` para `SwStage::Vertex` e rebaixou o log em `vk_rasterizer.cpp:1070` para `LOG_DEBUG`, um shader exclusivo do dia (auto-exposição, céu, sombra ou pós-processo) em `cs` ou `fs` pode estar lendo lixo sem aparecer no log.
2. **Efeitos colaterais de `EmitImageWrite` clampado a `±65504.0` em imagens `R32f`/`R11G11B10_FLOAT`** ou `NaN`/auto-exposição diurna sob luz solar forte.
3. **`present_mode: "Fifo"` + `readbacks_mode: 2` com GPU saturada a ~11 FPS / `100–130 ms` por quadro** ou interação do tradutor `pipelineBarrier2 -> pipelineBarrier` em `vk_command_recorder.h`.
