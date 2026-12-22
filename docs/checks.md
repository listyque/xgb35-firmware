[RU](hardware.ru.md) · [EN](hardware.md)

# XGB35 · SMP / LCD / NAND

Сводка отдельных аппаратных проверок. Память в журнале Linux указана после резервирования областей. Частоты относятся к тесту OpenCL C. Профили QEMU в таблицу не включены.

Summary of separate hardware runs. Linux reports memory after reservations. Clocks refer to the OpenCL C test. All observations are from physical hardware.

## Linux 3.10.52 · SMP

```text
CPU: ARMv7 Processor [410fc051] revision 1 (ARMv7)
CPU0, CPU1, CPU2, CPU3
Brought up 4 CPUs
NEON / VFPv4
Memory: 104MB 150MB = 254MB total
Keypad: 4 x 5 matrix, 4 AUXADC channels
```

## PowerVR SGX540 · OpenCL C

| CPU | GPU | LCD | Kernels | Frames | Readback samples | Guard checks |
| --- | --- | --- | --- | --- | --- | --- |
| 900 MHz | 360 MHz | 320x480 RGB565 | 3 | 3 | 24 | Pass |

## NAND · stock FTL

| Block device | Partition | KiB |
| --- | --- | ---: |
| `nand0` | Total | 7786496 |
| `nand0p1` | MISC | 8192 |
| `nand0p2` | RECOVERY | 10240 |
| `nand0p3` | CONFIG | 128 |
| `nand0p4` | SYSTEM | 40960 |
| `nand0p5` | UPGRADE | 5120 |
| `nand0p6` | RES | 40960 |
| `nand0p7` | MEDIA | 2621440 |
| `nand0p8` | UDISK | 5055343 |

NAND ID `2c 64 44 4b a9` · 8192 B + 744 B OOB · 256 pages/block
