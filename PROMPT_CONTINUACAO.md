# Prompt para Continuação — shadPS4 / inFAMOUS First Light (RX 590 GME)

Copie e cole o bloco abaixo em uma nova conversa para continuar exatamente de onde paramos:

```text
Estou depurando e corrigindo o jogo inFAMOUS First Light (CUSA00575, v01.04) no emulador shadPS4 v0.19.1 WIP (fork `cbc9a01-dirty`) rodando em Windows 11 Pro, Ryzen 5 5500, 16 GB RAM e GPU AMD Radeon RX 590 GME (Polaris, driver proprietário AMD 2.0.279 / `amdvlk64.dll`, Vulkan 1.3.260, `StorageMinAlignment() == 4`).

Leia primeiro o dossiê completo em:
C:\Users\FernandoPC\Documents\infamous\DOSSIE_TECNICO_SHADPS4.md

### Localização exata de todas as pastas e arquivos
- Pasta do jogo e executável ativo: `C:\Users\FernandoPC\Documents\infamous\` (`eboot.bin`, `shadPS4_mod.exe`, launcher `iniciar_jogo.bat`)
- Código-fonte do shadPS4 (17 arquivos modificados vs `HEAD`): `C:\Users\FernandoPC\Documents\shadps4_source\`
- Diretório de build: `C:\Users\FernandoPC\Documents\shadps4_source\build\`
- Ferramentas e script de compilação: `C:\Users\FernandoPC\Documents\build_tools\run_link.bat` (chama `vcvars64.bat` + `ninja -v shadps4.exe`; após compilar, copiar `build\shadps4.exe` para `C:\Users\FernandoPC\Documents\infamous\shadPS4_mod.exe`)
- Configurações, patches, cache e log:
  - `C:\Users\FernandoPC\AppData\Roaming\shadps4\config.json`
  - `C:\Users\FernandoPC\AppData\Roaming\shadps4\patches\InfamousFirstLight.xml`
  - `C:\Users\FernandoPC\AppData\Roaming\shadps4\cache\CUSA00575\` (limpar sempre que alterar shader_recompiler)
  - `C:\Users\FernandoPC\AppData\Roaming\shadps4\log\shad_log.txt`
- Dumps e screenshots:
  - `C:\Users\FernandoPC\AppData\Roaming\shadps4\shader\dumps\`
  - `C:\Users\FernandoPC\AppData\Roaming\shadps4\screenshots\`
  - `C:\Users\FernandoPC\Documents\ShareX\Screenshots\2026-11\` (referência PS4 real: `msedge_TbpRZ78rMX.png`)

### O que JÁ está resolvido (NÃO regredir!)
1. Boot estável sem crash `0x892` / `amdvlk64.dll` (`memory.cpp`, `address_space.cpp`, `signals.cpp`, `liverpool.cpp`, `vk_command_recorder.h`, `vk_graphics_pipeline.cpp`).
2. Neon colorido corrigido em `spirv_emit_context.cpp` (`DefineFloat32ToUfloatM5`: `OpBitFieldUExtract - 127` + clamp de overflow).
3. Clarão branco nos cabelos da Fetch e moicano do Brent (`0x7e39e9d8` / `0x618b4274` / `0xc8e247c8`) e triângulos pretos no asfalto corrigidos usando `PushData::buf_offsets` em tempo de execução (`EmitLoadBufferB32xN`) apenas para `SwStage::Vertex` (não usar `base_address & 3` estático por causa do `stream_buffer` alinhado, e não colocar `if/else` em `EmitReadConstBuffer` ou shaders de fragmento para não travar a GPU em 100%).

### Problema ATUAL para resolver agora
Quando o jogo muda de **noite para dia**, começa uma **piscada preta rápida e frequente na tela inteira** (incluindo o HUD), e no `shad_log.txt` o FPS cai de ~30 para **11.7 fps** (`host GPU busy 79.7 ms/frame`, `draws` sobem de ~3 us para `19.53 us`, `readback wait 10350.7 ms` em 10 s), com `0` erros de Swapchain/pipeline no log.

### Próximos passos sugeridos
1. Verificar com o usuário o teste de `"present_mode": "Mailbox"` (e comparar `"readbacks_mode": 1` vs `2` em `config.json`).
2. Se persistir a piscada preta diurna, adicionar log único por hash em `vk_rasterizer.cpp:BindBuffers` caso algum shader não-Vertex (`cs` ou `fs`) dispare `adjust % 4 != 0` durante o dia, e revisar `emit_spirv_image.cpp:EmitImageWrite` (clamp global `±65504.0` em imagens `R32f`) e `vk_command_recorder.h` (`pipelineBarrier2 -> pipelineBarrier`).
3. Responda sempre em português (Brasil), direto ao ponto, compilando com `run_link.bat` e atualizando `C:\Users\FernandoPC\Documents\infamous\shadPS4_mod.exe`.
```
