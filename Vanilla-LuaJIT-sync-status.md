The table can be updated later using 
```
git log --oneline --full-history <top hash in the table>..HEAD | grep -v "Merge branch"
```
with output put to the top of the table.

|LuaJIT Hash|Commit Description|Relevant Issue|Has Test|aarch64 Relevant|Tarantool Hash|
|-|-|-|-|-|-|
|8dc3cd6c|DynASM: Bump version to 1.5.0.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|0f8a340c|DynASM/ARM64: Add .long expr. Add .quad/.addr expr + refs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|1449663e|DynASM/x86: Fix x64 .aword refs. Add .qword, .quad, .addr and .long.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|521b3675|FFI/ARM64/OSX: Fix vararg call handling.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|431e81cd|Add FAQ about table iteration order.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|75ee3a61|Prevent compile of __concat with tailcall to fast function.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|de772054|Fix IR_RENAME snapshot number. Follow-up fix for a32aeadc.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5374a0a3|Fix compiler warning.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|20f556e5|DynASM: Fix global label references||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d1132afb|DynASM/ARM64: Add VREG support.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|66563bda|Fix build with busybox grep.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|3217240b|NetBSD: Use PROT_MPROTECT() and disable getentropy().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|94422268|Allow disabling the serializer.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|b9d52396|BSD: Fix build with BSD grep.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|668b1896|Fix .bat file builds.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d4a554d6|OSX: Fix build by hardcoding external frame unwinding.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|4c6b669c|String buffers, part 1: object serialization.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|836fb5bb|Reorganize lightuserdata interning code.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|da20ea45|Upgrade docs to HTML5. It's about time.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ad65934f|FFI: Handle zero-fill of struct-of-NYI.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ebc4919a|ARM64: Improve generation of immediates.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|33e3f4ba|Detect inconsistent renames even in the presence of sunk values.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|a32aeadc|Handle on-trace OOM errors from helper functions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ddd0fd8f|Use weak guards for on-trace allocations.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|de89c602|PPC: Fix GG_State loads.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|dbb78630|MIPS: Fix handling of long-range spare jumps.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e1319361|Cleanup and enable external unwinding for more platforms.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5ccfe94f|Remove specific version numbers from the docs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|78773699|iOS: Don't use getentropy() since it's disallowed in the App Store.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|67dbec82|Linux/ARM64: Make mremap() non-moving due to VA space woes.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9b000309|Clarify macOS build instructions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|f47c864b|Bump copyright date.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|31343597|Fix trace exit register dump for some archs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ee855749|Documentation cleanup.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|56c04acc|FFI: Fix recording of union initialization.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d67ff15a|x64: Fix __call metamethod return dispatch.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|377a8488|Fix binary number literal parsing.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|a50262c4|Fix warning.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|7aa3e313|Fix warning.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|05046655|Minor changes and https-ify links.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5c46f477|Fix snapshot PC when linking to BC_JLOOP that was a BC_RET*.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|de6b1a11|Ensure full init of IR_NOP instructions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e9af1abe|Add support for full-range 64 bit lightuserdata.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e67e2040|ARM64: Followup fix for exit branch patching.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e8ec6fe9|Prevent patching of the GC exit check branch.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|03a7ebca|x64: Fix 64 bit shift code generation.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|dd0f09f9|Another fix for lua_yield() from C hook.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|881d02d3|Mark CONV as non-weak, to prevent elimination of its side-effect.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|dd5032ed|Fix lua_yield() from C hook.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|412d5a40|DynASM/x86: Fix VREG support.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|90e65514|Limit path length passed to C library loader.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ff1e72ac|LJ_GC64: Always snapshot functions for non-base frames.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e296f56b|Call error function on rethrow after trace exit.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|12ab5969|Fix handling of errors during snapshot restore.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|2211f6f9|ARM: Ensure relative GG_State element alignment differently.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c4b1e0fe|Fix Makefile dependencies.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|570e758c|Handle old OSX/iOS without getentropy().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|7eb96843|Add FAQ about sandboxing. Minor fixes.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|53f82e6e|Fix frame traversal for __gc handler frames.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|384d6d56|Fix Clang build.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|18eef08f|Android/ARM: Fix build with recent NDK.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e1e3034c|Fix compiler warning.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5ef9e452|Fix OSX build.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|67654be5|Follow-up fix for iOS build.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|2e2fb8f6|OSX/iOS: Handle iOS simulator and ARM64 Macs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|471f8936|Fix pointer check for non-GC64 mode.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|17fb96d9|Windows: Fix NtAllocateVirtualMemory prototype.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|2e68e1fc|Add jit.security().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ff34b48d|Redesign and harden string interning.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|a44f53ac|Use a securely seeded global PRNG for the VM.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|34e53736|Cleanup some arch defines and fix builds.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d333b1a6|ARM: Implement FLOAD from GG_State.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|8ae5170c|Improve assertions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|f5b0fff5|Fix debug.debug() for non-string errors.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|1a4ff131|Optimize table length computation with hinting.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|b2307c8a|Remove pow() splitting and cleanup backends.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5655be45|Cleanup math function compilation and fix inconsistencies.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|2f3f0788|Fix bytecode register allocation for comparisons.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d75e2627|Don't compile math.modf() anymore.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|03208c81|Fix math.min()/math.max() inconsistencies.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|1e6e8aaa|Fix narrowing of unary minus.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|0eddcbea|Cleanup CPU detection and tuning for old CPUs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5bf0da3d|ARM64: Fix {AHUV}LOAD specialized to nil/false/true.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ae20998f|ARM, ARM64, PPC: Fix TSETR fallback.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|322db020|Remove unused file.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|cc4bbec4|FFI: Always fall back to metamethods for cdata length/concat.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|92c011b5|Windows: Make actual use of internal allocator optimization.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|179cf2eb|Fix overflow check in unpack().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|db0b7ec1|Fix Windows make clean.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9143e864|FFI/ARM64: Fix pass-by-value struct calling conventions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e613105c|Fix write barrier for lua_setupvalue() and debug.setupvalue().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|0ad60ccb|Make string to number conversions fail on NUL char.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|522d2073|x86/x64: Fix loop realignment.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|bd907032|Documentation cleanup.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|18c9cf7d|Fix POSIX install with missing or incompatible ldconfig.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|62903bac|Fix C file generation in jit.bcsave.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|38a5ed4b|Bump copyright date.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|981ec8d2|Remove support for de-facto dead archs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9749952b|DynASM/x86: Fix BMI instructions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|54484e25|Minor fixes.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|94d0b530|MIPS: Add MIPS64 R6 port.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|dfa692b7|Fix string.char() recording with no arguments.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e49863ed|Followup fix for embedded bytecode loader.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|82033996|Fix embedded bytecode loader.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|0bee44c9|Properly fix pointer diff in string.find().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|bd00094c|x64: Enable LJ_GC64 mode by default.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|70f4b15e|FFI: Eliminate hardcoded string hashes.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|92fa45f9|Fix interaction between profiler hooks and finalizers.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9600e431|Don't use STRREF for pointer diff in string.find().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|45a7e507|Fix tonumber("-0").||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|de48d000|Fix hash table chaining (again).||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|324aef08|Typo.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|41a25efc|Fix declarations of _BitScanForward/_BitScanReverse.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|46a1b268|Add stricter check for print() vs. tostring() shortcut.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|16e5605e|Prevent integer overflow while parsing long strings.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|e0388e6c|Fix stack check when recording BC_VARG.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|1d1bac5a|FFI: Add missing write barrier on C library index update.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|478bcfe5|FFI: Workaround for platform dlerror() returning NULL.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|44382e83|OSX: Use __thread attribute.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|8961a92d|OSX: Don't set a default MACOSX_DEPLOYMENT_TARGET.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|eba58685|Build MinGW import library, too.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c43b6a91|Fix MinGW make clean.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|08272de5|Update Android and iOS build docs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|a75d13c6|Add note about the unsuitabilty of math.random() for crypto.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c6c6e3b4|Update MSVC build script and docs.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|3ece3a3e|More recent MSVC is partially C99 compliant.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c4e15b45|Fix narrowing of conversions to U32.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|8755e0b7|Fix unsinking of 64 bit constants.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|20ac817a|Fix bytecode dump unpatching.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|0cd643d7|Fix debug.getinfo() argument check.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|51e01393|MIPS: Fix delay slot hint.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d4c0c6e1|Fix TNEW load forwarding with instable types.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9bd5a722|ARM: Fix GCC 7 -Wimplicit-fallthrough warnings.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5802ab56|ARM: Fix condition code check fusion.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|b33e3f2d|ARM64: Avoid side-effects of constant rematerialization.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|f0e865dd|Improve luaL_addlstring().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|fc63c938|Fix os.date() for wider libc strftime() compatibility.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|61464b0a|Fix MinGW build.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|5c911998|DynASM/MIPS: Fix shadowed variable.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|20e4c529|DynASM/PPC: Fix shadowed variable.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|380e4409|Fix overflow of snapshot map offset.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|3404183e|Better detection of MinGW build.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|0a9ff94c|Actually implement maxirconst trace limit.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9c1b6378|MIPS/MIPS64: Fix TSETR barrier (again).||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|646148e7|Fix memory probing allocator to check for valid end address, too.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|26f10238|DynASM/x86: Fix vroundps/vroundpd encoding.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9b410621|DynASM: Fix warning.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9da06535|ARM64: Fix exit stub patching.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c785131c|ARM64: Fix write barrier in BC_USETS.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c3c54ce1|Windows: Add UWP support, part 1.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|a5a89ab5|From Lua 5.3: assert() accepts any type of error object.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|55f70823|x86: Disassemble FMA3 instructions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|cc299958|DynASM/x86: Add FMA3 instructions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|b025b01c|PPC/NetBSD: Fix endianess check.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|fb5e522f|x86/x64: Check for jcc when using xor r,r in emit_loadi().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|f5d424af|FFI: Make FP to U64 conversions match JIT backend behavior.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|cf7a0540|Bump copyright date to 2018.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|02b52198|FFI: Add tonumber() specialization for failed conversions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|f3cf0d6e|Give expected results for negative non-base-10 numbers in tonumber().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|fe651bf6|DynASM/x86: Add BMI1 and BMI2 instructions.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|046129db|Fix rechaining of pseudo-resurrected string keys.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|03cd5aa7|Clear stack after print_jit_status() in CLI.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d4ee8034|Fix GCC 7 -Wimplicit-fallthrough warnings.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|b03a56f2|FFI: Don't assert on #1LL (5.2 compatibility mode only).||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|8071aa4a|MIPS64: Fix soft-float +-0.0 vs. +-0.0 comparison.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c88602f0|Fix LuaJIT API docs for LUAJIT_MODE_*.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9eaad857|Fix ARMv8 (32 bit subset) detection.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|430d9f8f|Fix string.format("%c", 0).||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|58d0dde0|Fix IR_BUFPUT assembly.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|ea7071d3|MIPS64: Fix xpcall() error case.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|d417ded1|ARM64: Fix xpcall() error case (really).||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|7dbf0b05|Fix saved bytecode encapsulated in ELF objects.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|33082a6f|ARM64: Fix xpcall() error case.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|99cdfbf6|MIPS64: Fix register allocation in assembly of HREF.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|06cd9fce|ARM64: Fix assembly of HREFK.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|9f0caad0|Fix FOLD rule for strength reduction of widening.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|850f8c59|LJ_GC64: Make ASMREF_L references 64 bit.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|b4ed3219|LJ_GC64: Fix ir_khash for non-string GCobj.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|0c0e7b16|DynASM/x86: Fix potential REL_A overflow.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|bf12f1da|MIPS64: Hide internal function.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|05fbdf56|x64/LJ_GC64: Fix type-check-only variant of SLOAD.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|71b7bc88|PPC: Add soft-float support to JIT compiler backend.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|6b082485|x64/LJ_GC64: Fix fallback case of asm_fuseloadk64().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|f3d75075|Use https for freelists.org links.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|fd37da0d|PPC: Add soft-float support to interpreter.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|7e662e4f|x64/LJ_GC64: Fix emit_rma().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|82151a45|Modify fix for warning from 'ar'.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|6a71e71c|Remove unused define.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|b0ecc6dd|FreeBSD/x64: Avoid changing resource limits, if not needed.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|a057a07a|MIPS64: Add soft-float support to JIT compiler backend.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|c7c3c4da|MIPS: Fix handling of spare long-range jump slots.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|7381b620|MIPS: Use precise search for exit jump patching.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|630ff319|Add missing LJ_MAX_JSLOTS check.||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
|1c89933f|Fix LJ_MAX_JSLOTS assertion in rec_check_slots().||<li align=center>- [ ] </li>|<li align=center>- [ ] </li>||
