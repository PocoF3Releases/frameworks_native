# frameworks/native for the POCO F3

Android's native framework from Synkaeon, with one change on top. We use it for the POCO F3, Redmi K40 and Mi 11X (alioth, Snapdragon 870), whose 4.19 kernel cannot run the newer way of counting CPU time per app.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

> [!IMPORTANT]
> This repository and [system_bpfprogs](https://github.com/PocoF3Releases/system_bpfprogs) belong together. With only one of them, battery usage has no CPU power.

## What is different here

- **Battery usage includes the CPU again.** Without the pair, the battery screen cannot say how much power each app used on the processor, so its numbers are incomplete.

How it works: a small program in the kernel, `timeInState`, adds up the CPU time of every app. This repository holds the library that starts it (`libtimeinstate`), and `system/bpfprogs` holds the program. Newer Android versions made both use a raw tracepoint for the event `sched_process_free`. That version needs kernel type data (BTF), which our 4.19 kernel does not have. Both halves now use the classic tracepoint again.

The two halves must agree. If one uses the raw tracepoint and the other the classic one, the library cannot start the count.

## Use it

Checkout paths `frameworks/native` and `system/bpfprogs`, branch `aosp-17` for both. From the top of a synced Synkaeon tree:

```sh
git -C frameworks/native fetch https://github.com/PocoF3Releases/frameworks_native aosp-17
git -C frameworks/native checkout FETCH_HEAD
git -C system/bpfprogs fetch https://github.com/PocoF3Releases/system_bpfprogs aosp-17
git -C system/bpfprogs checkout FETCH_HEAD
```

The [organization page](https://github.com/PocoF3Releases) has the full steps.

## Take the fix for another device

Run the two `fetch` commands above, then pick one commit in each repository instead of the checkouts:

```sh
git -C frameworks/native cherry-pick 'FETCH_HEAD^{/^libtimeinstate: Attach to the classic}'
git -C system/bpfprogs cherry-pick 'FETCH_HEAD^{/^timeInState: Use the classic}'
```

There is no config to set. The change applies to every device built from the tree.

- It is meant for older kernels without BTF. We use it on 4.19 only, other versions are not tested.
- Do not use it for kernels from 6.16 on. The event has a different layout there, which is why Android moved to the raw tracepoint.

## Credits

Based on [Synkaeon frameworks_native](https://github.com/Synkaeon/frameworks_native), branch `cnb`. License: Apache 2.0, see [NOTICE](../NOTICE).
