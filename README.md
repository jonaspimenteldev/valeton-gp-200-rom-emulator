# Valeton GP-200 — Visual ROM Emulator
# Valeton GP-200 ROM Emulator

> Emulador visual desktop em tempo real para testar firmwares oficiais e customizados da pedaleira **Valeton GP-200 (NXP i.MX RT1062 — ARM Cortex-M7)** diretamente no PC antes de gravar no hardware.
> **Ferramenta voltada para desenvolvedores** de firmware, mods, patches e traduções da pedaleira **Valeton GP-200 (NXP i.MX RT1062 — ARM Cortex-M7)**. Execute, inspecione e valide ROMs oficiais ou customizadas diretamente no PC antes de gravar no hardware real.

![Status](https://img.shields.io/badge/Status-BETA-F59E0B?style=flat-square)
![Audience](https://img.shields.io/badge/Focus-Firmware%20Developers-8B5CF6?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0A84FF?style=flat-square)
![Target](https://img.shields.io/badge/Target-Valeton%20GP--200%20V1.8.2-22C55E?style=flat-square)
![Distribution](https://img.shields.io/badge/Download-GitHub%20Releases-3B82F6?style=flat-square)
![Releases](https://img.shields.io/badge/Download-GitHub%20Releases-3B82F6?style=flat-square)

> [!WARNING]
> **Projeto em fase BETA:** o **Valeton GP-200 ROM Emulator** (`valeton-gp-200-rom-emulator`) ainda está em desenvolvimento ativo. Alguns periféricos de hardware (como processamento de áudio DSP real e USB MIDI) são simulados/mockados e podem ocorrer comportamentos inesperados ou crashes em mods específicos.  
> Encontrou um bug ou travamento? **[Abra uma Issue aqui](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/issues/new)** para ajudar a evoluir a ferramenta!

<!-- Substitua pelo print da sua aplicação após subir a imagem em assets/preview.png -->
![Valeton GP-200 Visual ROM Emulator](assets/preview.png)
<!-- ![Valeton GP-200 ROM Emulator](assets/preview.png) -->

---

## Para quem é esta ferramenta?

O **Valeton GP-200 ROM Emulator** foi criado com foco na comunidade de **desenvolvedores e pesquisadores de reverse engineering** da GP-200:

- **Testar mods e patches de firmware com segurança:** valide alterações em Thumb-2/Cortex-M7, traduções de strings, novas telas e ajustes de lógica sem precisar fazer flash via USB na pedaleira a cada compilação.
- **Inspecionar memória e registradores ao vivo:** acompanhe `PC`, `LR`, `SP`, `BPM Global`, `Preset BPM`, endereço de framebuffer `eLCDIF` e flags da struct `g_state` (`0x2025_F370`) em tempo real.
- **Depurar eventos e periféricos:** visualize logs filtráveis de `Boot`, `MMIO`, `DSP`, `Input` e `Crash` diretamente no **Painel Dev**.

---

## Download

Baixe a versão mais recente (`.exe` portátil para Windows x64) na aba **[Releases](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/releases/latest)**:

1. Baixe o arquivo `gp200-emu.exe` (ou `.zip`).
2. Execute o aplicativo — **não precisa instalar nada**.
3. Clique em **Abrir ROM** e selecione o arquivo de firmware `.bin` da Valeton GP-200 (ex.: `GP-200_USB_Firmware_V1.8.2.bin`).
3. Clique em **Abrir ROM** e selecione o arquivo de firmware `.bin` da Valeton GP-200 (ex.: `GP-200_USB_Firmware_V1.8.2.bin` ou sua ROM customizada).

> **Importante:** Este projeto **não distribui** arquivos de firmware proprietários (`.bin`). Você deve obter o firmware oficial diretamente no site da Valeton ou utilizar sua própria ROM modificada.
> [!IMPORTANT]
> Este repositório **não distribui** arquivos de firmware proprietários (`.bin`). Você deve obter o firmware oficial diretamente no site da Valeton ou utilizar sua própria ROM modificada.

---

## Principais Recursos

- **Execução real do firmware ARM Cortex-M7:** emula o bootloader e o aplicativo principal da GP-200 (FPU Cortex-M7, eLCDIF `480×272` ARGB8888, FlexSPI 8 MB NOR Flash virtual, SysTick, GPIO e fila de eventos de UI).
- **Execução real do firmware ARM Cortex-M7:** emula o bootloader e o aplicativo principal da GP-200 (FPU Cortex-M7, eLCDIF `480×272` ARGB8888, FlexSPI 8 MB NOR Flash virtual, SysTick, GPIO e fila circular de eventos de UI em `0x803D_CE08`).
- **Faceplate 3D interativo em tempo real:** tela LCD ao vivo, 8 footswitches com anéis de LED, 10 botões de módulo (`PRE` a `RVB`), 11 knobs/encoders (`PARA`, `MASTER`, `Quick 1–3`, seção de AMP) e pedal de expressão (`EXP 1/2`).
- **Press-and-Hold fiel à pedaleira:**
  - Segurar **`TAP`** por `0,6s` (ou clique direito) abre o **Afinador (Tuner)**.
  - Segurar **`CTRL`** por `0,6s` (ou clique direito) abre o **Looper**.
  - Segurar qualquer botão de módulo (`PRE..RVB`) alterna o bypass (`ON/OFF`).
- **Banco de efeitos, presets e CABs virtuais:** pré-carrega o banco de efeitos da própria ROM, 128 presets de fábrica (`01-A` .. `32-D`) e 24 CABs virtuais (ou carrega um dump real de 8 MB da Flash NOR via `gp200_nvram.bin`).
- **Painel Dev (lateral esquerdo, recolhível):** inspetor de registradores Cortex-M7 (`PC`, `LR`, `SP`), monitoramento de `BPM Global` / `Preset BPM` / flags de RAM (`0x2025_F370`), simulador de frequência do afinador e console de logs filtrável (`Boot`, `MMIO`, `DSP`, `Input`, `Crash`).
- **Banco de efeitos, presets e CABs virtuais:** pré-carrega o banco de efeitos da própria ROM, 128 presets de fábrica (`01-A` .. `32-D`) e 24 CABs virtuais — ou carrega um dump real de 8 MB da Flash NOR via `gp200_nvram.bin`.
- **Painel Dev (lateral esquerdo, recolhível):** inspetor Cortex-M7 & RAM, KPIs de BPM, simulador de frequência do afinador e console de logs virtualizado com filtros (`Boot`, `MMIO`, `DSP`, `Input`, `Crash`).

---

## Controles e Atalhos

### Mouse
| Controle | Ação |
| :--- | :--- |
| **Footswitches (`BANK-`, `BANK+`, `CTRL`, `TAP`, `A`–`D`)** | Clique esquerdo = toque curto · Segurar `0,6s` ou clique direito = **Hold** |
| **Botões de Módulo (`PRE`–`RVB`)** | Clique esquerdo = editar módulo · Segurar `0,6s` ou clique direito = **ON/OFF** |
| **Knob `PARA`** | Arrastar verticalmente / scroll = girar · Clique esquerdo = confirmar/selecionar · Clique direito = Hold |
| **Knobs (`Quick 1–3`, `VOLUME`..`TREBLE`, `MASTER`)** | Arrastar verticalmente ou scroll do mouse |
| **Pedal de Expressão (`EXP`)** | Arrastar verticalmente ou scroll · Duplo clique = **Toe Switch** (`EXP 1` / `EXP 2`) |

### Teclado
| Tecla | Footswitch |
| :--- | :--- |
| `1` / `2` | `BANK-` / `BANK+` |
| `3` / `4` | `CTRL` / `TAP` |
| `Q` / `W` / `E` / `R` | `A` / `B` / `C` / `D` |

---

## Reportar Problemas e Sugestões (Issues)

Como a ferramenta está em **fase BETA**, o feedback de outros desenvolvedores é fundamental! Se você encontrar algum bug, crash de emulação, periférico não mapeado ou tiver ideias de recursos para depuração:

- Abra uma **[Nova Issue](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/issues/new)** ou consulte as **[Issues abertas](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/issues)**.
- Se possível, inclua na descrição:
  1. Versão do emulador (tag da Release) e versão da ROM testada (ex.: `V1.8.2` stock ou mod específico).
  2. Logs da aba **Crash** / **MMIO** do Painel Dev (incluindo `PC`, `LR`, `SP`).
  3. Passos para reproduzir o problema (e print da tela, se ajudar).

---

## Requisitos

- **Sistema Operacional:** Windows 10 ou Windows 11 (64-bit)
- **GPU:** Suporte a OpenGL 3.2+ (qualquer placa integrada moderna)
- **Firmware:** Arquivo `.bin` compatível com a Valeton GP-200 (`V1.8.2`)

---

## Aviso Legal

Este é um projeto independente criado para fins educacionais, de pesquisa e desenvolvimento de mods de firmware. **Valeton** e **GP-200** são marcas registradas de seus respectivos proprietários. Nenhum arquivo binário ou firmware oficial é incluído ou distribuído neste repositório.
