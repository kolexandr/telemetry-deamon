# Telemetry Daemon

A Linux system monitoring application written in C. It collects system metrics and reports them to the Tuya IoT platform over MQTT with TLS. It can run in the foreground or as a background daemon, and saves text received through Tuya actions to a local file.

## Features

- System uptime, total and free RAM, and CPU usage.
- IPv4 and IPv6 interface addresses, netmasks, and received/transmitted byte counters.
- JSON property reports sent using the Tuya IoT Core SDK.
- Background daemon mode and graceful shutdown on termination signals.
- Application logging through syslog.

## Requirements

- Linux with `/proc` and `/sys` available.
- A C17 compiler, CMake 3.5 or newer, Make, Git, and pkg-config.
- cJSON development headers and library.
- Tuya product ID, device ID, and device secret.
- Network access to the configured MQTT endpoint, `m1.tuyacn.com:8883`.

On Debian or Ubuntu, install the build dependencies with:

```sh
sudo apt update
sudo apt install build-essential cmake git pkg-config libcjson-dev
```

## Clone and build

Clone the repository with its SDK submodule:

```sh
git clone --recurse-submodules https://github.com/kolexandr/telemetry-deamon.git
cd telemetry-deamon
```

If you already cloned it without submodules:

```sh
git submodule update --init --recursive
```

Build using the provided [Makefile](./Makefile):

```sh
make
```

Or run CMake directly:

```sh
cmake -S . -B build -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build --verbose
```

The executable is generated as `./monitor` in the repository root. Intermediate build files and SDK libraries are placed under `build/`. The policy option keeps the older SDK CMake configuration compatible with newer CMake versions.

To remove the build directory, run `make clean`. This does not remove the root-level executable.

## Usage

Replace the placeholders with your Tuya credentials:

```sh
./monitor -p 'YOUR_PRODUCT_ID' -i 'YOUR_DEVICE_ID' -s 'YOUR_DEVICE_SECRET'
```

### Command-line options

| Short option | Long option | Description |
| --- | --- | --- |
| `-p VALUE` | `--productId=VALUE` | Product ID; required by the argument parser. |
| `-i VALUE` | `--deviceId=VALUE` | Device ID used to connect and report properties. Required. |
| `-s VALUE` | `--deviceSecret=VALUE` | Device secret used for authentication. Required. |
| `-d` | `--deamon` | Run in the background. |
| `-?` | `--help` | Show command-line help. |

The long option is currently spelled `--deamon` in the code. The product ID is required at startup, but is not currently passed to the MQTT client. No positional arguments are needed, despite the `ARG1 ARG2` placeholder in the generated help.

Credentials are currently supplied only through command-line arguments; there is no configuration-file or environment-variable interface. Avoid committing real credentials, and be aware that command-line secrets can appear in shell history and process listings.

### Background mode

```sh
./monitor -d -p 'YOUR_PRODUCT_ID' -i 'YOUR_DEVICE_ID' -s 'YOUR_DEVICE_SECRET'
```

Daemon mode forks into the background, creates a new session, changes the working directory to `/`, and redirects standard input, output, and error to `/dev/null`. It does not create a PID file or install a system service.

### Stopping the application

Press `Ctrl+C` when running in the foreground. For a background process, find its PID and send `SIGTERM`:

```sh
pgrep -a -x monitor
kill -TERM <PID>
```

The application handles `SIGINT`, `SIGQUIT`, `SIGTERM`, and `SIGABRT` by leaving the reporting loop and disconnecting the MQTT client.

## Reported metrics

Each successful collection produces a JSON property payload with these fields:

| Field | Meaning |
| --- | --- |
| `Uptime` | System uptime in seconds. |
| `Total_ram_mib` | Total RAM in whole MiB. |
| `Free_ram_mib` | Free RAM in whole MiB, from Linux `sysinfo()`; this is not the same as available memory. |
| `Cpu_usage` | Aggregate CPU usage percentage, sampled over one second and rounded to two decimal places. |
| `Network_interfaces` | Array of non-loopback IPv4 and IPv6 address entries. |

Example payload:

```json
{
  "Uptime": 3600,
  "Total_ram_mib": 8192,
  "Free_ram_mib": 2048,
  "Cpu_usage": 12.34,
  "Network_interfaces": [
    {
      "name": "eth0",
      "ip": "192.168.1.10",
      "netmask": "255.255.255.0",
      "received_data_amount": 1048576,
      "transmitted_data_amount": 524288
    }
  ]
}
```

Network counters are cumulative byte totals, not transfer rates. An interface with multiple addresses can appear more than once, with the same counters.

After each collection/report cycle, the application services MQTT messages for 15 seconds before collecting again. CPU sampling adds about one second, so reports are typically at least 16 seconds apart. If collection fails, the report is skipped and the application waits before retrying. The delay is currently fixed in [src/main.c](./src/main.c).

## Receiving Tuya actions

For incoming action-execution messages, the application reads the string at `inputParams.text` and appends it, followed by a newline, to `/tmp/tuya-action.txt`.

Example action data:

```json
{
  "inputParams": {
    "text": "Hello from Tuya"
  }
}
```

The callback saves the text locally; it does not execute it as a command. The file is created when a valid text action is received and may be cleared by the system's temporary-file cleanup.

## Logging and troubleshooting

Application logs use the syslog identifier `MONITORING` and facility `LOG_LOCAL0`, including debug-level metric payloads. On systems where journald receives syslog messages, follow them with:

```sh
journalctl -t MONITORING -f
```

Other systems route these messages according to their syslog configuration. Tuya SDK console logs are separate and are hidden by the standard-output redirection in daemon mode.

| Problem | What to check |
| --- | --- |
| CMake cannot find SDK sources | Run `git submodule update --init --recursive`. |
| CMake cannot find `libcjson` | Install the cJSON development package and pkg-config. |
| Startup exits with missing arguments | Supply all three options: `-p`, `-i`, and `-s`. |
| Connection fails | Check device credentials, DNS/network access, and whether the hard-coded Tuya endpoint is appropriate for your device. |
| Metrics are not collected | Check access to `/proc/stat` and `/sys/class/net/*/statistics/`, then inspect application logs. |
| No action text file appears | Confirm an action-execution message contains a string at `inputParams.text` and the process can write to `/tmp`. |

The MQTT endpoint and connection settings are defined in [src/tuya_client.c](./src/tuya_client.c); they cannot currently be changed with command-line options.

## Project structure

| Path | Purpose |
| --- | --- |
| [src/main.c](./src/main.c) | Startup, collection/report loop, and shutdown. |
| [src/config.c](./src/config.c) | Command-line argument parsing. |
| [src/daemon.c](./src/daemon.c) | Background process setup. |
| [src/metrics.c](./src/metrics.c) | Metric collection and cleanup. |
| [src/cpu_usage.c](./src/cpu_usage.c), [src/memory.c](./src/memory.c), [src/system_time.c](./src/system_time.c) | CPU, RAM, and uptime collectors. |
| [src/network_interface.c](./src/network_interface.c) | Interface addresses and byte counters. |
| [src/payload.c](./src/payload.c) | JSON serialization and action-text extraction. |
| [src/tuya_client.c](./src/tuya_client.c) | MQTT connection, property reporting, and incoming actions. |
| [src/log_utils.c](./src/log_utils.c), [src/signal_utils.c](./src/signal_utils.c) | Logging and signal handling. |
| [include/](./include/) | Project headers and the embedded Tuya CA certificate. |
| [tuya-iot-core-sdkk/](./tuya-iot-core-sdkk/) | Tuya IoT Core SDK Git submodule. |
| [CMakeLists.txt](./CMakeLists.txt), [Makefile](./Makefile) | Build configuration and convenience commands. |
