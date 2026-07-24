# Embedded Fingerprint Gate

A multithreaded fingerprint-based access-control system written in C.

The application communicates with a fingerprint scanner over UART, verifies registered users, controls a simulated gate, and records access events in log files.

## Features

* UART communication with a fingerprint scanner
* Fingerprint-based user authentication
* User database stored in a local text file
* Gate control logic
* Event and error logging
* Thread-safe access to shared resources using mutexes
* Hardware-independent gate stub for testing
* Configurable serial communication settings

## Project Structure

```text
embedded-fingerprint-gate/
├── config.h
├── Makefile
├── users.example.txt
├── src/
│   ├── gate.h
│   ├── gate_stub.c
│   ├── main.c
│   ├── uart.c
│   ├── uart.h
│   ├── user_db.c
│   ├── user_db.h
│   ├── waveshare_fp.c
│   └── waveshare_fp.h
└── README.md
```

## Main Components

### `main.c`

Initializes the application, loads the user database, connects to the fingerprint scanner and starts the access-control workflow.

### `uart.c`

Handles low-level serial communication with the fingerprint module.

### `waveshare_fp.c`

Implements commands and responses used to communicate with the fingerprint scanner.

### `user_db.c`

Loads and manages registered users from `users.txt`.

### `gate_stub.c`

Provides a simulated gate implementation for development and testing without physical gate hardware.

## Requirements

* Linux-based system, such as Raspberry Pi
* GCC compiler
* GNU Make
* POSIX threads
* UART-compatible fingerprint scanner
* Permission to access the configured serial device

On Debian or Ubuntu-based systems, the required build tools can be installed with:

```bash
sudo apt update
sudo apt install build-essential
```

## Configuration

Hardware and communication settings are defined in:

```text
config.h
```

Before building the project, check values such as:

* UART device path
* Baud rate
* Communication timeout
* User database path
* Log directory

The serial device may look like:

```text
/dev/ttyUSB0
```

or:

```text
/dev/serial0
```

The exact path depends on the connected hardware and operating system.

## User Database

The application reads registered users from:

```text
users.txt
```

Create it from the provided example:

```bash
cp users.example.txt users.txt
```

The repository does not include the real `users.txt` file because it may contain local user information.

Use only test or non-sensitive values when sharing the project.

## Build

Compile the project with:

```bash
make
```

This generates the executable:

```text
finger_gate
```

## Run

Start the application with:

```bash
./finger_gate
```

Depending on the serial-device permissions, the application may need additional access rights.

For example, the current user can be added to the serial-port group:

```bash
sudo usermod -aG dialout "$USER"
```

Log out and sign in again after changing group membership.

Avoid running the program with `sudo` unless it is necessary.

## Cleaning Build Files

Remove generated build files with:

```bash
make clean
```

## Logging

Runtime events are written to the `logs/` directory.

Logged events may include:

* successful authentication
* rejected fingerprint scans
* unknown fingerprint IDs
* UART communication errors
* gate opening and closing
* application startup and shutdown

The `logs/` directory is generated during runtime and is not included in version control.

## Typical Workflow

1. Connect the fingerprint scanner to the system.
2. Configure the UART device in `config.h`.
3. Create `users.txt` from `users.example.txt`.
4. Build the application with `make`.
5. Run `./finger_gate`.
6. Scan a registered fingerprint.
7. The application verifies the fingerprint ID.
8. If access is approved, the gate is opened through the gate-control module.
9. The result is recorded in the log.

## Security and Privacy

This project is intended for educational and experimental use.

Fingerprint templates should remain stored on the fingerprint module whenever possible. Do not commit biometric templates, real user identities, credentials or private access logs to a public repository.

The included software should not be treated as a production-ready physical security system without additional security testing, hardware validation and failure-handling mechanisms.

## Technologies

* C
* UART serial communication
* POSIX threads
* Mutex synchronization
* Embedded Linux
* Make
