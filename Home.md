# GBL-Ninja Library Wiki

Welcome to the **GBL-Ninja Library** documentation! This library provides comprehensive tools for parsing, creating, and manipulating GBL (Gecko Bootloader) files used in Silicon Labs firmware updates.

## Quick Navigation

### 📚 **Getting Started**
- [[Installation](https:)](Installation) - Add the library to your project
- [[Quick Start Guide](https:)](Quick-Start-Guide) - Basic usage examples
- [[GBL Format Overview](https:)](GBL-Format-Overview) - Understanding the file format

### 🔧 **API Documentation**
- [[Gbl API](https://github.com/VladimirOnix/gbl-ninja/blob/main/library/src/main/kotlin/GblParser.kt)](GblParser-API) - Main parser class
- [[GblBuilder API](https:)](GblBuilder-API) - Builder pattern for creating GBL files
- [[Tag Types](https:)](Tag-Types) - All supported GBL tag types
- [[Serialization](https:)](Serialization) - JSON serialization/deserialization

### 📖 **Guides & Tutorials**
- [[Creating GBL Files](https:)](Creating-GBL-Files) - Step-by-step guide
- [[Parsing Existing Files](https:)](Parsing-Existing-Files) - Reading and analyzing GBL files
- [[Modifying GBL Files](https:)](Modifying-GBL-Files) - Updating existing files
- [[Security Features](https:)](Security-Features) - Certificates and signatures
- [[Compression Support](https:)](Compression-Support) - LZ4 and LZMA compression

### 🛠️ **Advanced Topics**
- [[Container System](https:)](Container-System) - Advanced tag management
- [[Error Handling](https:)](Error-Handling) - Best practices for error handling
- [[Performance Tips](https:)](Performance-Tips) - Optimization guidelines
- [[Custom Tag Types](https:)](Custom-Tag-Types) - Extending the library

### 🔍 **Reference**
- [[Tag ID Reference](https:)](Tag-ID-Reference) - Complete list of tag IDs
- [[File Structure](https:)](File-Structure) - Binary format specification
- [[API Reference](https:)](API-Reference) - Complete API documentation
- [[Troubleshooting](https:)](Troubleshooting) - Common issues and solutions

### 💡 **Examples**
- [[Basic Examples](https:)](Basic-Examples) - Simple usage scenarios

## What is GBL?

**GBL (Gecko Bootloader)** is a binary file format used for firmware updates on Silicon Labs devices. It provides:

- **Modular design** with different tag types for different purposes
- **Security features** including ECDSA signatures and encryption
- **Compression support** with LZ4 and LZMA algorithms
- **Version management** and dependency checking
- **Multi-platform support** for various Silicon Labs devices

## Library Features

✅ **Parse** existing GBL files into structured objects  
✅ **Create** new GBL files from scratch  
✅ **Modify** existing tag contents  
✅ **Validate** file integrity with automatic CRC verification  
✅ **Support** for all standard GBL tag types  
✅ **Compress** data with LZ4 and LZMA algorithms  
✅ **Secure** files with ECDSA signatures and encryption  
✅ **Serialize** tags to JSON for storage and transfer  
✅ **Container system** for advanced tag management  

## Quick Example

```kotlin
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

## Need Help?
- Review [[Examples](https:)](Basic-Examples) for usage patterns

---

**Next:** Start with the [[Installation](https:)](Installation) guide to add the library to your project.