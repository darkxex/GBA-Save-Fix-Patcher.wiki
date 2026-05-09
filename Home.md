# GBA Save Fix Patcher - Documentation

Welcome to the **GBA Save Fix Patcher** documentation. This tool applies security patches to Game Boy Advance ROMs to improve compatibility and stability of the save system.

---

## 📚 Documentation Available

Choose your preferred language to view the complete execution flow explanation:

### 🇪🇸 Español (Spanish)

**Explicación del Flujo de Ejecución - GBA Save Fix Patcher**

Documentación completa en español que detalla todos los pasos que ejecuta el programa, incluyendo fragmentos de código C# y ejemplos de salida.

👉 [**Explicación-del-Flujo-de-Ejecución-‐-GBA-Save-Fix-Patcher**](Explicación-del-Flujo-de-Ejecución-‐-GBA-Save-Fix-Patcher)

**Contenido:**
- Análisis de parámetros
- Ejecución sin argumentos
- Ejecución con archivo .gba
- Pasos de ejecución detallados (Validación, SRAM patches, Battery patches, etc.)
- Funciones auxiliares clave
- Diagrama de flujo visual
- Ejemplos de salida completa
- Tipos de flash soportados
- Información técnica
- Casos de error comunes

---

### 🇬🇧 English

**GBA Save Fix Patcher - Execution Flow Explanation**

Complete documentation in English detailing all the steps the program executes, including C# code snippets and output examples.

👉 [**GBA-Save-Fix-Patcher-‐-Execution-Flow-Explanation**](GBA-Save-Fix-Patcher-‐-Execution-Flow-Explanation)

**Contents:**
- Parameter Analysis
- Execution Without Arguments
- Execution With .gba File
- Detailed Execution Steps (Validation, SRAM patches, Battery patches, etc.)
- Key Helper Functions
- Visual Flow Chart
- Complete Output Example
- Supported Flash Types
- Technical Information
- Common Error Cases

---

## 🚀 Quick Start

### Basic Usage

```bash
GBASaveFixPatcher.exe game.gba
```

This applies both SRAM and Battery patches automatically (equivalent to `--sram --battery --auto`).

### With Options

```bash
# Only SRAM patches
GBASaveFixPatcher.exe game.gba --sram

# Only Battery patches (keypad mode)
GBASaveFixPatcher.exe game.gba --battery --keypad

# Both patches with keypad mode
GBASaveFixPatcher.exe game.gba --keypad
```

### Available Options

| Option | Effect |
|--------|--------|
| `--sram` | Apply SRAM patches only |
| `--battery` | Apply battery patches only |
| `--keypad` | Use keypad mode for battery (L+R+Start+Select to save) |
| `--auto` | Use auto detection mode (default) |

---

## 📋 What the Program Does

### SRAM Patches
Detects the flash memory type in the ROM and applies appropriate patches to improve SRAM (Static RAM) compatibility. Supports 10+ different flash types including:
- FLASH1M_V102, FLASH1M_V103
- FLASH512
- FLASH_V120 through FLASH_V126
- EEPROM_V120 through EEPROM_V126

### Battery Patches
Injects a custom payload into the ROM that:
- Handles battery-backed save operations
- Supports automatic detection (auto mode) or manual keypad activation (keypad mode)
- Patches write functions (SRAM, EEPROM, Flash)
- Modifies ROM entry point to intercept save operations

---

## 📁 Output Files

The patched ROM is saved with a suffix indicating which patches were applied:

- `_ready_auto.gba` - SRAM + Battery (auto mode)
- `_ready_keypad.gba` - SRAM + Battery (keypad mode)
- `_sram_only.gba` - SRAM patches only
- `_battery_auto.gba` - Battery patches only (auto mode)
- `_battery_keypad.gba` - Battery patches only (keypad mode)

---

## ⚙️ Technical Details

### ROM Requirements
- **Format:** GBA ROM file (.gba extension)
- **Maximum Size:** 32 MB (0x2000000 bytes)
- **Alignment:** 256 KB (0x40000 bytes) - auto-expanded if needed

### Patch Information
- **Payload Size:** 2160 bytes (0x870)
- **SRAM Size:** 0x8000 (32 KB)
- **EEPROM Size:** 0x2000 (8 KB)
- **Flash Sizes:** 0x10000 (64 KB) to 0x20000 (128 KB)

### Memory Mapping
- **GBA ROM Base:** 0x08000000
- **Entry Point Calculation:** 0x08000000 + 8 + (offset_in_rom)

---

## 🔍 Troubleshooting

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `ROM file not found` | File doesn't exist | Check the correct file path |
| `File must be a .gba file` | Wrong extension | Use a file with .gba extension |
| `ROM file too large` | ROM > 32MB | Use a valid ROM size |
| `ROM already patched!` | Signature detected | ROM already has patches applied |
| `ROM too small to install payload` | No free space | Program auto-expands ROM if possible |

---

## 🙏 Credits

- **Batteryless Patch:** [metroid-maniac/gba-auto-batteryless-patcher](https://github.com/metroid-maniac/gba-auto-batteryless-patcher)
- **SRAM Patch:** [bbsan2k/Flash1M_Repro_SRAM_Patcher](https://github.com/bbsan2k/Flash1M_Repro_SRAM_Patcher)
- **JavaScript Base:** [gbarompatcher.com](https://gbarompatcher.com/script.js)
- **Project Repository:** [darkxex/GBA-Save-Fix-Patcher](https://github.com/darkxex/GBA-Save-Fix-Patcher)

---

## 📖 How to Use This Documentation

1. **Choose your language:** Select either the Spanish or English documentation above
2. **Read the overview:** Start with the Parameter Analysis section
3. **Follow the execution flow:** Step through the detailed execution steps
4. **Reference the code:** Look at the C# code snippets for implementation details
5. **Check examples:** Review the complete output example to see what to expect

---

## 🔗 Related Resources

- Game Boy Advance Technical Documentation
- ARM Assembly Language Reference
- THUMB Instruction Set
- GBA Flash Memory Specifications

---

**Last Updated:** May 8, 2026

For more information, visit the [GitHub Repository](https://github.com/darkxex/GBA-Save-Fix-Patcher)
