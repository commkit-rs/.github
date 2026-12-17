<p align="center">
  <img src="https://raw.githubusercontent.com/commkit-rs/commkit/main/resources/icon.png" width="128" alt="commkit">
</p>

# commkit-rs

A modular ecosystem of Rust crates providing common abstractions and implementations for communication interfaces, transport protocols, and diagnostic services. Designed with portability, extensibility, and `no_std` compatibility in mind, commkit provides a consistent foundation for building communication stacks across embedded and desktop platforms.

You can try out commkit with the [commtool](https://github.com/commkit-rs/commtool) utility for desktop (Windows/macOS/Linux)

## Link

Implementations of core types for the data link/network layer. These include structures, packet implementations, and common code.

- [commkit-link-uart](https://github.com/commkit-rs/commkit-link-uart) — UART links and packets
- [commkit-link-can](https://github.com/commkit-rs/commkit-link-can) — CAN and CAN FD frames

## Transport

Common transport protocol code, which translates between raw network packets and complete messages.

- [commkit-tp-iso-15765-2](https://github.com/commkit-rs/commkit-tp-iso-15765-2) — ISO-TP over CAN
- [commkit-tp-cobs](https://github.com/commkit-rs/commkit-tp-cobs) — COBS framing over UART

## Diagnostic

Common diagnostic protocols which assign structured meaning to messages sent and received for the application layer.

- [commkit-diag](https://github.com/commkit-rs/commkit-diag) — Shared diagnostic types
- [commkit-diag-sae-j1979](https://github.com/commkit-rs/commkit-diag-sae-j1979) - OBD-II
- [commkit-diag-iso-14229-1](https://github.com/commkit-rs/commkit-diag-iso-14229-1) — UDS
- [commkit-diag-iso-14230-3](https://github.com/commkit-rs/commkit-diag-iso-14230-3) — KWP2000

## HAL

Implementations of data link layers for common hardware platforms

### Desktop

- [commkit-hal-desktop](https://github.com/commkit-rs/commkit-hal-desktop) — Desktop UART and Linux SocketCAN
- [commkit-hal-peak-can](https://github.com/commkit-rs/commkit-hal-peak-can) — PEAK CAN adapters on Windows
- [commkit-hal-j2534](https://github.com/commkit-rs/commkit-hal-j2534) — J2534 CAN adapters on Windows

### Embedded
- [commkit-hal-stm32f4xx](https://github.com/commkit-rs/commkit-hal-stm32f4xx) — STM32F4 UART and CAN
