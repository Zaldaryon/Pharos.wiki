# Pharos Wiki

Headless test harness for Vintage Story client and server systems. Pharos embeds a real Vintage Story client or server in your test process and drives it deterministically.

## Status

v0.3.0 complete. All 36 issues across M1 through M14 are merged. Pixnop.Atlas is no longer a dependency. NuGet packages are published.

## Quick Links

- [README](https://github.com/Zaldaryon/Pharos#readme): Overview, quick start, and package list
- [Roadmap](https://github.com/Zaldaryon/Pharos/blob/main/ROADMAP.md): Full development history
- [Issues](https://github.com/Zaldaryon/Pharos/issues): All open work items
- [NuGet](https://www.nuget.org/packages?q=Zaldaryon.Pharos): Published packages

## Packages

| Package | Install |
|---------|---------|
| Core + xUnit | `dotnet add package Zaldaryon.Pharos.XUnit` |
| Atlas compat shim | `dotnet add package Zaldaryon.Pharos.AtlasCompat` |

## Guides

### Getting Started

Set the `VINTAGE_STORY` environment variable to your game installation and add the package:

```bash
export VINTAGE_STORY=~/.local/share/vintagestory   # Linux
$env:VINTAGE_STORY = "C:\Program Files\Vintage Story"  # Windows (PowerShell)

dotnet add package Zaldaryon.Pharos.XUnit
```

Run tests:

```bash
dotnet test -c Release
```

On Linux without a display:

```bash
./scripts/run-headless-linux.sh
```

### Client Scenarios

```csharp
using Zaldaryon.Pharos.XUnit;
using Xunit;

public class RenderingTests : ClientScenarioBase
{
    [ClientScenario]
    public void ChunksLoadAroundPlayer()
    {
        FrameController!.Frames(60);
        Assert.True(Client!.WorldMap.LoadedChunks > 0);
    }
}
```

Full guide: [Writing Client Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-scenarios.md)

### Server Scenarios

```csharp
using Zaldaryon.Pharos.XUnit;
using Xunit;

[ServerWorld(seed: "42", playStyle: "creativebuilding", worldType: "superflat")]
public class BlockTests : ServerScenarioBase
{
    [ServerScenario]
    public void SetBlock_IsReadable()
    {
        var pos = new BlockPos(10, 64, 10);
        SetBlock(pos, "game:soil-low-none");
        Assert.NotEqual(0, GetBlock(pos).BlockId);
    }
}
```

Full guide: [Writing Server Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-server-scenarios.md)

### Client-Server Scenarios

```csharp
using Zaldaryon.Pharos.XUnit;
using Xunit;

public class SyncTests : ClientServerScenarioBase
{
    [ClientServerScenario]
    public async Task Block_SyncsBothSides()
    {
        var pos = new BlockPos(10, 64, 10);
        Server.Api.World.BlockAccessor.SetBlock(1, pos);
        await Session.StepUntilAsync(() => ClientServerAssert.BlockSynced(Session, pos));
        ClientServerAssert.ClientServerBlockSynced(Session, pos);
    }
}
```

Full guide: [Writing Client-Server Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-client-server-scenarios.md)

### Migrating from Atlas

Drop-in shim (zero code changes):

```bash
dotnet add package Zaldaryon.Pharos.AtlasCompat
```

Replace the package reference and keep your `using Atlas.Api;` and `using Atlas.XUnit;` statements unchanged. Or run the CLI migration tool:

```bash
pharos migrate-atlas ./your-test-project --dry-run  # preview
pharos migrate-atlas ./your-test-project            # apply
```

Full guide: [Migrating from Atlas](https://github.com/Zaldaryon/Pharos/blob/main/docs/migrating-from-atlas.md)

## Inspection APIs

### Client

| Class | What it measures |
|-------|-----------------|
| `GlCommandProxy` | Draw calls, indirect draws, buffer and VAO allocations |
| `IndirectDrawInspector` | GPU indirect draw command buffer stats and collapse ratio |
| `CullingInspector` | Per-frame chunk visibility, frustum cull, and BFS occlusion |
| `MemoryInspector` | Mesh pool hit/miss rates and allocation by type |
| `ShaderInspector` | Uniform uploads, redundant state changes, bound textures |
| `FramebufferSnapshot` | Pixel capture for visual regression and perceptual diff |
| `GoldenImageAssertion` | Compare framebuffer to golden reference with heatmap on failure |
| `GlResourceLeakDetector` | Unmatched buffer/texture/VAO allocations across a test |
| `TestReport` | HTML/Markdown diagnostic report with per-frame metrics |

### Server and Network

| Class | What it does |
|-------|-------------|
| `EmbeddedServerHost` | Native server boot with tick control, sandbox, and snapshot |
| `ServerSandbox` | Isolated temp directory with mod staging and retry cleanup |
| `WorldSnapshot` | In-memory world state capture and 50ms rollback |
| `PacketRecorder` | Record and replay deterministic packet streams |
| `PacketTracer` | Assert specific packet IDs cross the loopback boundary |
| `NetworkDegradationSimulator` | Inject latency, drop rate, and jitter |
| `DisconnectSimulator` | Simulate server disconnect and crash containment |

Full reference: [Inspection API](https://github.com/Zaldaryon/Pharos/blob/main/docs/inspection-api.md)

## Compatibility

| VS Version | Support |
|------------|---------|
| 1.22.7 | Primary (CI verified) |
| 1.22.0-1.22.6 | Best effort |
| 1.21.x | Best effort |

| Platform | Status |
|----------|--------|
| Windows | Supported |
| Linux (Xvfb + Mesa) | Supported |
| macOS | Not supported |

Full matrix: [Compatibility](https://github.com/Zaldaryon/Pharos/blob/main/docs/compatibility.md)

## Release History

| Version | Milestones | Description |
|---------|------------|-------------|
| v0.1.0 | M1-M5 | Foundation: headless client, frame stepper, inspection APIs, xUnit, CI, NuGet |
| v0.2.0 | M6-M10 | Optimum verification, input simulation, network simulation, visual regression, CLI |
| v0.3.0 | M11-M14 | Native embedded server, server scenarios, client-server lockstep, Atlas removal |
