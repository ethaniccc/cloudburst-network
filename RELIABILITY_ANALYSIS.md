# Reliability Layer Analysis

## Summary

**The library does NOT correctly handle all reliability layers.** It properly handles unreliable, reliable, and ordered packets, but **sequenced packets are not properly implemented**.

## Reliability Types Defined

The library defines the following reliability types in `RakReliability.java`:

1. `UNRELIABLE` - No guarantees
2. `UNRELIABLE_SEQUENCED` - Latest packet only, no delivery guarantee
3. `RELIABLE` - Guaranteed delivery, no ordering
4. `RELIABLE_ORDERED` - Guaranteed delivery, strict ordering
5. `RELIABLE_SEQUENCED` - Guaranteed delivery, latest packet only
6. Variants with `_WITH_ACK_RECEIPT` for each type

## Current Implementation Status

### ✅ Properly Implemented

1. **Unreliable Packets** (`UNRELIABLE`)
   - Immediately delivered without acknowledgment
   - No retransmission logic

2. **Reliable Packets** (`RELIABLE`, `RELIABLE_ORDERED`)
   - Acknowledgment tracking via `reliabilityIndex` (lines 298-330 in `RakSessionCodec.java`)
   - Retransmission on NAK (lines 551-558)
   - Proper reliability index tracking per packet

3. **Ordered Packets** (`RELIABLE_ORDERED`)
   - In-order delivery enforced (lines 355-394 in `RakSessionCodec.java`)
   - Queuing system using `orderingHeaps` per channel
   - Tracks `orderReadIndex` and `orderWriteIndex` per ordering channel
   - Waits for missing packets before delivery

### ❌ NOT Properly Implemented

**Sequenced Packets** (`UNRELIABLE_SEQUENCED`, `RELIABLE_SEQUENCED`, and variants)

#### Issues Found:

1. **No Sequencing Logic on Receive** (`RakSessionCodec.java:355-361`)
   ```java
   private void checkForOrdered(ChannelHandlerContext ctx, EncapsulatedPacket packet) {
       if (packet.getReliability().isOrdered()) {
           this.onOrderedReceived(ctx, packet);
       } else {
           ctx.fireChannelRead(packet.retain());  // Sequenced packets fall through here!
       }
   }
   ```
   - Only checks `isOrdered()`, not `isSequenced()`
   - Sequenced packets are immediately delivered like unreliable packets
   - No logic to track sequence indices per ordering channel
   - No logic to drop older sequenced packets

2. **No Sequence Index Assignment on Send** (`RakSessionCodec.java:724-738`)
   ```java
   // Set meta
   // TODO: sequencing
   int orderingIndex = 0;
   if (reliability.isOrdered()) {
       orderingIndex = this.orderWriteIndex[orderingChannel]++;
   }
   // ...
   // packet.setSequenceIndex(sequencingIndex);  // COMMENTED OUT!
   ```
   - `TODO: sequencing` comment indicates incomplete implementation
   - Sequence index assignment is commented out
   - Only ordered packets get ordering indices
   - Sequenced packets don't get sequence indices assigned

3. **Sequence Index Fields Exist But Are Not Used**
   - `EncapsulatedPacket` has `sequenceIndex` field
   - It's read/written from the wire protocol correctly
   - But the sequencing logic that should use it is missing

## Expected Behavior for Sequenced Packets

According to RakNet protocol specification:

- **Sequenced packets** should:
  1. Track sequence indices per ordering channel (similar to ordered packets)
  2. Only deliver the **latest** sequenced packet per channel
  3. Drop older sequenced packets that arrive out of order
  4. Use `sequenceIndex` to determine which packet is newer

- **Current behavior**: Sequenced packets are delivered immediately without any sequencing logic, meaning:
  - Out-of-order sequenced packets are delivered (should be dropped)
  - Older sequenced packets are delivered (should be dropped)
  - No tracking of sequence indices per channel

## Code Evidence

### Missing Sequencing Logic

**File**: `transport-raknet/src/main/java/org/cloudburstmc/netty/handler/codec/raknet/common/RakSessionCodec.java`

1. **Line 724**: `// TODO: sequencing` - Explicit acknowledgment of missing feature
2. **Line 738**: `// packet.setSequenceIndex(sequencingIndex);` - Commented out sequence assignment
3. **Line 355-361**: `checkForOrdered()` only handles ordered packets, sequenced packets bypass sequencing logic

### What Should Be Added

For proper sequenced packet handling:

1. **On Send**: Assign sequence indices per ordering channel (similar to `orderWriteIndex`)
2. **On Receive**: 
   - Track last received sequence index per ordering channel
   - Compare incoming sequence index with last received
   - Only deliver if sequence index is newer
   - Drop older sequenced packets silently

## Conclusion

The library **assumes packets are either unreliable or reliable-ordered**, but does not properly handle the **sequenced** reliability layer. Sequenced packets are currently treated as unreliable packets, which violates the RakNet protocol specification.
