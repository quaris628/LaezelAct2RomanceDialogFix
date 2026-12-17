Fixes some dialog in Lae'zel's act 2 romance scene not playing when it should.

Credit and thank you to SlimX for diagnosing what breaks this dialog, and to both SlimX and Rydiak for help in generally investigating the vanilla behavior and discussing ways to fix the dialog.

===== SPOILER-FREE ZONE =====

"When can I install/uninstall this?":
- Must be installed anytime before ending the night (choosing your camp supplies) just before Lae'zel's act 2 romance scene starts.
- Do NOT uninstall or install in the middle of the romance scene.
- It is safe to uninstall after the romance scene has ended.

Compatibility info:
- This mod is probably not compatible with mods that specifically affect Lae'zel's act 2 romance scene.
   - The only such mod that I have found is HyperspaceTowel's "Astral Pain - Lae'zel Romance Debuff" mod ( https://www.nexusmods.com/baldursgate3/mods/17067 ). I have not tested whether or not it is compatible.
- This mod should be compatible with most other mods.

For other mod developers/nerds:
- This mod's source code is publicly available at: https://github.com/quaris628/LaezelAct2RomanceDialogFix/
- You are free to use, repurpose, etc. this mod as long as you give me credit.

No generative AI was used in the making of this mod.

===== SPOILERS AHEAD =====

If you don't want the scene spoiled, stop reading now.

What exactly this mod changes:
This mod is meant to ensure that Lae'zel's dialog for after the duel has finished actually occurs. In the vanilla game, that dialog doesn't occur in the following situations...
- Lae'zel is unable to move (for example, she is stunned or entangled) or she is polymorphed, and then she gets downed or killed when the duel ends.
- Lae'zel is unable to move or is polymorphed when the duel ends, and then she gets downed or killed before all those conditions are removed from her.
- The Avatar character that Lae'zel is fighting gets downed or killed.
This mod delays the dialog starting until both Lae'zel and the Avatar are not downed, killed, unable to move, polymorphed, nor otherwise unable to join the dialog.
As a fallback, this mod also ensures the dialog will continue even if Lae'zel or the Avatar are downed or killed during it, though this shouldn't normally happen.

For other mod developers/nerds:
- This mod prevents the following vanilla osiris rules from being called. If a mod relies on these being called, then that mod is probably not compatible with this mod.
  - PROC_CAMP_Laezel_Romance2_DuelFinished()
  - QRY_ReadyToMoveOn((CHARACTER)S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12, "ORI_Laezel_Romance2_ReadyToStartAfterDuel")
