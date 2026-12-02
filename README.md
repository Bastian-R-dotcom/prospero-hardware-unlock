# Prospero Hardware Unlock

Prospero Hardware Unlock v1.2 is an ELF payload for the standard PS5 on 13.60 firmware. It lets you request the highest CPU performance state (**P0**), set a GPU clock target in MHz, and adjust the target temperature for the console's automatic fan control while a native PS5 game is running. The configuration and status readings are available through the console's FTP server.

## Requirements

- A standard PS5 with a working ELF loader.
- A running FTP server on the console with access to `/data`.
- A native PS5 game with a title ID starting with `PPSA`, such as GTA 6.

## Warning

- Use Prospero Hardware Unlock at your own risk. Its developers are not responsible for any damage resulting from the use of the payload.

- We recommend monitoring temperatures during gameplay.

## Quick start

1. Import `prospero-hardware-unlock_v1.2.elf` into Payload Manager or launch it with your ELF loader. If an older version is running, stop it before starting the new one.
2. Open `/data/hardware-unlock/settings.txt` over FTP. On first launch, the ELF creates the file with all settings set to `0`. Later launches use the saved settings.
3. To enable automatic CPU retries, request **2,230 MHz** for the GPU, and set a **65 °C** fan target, save the settings below and upload the file back to the console. In FileZilla, select **Transfer → Transfer type → Binary**.
4. Start the game or return to it if it is already running. Open `/data/hardware-unlock/status.txt` over FTP to check the payload execution result.

```ini
cpu_boost=1
cpu_auto=1
gpu_mhz=2230
fan_target_c=65
```

The running process is named `pldhrdunlock.elf`.

## Configuration

| Setting | Values | Effect |
| --- | --- | --- |
| `cpu_boost` | `0` or `1` | `1` requests P0 for cores in another P-state. `0` disables CPU requests. |
| `cpu_auto` | `0` or `1` | When `cpu_boost=1`, setting this to `1` enables automatic retries. This setting is optional and defaults to `0`. |
| `gpu_mhz` | `0`, `1800` to `2200` in 50 MHz steps, or `2230` | Sends the target frequency to the GPU driver. `0` disables GPU requests. |
| `fan_target_c` | `0` or `30` to `90` in °C | Sets the target for automatic fan control. This setting is optional and defaults to `0`. |

`cpu_boost` and `gpu_mhz` are required. The file supports comments starting with `#` and Windows line endings.

The ELF applies the settings to a newly detected PS5 game as soon as valid settings are available. It also applies them after accepting an edit or re-upload during gameplay.

P0 selects a CPU performance state. `gpu_mhz` sets a GPU clock target. The firmware continues to manage the actual clock speeds based on load and the available power budget.

## Fan temperature target

Set `fan_target_c` to a temperature in degrees Celsius to request a cooling target during a native PS5 game. This setting works independently of the CPU and GPU requests. The console's automatic fan controller uses the APU's internal temperature and the highest reading from three motherboard sensors. [Interview with PS5 mechanical design lead Yasuhiro Ootori](https://www.4gamer.net/games/990/G999027/20201016035/).

The ELF reads the active fan profile, changes the target when needed, and verifies the result by reading the profile back. If the console replaces its profile during gameplay, the ELF can apply the configured target to that profile. A failed write or failed verification pauses further attempts until a valid settings reload or a game change.

When you set `fan_target_c=0`, exit the game, or stop the ELF normally, it attempts to restore the previous target if the active profile still matches the one it wrote.

## Disabling requests

Set `cpu_boost`, `cpu_auto`, `gpu_mhz`, and `fan_target_c` to `0`. To restore the original clock profile, save these settings and restart the console.

## Notifications

| Event | PS5 notification |
| --- | --- |
| Payload starts | `Prospero Hardware Unlock v1.2 is starting.` followed by `By @Bastian-R-dotcom` on the next line. |
| Settings update accepted | `Prospero Hardware Unlock settings updated.` |
| Settings file fails validation | `Prospero Hardware Unlock rejected settings.txt.` followed by the validation error on the next line. |
| Native PS5 game detected | `Prospero Hardware Unlock detected PS5 game PPSA38500.` The message includes the detected title ID. |

The payload sends the game notification once per newly detected game session, including when a game is already running at startup.

## Polling

Settings, game detection, and hardware readings share one polling loop. The first pass runs at startup. The ELF waits **3 seconds** after each pass, so the time between passes also includes file and driver operations.

| Operation | Timing |
| --- | --- |
| `settings.txt` | Read at the start of each pass. Validation requires two consecutive matching reads. A stable edit is usually validated **3–6 seconds** after the FTP transfer finishes. |
| Native PS5 game detection | Checked each pass after reading `settings.txt`. |
| GPU clock request (`gpu_mhz`) | With a nonzero target, the ELF attempts one request when it first applies valid settings to a detected game. Each accepted edit or re-upload of `settings.txt` during gameplay triggers another request in the same pass. |
| GPU clock reading (`gpu_reported_mhz`) | Sampled on every pass while a native PS5 game is detected, about **3 seconds** plus processing time between readings. Sampling continues during the CPU retry cooldown. |
| CPU clock and P-state readings | All eight cores are sampled on the same pass as the GPU clock. |
| Fan target and telemetry | Checked on each pass while the fan option is enabled, valid settings are loaded, and a native PS5 game is detected. The fan controller adjusts its duty between polls. |
| `status.txt` | Checked at the end of each pass and rewritten when its contents change. |

### Automatic CPU retries

With `cpu_boost=1` and `cpu_auto=1`, retries use the CPU readings from the polling loop. The ELF needs **four consecutive samples** with at least one core outside P0 before it can retry. Each retry starts a new count of four samples and the timer enforces a **5-second minimum** between attempts. With the usual polling interval, persistent non-P0 readings lead to retries about **12 seconds** apart.

A retry can request P0 for multiple cores and counts as one attempt even if the driver returns an error. After **10 automatic retry attempts**, the ELF waits **5 minutes** before it can start another batch. It retries on the first eligible pass after the cooldown.

Settings checks, CPU readings, fan checks, and `status.txt` updates also continue during the cooldown. A valid settings reload can still apply its CPU and GPU clock requests. The retry schedule carries over when you reload the settings or switch games during the same payload session.

## Reading `status.txt`

Download a fresh copy of `status.txt` over FTP to see the latest values.

| Field | Meaning |
| --- | --- |
| `hardware_unlock` | Payload version, shown as `1.2` for this release. |
| `game` | Detected game title ID. `waiting_for_ps5_game` means the ELF is waiting for a native PS5 game. |
| `settings_status` | `ready` means the ELF has validated the settings. `waiting_for_stable_file` means it is waiting for a matching read. Check `settings_error` if the state is `invalid` or `unavailable`. |
| `cpu_result` | `already_p0` means all eight cores were already in P0 during the initial check. `request_accepted` means the driver accepted the requests it received. |
| `cpu_p0_requests` | Number of accepted per-core P0 requests when the settings were applied. The ELF skips cores already in P0. |
| `cpu_auto_state` | `all_p0` means all eight cores were in P0 in the latest reading. `observing` means the ELF is collecting readings or waiting to retry. `cooldown` means the five-minute pause is active. |
| `cpu_auto_result` and `cpu_auto_p0_requests` | Result of the latest automatic retry and the number of per-core P0 requests accepted in that retry. |
| `cpu_core_N_pstate` and `cpu_core_N_reported_mhz` | P-state and clock speed reported by the driver for CPU core `N` (0 to 7). A P-state of `0` means P0. |
| `gpu_requested_mhz` and `gpu_reported_mhz` | Configured GPU clock target and reported GPU clock speed. The two values can differ. `gpu_result=request_accepted` confirms that the driver accepted the target. |
| `fan_target_c` | The target you requested in `settings.txt`, in °C. `0` disables the override. |
| `fan_reported_target_c` | The active target that the ELF reads back from the fan controller, in °C. |
| `fan_original_target_c` | The target the active profile was using before the ELF changed it, in °C. This is the value the ELF attempts to restore. |
| `fan_filtered_temperature_c` and `fan_duty_percent` | Filtered temperature from the fan controller and the PWM duty it applies, as a percentage. `fan_sample_errno` reports a telemetry read error. |
| `fan_result` | `active` means the target read back matches the configured value. Driver and verification errors include `fan_request_errno`. |

If the active profile starts at 91 °C and you request 70 °C, a successful change looks like this in `status.txt`.

```text
fan_target_c=70
fan_reported_target_c=70
fan_original_target_c=91
```

If a driver request fails, check the available *_request_errno fields. For fan control, fan_request_errno gives the error code if opening the driver, reading or writing the fan profile, or verifying the change fails. fan_result identifies the failed step. fan_sample_errno reports an error reading the filtered temperature and PWM duty.

For CPU requests, partial_driver_error means the driver accepted requests for some cores and rejected at least one. For a core-specific error, cpu_error_core or cpu_auto_error_core identifies the first affected core.

## License and credits

This project is licensed under **GPL-3.0-only**. [License text](LICENSE).

Thanks to Bastian-R-dotcom for adding CPU and GPU monitoring, notification triggers, polling, P0 retries, support for native PS5 games, automatic game detection & fans target temperature. [GitHub profile](https://github.com/Bastian-R-dotcom).

Thanks to gasb07 and the NeoEnabler contributors for the original clock-control commands. [NeoEnabler](https://github.com/gasb07/NeoEnabler).

Thanks to PSDevWiki for its PS5 documentation. [PSDevWiki](https://www.psdevwiki.com/).

Thanks to drakmor for documenting the native fan controller. [PS5 fan control technical reference](https://github.com/drakmor/fan_target/blob/main/ps5_fan_control_technical_reference.md).
