# ShareX Copilot Instructions

## Project Overview

ShareX is a Windows desktop application (GPL v3) for screen capture, file sharing, and productivity tasks. Multi-module .NET 9 solution with Windows Forms UI and extensive plugin architecture for upload services.

## Architecture & Module Dependencies

### Core Modules

- **ShareX**: Main WinForms application. Entry point: [Program.cs](../ShareX/Program.cs) with lifecycle management, configuration loading, and CLI support
- **ShareX.HelpersLib**: General utilities for graphics, file operations, HTTP, clipboard, debug logging
- **ShareX.UploadersLib**: Plugin-based upload service architecture (Image, File, Text, URL Shortener, URL Sharing)
- **ShareX.ScreenCaptureLib**: Screen capture logic (region, window, monitor, scrolling)
- **ShareX.HistoryLib**: SQLite-based history tracking with JSON legacy format support
- **ShareX.ImageEffectsLib**: Image post-processing effects
- **ShareX.IndexerLib**: Indexing/search functionality
- **ShareX.MediaLib**: Media handling
- **ShareX.Setup**: Installation/deployment
- **ShareX.Steam**: Steam integration
- **ShareX.NativeMessagingHost**: Browser extension messaging

### Build Configurations

Conditional compilation in [Directory.build.props](../Directory.build.props): `Release`, `Debug`, `Steam`, `MicrosoftStore`, `MicrosoftStoreDebug`. Each defines separate constants (`STEAM`, `MicrosoftStore`) affecting features and API access.

## Critical Workflows

### Application Lifecycle ([Program.cs](../ShareX/Program.cs))

1. Startup: Single-instance mutex check, CLI parsing, personal folder setup
2. Initialization: Settings loading → Language init → History migration → MainForm creation
3. Configuration stored in `PersonalFolder` (default: `Documents\ShareX`, customizable via `PersonalPath.cfg`)
4. Cleanup on exit: Settings save, history close, resource disposal

**Key paths**: `Program.PersonalFolder`, `Program.HistoryFilePath`, `Program.LogsFolder`, `Program.ScreenshotsParentFolder`

### Upload Pipeline

**Flow**: Capture/File → WorkerTask → TaskManager.Start() → GenericUploader → UploaderFactory → Service-specific Uploader → UploadResult

1. [WorkerTask.cs](../ShareX/WorkerTask.cs): Wraps capture/upload with metadata, threading, and progress tracking
2. [UploaderFactory.cs](../ShareX.UploadersLib/UploaderFactory.cs): Reflection-based service registration (caches `ImageUploaderServices`, `FileUploaderServices`, etc.)
3. [Uploader.cs](../ShareX.UploadersLib/BaseUploaders/Uploader.cs): Base class with HTTP utilities, error handling, progress events
4. Service-specific: Inherit from `ImageUploader`, `FileUploader`, `TextUploader`, etc. in subfolders

**Events**: `StatusChanged`, `UploadStarted`, `UploadProgressChanged`, `UploadCompleted`, `TaskCompleted` on WorkerTask

### Configuration Management ([SettingManager.cs](../ShareX/SettingManager.cs))

- `ApplicationConfig.json`: UI state, hotkeys, task settings
- `UploadersConfig.json`: Service credentials, custom uploaders
- Task settings inherit from defaults with per-task overrides
- **Thread-safe pattern**: Lock file access, async loading/saving

### Capture System ([CaptureHelpers/](../ShareX/CaptureHelpers/))

- Capture types: FullScreen, Monitor, Region, Window, LastRegion, CustomRegion, CustomWindow, ActiveWindow, ActiveMonitor
- Each inherits from `CaptureBase`
- Post-capture: Effects applied, annotation possible, upload triggered

## Code Patterns & Conventions

### Licensing Header

**Every file** starts with GPL v3 header (use template from [Program.cs](../ShareX/Program.cs) lines 1-25)

### Static Managers

Design pattern: Static properties/methods for singletons managing application state

- `Program.Settings`: Main configuration (type: `ApplicationConfig`)
- `Program.HotkeyManager`: Hotkey registration
- `Program.TaskManager`: Upload task orchestration (list `Tasks`, methods `Start()`, `Remove()`)
- `Program.HistoryManager`: SQLite history access

**Access**: `Program.Settings.PropertyName` throughout codebase

### Upload Service Registration

Discovery via reflection in `UploaderFactory.CacheServices<T, T2>()`:

- Create enum (e.g., `ImageDestination.CustomService`)
- Inherit from `ImageUploaderService` with `[ExportService]` attribute (check existing patterns)
- Override `EnumValue` property
- Factory auto-discovers at startup

**Key interfaces**: `IUploaderService`, `IGenericUploaderService`, `UploaderService<T>`

### Error Handling

- `UploaderErrorManager` collects errors; check `Errors.Count` via `IsError` property
- `.ToErrorString()` for display
- Return `UploadResult` with `IsSuccess`, `URL`, `ThumbnailURL`, `DeletionURL`, errors
- **No exceptions expected** in normal upload flows; exceptions logged and UI-friendly errors shown

### Threading

- `ThreadWorker` wraps background tasks with cancellation support
- Long operations (capture, upload) always off UI thread
- Events (progress, completion) marshaled to UI via delegates
- `StopUploadRequested` flag checked in loops

### JSON Serialization

- Newtonsoft.Json used throughout
- Settings classes: Public properties with getters/setters, JSON attributes for field naming
- Backward compatibility: Check for null/missing fields with defaults

## Key File Locations

| Purpose                        | Path                                                                                |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| Upload services (base classes) | [ShareX.UploadersLib/BaseUploaders/](../ShareX.UploadersLib/BaseUploaders/)         |
| Image uploaders                | [ShareX.UploadersLib/ImageUploaders/](../ShareX.UploadersLib/ImageUploaders/)       |
| File uploaders                 | [ShareX.UploadersLib/FileUploaders/](../ShareX.UploadersLib/FileUploaders/)         |
| Custom uploader logic          | [ShareX.UploadersLib/CustomUploader/](../ShareX.UploadersLib/CustomUploader/)       |
| Capture helpers                | [ShareX/CaptureHelpers/](../ShareX/CaptureHelpers/)                                 |
| UI forms                       | [ShareX/Forms/](../ShareX/Forms/)                                                   |
| Helpers (graphics, file I/O)   | [ShareX.HelpersLib/](../ShareX.HelpersLib/)                                         |
| Build config                   | [Directory.build.props](../Directory.build.props), [.editorconfig](./.editorconfig) |

## Testing & Debugging

- **No unit test project discovered**—leverage existing patterns when adding tests
- **Debug logging**: Call `DebugHelper.WriteLine()` or `.WriteException()`—logged to `Program.LogsFilePath` (monthly file in `Logs/` folder)
- **Dev mode**: `Program.Settings.DevMode` shows build info in window title
- **Build command**: `dotnet build` or Visual Studio (targets net9.0-windows)

## Build Configurations & Deployment

- **Release**: Standard public build
- **Steam**: Steam API integration, different API keys
- **MicrosoftStore**: Sandboxed, restricted APIs, different distribution
- **Target**: net9.0-windows (Windows 10.0.22621.0+)
- **Platform**: x64 only
- **Output**: WinExe with High DPI support

When conditionally compiling: Use preprocessor directives:

```csharp
#if STEAM
  // Steam-specific code
#elif MicrosoftStore
  // Store-specific code
#endif
```

## External Dependencies

- **Newtonsoft.Json** (v13.0.4): Configuration & custom uploader serialization
- **ZXing.Net** (v0.16.11+): QR code generation
- Windows Forms libraries (built-in, via `UseWindowsForms` SDK)

## Quick Start for Contributors

1. **Setup**: Clone → `dotnet build` (Debug config recommended for development)
2. **Run**: Debug via Visual Studio or `dotnet run`
3. **Add a feature**:
   - New upload service? Inherit from appropriate base (`ImageUploaderService`, etc.), add to enum
   - New capture type? Inherit from `CaptureBase` in [CaptureHelpers/](../ShareX/CaptureHelpers/)
   - UI changes? Edit forms in [ShareX/Forms/](../ShareX/Forms/)
4. **Configuration**: Modify `ApplicationConfig.cs` class properties, SettingManager handles serialization
5. **Follow conventions**: GPL header, static Program.\* access patterns, no UI-thread blocking
