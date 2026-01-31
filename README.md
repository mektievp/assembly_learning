# x86 Assembly Development Environment

Docker environment for writing x86 assembly on Apple Silicon.

## Quick Start

```bash
# Build and start the container
docker-compose up -d --build

# Shell into the container
docker-compose exec asm bash

# Stop the container
docker-compose down
```

## Writing Assembly

Inside the container, your files are mounted at `/asm`. Example workflow:

```bash
# Assemble (32-bit)
as --32 -o program.o program.s

# Link (32-bit)
ld -m elf_i386 -o program program.o

# Run
./program
```

## Tools Available

- `as` - GNU Assembler
- `ld` - GNU Linker
- `nasm` - Netwide Assembler
- `gdb` - GNU Debugger
- `objdump` - Disassembler
# assembly_learning
