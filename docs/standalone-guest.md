# Driving an existing Windows PC with East India Standalone Guest

East India Standalone Guest lets a test that runs on a Windows PC drive that same PC: run programs, copy files, start desktop programs, work their windows and take screenshots. The test uses the same `endia` client library and the same calls that drive an East India virtual machine. The PC needs the Standalone Guest alone. It works without the East India service, Hyper-V, a virtual machine, an image, a certificate or a context file.

Use it when the PC already exists and cannot be replaced by a virtual machine, for example because the application under test needs a particular graphics card.

## How it works

East India Standalone Guest installs two programs:

* **The guest service**, the Windows service `EastIndiaGuest`. It runs as LocalSystem and starts with Windows. It runs programs and copies files.
* **The desktop helper.** It runs in a signed-in user's session and works that session's screen, keyboard and mouse.

The guest service answers East India's API on the Windows named pipe `\\.\pipe\eastindia_guest`. On that pipe the PC is one machine named `local`, which is always running and ready. A test on the PC opens the pipe through the client library and calls `local` as it would call any East India machine.

The guest service keeps every network port closed, and Windows refuses a pipe client that runs on another computer. So only a program on the PC itself can call.

## Install

1. Download `EastIndiaStandaloneGuest-<version>.msi` from the [Releases page](https://github.com/teaToolkit/EastIndia/releases).
2. Install it from an elevated command prompt:

   ```
   msiexec /i EastIndiaStandaloneGuest-<version>.msi /qn /l*v install.log
   ```

   Exit code 0 means installed. Exit code 3010 means that the MSI is installed and Windows needs a restart. Windows gives this code when the MSI replaces a desktop helper that is running. Restart the PC before the next test.

The programs need .NET 10 with its ASP.NET Core and Windows Desktop frameworks. When the PC lacks them, the MSI downloads them from Microsoft into `C:\Program Files\EastIndia\dotnet`, so the PC needs internet access during that installation. If the download fails, the installation fails and Windows rolls it back. `C:\ProgramData\EastIndia\install.log` records what was downloaded.

The MSI puts the programs in `C:\Program Files\EastIndia\Guest` and `C:\Program Files\EastIndia\Desktop`. It adds no firewall rule, no group, no account and no sign-in entry. Windows restarts the guest service 5 seconds after a failure.

To check the installation, run `sc query EastIndiaGuest`, which reports `RUNNING`.

## Who may call

LocalSystem and every member of the PC's Administrators group may call. An administrator's process does not have to be elevated. The guest service answers any other account with 403 `PERMISSION_DENIED`.

## Connect

Install the Python client, version 0.0.5 or later, for Python 3.10 or later:

```
pip install "endia>=0.0.5"
```

`EastIndiaClient.local()` connects to the pipe, and `endia.LOCAL_MACHINE` holds the machine name `local`:

```python
from endia import LOCAL_MACHINE, EastIndiaClient

with EastIndiaClient.local() as client:
    print(client.version().version)

    # Run a program and read its exit code and output.
    result = client.execs.run(LOCAL_MACHINE, ["cmd", "/c", "ver"])
    assert result.exit_code == 0
    print(result.stdout.decode())

    # Start a desktop program, wait for its window and take a screenshot.
    started = client.desktop.launch(LOCAL_MACHINE, "notepad.exe")
    client.desktop.wait(LOCAL_MACHINE, started.process_id, "Window", timeout=30)
    shot = client.desktop.screenshot(LOCAL_MACHINE)
    with open("screen.png", "wb") as file:
        file.write(shot.png)
    client.processes.stop(LOCAL_MACHINE, started.process_id)

    # Copy a folder's contents to another folder.
    client.archives.copy_out(LOCAL_MACHINE, "C:/Tests/results/.", "C:/evidence")
```

A test that already connects with `EastIndiaClient.from_env()` needs no change to its code: set `EASTINDIA_HOST=npipe:////./pipe/eastindia_guest` and it connects through the pipe.

The Node client, `npm install endia`, has the same connection from version 0.0.5. The clients' own READMEs list every call: [endia-python](https://github.com/teaToolkit/endia-python) and [endia-node](https://github.com/teaToolkit/endia-node).

These call groups work on `local` as they do on a virtual machine:

| Group | What it does |
|---|---|
| `client.version()` | Reports the guest service's version. |
| `client.machines.list()` and `client.machines.inspect("local")` | List `local` and report `ready`, `desktop_ready` and `desktop_user`. |
| `client.execs` | Runs a program and waits for it, with input, a working folder and environment variables, or starts it and returns at once. |
| `client.processes` | Lists, inspects, waits for and stops processes. |
| `client.archives` | Copies files and folders. |
| `client.desktop` | Starts desktop programs, lists and inspects windows, clicks, types, waits, reads the notification area and takes screenshots. |

## Where programs run

A program that `client.execs` starts runs as LocalSystem in the background session, which has no desktop. Start a program that shows a window with `client.desktop.launch`; it runs as the signed-in user, on that user's desktop.

## Which desktop

The guest service chooses the desktop from the session that the calling process runs in:

* **The caller runs in a signed-in user's session**, for example a test started from that user's command prompt. Every desktop action acts in that session, as that user. If no desktop helper is running there, the guest service starts one and waits up to 30 seconds for it. If the helper does not answer in that time, the call fails with `DESKTOP_UNAVAILABLE`.
* **The caller runs in the background session**, for example as a scheduled task that runs as SYSTEM. Desktop actions go to the first signed-in session whose desktop helper answers and whose desktop is not locked. The guest service starts a helper only for a caller in that helper's own session, so a session has a helper once a program in it has made a desktop call. Until then a background caller gets `DESKTOP_UNAVAILABLE`.

So start the test from the session whose screen it should drive, and keep that session unlocked.

The desktop helper runs without elevation. Windows stops it from sending input to the windows of an elevated program, so run the application under test without elevation when the test must work its windows.

## Elevation prompts

`client.desktop.uac` answers an elevation prompt only when Windows shows the prompt on the normal desktop. Set this registry value once, as an administrator:

```
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v PromptOnSecureDesktop /t REG_DWORD /d 0 /f
```

Without it the call fails with `CAPABILITY_MISSING`.

## What is refused

The PC is not a virtual machine, so the guest service refuses every call that manages one with 422 `ACTION_UNSUPPORTED` and a message that names the route:

* images, builds and bases;
* fleets, Compose and volumes;
* client certificates and system settings;
* statistics, system information, and the machine's log, purpose and update;
* starting, stopping, restarting, pausing, unpausing and removing the machine.

A call that names a machine other than `local` is refused with 404 `NOT_FOUND`.

## Remove

```
msiexec /x EastIndiaStandaloneGuest-<version>.msi /qn
```

The guest service keeps its records in `C:\ProgramData\EastIndia\guest\local\`.

## What has been proved

On 3 December 2026 the installed MSI was tested on a Windows 11 virtual machine. Twenty calls through the Python client, covering every group in the table above, passed for each of three callers: LocalSystem, an elevated administrator, and an administrator without elevation in their own console session. A standard user was refused with 403. Thirteen calls through the Node client passed as LocalSystem.

Four things have not yet been proved:

1. Driving the desktop of a Remote Desktop session.
2. The refusal of a caller on another computer.
3. Answering an elevation prompt through the local connection.
4. That removal leaves no East India file or service behind. The test machine already held East India's own copy of the guest programs, so it could not show this.

The proof ran on a virtual machine. It has not yet been repeated on a physical PC.
