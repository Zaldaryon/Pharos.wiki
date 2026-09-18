# Client-Server Testing

Client-server scenarios run a Vintage Story client and server together in the same test process. The two sides advance in a locked, deterministic step order so your tests can verify that client actions produce the correct server-side effects and vice versa.

## Quick Example

```csharp
using Zaldaryon.Pharos.XUnit;
using Xunit;

public class WorldSyncTests : ClientServerScenarioBase
{
    [ClientServerScenario]
    public async Task BlockPlacedOnServer_AppearsOnClient()
    {
        var pos = new BlockPos(10, 64, 10);
        Server.Api.World.BlockAccessor.SetBlock(1, pos);

        await Session.StepUntilAsync(
            () => ClientServerAssert.BlockSynced(Session, pos),
            maxFrames: 300
        );

        ClientServerAssert.ClientServerBlockSynced(Session, pos);
    }
}
```

## The Lockstep Pipeline

Each `Session.Step()` call executes six stages in order:

1. Flush client outbound packets
2. Server processes received packets
3. Server advances one simulation tick
4. Flush server outbound packets
5. Client processes received packets
6. Client advances one render frame

This order guarantees that a change applied on one side is visible on the other within one lockstep frame.

## Assertions

```csharp
// Block at pos is the same on both sides
ClientServerAssert.ClientServerBlockSynced(Session, pos);

// Client camera position is within maxDistance of server player entity
ClientServerAssert.PlayerPositionSynced(Session, maxDistance: 0.05);

// Client hotbar slot contents match server inventory
ClientServerAssert.InventorySynced(Session, "hotbar");

// Temporary client-side prediction resolved with server authority
ClientServerAssert.PredictionReconciled(Session, maxDistance: 0.01);
```

## Packet Tracing

```csharp
var tracer = new PacketTracer();
tracer.StartTracing();

// Trigger some action
await ExecuteCommandAsPlayer(Player.ServerPlayer, "/say ping");
Session.StepFrames(5);

tracer.StopTracing();
tracer.AssertPacketSent(48);                  // any direction
tracer.AssertClientSentPacket(1);             // client-to-server only
tracer.AssertServerSentPacket(15);            // server-to-client only
tracer.AssertPacketNotSent(99);               // should not have been sent
```

## Network Degradation

Inject adverse conditions to test resilience:

```csharp
Client.NetworkDegradation.Configure(new DegradedNetworkProfile
{
    LatencyMs = 200,
    PacketDropRate = 0.25f,
    JitterMs = 50,
});

Session.StepFrames(300);
Client.NetworkDegradation.Reset();

ClientServerAssert.PlayerPositionSynced(Session);
```

Use `DisconnectSimulator` to test disconnect and reconnect:

```csharp
Client.DisconnectSimulator.SimulateDisconnect(DisconnectReason.Timeout);
var history = Client.DisconnectSimulator.GetDisconnectHistory();
Assert.Single(history);
Assert.Equal(DisconnectReason.Timeout, history[0].Reason);
```

## Lifecycle

`ClientServerScenarioBase` manages the full lifecycle per test method:

1. Boot embedded server in isolated sandbox
2. Initialize headless client with null audio
3. Connect client over in-process loopback with correct handshake (Packet 33 then Packet 1)
4. Run test method
5. Disconnect client cleanly
6. Drain server background tasks
7. Stop server and delete sandbox

The default watchdog is 180 seconds. Override with:

```csharp
[ClientServerScenario(TimeoutMs = 30_000)]
```

## Full Reference

[Writing Client-Server Scenarios](https://github.com/Zaldaryon/Pharos/blob/main/docs/writing-client-server-scenarios.md)
