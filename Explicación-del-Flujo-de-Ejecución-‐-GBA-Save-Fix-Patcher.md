## Descripción General
El programa **GBA Save Fix Patcher** es una herramienta que aplica parches de seguridad a ROMs de Game Boy Advance para mejorar la compatibilidad y estabilidad del sistema de guardado. Existen dos tipos de parches: **SRAM patches** y **Battery patches**.

## Análisis de Parámetros

Cuando se ejecuta con un archivo .gba, el programa analiza los parámetros:

**Código:**
```csharp
private void PatchROM(string romPath, string[] args)
{
    // Parse arguments
    bool applySram = args.Contains("--sram");
    bool applyBattery = args.Contains("--battery");
    string batteryMode = args.Contains("--keypad") ? "keypad" : "auto";

    // If no specific options provided, apply both
    if (!applySram && !applyBattery)
    {
        applySram = true;
        applyBattery = true;
    }

    // ... resto del código
}
```

**Decisión automática:**
- Si **NO** se especifican `--sram` ni `--battery`, se aplican AMBOS automáticamente
- La ejecución de `GBASaveFixPatcher.exe game.gba` es equivalente a `GBASaveFixPatcher.exe game.gba --sram --battery --auto`

**Tabla de Parámetros:**

| Comando | applySram | applyBattery | batteryMode | Resultado |
|---------|-----------|--------------|-------------|-----------|
| `game.gba` | true | true | "auto" | SRAM + Battery (auto) |
| `game.gba --sram` | true | false | "auto" | Solo SRAM |
| `game.gba --battery` | false | true | "auto" | Solo Battery (auto) |
| `game.gba --keypad` | true | true | "keypad" | SRAM + Battery (keypad) |
| `game.gba --battery --keypad` | false | true | "keypad" | Solo Battery (keypad) |

---

## Ejecución sin Argumentos

### Caso 1: Sin parámetros
```bash
GBASaveFixPatcher.exe
```

**Resultado:** Se muestra el mensaje de uso y el programa finaliza sin hacer nada.

**Código ejecutado:**
```csharp
static void Main(string[] args)
{
    if (args.Length == 0)
    {
        PrintUsage();  // Muestra el mensaje de uso
        return;        // Termina el programa
    }
    // ... resto del código
}
```

**Salida en consola:**
```
GBA Save Fix Patcher - Applies SRAM and Battery patches

Usage:
  GBASaveFixPatcher.exe <rom_file> [options]

Options:
  --sram         Apply SRAM patches
  --battery      Apply battery patches
  --keypad       Use keypad mode for battery (default: auto)
  --auto         Use auto detection mode for battery

Examples:
  GBASaveFixPatcher.exe game.gba
  GBASaveFixPatcher.exe game.gba --keypad
  ...
```

---

## Ejecución con un archivo .gba sin opciones

### Caso 2: Con archivo .gba pero sin opciones específicas
```bash
GBASaveFixPatcher.exe game.gba
```

**Resultado:** Se aplican AMBOS parches (SRAM y Battery) automáticamente.

### Pasos de Ejecución Detallados:

#### **1. Validación y Carga del ROM**

```
Loading ROM: C:\path\to\game.gba
ROM size: 16.00 MB
```

**Código ejecutado:**
```csharp
string romPath = args[0];

if (!File.Exists(romPath))
{
    Console.WriteLine($"Error: ROM file not found: {romPath}");
    return;
}

if (!romPath.ToLower().EndsWith(".gba"))
{
    Console.WriteLine("Error: File must be a .gba file");
    return;
}

var patcher = new GBASaveFixPatcher();
patcher.PatchROM(romPath, args);
```

**En el método PatchROM:**
```csharp
Console.WriteLine($"Loading ROM: {romPath}");
byte[] romData = File.ReadAllBytes(romPath);
Console.WriteLine($"ROM size: {romData.Length / (1024 * 1024.0):F2} MB");

// Validar ROM size
if (romData.Length > 0x02000000)
{
    throw new Exception("ROM file too large (max 32MB)");
}
```

**Lo que hace:**
- Se verifica que el archivo existe
- Se verifica que tiene extensión `.gba`
- Se verifica que el tamaño no excede 32 MB (máximo permitido)
- Se carga el contenido completo del ROM en memoria

#### **2. Aplicación de Parches SRAM**

```
Applying SRAM patches...
```

**Código ejecutado en PatchROM:**
```csharp
if (applySram)
{
    Console.WriteLine("Applying SRAM patches...");
    romData = ApplySramPatches(romData);
    Console.WriteLine("SRAM patches applied successfully");
}
```

**Método ApplySramPatches:**
```csharp
private byte[] ApplySramPatches(byte[] fileData)
{
    InitializePatterns();  // Inicializa los patrones de flash

    Console.WriteLine("Searching for flash pattern...");
    var flashPattern = GetFlashPattern(fileData);  // Busca el tipo de flash
    byte[] patchedData = (byte[])fileData.Clone();

    if (flashPattern != null)
    {
        Console.WriteLine($"Found flash type: {flashPattern.FlashType}");
        patchedData = ApplyPatches(patchedData, flashPattern);
        Console.WriteLine($"SRAM patches applied for: {flashPattern.FlashType}");
    }
    else
    {
        Console.WriteLine("No SRAM patterns found - ROM may already use SRAM");
    }

    return patchedData;
}
```

**Búsqueda de patrón Flash:**
```csharp
private FlashPatternInfo GetFlashPattern(byte[] data)
{
    foreach (var flashPattern in flashPatterns)
    {
        int position = GetPosition(data, flashPattern.IdentPattern.Pattern);
        if (position != -1)
        {
            Console.WriteLine($"Flash type identified: {flashPattern.FlashType}");
            return flashPattern;
        }
    }
    return null;
}
```

**Aplicación de parches:**
```csharp
private byte[] ApplyPatches(byte[] data, FlashPatternInfo flashPattern)
{
    byte[] patchedData = (byte[])data.Clone();

    for (int i = 0; i < flashPattern.PatchCount; i++)
    {
        var patch = flashPattern.Patches[i];
        int position = GetPosition(patchedData, patch.Marker.Pattern);

        if (position != -1)
        {
            Console.WriteLine($"Applying patch {i + 1} at position 0x{position:X}");
            Array.Copy(patch.Replace.Pattern, 0, patchedData, position, patch.Replace.PatternLength);
        }
        else
        {
            Console.WriteLine($"Warning: Didn't find pattern #{i + 1} for {flashPattern.FlashType}");
        }
    }

    return patchedData;
}
```

**Proceso:**
1. **Búsqueda de patrón Flash**
   - El programa busca identificadores de tipo de flash en el ROM
   - Los tipos soportados incluyen: `FLASH1M_V102`, `FLASH1M_V103`, `FLASH512`, `FLASH_V120`, `FLASH_V121`, `FLASH_V123-126`, `EEPROM_V120-126`

2. **Identificación encontrada (Ejemplo)**
   ```
   Flash type identified: FLASH1M_V102
   ```

3. **Aplicación de parches específicos**
   ```
   Applying patch 1 at position 0x1A2F4C
   Applying patch 2 at position 0x1B5000
   Applying patch 3 at position 0x1B7F80
   ...
   SRAM patches applied successfully
   ```

   - Se aplican entre 3-7 parches dependiendo del tipo de flash encontrado
   - Cada parche reemplaza patrones de bytes específicos en el ROM

#### **3. Aplicación de Parches de Batería**

```
Applying battery patches (mode: auto)...
```

**Código ejecutado en PatchROM:**
```csharp
if (applyBattery)
{
    Console.WriteLine($"Applying battery patches (mode: {batteryMode})...");
    romData = ApplyBatteryPatches(romData, batteryMode);
    Console.WriteLine("Battery patches applied successfully");
}
```

**Subpaso 3.1: Validación y Alineamiento de ROM**

```
Payload will be injected at 0x1000000
```

**Código:**
```csharp
private byte[] ApplyBatteryPatches(byte[] romData, string batteryMode)
{
    InitializePatterns();

    int romSize = romData.Length;

    const int MAX_ROM_SIZE = 0x02000000; // 32MB
    if (romSize > MAX_ROM_SIZE)
    {
        throw new Exception($"ROM too large ({romSize} bytes). Max size is {MAX_ROM_SIZE} bytes.");
    }

    const int ALIGNMENT = 0x40000; // 256KB

    if (romSize % ALIGNMENT != 0)
    {
        Console.WriteLine("ROM has been trimmed and is misaligned. Padding to 256KB alignment.");
        int originalSize = romSize;
        romSize = ((romSize / ALIGNMENT) + 1) * ALIGNMENT;

        if (romSize > MAX_ROM_SIZE)
        {
            throw new Exception($"ROM too large after padding ({romSize} bytes). Max size is {MAX_ROM_SIZE} bytes.");
        }

        byte[] paddedRomData = new byte[romSize];
        for (int i = 0; i < paddedRomData.Length; i++)
            paddedRomData[i] = 0xFF;
        Array.Copy(romData, paddedRomData, originalSize);
        romData = paddedRomData;
    }
    
    // ... resto del código
}
```

- Se verifica que el ROM esté alineado a 256KB (0x40000)
- Si no está alineado, se expande automáticamente

**Subpaso 3.2: Búsqueda de Ubicación para el Payload**

```
ROM too small to install payload.
Expanding ROM.
ROM expanded to 0x2000000 bytes. Payload will be injected at 0x1F40000
```

**Código:**
```csharp
// Find location to insert payload
int payloadBase = -1;
const int calculationPayloadLen = 2160;

for (int i = romSize - ALIGNMENT - calculationPayloadLen; i >= 0; i -= ALIGNMENT)
{
    bool isAllZeroes = true;
    bool isAllOnes = true;

    for (int j = 0; j < ALIGNMENT + calculationPayloadLen; j++)
    {
        if (i + j >= romSize)
        {
            isAllZeroes = false;
            isAllOnes = false;
            break;
        }

        if (romData[i + j] != 0)
            isAllZeroes = false;
        if (romData[i + j] != 0xFF)
            isAllOnes = false;
    }

    if (isAllZeroes || isAllOnes)
    {
        payloadBase = i;
        break;
    }
}

if (payloadBase == -1)
{
    Console.WriteLine("ROM too small to install payload.");
    
    // Check if we can expand the ROM
    if (romSize + ALIGNMENT * 2 > MAX_ROM_SIZE)
    {
        throw new Exception("ROM already max size. Cannot expand. Cannot install payload.");
    }

    Console.WriteLine("Expanding ROM.");
    int originalSize = romSize;
    romSize += ALIGNMENT * 2;
    byte[] expandedRomData = new byte[romSize];
    for (int k = 0; k < expandedRomData.Length; k++)
        expandedRomData[k] = 0xFF;
    
    Array.Copy(romData, expandedRomData, originalSize);
    romData = expandedRomData;

    payloadBase = romSize - ALIGNMENT - calculationPayloadLen;
    Console.WriteLine($"ROM expanded to 0x{romSize:X} bytes. Payload will be injected at 0x{payloadBase:X}");
}
else
{
    Console.WriteLine($"Payload will be injected at 0x{payloadBase:X}");
}
```

- Busca una sección de ROM con 256KB de bytes iguales (todos 0x00 o todos 0xFF)
- Si no encuentra espacio, expande el ROM automáticamente

**Subpaso 3.3: Parches del Manejador de IRQ**

```
Found IRQ handler reference at 0xFFC00, patching
```

**Código:**
```csharp
// Patch IRQ handler address references
byte[] oldIrqAddr = new byte[] { 0xfc, 0x7f, 0x00, 0x03 };
byte[] newIrqAddr = new byte[] { 0xf4, 0x7f, 0x00, 0x03 };
int foundIrq = 0;

for (int i = 0; i <= romSize - oldIrqAddr.Length; i += 4)
{
    if (FindBytes(romData.Skip(i).Take(oldIrqAddr.Length).ToArray(), oldIrqAddr) == 0)
    {
        foundIrq++;
        Console.WriteLine($"Found IRQ handler reference at 0x{i:X}, patching");
        Array.Copy(newIrqAddr, 0, romData, i, newIrqAddr.Length);
    }
}
```

- Busca y modifica referencias al manejador de interrupciones
- Cambia: `0x03007FFC` → `0x03007FF4`

**Subpaso 3.4: Inyección del Payload**

```
Payload injected at 0x1F40000
```

**Código:**
```csharp
// Insert payload (only first 2160 bytes, matching JavaScript behavior)
Array.Copy(embeddedPayloadBin, 0, romData, payloadBase, calculationPayloadLen);

Console.WriteLine($"Payload injected at 0x{payloadBase:X}");
```

- Se inserta un payload de código máquina (2160 bytes) en la ubicación encontrada

**Subpaso 3.5: Parches del Punto de Entrada**

```
Original entrypoint instruction: 0xEA123456, offset: 0x123456, address: 0x08123456
New entrypoint address: 0x08F40000
```

**Código:**
```csharp
// Patch the ROM entrypoint to jump to the payload
uint originalEntrypointInstruction = BitConverter.ToUInt32(romData, 0);
uint originalEntrypointOffset = (originalEntrypointInstruction & 0x00FFFFFF) << 2;
uint originalEntrypointAddress = 0x08000000 + 8 + originalEntrypointOffset;

Console.WriteLine($"Original entrypoint instruction: 0x{originalEntrypointInstruction:X8}, offset: 0x{originalEntrypointOffset:X}, address: 0x{originalEntrypointAddress:X}");

// Write original entrypoint to payload
Array.Copy(BitConverter.GetBytes(originalEntrypointAddress), 0, romData, payloadBase + PAYLOAD_OFFSETS["ORIGINAL_ENTRYPOINT_ADDR"], 4);

// Set flush mode
int flushMode = batteryMode == "auto" ? 0 : 1;
Array.Copy(BitConverter.GetBytes(flushMode), 0, romData, payloadBase + PAYLOAD_OFFSETS["FLUSH_MODE"], 4);
Console.WriteLine($"Selected mode: {(flushMode == 0 ? "Auto" : "Keypad")}");

// Calculate new entrypoint address
uint patchedEntrypointOffset = BitConverter.ToUInt32(embeddedPayloadBin, PAYLOAD_OFFSETS["PATCHED_ENTRYPOINT"]);
uint newEntrypointAddress = 0x08000000 + (uint)payloadBase + patchedEntrypointOffset;
Console.WriteLine($"New entrypoint address: 0x{newEntrypointAddress:X}");

// Patch ROM entrypoint (ARM branch instruction)
uint newEntrypointOffsetEncoded = (newEntrypointAddress - 0x08000008) >> 2;
uint newBranchInstruction = 0xea000000 | newEntrypointOffsetEncoded;
Array.Copy(BitConverter.GetBytes(newBranchInstruction), 0, romData, 0, 4);
```

- Se reemplaza la instrucción de rama del ROM para apuntar al código del payload
- La instrucción es: `0xEAxxxxxx` (ARM branch instruction)

**Subpaso 3.6: Búsqueda y Parches de Funciones de Escritura**

```
WriteSram identified at offset 0x2A0F4, patching
Save size set to 0x8000
Patched Thumb function at 0x2A0F4 to jump to 0x08F40123
```

**Código:**
```csharp
bool foundWriteLocation = false;

for (int i = 0; i <= romSize - 64; i += 2)
{
    byte[] signatureMatch = null;
    string patchType = null;
    uint saveSize = 0;
    int patchOffset = 0;
    int payloadHookOffset = 0;

    // Check for each signature
    if (MatchesSignature(romData, i, writeSramSignature))
    {
        patchType = "thumb";
        saveSize = 0x8000;
        patchOffset = 0;
        payloadHookOffset = PAYLOAD_OFFSETS["WRITE_SRAM_PATCHED"];
        Console.WriteLine($"WriteSram identified at offset 0x{i:X}, patching");
    }
    else if (MatchesSignature(romData, i, writeEepromSignature))
    {
        patchType = "thumb";
        saveSize = 0x2000;
        patchOffset = 0;
        payloadHookOffset = PAYLOAD_OFFSETS["WRITE_EEPROM_PATCHED"];
        Console.WriteLine($"EEPROM write identified at offset 0x{i:X}, patching");
    }
    else if (MatchesSignature(romData, i, writeFlashSignature))
    {
        patchType = "thumb";
        saveSize = 0x10000;
        patchOffset = 0;
        payloadHookOffset = PAYLOAD_OFFSETS["WRITE_FLASH_PATCHED"];
        Console.WriteLine($"Flash write 1 identified at offset 0x{i:X}, patching");
    }
    // ... más tipos de firmas

    if (patchType != null)
    {
        foundWriteLocation = true;
        
        // Set save size
        Array.Copy(BitConverter.GetBytes((uint)saveSize), 0, romData, payloadBase + PAYLOAD_OFFSETS["SAVE_SIZE"], 4);
        Console.WriteLine($"Save size set to 0x{saveSize:X}");

        if (flushMode == 0) // Only patch in auto mode
        {
            if (patchType == "thumb")
            {
                Array.Copy(thumbBranchThunk, 0, romData, i + patchOffset, thumbBranchThunk.Length);
                uint jumpAddress = 0x08000000 + (uint)payloadBase + BitConverter.ToUInt32(embeddedPayloadBin, payloadHookOffset);
                Array.Copy(BitConverter.GetBytes(jumpAddress), 0, romData, i + patchOffset + thumbBranchThunk.Length, 4);
                Console.WriteLine($"Patched Thumb function at 0x{i + patchOffset:X} to jump to 0x{jumpAddress:X}");
            }
            // ... más tipos de parches
        }
    }
}
```

Se buscan y parchean las siguientes funciones:
- `WriteSram` - Para guardar en SRAM (32KB)
- `WriteSram2` - Variante alternativa de SRAM
- `WriteSramFast` - Escritura rápida en SRAM (ARM)
- `WriteEeprom` - Para guardar en EEPROM (8KB)
- `WriteFlash` - Para guardar en Flash memory (64KB-128KB)

**Subpaso 3.7: Finalización**

```csharp
Console.WriteLine("Battery patches completed successfully");
return romData;
```

```
Battery patches completed successfully
```

#### **4. Generación del Archivo de Salida**

**Código ejecutado:**
```csharp
// Generate output filename
string fileName = Path.GetFileNameWithoutExtension(romPath);
string outputPath = GenerateOutputFilename(fileName, applySram, applyBattery, batteryMode);

// Save patched ROM
File.WriteAllBytes(outputPath, romData);
Console.WriteLine($"Patched ROM saved: {outputPath}");
Console.WriteLine("Done!");
```

**Método GenerateOutputFilename:**
```csharp
private string GenerateOutputFilename(string baseName, bool sramEnabled, bool batteryEnabled, string batteryMode)
{
    string suffix;

    if (sramEnabled && batteryEnabled)
    {
        suffix = batteryMode == "auto" ? "_ready_auto.gba" : "_ready_keypad.gba";
    }
    else if (sramEnabled)
    {
        suffix = "_sram_only.gba";
    }
    else if (batteryEnabled)
    {
        suffix = batteryMode == "auto" ? "_battery_auto.gba" : "_battery_keypad.gba";
    }
    else
    {
        suffix = "_no_patches.gba";
    }

    return $"{baseName}{suffix}";
}
```

El nombre del archivo se genera automáticamente según los parches aplicados:

```
Patched ROM saved: game_ready_auto.gba
```

**Nomenclatura:**
- `_ready_auto.gba` - SRAM + Battery en modo automático
- `_ready_keypad.gba` - SRAM + Battery en modo keypad
- `_sram_only.gba` - Solo parches SRAM
- `_battery_auto.gba` - Solo parches de batería (auto)
- `_battery_keypad.gba` - Solo parches de batería (keypad)

#### **5. Mensaje de Finalización**

```
Done!
```

## Funciones Auxiliares Clave

### 1. Búsqueda de Patrones

**Método GetPosition (usado en SRAM):**
```csharp
private int GetPosition(byte[] data, byte[] pattern)
{
    for (int i = 0; i <= data.Length - pattern.Length; i++)
    {
        bool match = true;
        for (int j = 0; j < pattern.Length; j++)
        {
            // 0x00 en el patrón es un wildcard (comodín)
            if (pattern[j] != 0x00 && data[i + j] != pattern[j])
            {
                match = false;
                break;
            }
        }

        if (match)
            return i;
    }

    return -1;
}
```

**Método MatchesSignature (usado en Battery):**
```csharp
private bool MatchesSignature(byte[] data, int offset, byte[] signature)
{
    if (offset + signature.Length > data.Length)
        return false;

    for (int i = 0; i < signature.Length; i++)
    {
        if (data[offset + i] != signature[i])
            return false;
    }
    return true;
}
```

### 2. Búsqueda de Bytes Exactos

```csharp
private int FindBytes(byte[] haystack, byte[] needle, int stride = 1)
{
    int haystackLen = haystack.Length;
    int needleLen = needle.Length;

    if (needleLen > haystackLen)
        return -1;

    for (int i = 0; i <= haystackLen - needleLen; i += stride)
    {
        bool match = true;
        for (int j = 0; j < needleLen; j++)
        {
            if (haystack[i + j] != needle[j])
            {
                match = false;
                break;
            }
        }

        if (match)
            return i;
    }

    return -1;
}
```

### 3. Inicialización de Patrones Flash

El programa inicializa patrones para múltiples versiones de flash:

```csharp
private void InitializePatterns()
{
    // Initialize flash patterns with EXACT byte patterns from JavaScript
    flashPatterns = new List<FlashPatternInfo>();

    // FLASH1M_V102 - 6 patches
    AddFlashPattern("FLASH1M_V102",
        new byte[] { 0x46, 0x4C, 0x41, 0x53, 0x48, 0x31, 0x4D, 0x5F, 0x56, 0x31, 0x30, 0x32, 0x00 },
        new (byte[], byte[])[]
        {
            // Patch 1: Find this pattern and replace with...
            (new byte[] { 0x05, 0x4b, 0xaa, 0x21, 0x19, 0x70, ... },
             new byte[] { 0x05, 0x4B, 0x80, 0x21, 0x09, 0x02, ... }),
            
            // Patch 2, 3, etc...
        });

    // FLASH1M_V103, FLASH512, etc...
    // ... más patrones
}
```

### 4. Inicialización del Payload

```csharp
private void InitializeBatteryPayload()
{
    // Embedded payload from https://gbarompatcher.com/script.js
    embeddedPayloadBin = new byte[]
    {
        0xc0, 0x00, 0x00, 0x08, 0x00, 0x00, 0x00, 0x00, 0x00, 0x20, 0x00, 0x00,
        0x54, 0x00, 0x00, 0x00, 0xcd, 0x00, 0x00, 0x00, 0x1d, 0x01, 0x00, 0x00,
        // ... más bytes (total 2160 bytes)
    };

    PAYLOAD_OFFSETS = new Dictionary<string, int>
    {
        { "ORIGINAL_ENTRYPOINT_ADDR", 0 },
        { "FLUSH_MODE", 4 },
        { "SAVE_SIZE", 8 },
        { "PATCHED_ENTRYPOINT", 12 },
        { "WRITE_SRAM_PATCHED", 16 },
        { "WRITE_EEPROM_PATCHED", 20 },
        { "WRITE_FLASH_PATCHED", 24 },
        { "WRITE_EEPROM_V111_POSTHOOK", 28 }
    };

    // Firmas de funciones a buscar
    signature = Encoding.ASCII.GetBytes("<3 from Maniac");
    thumbBranchThunk = new byte[] { 0x00, 0x4b, 0x18, 0x47 };
    armBranchThunk = new byte[] { 0x00, 0x30, 0x9f, 0xe5, 0x13, 0xff, 0x2f, 0xe1 };

    writeSramSignature = new byte[] { 0x30, 0xB5, 0x05, 0x1C, 0x0C, 0x1C, 0x13, 0x1C, 0x0B, 0x4A, 0x10, 0x88, 0x0B, 0x49, 0x08, 0x40 };
    writeEepromSignature = new byte[] { 0x70, 0xB5, 0x00, 0x04, 0x0A, 0x1C, 0x40, 0x0B, 0xE0, 0x21, 0x09, 0x05, 0x41, 0x18, 0x07, 0x31, 0x00, 0x23, 0x10, 0x78 };
    writeFlashSignature = new byte[] { 0x70, 0xB5, 0x00, 0x03, 0x0A, 0x1C, 0xE0, 0x21, 0x09, 0x05, 0x41, 0x18, 0x01, 0x23, 0x1B, 0x03 };
    // ... más firmas
}
```

---

```
┌─ Inicio
│
├─ Validar archivo .gba
│
├─ Cargar ROM en memoria
│
├─ ✓ APLICAR PARCHES SRAM
│  ├─ Buscar patrón Flash (FLASH1M_V102, FLASH512, etc.)
│  ├─ Identificar tipo de flash
│  └─ Aplicar 3-7 parches según tipo
│
├─ ✓ APLICAR PARCHES DE BATERÍA
│  ├─ Alinear ROM a 256KB (expandir si es necesario)
│  ├─ Buscar ubicación libre (0xFF o 0x00)
│  ├─ Parchar referencias al manejador de IRQ
│  ├─ Inyectar payload (2160 bytes)
│  ├─ Parchar punto de entrada del ROM
│  └─ Buscar y parchar funciones de escritura:
│     ├─ WriteSram
│     ├─ WriteEeprom
│     └─ WriteFlash
│
├─ Generar nombre de salida
│
├─ Guardar ROM modificado
│
└─ Finalizar (Done!)
```

---

## Ejemplo de Salida Completa

```
Loading ROM: C:\Games\Pokemon.gba
ROM size: 16.00 MB
Applying SRAM patches...
Searching for flash pattern...
Flash type identified: FLASH1M_V103
Applying patch 1 at position 0x1A2F4C
Applying patch 2 at position 0x1B5000
Applying patch 3 at position 0x1B7F80
Applying patch 4 at position 0x1C8F04
Applying patch 5 at position 0x1D0F20
Applying patch 6 at position 0x1E5A1C
Applying patch 7 at position 0x1F2B00
SRAM patches applied successfully
Applying battery patches (mode: auto)...
Payload will be injected at 0x1F40000
Found IRQ handler reference at 0x8FFC00, patching
Payload injected at 0x1F40000
Original entrypoint instruction: 0xEA00007F, offset: 0x1FC, address: 0x080001FC
New entrypoint address: 0x08F40000
WriteSram identified at offset 0x2A0F4, patching
Save size set to 0x8000
Patched Thumb function at 0x2A0F4 to jump to 0x08F40123
EEPROM write identified at offset 0x3B5F8, patching
Save size set to 0x2000
Patched Thumb function at 0x3B5F8 to jump to 0x08F40456
Flash write 1 identified at offset 0x4A1C4, patching
Save size set to 0x10000
Patched Thumb function at 0x4A1C4 to jump to 0x08F40789
Battery patches completed successfully
Patched ROM saved: Pokemon_ready_auto.gba
Done!
```

---

## Tipos de Parámetros Soportados

| Parámetro | Efecto |
|-----------|--------|
| (sin parámetros) | Aplica SRAM + Battery (auto) |
| `--sram` | Solo aplica parches SRAM |
| `--battery` | Solo aplica parches de batería |
| `--keypad` | Modo keypad (L+R+Start+Select para guardar) |
| `--auto` | Modo automático (detección automática del sistema de guardado) |

---

## Tipos de Flash Soportados

El programa reconoce automáticamente:

| Tipo Flash | Cantidad de Parches |
|-----------|-------------------|
| `FLASH1M_V102` | 6 |
| `FLASH1M_V103` | 7 |
| `FLASH512` | 5 |
| `FLASH_V120` | 3 |
| `FLASH_V121` | 3 |
| `FLASH_V123` | 4 |
| `FLASH_V124` | 4 |
| `FLASH_V125` | 4 |
| `FLASH_V126` | 4 |
| `EEPROM_V120-V126` | 2-3 |

---

## Información Técnica

### Tamaños de Guardado

| Tipo | Tamaño |
|------|--------|
| SRAM | 0x8000 (32 KB) |
| EEPROM | 0x2000 (8 KB) |
| Flash 64KB | 0x10000 (64 KB) |
| Flash 128KB | 0x20000 (128 KB) |

### Alineamiento y Límites

- **Alineamiento:** 256 KB (0x40000)
- **Tamaño máximo de ROM:** 32 MB (0x2000000)
- **Tamaño de payload:** 2160 bytes (0x870)

### Dirección Base del ROM

- Todos los ROMs de GBA comienzan en: `0x08000000`
- El punto de entrada se calcula como: `0x08000000 + 8 + (offset_en_rom)`

---

## Casos de Error Comunes

| Error | Causa | Solución |
|-------|-------|----------|
| `ROM file not found` | El archivo no existe | Verificar la ruta correcta |
| `File must be a .gba file` | Extensión incorrecta | Usar archivo con extensión .gba |
| `ROM file too large` | ROM > 32MB | Usar un ROM de tamaño válido |
| `ROM already patched!` | Firma detectada | El ROM ya tiene los parches aplicados |
| `ROM too small to install payload` | No hay espacio libre | El programa intentará expandir automáticamente |

---

## Créditos y Referencias

- **Batteryless patch:** https://github.com/metroid-maniac/gba-auto-batteryless-patcher
- **SRAM patch:** https://github.com/bbsan2k/Flash1M_Repro_SRAM_Patcher  
- **JavaScript base:** https://gbarompatcher.com/script.js
- **Proyecto GitHub:** https://github.com/darkxex/GBA-Save-Fix-Patcher

