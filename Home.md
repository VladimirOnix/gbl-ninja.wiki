# GBL-Ninja

**GBL-Ninja** is a comprehensive toolkit for working with GBL (Gecko Bootloader) files used in Silicon Labs firmware updates.

## 🚀 Overview

GBL-Ninja provides both a powerful Kotlin library and a command-line tool for parsing, creating, and manipulating GBL files. Whether you're developing firmware update systems or analyzing existing GBL files, this toolkit has you covered.

## 📦 Project Structure

This repository contains two main components:

- **[[Library](https://github.com/VladimirOnix/gbl-ninja/tree/main/library)](Library)** - Core Kotlin library for parsing and creating GBL files
- **[[CLI Tool](https://github.com/VladimirOnix/gbl-ninja/tree/main/gbl-tool-cli)](gbl-tool-cli)** - Command-line tool for GBL file manipulation

## 🎯 Key Features

### Core Capabilities
- **Parse** existing GBL files into structured data
- **Create** new GBL files from scratch
- **Modify** existing GBL files
- **Validate** file integrity with CRC checks
- **Support** for compression (LZ4, LZMA)
- **Security** features (ECDSA signatures, encryption)

### Supported Tag Types
- `HEADER_V3` - GBL file header (version 3)
- `APPLICATION` - Application data and metadata
- `BOOTLOADER` - Bootloader information
- `PROG` - Raw programming data
- `PROG_LZ4` / `PROG_LZMA` - Compressed programming data
- `METADATA` - File metadata
- `SE_UPGRADE` - SE upgrade data
- `ENCRYPTION_*` - Encryption features
- `SIGNATURE_*` - Digital signatures
- `CERTIFICATE_*` - Security certificates
- `END` - File termination with CRC

## 🛠️ Quick Start

### Using the Library

Add to your project:

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.VladimirOnix:gbl-ninja:v3")
}
```

Basic usage:

```kotlin
import Gbl
import results.ParseResult

// Parse existing GBL file
val parser = Gbl()
val result = parser.parseByteArray(gblFileBytes)

when (result) {
    is ParseResult.Success -> {
        println("Parsed ${result.resultList.size} tags")
    }
    is ParseResult.Fatal -> {
        println("Parse error: ${result.error}")
    }
}

// Create new GBL file
val builder = Gbl.GblBuilder.create()
    .application(type = 32U, version = 0x10000U)
    .prog(flashStartAddress = 0x1000U, data = firmwareData)

val gblBytes = builder.buildToByteArray()
```

### Using the CLI Tool

```bash
# Analyze GBL file
./gblninja.sh -i -f firmware.gbl

# Create new GBL file
./gblninja.sh --pack -f new.gbl

# Add program data
./gblninja.sh --add -f firmware.gbl --index 1 --type prog --address 0x08000000 --data app.bin
```

## 📋 About GBL Format

GBL (Gecko Bootloader) is a binary file format used for firmware updates on Silicon Labs devices. It consists of tagged data blocks that contain:

- Application code and data
- Bootloader updates  
- Security certificates and signatures
- Metadata and version information

### File Structure

```
┌─────────────┬─────────────┬──────────────────┐
│  Tag ID     │ Data Length │    Tag Data      │
│  (4 bytes)  │  (4 bytes)  │   (variable)     │
│  uint32_le  │  uint32_le  │   byte array     │
└─────────────┴─────────────┴──────────────────┘
```

All multi-byte values use **Little-Endian** byte order.

## 🔧 Installation

### Prerequisites
- Java 17 or higher (for CLI tool)
- Kotlin/JVM environment (for library development)

### CLI Tool Setup
1. Download `gbl-ninja.jar` from releases
2. Use provided wrapper scripts:
   - Linux/macOS: `./gblninja.sh`
   - Windows: `gblninja.bat`
3. Or run directly: `java -jar gbl-ninja.jar`

## 📖 Documentation

- **[[Library Documentation](https://github.com/VladimirOnix/gbl-ninja/tree/main/library)](Library)** - Complete API reference and examples
- **[[CLI Tool Documentation](https://github.com/VladimirOnix/gbl-ninja/tree/main/gbl-tool-cli)](gbl-tool-cli)** - Command-line usage guide

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

Apache License 2.0

---

For detailed documentation and examples, explore the **[[Library](https://github.com/VladimirOnix/gbl-ninja/tree/main/library)](Library)** and **[[CLI Tool](https://github.com/VladimirOnix/gbl-ninja/tree/main/gbl-tool-cli)](gbl-tool-cli)** pages.