+++
draft = false
date = 2026-12-13T10:00:00+01:00
title = "Per-container CPU scheduling with sched_ext sub-schedulers"
description = "How cgroup sub-schedulers in sched_ext let each container run its own BPF CPU scheduler, and what we changed in Podman and crun to make it work."
slug = ""
authors = ["Alessio Greggi"]
tags = ["ebpf", "sched_ext", "podman", "crun", "cgroups", "linux"]
categories = ["linux"]
externalLink = ""
series = []
+++

A few weeks ago I was scrolling through Phoronix and found an article titled [*"Sub-Scheduler Support Could Be One Of The Most Exciting Features To Come For Linux 7.1"*](https://www.phoronix.com/news/cgroup-sub-scheduler-sched-ext). One sentence, taken from the patchset written by Tejun Heo, stuck with me:

> Each application domain runs its own BPF scheduler tailored to its needs, while a parent scheduler dynamically controls CPU allocation to children.

If you work with containers, the words *cgroup* and *application domain* should ring a bell. A container is, among other things, a process tree placed inside a cgroup. If a BPF scheduler can be attached to a cgroup, then a container can, in principle, have its own CPU scheduler.

That idea became a small research project, which ended with a [PR on Podman](https://github.com/podman-container-tools/podman/pull/30426) from me and a [PR on crun](https://github.com/containers/crun/pull/2499) from my colleague Giuseppe Scrivano. This post explains what I learned, how the pieces fit together, and how to try it yourself.

## How I got here

I first heard about sched_ext from my friend and ex-colleague Alessio Biancalana, who works on [schedkit](https://schedkit.io/). Until then I thought of the Linux CPU scheduler as something fixed: you pick a kernel and you live with whatever CFS (now EEVDF) decides.

sched_ext changes that. It is a scheduler class, merged in Linux 6.12, whose scheduling decisions are delegated to a BPF program loaded at runtime. You can write a scheduler, load it, watch how it behaves, and unload it, all without rebooting or patching the kernel. If the BPF scheduler misbehaves (for example it leaves a runnable task waiting too long), the kernel kicks it out and falls back to the default scheduler.

Most of the schedulers you can use today live in the [sched-ext/scx](https://github.com/sched-ext/scx) repository: `scx_lavd` (built with gaming and interactivity in mind), `scx_bpfland`, `scx_rusty`, `scx_layered`, `scx_flash` and many others. Each of them has a different idea of what "good scheduling" means.

Until recently, though, there was one rule: **only one sched_ext scheduler at a time**, for the whole machine. The sub-scheduler work changes this.

## Parent and child schedulers

With cgroup sub-scheduler support, sched_ext schedulers form a tree that follows the cgroup tree:

- the **root scheduler** (the parent) is loaded for the whole machine, as before;
- a **sub-scheduler** (a child) is loaded and attached to a specific cgroup;
- every task belongs to exactly one scheduler: the one attached to its cgroup, or to the nearest ancestor that has one.

```
/                      root scheduler (parent)
│
├── latency.slice      child A: schedules everything below
│   └── container 1
└── batch.slice        child B: schedules everything below
    └── container 2
```

The parent never schedules a child's tasks directly. Instead it controls *where* and *when* the child can run:

- **Where**: the parent grants each child per-CPU permissions (to enqueue tasks on a CPU, to preempt tasks of other schedulers on it, and to set its frequency target). A child can only use the CPUs it has been granted, and it can pass them on to its own children, never more than it holds.
- **When**: when a CPU needs something to run, the kernel asks the parent first. The parent either picks one of its own tasks or calls `scx_bpf_sub_dispatch()` to let a child pick one.

The kernel provides the mechanism and leaves the policy to the parent. `scx_qmap`, for instance, splits the CPUs it holds among itself and its children in proportion to each cgroup's `cpu.weight`.

Failures are contained too. Each scheduler has its own watchdog: if a child breaks, it is removed and its tasks go back to the parent. And when the cgroup a child is attached to disappears, the kernel shuts that child down.

### The two new hooks

Reading the sources of the kernel tree (more on that below), two names come up again and again:

- **`sub_attach`** (and `sub_detach`): callbacks implemented by the *parent*. When a child loads, the kernel finds the nearest scheduler above the target cgroup and calls its `sub_attach`, which can accept or refuse the child. A parent without `sub_attach` simply cannot have children.
- **`sub_cgroup_id`**: a field the child's loader sets *before* loading the scheduler. It holds the ID of the cgroup the child wants to attach to. A scheduler that doesn't set it tries to become the root scheduler, which fails if a root is already running.

### Which schedulers can do this today?

This is where the excitement meets reality. To find out what actually works, I cloned the stable kernel and built the sample schedulers that ship with it:

```bash
git clone --depth 1 --branch v7.3.4 \
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git ~/src/linux-7.3.4
make -C ~/src/linux-7.3.4/tools/sched_ext
```

Of the samples in `tools/sched_ext`, only **`scx_qmap`** implements both roles. Its own help text describes it as a demo that exists "to exercise every sub-scheduling primitive". It can run as a parent (it implements `sub_attach`) and as a child (`-c PATH` attaches it to a cgroup). The others (`scx_simple`, `scx_central`, `scx_flatcg`, ...) can only run as root schedulers.

The production schedulers in `sched-ext/scx` don't support it yet either, but things are moving. In the [`scheds/experimental`](https://github.com/sched-ext/scx/tree/main/scheds/experimental) directory there are two interesting forks:

- [`scx_mavd`](https://github.com/sched-ext/scx/tree/main/scheds/experimental/scx_mavd), a fork of `scx_lavd` that can run as a **child** with `--cgroup PATH`;
- `scx_nitosis`, a fork of `scx_mitosis` that can run as a **parent**.

Both depend on sched_ext changes targeted at Linux 7.4, so the next kernel release should be the point where sub-scheduling stops being a `scx_qmap`-only demo and becomes something you can use with real schedulers. Importantly, the kernel itself doesn't require the parent and the child to be the same scheduler: nothing compares their names or code. Mixing different schedulers is the whole point of the design.

For the rest of this post I'll use `scx_qmap` in both roles, since it's what works on 7.3.

## Where Podman fits

Here's the diagram I drew to keep the pieces straight:

![Parent and child sched_ext schedulers with Podman](/images/sched-ext/parent-child-scheds.png)

Reading it from top to bottom:

1. A **root scheduler** is already running on the host. I run it in *partial mode* (`scx_qmap -p`): only tasks whose scheduling policy is `SCHED_EXT` are handed to sched_ext, everything else stays on the default Linux scheduler. This is the safest setup on a machine you actually use, and it's the reason the next sections exist.
2. A **cgroup** must exist *before* the child scheduler is loaded, because the child needs its ID. With systemd, the natural cgroup is a slice, `test.slice` in the example.
3. The **child scheduler** is loaded with `sub_cgroup_id` pointing to that slice, and attaches to the root through `sub_attach`.
4. **Podman** runs the container with `--cgroup-parent=test.slice`, so the container's cgroup is created *below* the slice, inside the child's subtree.
5. The container's **process** is now scheduled by the child scheduler.

Podman already had the piece for step 4: `--cgroup-parent` has existed for years. What was missing is the link between the process and sched_ext.

### The missing piece: the scheduling policy

Since the root is in partial mode, a task only enters sched_ext if its scheduling policy is `SCHED_EXT`. Placing a container under the right slice isn't enough: its processes start with the default `SCHED_OTHER` policy and are ignored by sched_ext entirely.

When I brought this up with Giuseppe, he suggested a quick test: set the policy by hand from inside the container.

```bash
podman run -it --cgroup-parent=test.slice fedora chrt --ext bash
```

`chrt --ext` (only in recent util-linux releases: the 2.41 on my host does not have it yet) switches the process to `SCHED_EXT`. The shell and everything started from it inherit that policy. Once the process is `SCHED_EXT`, the kernel hands it to whichever sched_ext scheduler owns its cgroup. In our case, the child attached to `test.slice`.

### Checking who schedules what

How do you know it actually works? `/proc/<pid>/sched` tells you whether a task is on sched_ext (`ext.enabled`), but not *which* sched_ext scheduler owns it. To see that, we used [drgn](https://github.com/osandov/drgn), which lets you inspect live kernel data structures from Python:

```python
#!/usr/bin/env drgn
from drgn.helpers.linux.pid import for_each_task
from drgn.helpers.linux.cgroup import cgroup_path

ext = prog['ext_sched_class'].address_of_()
for t in for_each_task(prog):
    if t.sched_class.value_() != ext.value_():
        continue
    sch = t.scx.sched
    cg = sch.cgrp
    where = cgroup_path(cg).decode() if cg else '(root)'
    print(t.pid.value_(), t.comm.string_().decode(),
          sch.ops.name.string_().decode(), where)
```

The script walks every task, keeps the ones whose scheduling class is `ext_sched_class`, and prints the PID, the command name, the name of the scheduler that owns the task (`t.scx.sched`) and the cgroup that scheduler is attached to (`(root)` for the root scheduler).

Running it with `sudo drgn sched_class.drgn` while the container was up showed exactly what we hoped: the `bash` process inside the container (and its children) owned by the `qmap` instance attached to `test.slice`, and nothing else on the host on sched_ext at all, since the root was in partial mode. You'll see a real output of the script in the hands-on section below.

Note that the cgroup column matters: every `scx_qmap` instance reports the same name, `qmap`. The cgroup is the only thing that tells two instances apart.

## Making it a first-class option

`chrt` inside the container proved the idea, but it's a hack: the image needs util-linux, the entrypoint has to be wrapped, and the container's first process starts with the wrong policy.

The OCI runtime spec already has the right place for this: `process.scheduler.policy`, which the runtime applies to the container's process before executing it. So the work was split in two:

- **crun**: Giuseppe added support for `SCHED_EXT` as a valid value of `process.scheduler.policy` ([containers/crun#2499](https://github.com/containers/crun/pull/2499), already merged).
- **Podman**: I added a `--sched-policy` option to `podman create` and `podman run` ([podman#30426](https://github.com/podman-container-tools/podman/pull/30426), under review). It accepts `other`, `batch`, `idle` and `ext`, writes the value to the OCI configuration, and reports it back in `podman inspect`:

```bash
podman run --sched-policy=ext --cgroup-parent=test.slice IMAGE
podman inspect --format '{{.HostConfig.SchedPolicy}}' CONTAINER
```

The option only sets the policy: it doesn't choose or start a scheduler. That is the next thing I want to propose for Podman: when it runs in rootful mode, letting you launch your own scheduler for each workload, so that a single `podman run` starts a child scheduler on the container's cgroup and runs the container on it. Rootful mode matters here because loading a BPF scheduler requires privileges on the host.

## Trying it yourself (rootless)

This is the full sequence I used on a Fedora VM with Linux 7.3.4. Everything is rootless except loading the schedulers, which needs BPF privileges on the host.

```bash
# Build the sample schedulers from the kernel tree
sudo dnf install clang llvm bpftool libbpf-devel elfutils-libelf-devel make gcc openssl-devel
git clone --depth 1 --branch v7.3.4 \
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git ~/src/linux-7.3.4
make -C ~/src/linux-7.3.4/tools/sched_ext
QMAP=~/src/linux-7.3.4/tools/sched_ext/build/bin/scx_qmap
CG=/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/test.slice
```

**1. Start the root scheduler in partial mode** (terminal 1):

```bash
sudo $QMAP -p
```

**2. Create the slice** in your user's systemd tree. A slice only exists as a cgroup while something is in it, so I start a placeholder process to keep it alive. Think of it as a blueprint slice: containers will be placed next to it.

```bash
systemd-run --user --unit=test-anchor --slice=test.slice sleep infinity
ls -d $CG
```

**3. Attach the child scheduler** to the slice (terminal 2), and check that it shows up in sysfs:

```bash
sudo $QMAP -c $CG
cat /sys/kernel/sched_ext/root/sub/sub-$(stat -c %i $CG)/ops
```

The directory name is `sub-` followed by the cgroup ID, which on cgroup v2 is the inode number of the cgroup directory.

**4. Run the container** with the new option. This step needs a Podman built with the `--sched-policy` [patch](https://github.com/podman-container-tools/podman/pull/30426) and a crun built with Giuseppe's [`SCHED_EXT` support](https://github.com/containers/crun/pull/2499). I built crun locally and pointed Podman to it with `--runtime`:

```bash
podman run -it --rm --name app --runtime $PWD/test/crun \
  --cgroup-parent=test.slice --sched-policy=ext \
  alpine sh -c 'while :; do :; done'
```

Rootless Podman resolves `test.slice` inside your user tree, so the short name is enough.

**5. Verify** from another terminal:

```bash
PID=$(podman inspect -f '{{.State.Pid}}' app)
cat /proc/$PID/cgroup              # .../user@UID.service/test.slice/libpod-<id>.scope
grep ext.enabled /proc/$PID/sched  # 1
```

The stats printed by the child in terminal 2 should start showing activity. Then run the drgn script and keep it refreshing:

```bash
sudo watch drgn sched_class.drgn
```

```
8310 sh qmap /user.slice/user-1000.slice/user@1000.service/test.slice
```

The container's `sh` process is on sched_ext, owned by the `qmap` instance attached to `test.slice`, and it's the only task listed: the rest of the host stays on the default scheduler.

**6. Tear down:**

```bash
# Ctrl-C the container (--rm removes it), then terminal 2, then terminal 1
systemctl --user stop test-anchor
```

If you stop `test-anchor` first (or simply log out), the slice's cgroup goes away and the kernel shuts the child scheduler down on its own.

## Why a scheduler per workload?

So far this has been about plumbing. Why would anyone want it?

The default Linux scheduler is a general-purpose compromise. It has to be decent for a laptop, a build server and a database host at the same time. On a machine that runs several containers with very different needs, that compromise is applied to all of them. Sub-schedulers let each workload get a policy designed for it, while the parent keeps the global picture (which CPUs, how much time) under control.

A few examples of what this could look like with Podman:

**A database with its own scheduler.** A database like PostgreSQL has lots of short-lived, latency-sensitive work: a connection wakes up, runs a query for a few milliseconds, waits on I/O, wakes up again. A scheduler tuned for it could favour tasks that wake up often, keep backend workers on the same cores to preserve warm caches, and avoid preempting a process holding a lock. You'd run:

```bash
podman run -d --cgroup-parent=db.slice --sched-policy=ext postgres
```

with a latency-oriented child attached to `db.slice`, and only the database pays for (and benefits from) those choices.

**Batch jobs next to interactive services.** CI builds, video transcoding or ML training care about throughput, not latency. A child scheduler for `batch.slice` can give them long time slices and pack them tightly, while the parent makes sure they never take the CPUs granted to the database. Today you'd approximate this with `cpu.weight` and `cpuset`, but those only control *how much* CPU a container gets, not *how* its tasks are scheduled on it.

**Interactive and real-time-ish workloads.** Audio processing, game servers or a desktop-like container are a good match for schedulers such as `scx_lavd`, which was designed around interactivity. Its sub-scheduler fork, `scx_mavd`, is exactly the kind of child that could own a single container's slice.

**Noisy neighbours on a shared host.** The parent decides which CPUs each child can use and whether it can preempt others. That gives you a scheduler-level boundary between tenants, enforced by the kernel, on top of the usual cgroup limits.

And because all of this is driven by cgroups, it maps naturally onto concepts Podman users already have: slices, `--cgroup-parent`, pods, and Quadlet units with `Slice=`.

## What's still missing

This is early work, and I want to be honest about the gaps:

- **Few schedulers support it.** On 7.3, `scx_qmap` is the only option, and it's a demo. Real parent/child pairs (for example `scx_nitosis` with `scx_mavd` children) depend on 7.4, and I haven't tested any combination of two different schedulers yet.
- **The scheduler lifecycle is manual.** Someone has to start the child before the container and keep it running, which is what the rootful proposal above would solve. Having crun start schedulers directly doesn't fit well: a scheduler is a long-running privileged program, and crun exits once the container starts.
- **Visibility.** Once a container can run on its own scheduler, `podman inspect`, `ps` and `info` should be able to tell you *which* one, including the cgroup it's attached to. That's the next thing I'd like to work on.

## Wrapping up

What started as one sentence in a Phoronix article ended up as a small but useful change: with `--cgroup-parent` and the new `--sched-policy=ext`, a Podman container can be handed to a sched_ext scheduler dedicated to it. The kernel does the hard work, crun sets the policy, and Podman just needs to put the right values in the right place.

The ecosystem is young, and Linux 7.4 should be where it gets interesting, as more schedulers learn to be parents and children. If you're working on a sched_ext scheduler and want to try it as a child under Podman, or if you have ideas about how Podman should expose this, I'd love to hear from you.

Thanks to [Giuseppe Scrivano](https://github.com/giuseppe) for helping me with the analysis and for the crun side of the work, and to [Alessio Biancalana](https://github.com/dottorblaster) for getting me interested in sched_ext in the first place.

I also want to thank two people I haven't had the chance to talk to, but whose work made all of this possible: [Andrea Righi](https://github.com/arighi), for his work on the [sched-ext/scx](https://github.com/sched-ext/scx/tree/main) schedulers, and [Tejun Heo](https://github.com/htejun), for the sub-scheduler feature itself.
