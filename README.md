# RLS Career Overhaul 2.7.0 Beta CareerMP Compatability Patch Notes
# Releases includes both the bridge itself, and a Ready To Use package.
## Base Goal
- Ported RLS Career Overhaul 2.7.0 beta to work alongside my working CareerMP 0.39.24 setup.
- Targeted BeamNG 0.39.x and BeamMP/CareerMP server use.
## CareerMP / BeamMP Compatibility
- Stopped RLS from disabling BeamMP during startup.
- Added CareerMP-safe startup handling so RLS can load after the server mod syncs.
- Fixed multiple infinite loading screen hangs during save selection and server join.
- Fixed RLS loading into plain career/freeroam instead of the CareerMP session.
- Added safer extension loading/unloading behavior for BeamNG 0.39.
- Added protection around BeamNG extension serialization issues that could break Lua reloads.
- Added compatibility hooks for CareerMP vehicle sync and delayed post-load vehicle refreshes.
## Save / Migration
- Added safer legacy save migration/preflight handling.
- Added compatibility checks for old saves, map availability, garage availability, and vehicle compatibility.
- Improved behavior when old/incompatible vehicles need to be removed or cashed out.
- Reduced cases where selecting a save would hang on the loading screen.
## Traffic / Multiplayer
- Disabled unwanted career traffic behavior for CareerMP multiplayer sessions.
- Prevented traffic from spawning when it would not sync properly between players.
- Avoided traffic AI overrides that could freeze or interfere with police/suspect behavior.
- Kept suspect/pursuit AI behavior available where needed.
## Phone / UI
- Restored RLS phone startup in BeamNG 0.39.
- Fixed phone route registration so RLS phone apps can open again.
- Changed the phone app list back toward the traditional grid-style app layout.
- Added compatibility mount for RLS Vue overlays inside BeamNG’s newer ui-vue shell.
- Fixed phone route/open state handling so notification clicks and app navigation stay in sync.
- Added input binding refreshes for the phone keybind.
- Latest v17 adds repeated phone input refresh after vehicle spawn/switch, aimed at vehicles like the T-Series dump truck.
## Dealerships / Vehicle Shopping
- Fixed vehicle shopping/marketplace soft-locks when loading dealer inventory.
- Fixed empty “As Seen On TV” dealer inventory.
- Added safer dealership cache/value handling.
- Reduced value-calculator warning storms from dealer caching.
- Fixed bad/empty shopping data calls that could break the vehicle marketplace UI.
## Marketplace
- Fixed vehicle listing flow enough for sales/offers to function.
- Fixed marketplace app crashes/soft-locks from missing store functions.
- Improved sale/listing data formatting.
- Fixed some broken text/layout behavior in marketplace screens.
- Fixed offer handling enough for accept/deny flow to work in testing.
## Repo / Taxi / BeamEats / Jobs
- Fixed Repo app Lua errors during opening.
- Fixed Taxi app Lua errors during opening.
- Fixed Taxi and BeamEats job lookup failures where apps could not find missions.
- Added safer checks around missing mission/job data so apps fail gracefully instead of hard-erroring.
- Improved RLS job modules loading under CareerMP.
## Quarry / Materials
- Fixed Quarry app Lua error.
- Added a safe async quarry state request path through gameplay_loading.
- Prevented the UI from calling gameplay_loading.requestQuarryState() before the Lua extension existed.
- User testing confirmed Quarry app is now working.
## Garage / Repairs
- Fixed repair flow where vehicles could remain spawned after being sent into repair/storage.
- Improved storage handling after repair actions.
- Fixed garage “put in storage” state mismatch where the UI said stored but the vehicle remained in-world.
- Fixed “Expedite Repair NaN” display/logic issue.
- Added safer repair cost/time handling where values are missing or not numeric.
## Vehicle Sync / Spawn Behavior
- Added CareerMP vehicle sync nudges after vehicle spawn/load.
- Improved handling when another player spawns a vehicle and local sync does not fully catch up.
- Added safer inventory vehicle extension application.
- Reduced false broken/corrupted mod behavior where base-game vehicles could spawn but still throw warnings.
## Known / Watch Items
- BeamMP server zlib uncompress() failed, trying with a larger buffer appears to be a BeamMP payload retry warning and not necessarily fatal.
- Some marketplace UI layout polish may still need another pass.
- Some vehicle-specific input-map warnings from BeamNG itself may still appear even when gameplay works.
