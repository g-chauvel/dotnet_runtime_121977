# Startup-profile cache corruption (dotnet/runtime#121977)

Reproduction of the MulticoreJIT (ProfileOptimization) profile corruption that occurs when
several processes share one profile. Prepared with AI assistance.

## Cause

Processes that use the same profile root write the same file, for example pwsh's
`~/.cache/powershell/StartupProfileData-NonInteractive`. `MulticoreJitRecorder::WriteOutput`
rewrites that file in place (`fopen("wb")`, then buffered writes), without an inter-process
lock.

- Linux: a process that starts during a write can read a truncated or mixed profile. The
  player checks only the header, and a mixed body can end the process at startup with
  `Stack overflow.` (SIGABRT) or a segfault.
- Windows: the file is opened without read sharing. A concurrent reader gets
  `ERROR_SHARING_VIOLATION` and never reads a torn profile.

The fix writes a temp file in the same directory and publishes it with `rename()` on Unix and
`MoveFileExW(MOVEFILE_REPLACE_EXISTING)` on Windows. It also moves the format to version 103,
whose header holds a checksum of the records. A version 102 profile, or one whose records do
not match the checksum, is not replayed and is replaced at exit.

## Requirements

- A .NET SDK that targets `net11.0`, with `dotnet` on `PATH`.
- Linux: `gcc`, glibc, GNU coreutils or uutils (not Alpine/BusyBox).

## Run

```sh
cd linux
chmod +x run.sh
./run.sh
```

```powershell
cd windows
.\run.ps1      # or: powershell -ExecutionPolicy Bypass -File .\run.ps1
```

A run takes about 40 s and leaves its work directory in place (the path is printed).
Parameters: `DUR_MS`, `WRITERS` (Linux, environment), `-DurationMs`, `-Writers` (Windows).

| Exit | Meaning |
|---|---|
| 2 | Bug present: the detector saw an incomplete or torn profile (Linux) or a sharing violation (Windows), and the profile is still the seeded file. |
| 0 | Fixed: every read was complete and valid, every writer succeeded, and the profile is a new file. |
| other | No verdict: harness error, or the detector observed no write window. |

Output of one Linux run on a stock runtime (counts vary):

```
DETECTOR path=.../cache/StartupProfileData-Repro dur=15000ms samples=1382337 OK=152091 (version 102=152091, 103=0) INCOMPLETE=102555 TORN=1127691 SHARING_VIOLATION=0 MISSING=0 ACCESS_DENIED=0 IO_ERROR=0
writers: started=24, failed=0
shim: final-path fopen hits=24, delayed fwrites=49054 (0 = the runtime never wrote the final path in place)
shim: *.tmp opens=0, writers without one=24
profile inode: seeded=474390, final=474390 (unchanged = rewritten in place)
RESULT: NON-ATOMIC -- reader observed an incomplete/torn profile (bug present).
```

On Windows the expected result is `RESULT: CONTENTION` with `SHARING_VIOLATION` > 0. With a
fixed runtime, a few `ACCESS_DENIED` can appear while a rename replaces the file. They are
reported and do not fail the run.

### Other runtimes

`DOTNET_ROOT` selects the runtime under test: a layout with a `dotnet` host and
`shared/Microsoft.NETCore.App/<version>/`, for example a local build assembled per
[using-your-build-with-installed-sdk.md](https://github.com/dotnet/runtime/blob/main/docs/workflow/testing/using-your-build-with-installed-sdk.md).
The seed run prints the runtime used (`runtime: .NET ... from ...`).

```sh
DOTNET_ROOT=/path/to/runtime ./run.sh                  # fixed runtime: exit 0
```
```powershell
$env:DOTNET_ROOT = "C:\path\to\runtime"; .\run.ps1     # fixed runtime: exit 0
```

For a runtime older than .NET 11, set `<TargetFramework>` to that version in
`app/mcjrepro.csproj` and `detector/detector.csproj`. The corruption still reproduces, but
the shim reports 0 hits because these runtimes write the profile through another path. The
write window is then narrower, and a run can end without a verdict.

## How it works

- `app/Program.cs`: each process calls `ProfileOptimization.StartProfile` on the same file,
  as pwsh does. Workers write profiles of different sizes.
- `detector/Detector.cs`: reads the profile in a loop and validates the whole record stream
  (record types and sizes, module indexes, header counts, end of file, checksum for version
  103). It counts `INCOMPLETE` (shorter than the header), `TORN` (valid header over records
  that do not match it, the state that crashes the player), `MISSING`, and on Windows
  `SHARING_VIOLATION` and `ACCESS_DENIED`.
- `linux/mcj_delay.c`: `LD_PRELOAD` shim that delays `fopen` and each `fwrite` of the final
  profile path, to widen the write window. It hooks stdio because glibc's stdio calls its
  internal `open`/`write` without going through `LD_PRELOAD`. Each writer reports its hits on
  the final path and its opens of a `*.tmp` file.
- `windows/run.ps1`, `linux/run.sh`: drivers. They compare the final profile with the seeded
  one (inode on Linux, file index on Windows): a rename installs a new file, an in-place
  write keeps the same one. On Linux, exit 0 also requires 0 hits on the final path and a
  `*.tmp` open by every writer.

## Limits

- The detector checks the record structure only. It does not check method tokens or
  signatures, and does not run the replay.
- A run tests one runtime. When unpatched and patched processes share a profile, the
  unpatched ones still rewrite it in place. Patched readers reject what they write (version
  102 or checksum mismatch), and the two groups stop replaying each other's profile.

## Startup crash

The crash reported in the issue appears when many such processes share one `$HOME` under a
CPU-limited cgroup (`--cpus=2` or `CPUQuota=200%`) on an otherwise idle host: `Stack overflow.`
(exit 134) or a segfault (exit 139). It is probabilistic, typically after a few minutes. The
harness measures the write instead of waiting for the crash.
