# Settings → System

Version information, Report a problem, storage, the logs, and restarting or shutting down.

## System

An info block with the NebulaScreen version, the NebulaOS build, boot slot, kernel, host name and
storage. Buttons:

![The System page: version, build, boot slot, kernel, host name and storage](images/r-system.png)

*The real screen app, showing data from a printer running NebulaOS.*

| Button | What it does |
|---|---|
| **Report a problem** | Three steps: set the **Log level** (Info / Warning / Debug / Verbose; Debug stays on until you switch it back; Verbose switches back to Info after 24 hours), **Save logs to USB**, and report on GitHub (QR code and address on screen). |
| **Storage** | Disk usage, **Free up space** and **Clean up Creality files** — see [Resetting](Resetting#freeing-up-space). Neither removes the figures behind [Statistics](Screen-Printer#statistics-panel). |
| **Logs** | Read log files on the screen, including the Wi-Fi lines of `system.log`. |
| **Restart GUI** | Restarts NebulaScreen only. Klipper keeps running. |
| **CPU at 1200 MHz** | Off = 912 MHz (the default), on = Creality's 1200 MHz. See [CPU speed](#cpu-speed) below. |
| **Reboot** / **Shut down** | Ask first. Since 1.0.6, Shut down really shuts the pad down: it stays off until you switch the printer off and on again. |

**Logs** lists the printer's log files on the left; tap one to read it on the right:

![The Logs page: the list of log files, with boot-timing.log open](images/p-logs.png)

*The real screen on a printer running NebulaOS. The open log is `boot-timing.log`.*

![The Reboot question](images/reboot-confirm.png)

*The real screen app, showing data from a printer running NebulaOS.*

![The Shut down question](images/shutdown-confirm.png)

*The real screen app, showing data from a printer running NebulaOS.*

**Save logs to USB** (in Report a problem) also asks first:

![The Save logs to USB question](images/report-save-confirm.png)

*The real screen app, showing data from a printer running NebulaOS.*

---

Previous: [Settings → Printer](Screen-Printer) · [Using NebulaScreen](Screen-Reference) · Next: [Settings → Updates](Screen-Updates)

## CPU speed

NebulaOS runs the CPU at 912 MHz instead of Creality's 1200. Why: at 1200 our test printer's CPU
got a floating-point calculation wrong about once every 270 test runs. At 912 it was once in
877,000 (details in [#41](https://github.com/NebulaOS-KE/NebulaOS/issues/41)).

**CPU at 1200 MHz** off = 912 MHz, the default, and what we recommend. On = 1200 MHz. The screen
asks first, then restarts the printer. It doesn't work while printing. The line under the switch
shows the speed the CPU is actually running at. This switch is only on the touchscreen, not in
Mainsail. Needs NebulaOS 1.0.6 or newer.

If the printer freezes or crashes within 2 minutes of starting at 1200, it goes back to 912 on its
own and tells you on the screen. One power cut in that window doesn't count, a second one in a row
does. You can always switch back to 1200, but if it keeps happening, stick with 912.
