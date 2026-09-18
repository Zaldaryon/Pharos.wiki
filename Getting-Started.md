# Getting Started

## Prerequisites

- [Vintage Story](https://www.vintagestory.at) 1.22.7 (other 1.22.x versions work)
- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- A GPU with OpenGL 4.3+ drivers, or Mesa llvmpipe on Linux for software rendering

## 1. Point Pharos at Vintage Story

Set the `VINTAGE_STORY` environment variable to your game installation directory. This is the folder that contains `VintagestoryAPI.dll`.

```bash
# Linux
export VINTAGE_STORY=~/.local/share/vintagestory

# Windows (PowerShell)
$env:VINTAGE_STORY = "C:\Program Files\Vintage Story"

# Windows (Command Prompt)
set VINTAGE_STORY=C:\Program Files\Vintage Story
```

For CI, add this as a pipeline environment variable or set it in your workflow file.

## 2. Add the Package

```bash
dotnet add package Zaldaryon.Pharos.XUnit
```

This installs `Zaldaryon.Pharos`, `Zaldaryon.Pharos.XUnit`, and xUnit core.

## 3. Write Your First Test

```csharp
using Zaldaryon.Pharos.XUnit;
using Xunit;

public class SmokeTest : ClientScenarioBase
{
    [ClientScenario]
    public void Client_Boots_WithoutCrashing()
    {
        Assert.NotNull(Client);
    }
}
```

## 4. Run Tests

```bash
dotnet test -c Release
```

On Linux without a physical display:

```bash
# Install Xvfb and Mesa once
sudo apt install xvfb mesa-utils libosmesa6

# Run with the headless script
./scripts/run-headless-linux.sh
```

The script wraps `xvfb-run` with Mesa llvmpipe and the correct environment variables.

## Next Steps

- [Writing Client Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-scenarios.md): Camera control, frame stepping, isolation modes
- [Writing Server Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-server-scenarios.md): Embedded server, tick control, test players
- [Writing Client-Server Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-client-server-scenarios.md): Lockstep testing across both sides
- [Inspection API](https://github.com/Zaldaryon/Pharos/blob/main/docs/inspection-api.md): Draw calls, culling, memory, framebuffer

## Migrating from Pixnop.Atlas

If you already have Atlas test suites, see [Migrating from Atlas](https://github.com/Zaldaryon/Pharos/blob/main/docs/migrating-from-atlas.md). The fastest path is the drop-in shim:

```bash
dotnet add package Zaldaryon.Pharos.AtlasCompat
```

Replace `Pixnop.Atlas` in your `.csproj` and keep all existing code unchanged.
