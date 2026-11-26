# "Catastrophic failure" and a runner that looks dead: when WSL2 wedges under CI

**Symptom.** A self-hosted runner in WSL2 looks stuck. Your monitoring shows nothing, the
memory guard goes quiet, and every `wsl.exe` call either fails at once with

```
Catastrophic failure
Error code: Wsl/Service/E_UNEXPECTED
```

or simply never returns. `wsl -l -v` may still say the distro is `Running`. Even
`wsl --shutdown` can hang.

And yet, if you look at GitHub, **the runner is still taking jobs.**

## What was measured

On the box joggo was extracted from (Windows 11, 16 GB, WSL 2.7.3, three runner slots),
between 2026-11-02 and 2026-11-23:

- **After 3 of 3 Windows reboots** (11-02, 11-04, 11-23), WSL came back with
  `E_UNEXPECTED` for every `wsl.exe` command. One more reboot (11-22) produced a slower
  variant: commands into the distro hung, and the `\\wsl.localhost` file share hung too.
- **The runner slots kept working through all of it.** On 11-22 they took jobs for about
  18 hours while nothing on the Windows side could see into the VM: GitHub showed
  acquisitions at 20:45Z, 02:51Z and 06:18Z the next morning.
- **The memory guard was blind for those 18 hours and said nothing.** It only looked at WSL
  when memory was low, and memory was fine.
- **On 11-02 the wedge was not harmless:** 33 minutes in, the whole WSL VM died with no
  shutdown sequence, mid-job, taking every running job with it.
- **One wedge on 11-23 came 3.5 hours after a clean start,** with no reboot involved.

So there are two problems, and the second is the one that costs you: WSL's control channel
breaks, and **everything that watches the runner from Windows goes blind without saying so.**

## The trap that hides it

A guard that asks WSL "how many jobs are running?" and parses the answer has a nasty
failure mode. In the `E_UNEXPECTED` state, `wsl.exe` does not hang; it prints its error
message and exits at once. Code that treats "got some output" as "got an answer" parses
that message as **0 jobs, idle**: the one reading that makes a guard feel safe restarting
things, in exactly the state where it knows nothing. **Only a number is an answer.**

## How to clear it (the ladder)

Try these in order; each step is only needed if the one before fails.

1. `wsl --shutdown`, then start the distro again. Cleared every post-reboot wedge here.
2. If `wsl --shutdown` itself hangs: from an **elevated** PowerShell,
   ```powershell
   Stop-Process -Name wsl -Force; Restart-Service WSLService -Force; wsl --shutdown
   ```
3. If that fails too: reboot Windows, then do step 1 once more, because the reboot is likely to
   come back wedged.

Any of these kills jobs running in the VM; re-run them afterwards. joggo's
`rerun-after-reboot` re-runs jobs killed by a VM restart automatically.

## What joggo does about it

joggo's memory guard now **checks WSL on every pass**, not only under memory pressure:

- It asks twice (15 s, then 45 s), so a VM that is merely slow under disk load is not
  mistaken for a wedged one, and **only a number counts as an answer.**
- **Two silent passes in a row (about 10 minutes) count as a wedge.** The guard restarts WSL
  itself with a bounded `wsl --shutdown` (90 s), then waits up to 5 minutes for the distro.
- **If it cannot fix it** (the shutdown hangs, the VM stays dead, or it already restarted
  recently), it **raises an alarm**: a desktop pop-up, plus an `ALARM.txt` next to its log
  naming the elevated fix. It never goes silent again.

On 2026-11-23 this ran for real: WSL stopped answering at 10:09Z, the guard restarted it at
10:14Z, and all three slots were back at 10:18Z, with nobody involved.

## What probably causes it (inferred, not proven)

- **A WSL bug, fixed in newer releases.** On a WSL issue with these exact symptoms
  ([microsoft/WSL#42281](https://github.com/microsoft/WSL/issues/42281): the VM hangs,
  then `Wsl/Service/E_UNEXPECTED`), a WSL maintainer replied: *"This is a known issue on
  2.6.3. Where a timed-out message could break the WSL communication channel permanently."*
  A channel that breaks after one timed-out call and stays broken is what was measured here.
  That box ran 2.7.3, and the wedges began on the day Windows update KB5132061 was
  installed (2026-11-22), the same update named in that issue. **Update WSL first**
  (`wsl --update`, elevated, then `wsl --version`). That box went to 3.0.5 on 2026-11-23.
- **Several things calling `wsl.exe` at boot and logon at once.** That box had four
  keepalive tasks, one of them at boot in a background session before anyone had logged
  in, and it failed every time. joggo installs one keepalive, at logon. If you have others,
  delay or remove them.
Whether the update alone stops the wedges is still being watched; this page will say.

## How to check you have this problem

- `wsl -d <distro> -- echo alive` hangs or prints `E_UNEXPECTED`, while `wsl -l -v` says
  `Running`.
- Several `wsl.exe` processes in Task Manager, all started around the same time and never
  exiting.
- GitHub shows your runner still picking up jobs while every local tool says it is dead.
  Check that before restarting anything: a runner that is working gets restarted for nothing.
