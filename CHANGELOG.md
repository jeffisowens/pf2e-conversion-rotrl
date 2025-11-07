# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2025-11-07

### Changed
- **BREAKING:** Updated minimum Foundry VTT compatibility to v13
- Updated verified compatibility to Foundry VTT v13
- Forked from original module by JamzTheMan
- Updated module title to indicate v13 compatibility
- Updated all repository URLs to new fork location
- Updated author information to include both fork maintainer and original author

### Migration Notes
**Important for users upgrading from v1.0.0:**
- This version requires Foundry VTT v13 or higher
- Compendium packs will be automatically migrated from NeDB to LevelDB format when first loaded in Foundry v13
- If you're running Foundry v10-v12, please use the [original module](https://github.com/JamzTheMan/pf2e-conversion-rotrl) instead

### Testing Checklist
After installing this version in Foundry v13:
- [ ] Verify module appears in module list
- [ ] Enable module in a test world
- [ ] Confirm all 18 compendium packs load without errors
- [ ] Test importing actors from creature compendiums
- [ ] Test importing scenes from scene compendiums  
- [ ] Verify journal entries display correctly
- [ ] Test macros execute properly
- [ ] Confirm roll tables function
- [ ] Check that playlists load

## [1.0.0] - Original Release
- Original module created by JamzTheMan
- Compatible with Foundry VTT v10
- Contains all 6 chapters of Rise of the Runelords converted to PF2e
