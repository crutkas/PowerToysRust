# Phase 1: Rust Module Foundation + First Module Port (Awake)

## Problem

The PowerToys runner loads C++ module DLLs via `LoadLibraryW` → `GetProcAddress("powertoy_create")`. That function returns a `PowertoyModuleIface*` — a C++ abstract class with a vtable. Rust can't directly produce a C++ vtable. We need to solve this FFI boundary, integrate Cargo into the MSBuild pipeline, and prove the approach works by shipping the Awake module as Rust.

## Approach

Three workstreams that must happen together:

1. **Build Integration** — Get `Microsoft.Build.Cargo` SDK working in the PowerToys solution
2. **FFI Bridge** — Enable the C++ runner to load Rust module DLLs
3. **Pilot Module** — Port the Awake module interface from C++ to Rust

---

## 1. Build Integration: Microsoft.Build.Cargo

Microsoft ships an official MSBuild SDK for Cargo: [`Microsoft.Build.Cargo`](https://www.nuget.org/packages/Microsoft.Build.Cargo). This lets `.cargoproj` files sit in the VS solution alongside `.vcxproj` and `.csproj` files.

### What to do

**a) Add Cargo SDK to the repo:**

```
// global.json (update existing or create)
{
  "msbuild-sdks": {
    "Microsoft.Build.Cargo": "1.0.347-preview"  // or latest stable
  }
}
```

**b) Create a Cargo workspace at the repo root:**

```
// src/rust/Cargo.toml
[workspace]
resolver = "2"
members = [
  "powertoys-module-ffi",
  "modules/awake-module-interface",
]

[workspace.dependencies]
windows = { version = "0.58", features = [
    "Win32_Foundation",
    "Win32_System_LibraryLoader",
    "Win32_UI_WindowsAndMessaging",
    "Win32_System_Threading",
    "Win32_Security",
] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

**c) Create `.cargoproj` files for each Rust crate:**

```xml
<!-- src/rust/modules/awake-module-interface/AwakeModuleInterface.cargoproj -->
<Project Sdk="Microsoft.Build.Cargo">
  <PropertyGroup>
    <!-- Output goes to the same bin directory as C++ DLLs -->
    <CargoTargetDir>$(SolutionDir)$(Platform)\$(Configuration)\modules\Awake</CargoTargetDir>
  </PropertyGroup>
</Project>
```

**d) Add to PowerToys.slnx:**

Add the `.cargoproj` to the solution. MSBuild will invoke `cargo build` as part of the normal build. `msbuild /t:build` builds Rust. `msbuild /t:test` runs `cargo test`. `msbuild /t:clean` runs `cargo clean`.

**e) CI/CD:**

- Add `rustup` install to the build pipeline (if not already present)
- Ensure `x86_64-pc-windows-msvc` target is available
- Cargo builds are cached via `CARGO_HOME` and `target/` directory caching

**f) Installer integration:**

The PowerToys installer (`installer/PowerToysSetupVNext/`) uses WiX v4. Each module has a `.wxs` file defining its file components. The build flow:

1. MSBuild compiles everything → `$(BinDir)\` (e.g., `x64\Release\`)
2. `generateFileComponents.ps1` scans `$(BinDir)` and auto-generates WiX component XML
3. WiX compiles the `.wxs` files into an MSI

For Rust artifacts, we need:
- Cargo's output DLLs/EXEs to land in the same `$(BinDir)` layout that WiX expects
- Set `CARGO_TARGET_DIR` (or use `.cargo/config.toml`) to output to `$(BinDir)\modules\Awake\` for the DLL and `$(BinDir)\` for the EXE
- The `generateFileComponents.ps1` will automatically pick up new files — no manual WiX editing needed for file components
- Update `.pipelines/ESRPSigning_core.json` to include `*.dll` and `*.exe` patterns for Rust outputs (Rust PE binaries are signable with standard signtool)
- ARM64: ensure `aarch64-pc-windows-msvc` Rust target is installed for ARM64 builds

### Directory structure

```
src/rust/
├── Cargo.toml                              # Workspace root
├── powertoys-module-ffi/
│   ├── Cargo.toml
│   ├── src/
│   │   ├── lib.rs                          # Safe Rust trait + FFI bridge
│   │   └── vtable.rs                       # C++ vtable compatibility layer
│   └── PowerToysModuleFFI.cargoproj
└── modules/
    └── awake-module-interface/
        ├── Cargo.toml
        ├── src/
        │   └── lib.rs                      # Awake module implementation
        └── AwakeModuleInterface.cargoproj
```

---

## 2. FFI Bridge: The Vtable Problem

### The challenge

The runner does this (from `src/runner/powertoy_module.cpp`):

```cpp
auto handle = LoadLibraryW(filename.data());
auto create = reinterpret_cast<powertoy_create_func>(GetProcAddress(handle, "powertoy_create"));
auto pt_module = create();  // Returns PowertoyModuleIface*
// Then calls pt_module->get_key(), pt_module->enable(), etc. via C++ vtable dispatch
```

`PowertoyModuleIface` is a C++ abstract class. The runner dereferences a **C++ vtable pointer** to call virtual methods. Rust can't produce MSVC-compatible vtables directly.

### Three options (pick one)

#### Option A: Thin C++ adapter DLL (safest, no runner changes)

Keep a ~50 LOC C++ file that implements `PowertoyModuleIface` and delegates every call to Rust `extern "C"` functions:

```cpp
// adapter.cpp — linked with the Rust static lib
extern "C" {
    const wchar_t* rust_awake_get_name();
    const wchar_t* rust_awake_get_key();
    void rust_awake_enable();
    void rust_awake_disable();
    bool rust_awake_is_enabled();
    bool rust_awake_get_config(wchar_t* buffer, int* buffer_size);
    void rust_awake_set_config(const wchar_t* config);
    void rust_awake_destroy();
}

class RustAwakeModule : public PowertoyModuleIface {
    const wchar_t* get_name() override { return rust_awake_get_name(); }
    const wchar_t* get_key() override { return rust_awake_get_key(); }
    void enable() override { rust_awake_enable(); }
    void disable() override { rust_awake_disable(); }
    bool is_enabled() override { return rust_awake_is_enabled(); }
    bool get_config(wchar_t* b, int* s) override { return rust_awake_get_config(b, s); }
    void set_config(const wchar_t* c) override { rust_awake_set_config(c); }
    void destroy() override { rust_awake_destroy(); delete this; }
};

extern "C" __declspec(dllexport) PowertoyModuleIface* __cdecl powertoy_create() {
    return new RustAwakeModule();
}
```

The Rust crate compiles as a `staticlib`. The C++ adapter links against it. Result: a single `.dll` with a C++ vtable that the runner understands, but all logic in Rust.

**Pros:** Works today, no runner changes, zero risk to existing modules.
**Cons:** ~50 LOC of C++ boilerplate per module. Can be templated/generated.

#### Option B: Runner-side C ABI support (cleanest long-term)

Add a second entry point to the runner. If `powertoy_create` isn't found, try `powertoy_create_v2` which returns a C function table:

```cpp
// In runner/powertoy_module.cpp — add alongside existing load:
struct PowertoyModuleV2 {
    void* context;
    const wchar_t* (*get_name)(void* ctx);
    const wchar_t* (*get_key)(void* ctx);
    bool (*get_config)(void* ctx, wchar_t* buffer, int* buffer_size);
    void (*set_config)(void* ctx, const wchar_t* config);
    void (*enable)(void* ctx);
    void (*disable)(void* ctx);
    bool (*is_enabled)(void* ctx);
    void (*destroy)(void* ctx);
    size_t (*get_hotkeys)(void* ctx, Hotkey* buffer, size_t buffer_size);
    bool (*on_hotkey)(void* ctx, size_t hotkeyId);
    // ... remaining methods
};
```

Runner wraps this in a `PowertoyModuleIface` adapter internally. Rust modules export `powertoy_create_v2()` returning this struct directly.

**Pros:** Pure C ABI — no C++ boilerplate per module. Future-proof for any language.
**Cons:** Requires a small runner change. Slight risk.

#### Option C: Manual MSVC vtable in Rust (fragile, not recommended)

Manually construct the MSVC vtable layout in Rust using `#[repr(C)]`. This is brittle, compiler-version-dependent, and hard to maintain. **Not recommended.**

### Recommendation: Start with Option A, plan for Option B

Option A lets us ship Phase 1 without touching the runner. Option B is the right long-term architecture and can be added in a follow-up PR. Both options are backward-compatible — old C++ modules continue to work unchanged.

---

## 3. Pilot Module: Awake

### What Already Exists

**`crutkas/awake`** ([github.com/crutkas/awake](https://github.com/crutkas/awake)) — a complete standalone Rust Awake binary:

- ✅ `SetThreadExecutionState` via `windows-sys` — prevent sleep/display sleep
- ✅ `caffeinate`-compatible CLI (`-d`, `-i`, `-s`, `-t`, `-w`, `--list`)
- ✅ `uutils` convention — `uumain()` library entry point for embedding
- ✅ RAII guard pattern — sleep state reset on drop
- ✅ Process management — run child commands, watch PIDs, Ctrl+C handling
- ✅ 20+ integration tests via `assert_cmd` + `predicates`
- ✅ Process listing with window enumeration
- ✅ Cross-compilable, minimal binary (~200-400 KB)

**This replaces the C# `PowerToys.Awake.exe`.** The C++ module interface DLL (`AwakeModuleInterface`) still needs porting — it's the thin shim loaded by the runner that launches the Awake process.

### What's Left for Phase 1

Since the Awake binary is done, Phase 1 reduces to:

1. **Build integration** — Get Cargo + MSBuild working
2. **FFI bridge** — `powertoys-module-ffi` crate (PowerToyModule trait)
3. **Awake module DLL** — Rust DLL implementing `PowertoyModuleIface` that:
   - Either **launches** `awake.exe` (same architecture as today: C++ DLL → C# exe)
   - Or **embeds** `uu_awake::uumain()` directly in the DLL (simpler, no separate process)
4. **Integration into PowerToys repo** — Add `crutkas/awake` as a workspace member or submodule

### Embedding vs. Launching

| Approach | Pros | Cons |
|----------|------|------|
| **Embed** `uumain()` in DLL | Simpler, no IPC, no process management | Settings/config would need adaptation |
| **Launch** `awake.exe` | Same architecture as today, familiar | Extra process, needs exit event signaling |

**Recommendation:** Start with **launching** (matches current architecture, less risk), plan to **embed** later.

### What the Rust DLL needs to do

Port `src/modules/awake/AwakeModuleInterface/dllmain.cpp` (~160 LOC):
- `enable()` → `CreateProcessW` to launch `awake.exe` with `--use-pt-config --pid <runner_pid>`
- `disable()` → Signal `AWAKE_EXIT_EVENT` named event
- `get_config()` / `set_config()` → JSON settings serialization
- `gpo_policy_enabled_configuration()` → Registry check for Awake GPO policy
- `get_name()` / `get_key()` → Return `L"Awake"` wide strings

---

## Todos (ordered)

### 1. Build system setup
- [ ] Add `Microsoft.Build.Cargo` SDK to `global.json`
- [ ] Create `src/rust/Cargo.toml` workspace
- [ ] Create `powertoys-module-ffi` crate skeleton
- [ ] Create `.cargoproj` file, add to PowerToys.slnx
- [ ] Verify `msbuild /t:build` invokes Cargo and produces a `.dll` / `.lib`
- [ ] Add Rust toolchain install to CI pipeline (`.pipelines/`)

### 2. FFI bridge crate (`powertoys-module-ffi`)
- [ ] Define `PowerToyModule` Rust trait with all `PowertoyModuleIface` methods
- [ ] Define `Hotkey`, `HotkeyEx`, `GpoRuleConfigured` Rust types matching C++ layout
- [ ] Implement `extern "C"` function exports that delegate to the trait
- [ ] Create C++ adapter template (`adapter.cpp`) — ~50 LOC
- [ ] Integration test: build a no-op Rust module, load it in a test harness
- [ ] Verify DLL loads via `LoadLibrary` + `GetProcAddress("powertoy_create")` works

### 3. Awake module DLL port
- [ ] Create `awake-module-interface` Rust crate
- [ ] Implement `PowerToyModule` trait for `AwakeModule`
- [ ] Port process launch logic (launches `awake.exe` from `crutkas/awake`)
- [ ] Port exit event signaling (`CreateEventW`, `SetEvent`)
- [ ] Port settings get/set (inline JSON for now)
- [ ] Port GPO policy check (registry read)
- [ ] Integrate `crutkas/awake` into workspace (submodule or copy)
- [ ] Build produces DLL compatible with runner
- [ ] Manual test: replace existing Awake DLL with Rust version, verify it works
- [ ] Run existing Awake UI tests against Rust backend
- [ ] Remove old C++ `AwakeModuleInterface` project

### 4. Validation
- [ ] Awake module loads in runner without errors
- [ ] Awake.exe launches on enable, exits on disable
- [ ] Settings round-trip (get_config → set_config → verify)
- [ ] GPO policy respected
- [ ] No memory leaks (run under Application Verifier)
- [ ] CI builds green (MSBuild + Cargo)

### 5. Installer Integration
- [ ] Rust DLL output lands in correct `$(BinDir)\modules\Awake\` directory
- [ ] Rust `awake.exe` output lands in correct `$(BinDir)\` directory
- [ ] Update `installer/PowerToysSetupVNext/Awake.wxs` if filenames change
- [ ] Run `generateFileComponents.ps1` to regenerate component lists
- [ ] Verify ESRP code signing works for Rust `.dll` and `.exe` files
   - Update `.pipelines/ESRPSigning_core.json` to include Rust binary patterns
   - Rust PE binaries sign with same signtool as C++ — same format, just verify
- [ ] Build full installer (`PowerToysSetup.slnx`) with Rust artifacts included
- [ ] Install → verify Awake module appears → enable → works → uninstall → clean

---

## Risk Mitigations

| Risk | Mitigation |
|------|-----------|
| `Microsoft.Build.Cargo` is preview | Fall back to MSBuild `<Exec>` custom target calling `cargo build` directly. ~10 lines of MSBuild XML. |
| C++ vtable adapter is boilerplate | Create a template/generator. Each new module is copy-paste-rename of ~50 LOC. |
| Awake module has subtle Win32 behavior | Keep the C++ version as a fallback. Feature-flag which DLL the runner loads. |
| Team unfamiliarity with Rust | Awake is ~160 LOC — small enough to learn on. The `powertoys-module-ffi` crate is the hard part and only needs to be written once. |

---

## Success Criteria

Phase 1 is done when:
1. ✅ `msbuild /t:build` builds both C++ and Rust projects in one invocation
2. ✅ A Rust DLL implementing the Awake module loads in the PowerToys runner
3. ✅ Awake functionality works identically to the C++ version
4. ✅ CI pipeline builds and tests the Rust code
5. ✅ The `powertoys-module-ffi` crate is documented and ready for the next module

## What comes next

With the FFI bridge and build integration proven, Phase 1 expansion ports 7 more simple module interfaces (EnvironmentVariables, PowerOCR, PowerDisplay, LightSwitch, PowerAccent, Workspaces, MouseWithoutBorders). These are all mechanical — implement the same `PowerToyModule` trait with module-specific process launch logic.

---

## 5. Comprehensive Test Plan

Every module needs tests before, during, and after the Rust port. Below is the full inventory of **existing tests** and **new tests to add**. The goal: every area of PowerToys has thorough test coverage so we can port with confidence and move fast.

### Existing Test Coverage (current state)

#### C++ Unit Tests (10 projects)
| Test Project | Tests | Module |
|-------------|-------|--------|
| `UnitTests-CommonLib` | Common library functions | `src/common/` |
| `UnitTests-CommonUtils` | Utility functions | `src/common/` |
| `FancyZonesTests/UnitTests` | Zone calculation, snapping logic | FancyZones |
| `KeyboardManagerEditorTest` | Key remapping editor logic | KeyboardManager |
| `KeyboardManagerEngineTest` | Hook engine, key interception | KeyboardManager |
| `PowerRenameTest` | Rename operations | PowerRename |
| `PowerRenameLibUnitTests` | Rename library logic | PowerRename |
| `PowerRename.FuzzingTest` | Fuzz testing rename patterns | PowerRename |
| `FileLocksmithCLIUnitTests` | File handle enumeration | FileLocksmith |
| `WorkspacesLibUnitTests` | Workspace management | Workspaces |

#### C# Unit Tests (50+ projects)
| Area | Test Projects | Coverage |
|------|--------------|----------|
| **CmdPalette** | 14 test projects | Extensions, ViewModels, Common, UI tests |
| **Launcher/PowerToys Run** | 12 plugin test projects | Calculator, Registry, System, TimeDate, etc. |
| **PreviewPane** | 13 handler test projects | SVG, PDF, Markdown, QOI, Gcode, Bgcode, STL |
| **AdvancedPaste** | Unit tests + fuzz tests | Paste operations |
| **ColorPicker** | Unit tests | Color manipulation, UI |
| **FancyZones** | Editor unit tests + fuzz tests | Zone editor logic |
| **Hosts** | Unit tests + fuzz tests | Host file operations |
| **ImageResizer** | Unit tests | Image resize logic |
| **MouseJump** | Unit tests | Mouse coordinate math |
| **MouseWithoutBorders** | Unit tests | Network protocol |
| **PowerDisplay** | Unit tests | Display library |
| **RegistryPreview** | Fuzz tests | Registry file parsing |
| **Settings UI** | Unit tests | Settings logic |
| **Interop** | Unit tests | C++/C# interop |
| **DSC** | Unit tests | Desired State Configuration |

#### UI Tests (using WinAppDriver)
| Module | Project |
|--------|---------|
| AdvancedPaste | `AdvancedPaste-UITests` |
| CmdPalette | `Microsoft.CmdPal.UITests` |
| ColorPicker | `UITest-ColorPicker` |
| FancyZones | `FancyZones.UITests` + `FancyZonesEditor.UITests` |
| Hosts | `HostsEditor.UITests` |
| LightSwitch | `LightSwitch.UITests` |
| MeasureTool | `ScreenRuler.UITests` |
| MouseUtils | `MouseUtils.UITests` |
| Peek | `Peek.UITests` |
| PowerOCR | `PowerOCR.UITests` |
| PowerRename | `PowerRename.UITests` |
| Settings | `UITest-Settings` |
| Workspaces | `Workspaces.Editor.UITests` |

### Gaps: Modules With NO Tests

| Module | C++ Code | Has Unit Tests? | Has UI Tests? | Priority |
|--------|----------|----------------|---------------|----------|
| **Awake** | ModuleInterface shim | ❌ None | ❌ None | 🔴 Must add (Phase 1 pilot) |
| **AlwaysOnTop** | Full C++ module | ❌ None | ❌ None | 🔴 Must add |
| **ShortcutGuide** | Full C++ module | ❌ None | ❌ None | 🔴 Must add |
| **PowerAccent** | KeyboardService | ❌ None | ❌ None | 🟡 Should add |
| **CropAndLock** | Full C++ module | ❌ None | ❌ None | 🟡 Should add |
| **ZoomIt** | Full C++ module | ❌ None | ❌ None | 🟡 Should add |
| **NewPlus** | Shell extension | ❌ None | ❌ None | 🟡 Should add |
| **EnvironmentVariables** | ModuleInterface shim | ❌ None | ❌ None | 🟢 Nice to have |
| **PowerDisplay** | ModuleInterface shim | ✅ Lib tests | ❌ None | 🟢 Partial |
| **Runner** | Main process | ❌ None | ❌ None | 🔴 Must add |

### New Tests to Add for Phase 1

#### A. FFI Bridge Tests (Rust — `cargo test`)

```
src/rust/powertoys-module-ffi/tests/
├── test_vtable_layout.rs        # Verify C++ vtable struct layout matches
├── test_module_lifecycle.rs     # create → enable → disable → destroy
├── test_hotkey_registration.rs  # get_hotkeys buffer fill
├── test_config_serialization.rs # get_config / set_config roundtrip
├── test_gpo_policy.rs           # GPO enum values match C++ definitions
└── test_dll_export.rs           # LoadLibrary + GetProcAddress works
```

| Test | What It Validates |
|------|-------------------|
| **vtable_layout** | C-compatible struct fields match `PowertoyModuleIface` memory layout exactly |
| **module_lifecycle** | Module starts disabled, enable() activates, disable() deactivates, destroy() cleans up |
| **hotkey_registration** | `get_hotkeys()` fills buffer correctly, handles null buffer / too-small buffer |
| **config_serialization** | `get_config()` outputs valid JSON, `set_config()` parses and persists |
| **gpo_policy** | `gpo_rule_configured_t` enum values (-3 through -1, 0, 1) match C++ exactly |
| **dll_export** | Built DLL can be loaded with `LoadLibrary`, `powertoy_create` resolves, returns non-null |

#### B. Awake Module Tests

**Already existing** in `crutkas/awake` (20+ tests):
- ✅ Help/version flags
- ✅ Error cases (unknown flags, invalid timeout, invalid PID)
- ✅ Timed mode (exits after timeout, zero timeout, combined flags)
- ✅ Command execution (success, exit code forwarding, not found)
- ✅ PID watching (nonexistent PID)
- ✅ Disk warning on Windows
- ✅ Process listing (apps only, all, short flags)

**New tests to add** for the module DLL:

```
src/rust/modules/awake-module-interface/tests/
├── test_awake_module_lifecycle.rs    # Enable launches awake.exe, disable kills it
├── test_awake_settings.rs            # Settings JSON parse/serialize/persist
├── test_awake_gpo.rs                 # GPO registry policy respected
├── test_awake_event_signaling.rs     # Named exit event created and signaled
└── test_awake_config_roundtrip.rs    # get_config → buffer → parse → verify
```

| Test | What It Validates |
|------|-------------------|
| **module_lifecycle** | `enable()` spawns `awake.exe`. `disable()` signals exit event. Process terminates. |
| **settings** | JSON config serializes all expected fields. `set_config()` persists to correct file path. |
| **gpo** | When GPO registry key says "disabled", module reports disabled. |
| **event_signaling** | Named event `AWAKE_EXIT_EVENT` created, signaled, process responds. |
| **config_roundtrip** | `get_config()` → buffer → JSON parse → `set_config()` → re-read → values match |

#### C. Integration Tests (Rust + C++ runner)

```
src/rust/tests/integration/
├── test_runner_loads_rust_module.rs  # Runner loads Rust DLL successfully
├── test_side_by_side.rs              # Rust + C++ modules coexist
└── test_module_hot_reload.rs         # Disable → replace DLL → enable
```

| Test | What It Validates |
|------|-------------------|
| **runner_loads** | Runner discovers and loads the Rust Awake DLL. `get_key()` returns "Awake". Module appears in Settings UI. |
| **side_by_side** | Rust Awake module works while all other C++ modules are loaded. No interference. |
| **hot_reload** | Swap C++ DLL for Rust DLL. Runner loads new version on next start. |

#### D. Behavioral Parity Tests (PowerShell / C# test harness)

These verify the Rust module behaves **identically** to the C++ version:

```
src/rust/tests/parity/
├── Test-AwakeEnableDisable.ps1    # Enable → verify process → disable → verify exit
├── Test-AwakeSettings.ps1         # Change settings → verify file written → restart → verify applied
├── Test-AwakeGPO.ps1              # Set GPO key → verify module disabled
├── Test-AwakeEventSignaling.ps1   # Verify named event created and signaled correctly
└── Test-AwakeProcessArgs.ps1      # Verify Awake.exe launched with --use-pt-config --pid <PID>
```

#### E. Build System Tests

| Test | What It Validates |
|------|-------------------|
| `msbuild /t:build` succeeds | Cargo invoked, Rust DLL produced, no MSBuild errors |
| `msbuild /t:test` succeeds | `cargo test` runs, all Rust tests pass |
| `msbuild /t:clean` succeeds | Rust build artifacts cleaned |
| CI pipeline green | Full build + test in Azure DevOps / GitHub Actions |
| ARM64 cross-compilation | Rust builds for ARM64 target |

### Tests to Add for ALL Future Module Ports

When porting any module from C++ to Rust, create this test matrix:

| Test Type | Framework | What to Test |
|-----------|-----------|-------------|
| **Unit tests** | `cargo test` (Rust) | Pure logic: settings parsing, math, data structures, state machines |
| **Win32 API tests** | `cargo test` (Rust) | Hook setup/teardown, process management, registry access, event signaling |
| **FFI boundary tests** | `cargo test` + C++ test harness | Vtable compatibility, buffer handling, null safety |
| **Behavioral parity** | PowerShell + WinAppDriver | Feature works identically to C++ version from user perspective |
| **UI tests** | Existing C# WinAppDriver | UI tests should pass unchanged (UI is still C#) |
| **Fuzz tests** | `cargo-fuzz` (Rust) | Config parsing, regex handling, file path processing |
| **Memory safety** | Application Verifier + `miri` | No leaks, no UB, no crashes under stress |
| **Performance** | `cargo bench` (Rust) | Hook callback latency, settings load time, startup time |

### Specific Test Additions Per Module (Future Phases)

| Module | Tests to Add | Priority |
|--------|-------------|----------|
| **Runner** | Module loading, hotkey dispatch, tray icon, IPC | 🔴 Critical |
| **AlwaysOnTop** | SetWindowPos behavior, border rendering, multi-monitor | 🔴 High |
| **ShortcutGuide** | Win key detection timing, overlay display/dismiss | 🔴 High |
| **FancyZones** (C++) | Zone snap algorithm edge cases, multi-monitor, DPI | 🟡 Expand existing |
| **KeyboardManager** (C++) | Multi-key remapping, modifiers, SendInput | 🟡 Expand existing |
| **MeasureTool** | Coordinate math, cross-monitor measurement | 🟡 Medium |
| **CropAndLock** | Window capture, DWM thumbnail lifecycle | 🟡 Medium |
| **PowerAccent** | Character mapping, keyboard hook timing | 🟡 Medium |
| **ZoomIt** | Magnification levels, drawing persistence | 🟡 Medium |
| **NewPlus** | Template discovery, shell extension registration | 🟡 Medium |

