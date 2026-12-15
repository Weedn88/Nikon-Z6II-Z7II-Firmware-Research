# Own SDK reconstruction: architecture and interface contracts

Source basis: selected D11-R3V project-local specification records, including the inherited D10-R8 contracts. Identifiers below refer to own host interfaces, not Nikon entry points. Signatures are abbreviated argument lists, not executable declarations or complete type/exception contracts. The original source and full tests are not distributed.

## Shared runtime

| Module (under the private development root) | Key interface | Contract |
|---|---|---|
| host/host_interface.py | HostSession.start(request), state() | Version/capability preflight; reject unverified native backend. Separate synthetic ABI version 1 (32 bytes). |
| sdk/core/activation_transaction.py | activate(specs,task_name,entry), rollback(entry_detached), quarantine(reason) | Install only matching expected entries; stop owned tasks and verify references before releasing state; retain uncertain resources. |
| sdk/core/hook_registry.py | Registry.attach(slot,native), register(slot,owner,callback,override), dispatch(slot,event), rollback_unused(slot) | One dispatcher per slot; ordered observers, exclusive override, original handler at most once; preserve foreign replacement, reject hot unload. |
| sdk/property/property_sdk.py | PropertySDK.read(key,context), begin(changes,context), restore(token,context) | Typed keys, writable whitelist, correct context, READY gate, one transaction; save values with revisions, compare before changing/restoring, preserve competing writes. |
| sdk/input/input_sdk.py | InputSDK.observe(event), drain(context) | Bounded queue, default 32; duplicate press rejection, property work deferred out of hook context, overflow cleanup, inhibit further operations on uncertain restoration. |
| sdk/menu/menu_sdk.py; sdk/settings/settings_sdk.py | SettingsStore.load(), save(values,language,expected_generation) | Validated choices and language; alternating two generations, format version 1, 65,536-byte file bound, schema fingerprint, SHA-256 integrity, replace/fsync/readback. Stale generations rejected; degraded read-only operation for damage. No native persistence claim. |
| sdk/core/sdk_session.py | Serialized menu/settings/diagnostic/video-metadata coordination | Single writer; uncertain publication blocks new edits. One pending video handoff, metadata only, no real muxer. |

The registry resolves dependencies topologically, rejects cycles and unknown IDs and preserves the 91-record catalogue. Planning success is not runtime compatibility.

## Memory, frames and resource ownership

The frame broker descriptor records sequence, capture time in milliseconds, dimensions, stride, format, signal range and transfer characteristics. A frame holds descriptor and data; a lease identifies consumer, context epoch and sequence. Broker operations: configure(context,now), publish(descriptor,data,now), acquire(consumer,now), read(token,now), release(token,now). Budget and freshness limit retention; reject stale leases. Keep immutable published frames distinct from writable memory.

The memory pool takes capacity and alignment. A buffer identifies offset, size and reserved extent; a transfer identifies buffer and direction. Operations: allocate(size), read(handle), write(handle,offset,data), clean(handle), start(handle,direction), device_read(transfer), complete(transfer,data), invalidate(handle), abort(transfer), free(handle). CPU and device views are separately modeled. DMA visibility requires clean/invalidate; free requires no outstanding reader/transfer and safe state. Exact compatible aliases share an allocator; partial or conflicting aliases are rejected. Uncertain DMA stop retains capacity in quarantine. Simulated atomics are restricted to verified modeled CPU-local cached words; not a native MMU/atomic proof.

Resource coordinator accepts a trusted owner, capacity/reserve vectors and freshness TTL (default 100 ms, allowed 1–1000 ms). Four dimensions: main work, peer work, memory bytes, bus bytes/second. Protection sample: integer sequence and observation time, thermal/power/storage booleans. Lease: generation, features, context, demand. Snapshot: status, active and quarantined leases, used vector. Calls: observe(owner,context,sample,now), arm(owner,now), acquire(owner,features,demand,start,stop,now,open_gate_experiment), valid(owner,lease,now), release(owner,lease,now), service(owner,now). Require fresh explicit safe status; existing owner precedes competing requests. Cancel in reverse acquisition order, quarantine failed stop, no automatic rearm. Protection values are caller-provided, not physical telemetry. Native budget and global wiring remain unresolved.

## Feature clients and dependencies

| Family | Own design contract |
|---|---|
| AF hold | Input observation, deferred service, property transaction and native fallback are separate. AF-ON legacy handler preserved. Optional Fn1 area-only or continuous-mode override, exclusive managed hold; reconcile lost edges and context change. See native AF document. |
| AF inference | Subject provider/association, bounded fixed-point/INT8 inference and memory arena, class filters and EXPEED job scheduler remain distinct from native focus actuation. |
| Display | Single owner consumes original DISP dispatch; monotonic event/clock, revision-matched profile replacement, same-frame horizon vector, 2–12 grid subdivisions per axis. Portrait EVF and rotated movie remain unverified/prohibited by the current router. |
| Photo | Capture sequence and retained frame broker coordinate pre-capture, burst, pixel shift and trap focus. Half press arms the modeled pre-capture adapter; full edge freezes synthetic batch. No native shutter/card acknowledgments. |
| Video | Frame broker, pool, mode/clock and exclusive session separate from compression, recording plan and storage. Rational rate numerator/denominator; timeline maps sequence/capture ns to PTS, duration, and missing count; avoid cumulative floating-point drift. |
| RAW | Layout describes width,height,stride,CFA,effective bits,black/white; frame carries sequence,capture_ns,layout,payload. Private host codec tag 0 = canonical packed active samples; tag 1 = bounded zlib stream with no trailing data. Batch bound 16 frames / 33,554,432 input bytes. Not a Nikon codec. |
| Open Gate | Opt-in 3840×2560 RAW12 at 24/25/30 fps; 14,745,600 densely packed bytes/frame; no actual sensor readout or full field of view demonstrated. |
| Other clients | Playback operates on supplied decoded frames; networking/PTP uses mock transport; telemetry uses supplied snapshots; display and photo processing consume supplied pixels. |

RAW10 is excluded by policy. HDMI HFR is deferred, not proved impossible. A logical combined RAW12/Open Gate lease is an experiment, not resolution of the historical native conflict. No host model proves physical bandwidth, sensor, lens, card or recovery behavior.

## State restoration requirements

Snapshot once at acquisition, keep ownership and generation with every temporary change, restore only matching installed revisions. On an unknown write outcome, retain the last observed state, block automatic retry, quarantine rather than falsely free ownership. Do not use value equality alone as a generation check; same-value writes and ABA changes matter. These are reconstruction requirements, not proof Nikon offers compare-and-swap or a valid global revision provider.
