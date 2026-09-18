# Migrating from Atlas

Pharos is 100% independent of Pixnop.Atlas and replaces it as the Vintage Story test framework. There are three migration paths.

## Option 1: Compatibility Shim (Zero Code Changes)

Install `Zaldaryon.Pharos.AtlasCompat`:

```bash
dotnet add package Zaldaryon.Pharos.AtlasCompat
```

Replace the package reference in your `.csproj`:

```diff
- <PackageReference Include="Pixnop.Atlas" Version="..." />
+ <PackageReference Include="Zaldaryon.Pharos.AtlasCompat" Version="0.1.0" />
```

Your existing `using Atlas.Api;` and `using Atlas.XUnit;` statements, attribute usages, and base class references all continue to work without changes. The shim re-exports the exact Atlas type signatures mapped onto native Pharos types.

## Option 2: Automatic CLI Migration

```bash
# Preview changes without writing
pharos migrate-atlas ./your-test-project --dry-run

# Apply changes
pharos migrate-atlas ./your-test-project
```

The tool scans `.csproj` files, replaces the package reference, and updates `using` statements and type references in all `.cs` files. Run `dotnet build` afterward to verify.

## Option 3: Manual Migration

### Package Reference

Replace in `.csproj`:

```diff
- <PackageReference Include="Pixnop.Atlas" Version="..." />
+ <PackageReference Include="Zaldaryon.Pharos.XUnit" Version="0.1.0" />
```

### Using Statements

```diff
- using Atlas.Api;
- using Atlas.XUnit;
+ using Zaldaryon.Pharos.Server;
+ using Zaldaryon.Pharos.XUnit;
```

### Type Mapping

| Atlas Type | Pharos Type |
|------------|-------------|
| `IWorldSession` | `EmbeddedServerHost` |
| `WorldOptions` | `ServerWorldOptions` |
| `ITestPlayer` | `IServerTestPlayer` |
| `CommandResult` | `CommandResult` |
| `[AtlasScenario]` | `[ServerScenario]` |
| `[AtlasTheory]` | `[ServerTheory]` |
| `AtlasScenarioBase` | `ServerScenarioBase` |
| `[AtlasWorld(...)]` | `[ServerWorld(...)]` |
| `[AtlasMods(...)]` | `[ServerMods(...)]` |

### Before and After

**Before (Atlas):**

```csharp
using Atlas.Api;
using Atlas.XUnit;

[AtlasWorld(seed: 12345, playStyle: "creativebuilding")]
public class InventoryTests : AtlasScenarioBase
{
    [AtlasScenario]
    public async Task GiveItem()
    {
        var player = await Session.CreateTestPlayer();
        player.GiveItem("game:sword-iron");
        Assert.True(player.HasItem("game:sword-iron"));
    }
}
```

**After (Pharos native):**

```csharp
using Zaldaryon.Pharos.XUnit;

[ServerWorld(seed: "12345", playStyle: "creativebuilding")]
public class InventoryTests : ServerScenarioBase
{
    [ServerScenario]
    public async Task GiveItem()
    {
        var player = await CreateTestPlayerAsync("TestPlayer");
        player.GiveItem("game:sword-iron");
        Assert.True(player.HasItem("game:sword-iron"));
    }
}
```

## Full Migration Guide

[docs/migrating-from-atlas.md](https://github.com/Zaldaryon/Pharos/blob/main/docs/migrating-from-atlas.md)
