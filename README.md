# py-vault-adb-wrapper

Define Android device actions as named steps in a JSON file and run them from
Python. Built on [adbutils](https://github.com/openatx/adbutils).

```python
phone.action("call_start", "+491234567890")
```

- Chain shell commands, taps, waits, file transfers and port forwards
- Pass arguments into actions with `$ARG0`, `$ARG1`, ...
- Reuse actions inside other actions
- Connect over USB or WiFi

## Requirements

- Python 3.9+
- adbutils 2.8.0 or newer (installed automatically)
- A running ADB server (part of the Android SDK Platform Tools)
- A device with USB or wireless debugging enabled

## Installation

```bash
pip install git+https://github.com/vaultecki/py-vault-adb-wrapper.git
```

## Quick start

1. Find your device's serial number with `adb devices`.

2. Create a `phone.json`, using that serial number as the key:

   ```json
   {
     "TA986027DH": {
       "call_start": [
         ["shell", "am start -a android.intent.action.CALL -d tel:$ARG0"]
       ],
       "call_end": [
         ["shell", "input keyevent KEYCODE_ENDCALL"]
       ],
       "screenshot": [
         ["shell", "screencap -p /sdcard/screenshot.png"],
         ["pull", "/sdcard/screenshot.png", "./screenshot.png"]
       ]
     }
   }
   ```

3. Run the actions:

   ```python
   from vault_adb_wrapper import VaultPhone, VaultPhoneException

   try:
       phone = VaultPhone(uuid="TA986027DH", config="phone.json")
       phone.action("call_start", "+491234567890")
       phone.action("call_end")
       phone.action("screenshot")
   except VaultPhoneException as e:
       print(f"Error: {e}")
   ```

### Connecting over WiFi

The device must be in TCP/IP debugging mode (`adb tcpip 5555`). Pass the
address as a list, and use `"ip:port"` as the key in the config file:

```python
phone = VaultPhone(uuid=["192.168.1.100", "5555"], config="phone.json")
```

```json
{
  "192.168.1.100:5555": {
    "home": [["shell", "input keyevent KEYCODE_HOME"]]
  }
}
```

## Configuration

The top-level keys are device serial numbers (or `ip:port`). Each device maps
action names to a list of steps, and each step is a list: `[type, ...data]`.

### Step types

| Type | Description | Example |
|------|-------------|---------|
| `shell` | Run a shell command on the device | `["shell", "input keyevent KEYCODE_HOME"]` |
| `tap` | Tap at the given screen coordinates | `["tap", "500 300"]` |
| `action` | Run another action from the config | `["action", "unlock_screen"]` |
| `sleep` | Wait for a number of seconds | `["sleep", 2]` |
| `push` | Copy a local file to the device | `["push", "local.txt", "/sdcard/remote.txt"]` |
| `pull` | Copy a file from the device | `["pull", "/sdcard/remote.txt", "local.txt"]` |
| `forward` | Forward a local TCP port to a device port | `["forward", "8080", "8080"]` |

### Argument placeholders

`$ARG0`, `$ARG1`, ... are replaced with the arguments passed to `action()`.
They work in every step type except `action`, which instead passes all of its
arguments on to the nested action. A placeholder without a matching argument is
left unchanged.

```json
"tap_at": [["tap", "$ARG0 $ARG1"]]
```

```python
phone.action("tap_at", 500, 300)
```

## API

### `VaultPhone(uuid, config, host_ip="127.0.0.1", host_port=5037, connect_timeout=1.0)`

| Parameter | Description |
|-----------|-------------|
| `uuid` | Device serial number, or `[ip, port]` for a WiFi connection |
| `config` | Path to the JSON config file |
| `host_ip`, `host_port` | Address of the ADB server |
| `connect_timeout` | Timeout in seconds for the WiFi connection |

| Member | Description |
|--------|-------------|
| `action(name, *args) -> list` | Run an action and return one result per step |
| `get_available_actions() -> list[str]` | Names of the configured actions |
| `status() -> bool` | Whether the device was found at initialization (not a live check) |
| `uuid` | The device serial number or `ip:port` |

### Error handling

All custom exceptions derive from `VaultPhoneException`:

| Exception | Raised when |
|-----------|-------------|
| `DeviceNotFoundException` | The device is not connected or the ADB server is unreachable |
| `ConfigNotFoundException` | The config file is missing or invalid, or has no entry for the device |
| `ActionNotFoundException` | The requested action does not exist or has no steps |
| `InsufficientArgumentsException` | A `push`, `pull` or `forward` step lacks its second field (logged by `action()`, see below) |

**A failing step does not abort the action.** The error is logged, `None` is
added to the result list, and the next step runs. Malformed steps (not a list,
or without data) are skipped with a warning and add no result.

### Logging

Messages go to the `vault_adb_wrapper` logger. To see all of them:

```python
import logging

logging.basicConfig()
logging.getLogger("vault_adb_wrapper").setLevel(logging.DEBUG)
```

## Known limitations

- Argument substitution only escapes quotes; it is not full shell quoting. Do
  not pass untrusted input to `shell` or `tap` steps.
- Actions that call each other in a cycle are not detected.

## Development

```bash
git clone https://github.com/vaultecki/py-vault-adb-wrapper.git
cd py-vault-adb-wrapper
pip install -e ".[dev]"

pytest
ruff check .
ruff format --check .
```

The tests use mocks and need neither a device nor an ADB server.

## License

Apache License 2.0, see [LICENSE](LICENSE).
