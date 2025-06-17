# GBL-Ninja Library Wiki

Welcome to the **GBL-Ninja Library** documentation! This library provides comprehensive tools for parsing, creating, and manipulating GBL (Gecko Bootloader) files used in Silicon Labs firmware updates.

## Quick Navigation

### 📚 **Getting Started**
- [[Installation](https://claude.ai/chat/Installation)](Installation) - Add the library to your project
- [[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide) - Basic usage examples
- [[GBL Format Overview](https://claude.ai/chat/GBL-Format-Overview)](GBL-Format-Overview) - Understanding the file format

### 🔧 **API Documentation**
- [[Gbl API](https://github.com/VladimirOnix/gbl-ninja/blob/main/library/src/main/kotlin/GblParser.kt)](GblParser-API) - Main parser class
- [[GblBuilder API](https://claude.ai/chat/GblBuilder-API)](GblBuilder-API) - Builder pattern for creating GBL files
- [[Tag Types](https://claude.ai/chat/Tag-Types)](Tag-Types) - All supported GBL tag types
- [[Serialization](https://claude.ai/chat/Serialization)](Serialization) - JSON serialization/deserialization

### 📖 **Guides & Tutorials**
- [[Creating GBL Files](https://claude.ai/chat/Creating-GBL-Files)](Creating-GBL-Files) - Step-by-step guide
- [[Parsing Existing Files](https://claude.ai/chat/Parsing-Existing-Files)](Parsing-Existing-Files) - Reading and analyzing GBL files
- [[Modifying GBL Files](https://claude.ai/chat/Modifying-GBL-Files)](Modifying-GBL-Files) - Updating existing files
- [[Security Features](https://claude.ai/chat/Security-Features)](Security-Features) - Certificates and signatures
- [[Compression Support](https://claude.ai/chat/Compression-Support)](Compression-Support) - LZ4 and LZMA compression

### 🛠️ **Advanced Topics**
- [[Container System](https://claude.ai/chat/Container-System)](Container-System) - Advanced tag management
- [[Error Handling](https://claude.ai/chat/Error-Handling)](Error-Handling) - Best practices for error handling
- [[Performance Tips](https://claude.ai/chat/Performance-Tips)](Performance-Tips) - Optimization guidelines
- [[Custom Tag Types](https://claude.ai/chat/Custom-Tag-Types)](Custom-Tag-Types) - Extending the library

### 🔍 **Reference**
- [[Tag ID Reference](https://claude.ai/chat/Tag-ID-Reference)](Tag-ID-Reference) - Complete list of tag IDs
- [[File Structure](https://claude.ai/chat/File-Structure)](File-Structure) - Binary format specification
- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) - Complete API documentation
- [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) - Common issues and solutions

### 💡 **Examples**
- [[Basic Examples](https://claude.ai/chat/Basic-Examples)](Basic-Examples) - Simple usage scenarios
- [[Advanced Examples](https://claude.ai/chat/Advanced-Examples)](Advanced-Examples) - Complex use cases
- [[Integration Examples](https://claude.ai/chat/Integration-Examples)](Integration-Examples) - Using with Android projects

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

- Check the [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) page for common issues
- Review [[Examples](https://claude.ai/chat/Basic-Examples)](Basic-Examples) for usage patterns
- Browse the [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) for detailed documentation

---

**Next:** Start with the [[Installation](https://claude.ai/chat/Installation)](Installation) guide to add the library to your project.