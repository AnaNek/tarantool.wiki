This doc should guide developer through the procedure of backporting the patches from the LuaJIT upstream. All patches not presented in our fork are classified into two queues: primary and backlog. Current status is available [here](https://github.com/tarantool/tarantool/wiki/Vanilla-LuaJIT-sync-status). In the future the postponed changes originally placed to backlog can be re-prioritized and scheduled to be applied to the trunk.

## Backporting the patch

Every bullet of this list is obligatory, but the order is not strict. If one is missing, please consult the maintainer.
* You have a **patch**. Otherwise there is nothing to backport.
* You have a **problem** ([GitHub issue or pull request](https://github.com/LuaJIT/LuaJIT/issues?q=) or [thread in LuaJIT mailing list](https://www.freelists.org/archive/luajit/)). Otherwise this is unlikely a patch, but rather enhancement or refactoring.
* You have a **test** (i.e. reproducer for the problem). Otherwise the backported changes are likely to be broken later. Again.
* You have a **rationale** for backporting. Otherwise drop this and do something more vital today.

If everything is done, you can send a series to our [mailing list](https://lists.tarantool.org/), so the maintainer apply it to the trunk.

Please, leave the commit subject unchanged, do not drop the original commit message and mention the changes you've done (see the examples [here](https://github.com/tarantool/luajit/commit/1672bdc) and [here](https://github.com/tarantool/luajit/commit/c9588f5)). If you can make the commit message more verbose, feel free to do it.

## Backporting priority

This section describes the procedure to fill the primary queue with the patches having a quite high relevance for backporting. Here are the approximate priorities:
* The most important patches are those related to VM and runtime. As for JIT it can be disabled, which can't be done for other platform components.
* Talking about host architectures, the priority list is the following:
  + `x86_64` w/o `LJ_GC64`  -- this is the most popular choice for the Tarantool installations today
  + `x86_64` w/ `LJ_GC64` -- this is used only on OSX on developers laptops (at least I have seen no production on it)
  + `aarch64` -- this platform to be fully supported in the nearest future
  + Other host architectures
* Talking about OS, the priority list is the following:
  + `GNU/Linux` -- this is the most popular choice for the Tarantool installations today
  + `OSX` and `*BSD` -- these are also used, but not such widely as Linux
  + Other marginal operating systems

## Backlog queue

This is a secondary queue that contains the changes lacking one of the bullets from the checklist above: [fixes with no tests](https://github.com/LuaJIT/LuaJIT/issues/624), [enhancements](https://github.com/LuaJIT/LuaJIT/commit/ff34b48) and [refactoring](https://github.com/LuaJIT/LuaJIT/commit/8ae5170). They can be moved to the primary one when all four bullets are checked, so there should be a regular activity for this.

## FAQ

Q: When the activity is "triggered"?
A: I guess there is no strict triggers for activity. For now we have an upcoming task for backporting all aarch64-related patches. ([#5629](https://github.com/tarantool/tarantool/issues/5629)). Later this definitely should be a regular activity (fortnightly, monthly), but it also can be triggered by the issues faced when using Tarantool (e.g. [#4537](https://github.com/tarantool/tarantool/issues/4537)).

This section will grow when we start the backporting process for the existing patches.
