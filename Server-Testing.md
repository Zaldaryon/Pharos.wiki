# Server Testing

Pharos can boot a real Vintage Story server inside your test process. Tests run without a game client or any running game instance. The server starts in an isolated sandbox, and world state is snapshotted and restored between test methods in about 50ms.

## Quick Example

```csharp
using Zaldaryon.Pharos.XUnit;
using Xunit;

[ServerWorld(seed: "12345", playStyle: "creativebuilding", worldType: "superflat")]
public class CraftingTests : ServerScenarioBase
{
    [ServerScenario]
    public async Task Player_CanPickUpItem()
    {
        var player = await CreateTestPlayerAsync("Scout");
        player.GiveItem("game:stone-granite", 10);
        Assert.True(player.HasItem("game:stone-granite", 10));
    }
}
```

## EmbeddedServerHost

The server is wrapped in `EmbeddedServerHost`, which handles:

- Configuring `GamePaths.DataPath` before engine initialization
- Assigning `exitState` before `PreLaunch()` to prevent packet-thread crashes
- Waiting for `BuildServerAssetsPacket` background tasks before dispose
- Swallowing known `ServerSystemMonitor` NREs (a VS 1.22+ engine bug)

You access it as `Host` inside `ServerScenarioBase`.

## Tick Stepping

```csharp
// Single simulation tick
Host.Tick();

// Ten ticks
Host.Ticks(10);

// Tick until predicate
bool reached = await Host.TickUntilAsync(
    () => Server.Api.World.AllOnlinePlayers.Length > 0,
    maxTicks: 300
);
```

If the server crashes during a `Tick()` or `TickUntilAsync()`, all pending waiters fault immediately with `ServerCrashedException`.

## World Snapshots and Rollback

With `WorldIsolation.Rollback` (default), Pharos snapshots the world after boot and restores it between tests. This is much faster than rebooting the server:

```csharp
var snap = Host.TakeSnapshot();
// ... run test, modify world ...
Host.RestoreSnapshot(snap);  // back to pre-test state
```

Rollback resets chunk data and savegame globals. It does not reboot server subsystems or reload mods.

## Sandboxed Data Paths

Each server instance boots in an isolated temp directory under `Path.GetTempPath()/pharos-server-<guid>`. The sandbox exposes helpers for staging mods and config files:

```csharp
Host.Sandbox.StageModFile("path/to/mymod.zip");
Host.Sandbox.StageConfigFile("mymod-config", @"{ ""enabled"": true }");
```

The sandbox is deleted on dispose. If SQLite database files are still locked, cleanup retries with exponential backoff.

## Game Thread Dispatch

Some Vintage Story APIs must be called from the game thread. Use `RunOnGameThreadAsync`:

```csharp
await Host.RunOnGameThreadAsync(() =>
{
    Server.Api.World.BlockAccessor.SetBlock(1, new BlockPos(10, 64, 10));
});
```

The action is queued and drained at the start of the next `Tick()`.

## Sequential Execution

Vintage Story uses process-wide static state. `[ServerScenario]` tests within a class execute sequentially. Tests in different classes also run sequentially by default to prevent concurrent server instances from corrupting shared globals.

## Full Reference

[Writing Server Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-server-scenarios.md)
