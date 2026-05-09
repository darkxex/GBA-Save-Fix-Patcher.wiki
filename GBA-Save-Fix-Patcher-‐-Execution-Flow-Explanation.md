## Overview
The **GBA Save Fix Patcher** is a tool that applies security patches to Game Boy Advance ROMs to improve compatibility and stability of the save system. There are two types of patches: **SRAM patches** and **Battery patches**.

## Parameter Analysis

When executed with a .gba file, the program analyzes the parameters:

**Code:**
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

    // ... rest of the code
}
```

**Automatic Decision:**
- If `--sram` and `--battery` are **NOT** specified, BOTH are applied automatically
- Running `GBASaveFixPatcher.exe game.gba` is equivalent to `GBASaveFixPatcher.exe game.gba --sram --battery --auto`

**Parameter Table:**

| Command | applySram | applyBattery | batteryMode | Result |
|---------|-----------|--------------|-------------|--------|
| `game.gba` | true | true | "auto" | SRAM + Battery (auto) |
| `game.gba --sram` | true | false | "auto" | SRAM only |
| `game.gba --battery` | false | true | "auto" | Battery only (auto) |
| `game.gba --keypad` | true | true | "keypad" | SRAM + Battery (keypad) |
| `game.gba --battery --keypad` | false | true | "keypad" | Battery only (keypad) |

---

## Execution Without Arguments

### Case 1: No parameters
```bash
GBASaveFixPatcher.exe
```

**Result:** The usage message is displayed and the program terminates without doing anything.

**Code Executed:**
```csharp
static void Main(string[] args)
{
    if (args.Length == 0)
    {
        PrintUsage();  // Display usage message
        return;        // Terminate program
    }
    // ... rest of the code
}
```

**Console Output:**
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

## Execution With a .gba File Without Options

### Case 2: With .gba file but without specific options
```bash
GBASaveFixPatcher.exe game.gba
```

**Result:** BOTH patches (SRAM and Battery) are applied automatically.

### Detailed Execution Steps:

#### **1. ROM Validation and Loading**

```
Loading ROM: C:\path\to\game.gba
ROM size: 16.00 MB
```

**Code Executed:**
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

**In the PatchROM Method:**
```csharp
Console.WriteLine($"Loading ROM: {romPath}");
byte[] romData = File.ReadAllBytes(romPath);
Console.WriteLine($"ROM size: {romData.Length / (1024 * 1024.0):F2} MB");

// Validate ROM size
if (romData.Length > 0x02000000)
{
    throw new Exception("ROM file too large (max 32MB)");
}
```

**What It Does:**
- Verifies that the file exists
- Verifies that it has a `.gba` extension
- Verifies that the size does not exceed 32 MB (maximum allowed)
- Loads the entire ROM content into memory

#### **2. Application of SRAM Patches**

```
Applying SRAM patches...
```

**Code Executed in PatchROM:**
```csharp
if (applySram)
{
    Console.WriteLine("Applying SRAM patches...");
    romData = ApplySramPatches(romData);
    Console.WriteLine("SRAM patches applied successfully");
}
```

**ApplySramPatches Method:**
```csharp
private byte[] ApplySramPatches(byte[] fileData)
{
    InitializePatterns();  // Initialize flash patterns

    Console.WriteLine("Searching for flash pattern...");
    var flashPattern = GetFlashPattern(fileData);  // Search for flash type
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

**Flash Pattern Search:**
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

**Patch Application:**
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

**Process:**
1. **Flash Pattern Search**
   - The program searches for flash type identifiers in the ROM
   - Supported types include: `FLASH1M_V102`, `FLASH1M_V103`, `FLASH512`, `FLASH_V120`, `FLASH_V121`, `FLASH_V123-126`, `EEPROM_V120-126`

2. **Identification Found (Example)**
   ```
   Flash type identified: FLASH1M_V102
   ```

3. **Application of Specific Patches**
   ```
   Applying patch 1 at position 0x1A2F4C
   Applying patch 2 at position 0x1B5000
   Applying patch 3 at position 0x1B7F80
   ...
   SRAM patches applied successfully
   ```

   - Between 3-7 patches are applied depending on the flash type found
   - Each patch replaces specific byte patterns in the ROM

#### **3. Application of Battery Patches**

```
Applying battery patches (mode: auto)...
```

**Code Executed in PatchROM:**
```csharp
if (applyBattery)
{
    Console.WriteLine($"Applying battery patches (mode: {batteryMode})...");
    romData = ApplyBatteryPatches(romData, batteryMode);
    Console.WriteLine("Battery patches applied successfully");
}
```

**Substep 3.1: ROM Validation and Alignment**

```
Payload will be injected at 0x1000000
```

**Code:**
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
    
    // ... rest of the code
}
```

- Verifies that the ROM is aligned to 256KB (0x40000)
- If not aligned, it expands automatically

**Substep 3.2: Payload Location Search**

```
ROM too small to install payload.
Expanding ROM.
ROM expanded to 0x2000000 bytes. Payload will be injected at 0x1F40000
```

**Code:**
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

- Searches for a ROM section with 256KB of identical bytes (all 0x00 or all 0xFF)
- If no space is found, it expands the ROM automatically

**Substep 3.3: IRQ Handler Patches**

```
Found IRQ handler reference at 0xFFC00, patching
```

**Code:**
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

- Searches and modifies interrupt handler references
- Changes: `0x03007FFC` → `0x03007FF4`

**Substep 3.4: Payload Injection**

```
Payload injected at 0x1F40000
```

**Code:**
```csharp
// Insert payload (only first 2160 bytes, matching JavaScript behavior)
Array.Copy(embeddedPayloadBin, 0, romData, payloadBase, calculationPayloadLen);

Console.WriteLine($"Payload injected at 0x{payloadBase:X}");
```

- A machine code payload (2160 bytes) is inserted at the found location

**Substep 3.5: Entry Point Patches**

```
Original entrypoint instruction: 0xEA123456, offset: 0x123456, address: 0x08123456
New entrypoint address: 0x08F40000
```

**Code:**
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

- The ROM branch instruction is replaced to point to the payload code
- The instruction is: `0xEAxxxxxx` (ARM branch instruction)

**Substep 3.6: Search and Patch Write Functions**

```
WriteSram identified at offset 0x2A0F4, patching
Save size set to 0x8000
Patched Thumb function at 0x2A0F4 to jump to 0x08F40123
```

**Code:**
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
    // ... more signature types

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
            // ... more patch types
        }
    }
}
```

The following functions are searched for and patched:
- `WriteSram` - For saving to SRAM (32KB)
- `WriteSram2` - Alternative SRAM variant
- `WriteSramFast` - Fast SRAM write (ARM)
- `WriteEeprom` - For saving to EEPROM (8KB)
- `WriteFlash` - For saving to Flash memory (64KB-128KB)

**Substep 3.7: Finalization**

```csharp
Console.WriteLine("Battery patches completed successfully");
return romData;
```

```
Battery patches completed successfully
```

#### **4. Output File Generation**

**Code Executed:**
```csharp
// Generate output filename
string fileName = Path.GetFileNameWithoutExtension(romPath);
string outputPath = GenerateOutputFilename(fileName, applySram, applyBattery, batteryMode);

// Save patched ROM
File.WriteAllBytes(outputPath, romData);
Console.WriteLine($"Patched ROM saved: {outputPath}");
Console.WriteLine("Done!");
```

**GenerateOutputFilename Method:**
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

The filename is generated automatically based on the patches applied:

```
Patched ROM saved: game_ready_auto.gba
```

**Naming:**
- `_ready_auto.gba` - SRAM + Battery in automatic mode
- `_ready_keypad.gba` - SRAM + Battery in keypad mode
- `_sram_only.gba` - SRAM patches only
- `_battery_auto.gba` - Battery patches only (auto)
- `_battery_keypad.gba` - Battery patches only (keypad)

#### **5. Completion Message**

```
Done!
```

## Key Helper Functions

### 1. Pattern Search

**GetPosition Method (used in SRAM):**
```csharp
private int GetPosition(byte[] data, byte[] pattern)
{
    for (int i = 0; i <= data.Length - pattern.Length; i++)
    {
        bool match = true;
        for (int j = 0; j < pattern.Length; j++)
        {
            // 0x00 in the pattern is a wildcard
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

**MatchesSignature Method (used in Battery):**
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

### 2. Exact Bytes Search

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

### 3. Flash Pattern Initialization

The program initializes patterns for multiple flash versions:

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
    // ... more patterns
}
```

### 4. Payload Initialization

```csharp
private void InitializeBatteryPayload()
{
    // Embedded payload from https://gbarompatcher.com/script.js
    embeddedPayloadBin = new byte[]
    {
        0xc0, 0x00, 0x00, 0x08, 0x00, 0x00, 0x00, 0x00, 0x00, 0x20, 0x00, 0x00,
        0x54, 0x00, 0x00, 0x00, 0xcd, 0x00, 0x00, 0x00, 0x1d, 0x01, 0x00, 0x00,
        // ... more bytes (total 2160 bytes)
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

    // Function signatures to search for
    signature = Encoding.ASCII.GetBytes("<3 from Maniac");
    thumbBranchThunk = new byte[] { 0x00, 0x4b, 0x18, 0x47 };
    armBranchThunk = new byte[] { 0x00, 0x30, 0x9f, 0xe5, 0x13, 0xff, 0x2f, 0xe1 };

    writeSramSignature = new byte[] { 0x30, 0xB5, 0x05, 0x1C, 0x0C, 0x1C, 0x13, 0x1C, 0x0B, 0x4A, 0x10, 0x88, 0x0B, 0x49, 0x08, 0x40 };
    writeEepromSignature = new byte[] { 0x70, 0xB5, 0x00, 0x04, 0x0A, 0x1C, 0x40, 0x0B, 0xE0, 0x21, 0x09, 0x05, 0x41, 0x18, 0x07, 0x31, 0x00, 0x23, 0x10, 0x78 };
    writeFlashSignature = new byte[] { 0x70, 0xB5, 0x00, 0x03, 0x0A, 0x1C, 0xE0, 0x21, 0x09, 0x05, 0x41, 0x18, 0x01, 0x23, 0x1B, 0x03 };
    // ... more signatures
}
```

---

## Visual Flow Chart

```
┌─ Start
│
├─ Validate .gba file
│
├─ Load ROM into memory
│
├─ ✓ APPLY SRAM PATCHES
│  ├─ Search for Flash pattern (FLASH1M_V102, FLASH512, etc.)
│  ├─ Identify flash type
│  └─ Apply 3-7 patches based on type
│
├─ ✓ APPLY BATTERY PATCHES
│  ├─ Align ROM to 256KB (expand if necessary)
│  ├─ Search for free location (0xFF or 0x00)
│  ├─ Patch IRQ handler references
│  ├─ Inject payload (2160 bytes)
│  ├─ Patch ROM entry point
│  └─ Search and patch write functions:
│     ├─ WriteSram
│     ├─ WriteEeprom
│     └─ WriteFlash
│
├─ Generate output filename
│
├─ Save modified ROM
│
└─ Finalize (Done!)
```

---

## Complete Output Example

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

## Supported Parameter Types

| Parameter | Effect |
|-----------|--------|
| (no parameters) | Apply SRAM + Battery (auto) |
| `--sram` | Apply SRAM patches only |
| `--battery` | Apply battery patches only |
| `--keypad` | Keypad mode (L+R+Start+Select to save) |
| `--auto` | Automatic mode (auto detection of save system) |

---

## Supported Flash Types

The program automatically recognizes:

| Flash Type | Number of Patches |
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

## Technical Information

### Save Sizes

| Type | Size |
|------|------|
| SRAM | 0x8000 (32 KB) |
| EEPROM | 0x2000 (8 KB) |
| Flash 64KB | 0x10000 (64 KB) |
| Flash 128KB | 0x20000 (128 KB) |

### Alignment and Limits

- **Alignment:** 256 KB (0x40000)
- **Maximum ROM Size:** 32 MB (0x2000000)
- **Payload Size:** 2160 bytes (0x870)

### ROM Base Address

- All GBA ROMs start at: `0x08000000`
- The entry point is calculated as: `0x08000000 + 8 + (offset_in_rom)`

---

## Common Error Cases

| Error | Cause | Solution |
|-------|-------|----------|
| `ROM file not found` | File does not exist | Verify the correct path |
| `File must be a .gba file` | Incorrect extension | Use a file with .gba extension |
| `ROM file too large` | ROM > 32MB | Use a ROM of valid size |
| `ROM already patched!` | Signature detected | ROM already has patches applied |
| `ROM too small to install payload` | No free space | Program will try to expand automatically |

---

## Credits and References

- **Batteryless patch:** https://github.com/metroid-maniac/gba-auto-batteryless-patcher
- **SRAM patch:** https://github.com/bbsan2k/Flash1M_Repro_SRAM_Patcher  
- **JavaScript base:** https://gbarompatcher.com/script.js
- **GitHub Project:** https://github.com/darkxex/GBA-Save-Fix-Patcher
