# My Utility Mod - Jump Crit (work in progress)

Target: LeviLauncher 1.7.3, Minecraft 1.26.70.x, arm64-v8a.

## Status (be honest with yourself about this)
- Done and tested on PC: jump-timing logic, settings parsing/saving (`tests/logic_test.cpp`).
- Written but NOT compiled or run by me: the mod itself (`MyMod.cpp`), the GitHub build, anything on a phone.
- NOT done: the two game function names (see below) and the code that actually forces a crit.
  Until the names are filled in, the mod loads, shows a "Jump Crit" menu entry, logs
  "Hook skipped", and does nothing else. That is intentional and safe.

## Fill in these (src/mod/MyMod.cpp, top of the file)
- `kJumpSymbol`   - the game function that runs when the player jumps
- `kAttackSymbol` - the game function that runs when the player attacks
Both must exist in libminecraftpe.so for Minecraft 1.26.70. While they start with
REPLACE_ME the hooks are skipped.

## Still to write: the crit itself
`forceCrit()` currently only logs "Jump-crit window matched". Making the game count the
hit as a crit needs either the offsets of the player's onGround / fallDistance fields,
or a hook on the game's crit check. Use the log line to confirm the two hooks fire first.

## Build from a phone (GitHub)
Same as before: upload this zip to the repo root, keep `.github/workflows/build.yml`,
download the `my_utility_mod` artifact from the Actions tab, import the `.levipack`.
If the run fails, copy the red error text and send it back.

## PC logic test
    g++ -std=c++20 -Isrc/mod tests/logic_test.cpp -o logic_test && ./logic_test
