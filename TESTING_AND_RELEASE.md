# Testing and Release Guide for v2.0.0

## Pre-Release Testing Steps

### 1. Install Module in Foundry v13
1. Copy the entire module folder to your Foundry v13 `Data/modules/` directory
2. Launch Foundry VTT v13
3. Create a new test world using the PF2e system
4. In the Module Management screen, locate "PF2e Conversion - Rise of the Runelords (v13)"
5. Enable the module and launch the world

### 2. Monitor Console for Errors
- Press F12 to open Developer Tools
- Check the Console tab for any errors during module initialization
- You should see: `### PF2e Conversion - RotRL Initialized.`

### 3. Verify Compendium Migration
**Important:** Foundry v13 uses LevelDB format instead of NeDB (.db files)
- When you first open the world, Foundry may automatically migrate the compendium packs
- Watch for any migration messages or errors in the console
- The migration should be automatic and seamless

### 4. Test All Compendium Packs (18 total)
Open each compendium and verify it loads without errors:

#### Adventure Pack
- [ ] Rise of the Runelords - Opens successfully

#### Actor Packs (6)
- [ ] RotRL Creatures - Chapter 1 - Opens and displays actors
- [ ] RotRL Creatures - Chapter 2 - Opens and displays actors
- [ ] RotRL Creatures - Chapter 3 - Opens and displays actors
- [ ] RotRL Creatures - Chapter 4 - Opens and displays actors
- [ ] RotRL Creatures - Chapter 5 - Opens and displays actors
- [ ] RotRL Creatures - Chapter 6 - Opens and displays actors

#### Scene Packs (6)
- [ ] RotRL Scenes - Chapter 1 - Opens and displays scenes
- [ ] RotRL Scenes - Chapter 2 - Opens and displays scenes
- [ ] RotRL Scenes - Chapter 3 - Opens and displays scenes
- [ ] RotRL Scenes - Chapter 4 - Opens and displays scenes
- [ ] RotRL Scenes - Chapter 5 - Opens and displays scenes
- [ ] RotRL Scenes - Chapter 6 - Opens and displays scenes

#### Other Packs (5)
- [ ] RotRL Items - Opens and displays items
- [ ] RotRL Journal Entries - Opens and displays journal entries
- [ ] RotRL Macros - Opens and displays macros
- [ ] RotRL Roll Tables - Opens and displays roll tables
- [ ] RotRL Playlists - Opens and displays playlists

### 5. Functional Testing
- [ ] Import an actor from a creature compendium to the Actors tab
- [ ] Verify actor stats display correctly
- [ ] Import a scene from a scene compendium
- [ ] Verify scene loads with walls, lighting, and tokens
- [ ] Open a journal entry and verify formatting
- [ ] Execute a macro (if any exist)
- [ ] Roll on a roll table
- [ ] Test playlist playback (if applicable)

### 6. Check for Data Issues
- [ ] Look for any broken image links (white triangle with !)
- [ ] Verify all asset paths still resolve correctly
- [ ] Check that PF2e system-specific data displays properly

## Creating the GitHub Release

### 1. Commit All Changes
```bash
git add .
git commit -m "Update to v2.0.0 - Foundry v13 compatibility"
git push origin main
```

### 2. Create Release ZIP
You need to create a zip file of the module folder:
1. Navigate to the parent directory of your module
2. Create a zip file named `module.zip` containing:
   - All files and folders from the module root
   - Do NOT include the `.git` folder
   - Do NOT include `node_modules` if present
   - Do NOT include this TESTING_AND_RELEASE.md file

**Command line example (from parent directory):**
```bash
zip -r module.zip pf2e-conversion-rotrl/ -x "*.git*" "*node_modules*" "*TESTING_AND_RELEASE.md"
```

Or use a GUI tool to create the zip file.

### 3. Create Git Tag
```bash
git tag -a v2.0.0 -m "Release v2.0.0 - Foundry v13 compatibility"
git push origin v2.0.0
```

### 4. Create GitHub Release
1. Go to your repository: https://github.com/jeffisowens/pf2e-conversion-rotrl
2. Click "Releases" → "Create a new release"
3. Choose tag: `v2.0.0`
4. Release title: `v2.0.0 - Foundry v13 Compatibility`
5. Release description: Copy content from CHANGELOG.md for v2.0.0
6. Upload the `module.zip` file you created
7. Also upload the `module.json` file separately (this allows auto-updates)
8. Mark as pre-release if you want additional testing before marking stable
9. Click "Publish release"

### 5. Verify Installation
After creating the release:
1. In a fresh Foundry v13 installation
2. Use the module installer with your manifest URL:
   `https://github.com/jeffisowens/pf2e-conversion-rotrl/releases/latest/download/module.json`
3. Verify it installs and works correctly

## Post-Release

### Update Repository Settings
1. Edit the repository description to mention "Foundry v13"
2. Add topics/tags: `foundry-vtt`, `pathfinder2e`, `pf2e`, `foundryvtt-module`, `v13`
3. Update the README if needed

### Monitor for Issues
- Watch GitHub issues for user reports
- Test on different operating systems if possible
- Be prepared to create patch releases (v2.0.1) if critical issues are found

## Troubleshooting Common Issues

### Compendium Won't Open
- Check console for specific error messages
- Verify .db files are present in the packs/ directory
- May need to delete and re-extract from original module if corruption occurred

### Module Not Appearing
- Verify module.json is valid JSON (use JSON validator)
- Check that "id" in module.json matches folder name exactly
- Restart Foundry VTT

### Assets Not Loading
- Verify all paths in module.json are correct
- Check that image files exist at specified paths
- Review browser console for 404 errors on specific files

Good luck with testing and release!
