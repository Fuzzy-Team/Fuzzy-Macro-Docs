---
description: Choose Stable, Beta or Nightly, run optional tests together and recover if an update goes wrong.
---

# Updates and the Testing Library

## Choose a channel

Open **Config → Updates & Support**. In **Update Channel**, choose which builds you want this installation to receive. Changing profiles leaves this choice alone.

* **Stable** gives you regular releases.
* **Beta** offers the newest beta or stable release. A letter at the end of a version, like 1.5.0a, marks a beta.
* **Nightly** offers the latest checked build from the main branch. Nights with no changes or failed checks are skipped.

Changing channels checks for a build right away. Read the version before accepting. Going back to Stable can mean installing an older version. To check again later, press the circular arrow in the top bar.

The macro saves your profiles and patterns before updating. If an older version needs earlier settings, Fuzzy asks before using a saved copy. Cancel to keep running the current version. If there’s no compatible copy, the update stops.

## Try a feature

1. Stop the macro and any tools. Open **Config → Updates & Support → Manage Tests**.
2. Browse the Testing Library or enter a tester code. Click a test’s name for instructions and known issues. A numbered code like `RED-AI-4` identifies one revision. You can also search by the first seven characters of a published test’s commit.
3. Switch on the tests you want. You can pick several. If two tests can’t run together, the library explains which one to switch off.
4. Review the download size and press **Apply & Restart**. Fuzzy restarts in the same installation. The tests you select apply to every profile in it.

To stop a test, switch it off and apply the change. **Turn all off** clears your selection. Your test settings stay in your profile. Fuzzy reuses downloaded tests when you switch them back on.

An unlisted test needs a code to find it. Anyone with the code can try it. A revision stays selected until you change it. A withdrawn test can no longer load once Fuzzy has received the withdrawal.

## If Fuzzy won’t open

Close Fuzzy first. With the [launcher](../launcher/managing-instances.md), turn off **Keep Running** and open the instance’s **...** menu. Without the launcher, open **Recover.bat** on Windows or **Recover.command** on Mac in your Fuzzy Macro folder.

* Choose **Disable All Tests** (1) to keep your current version and settings and start without tests.
* Choose **Restore Last Working Version** (2) to go back one change, including the settings from before that change. Fuzzy keeps the newer files in a folder starting with `preserved-` under `src/data/user/updates`.

Open the macro again. When reporting a problem, include **Export Debug** or the launcher’s **Health Check → Copy Report** so support can see your build and test codes.

## If you still see Beta Testing

You have an older version. Choose **Stable Releases** or **Beta Releases** and check for updates as usual. Before 1.5.1, that setting is under **Config → App Settings → Updates**. Once you install a release with the Testing Library, use **Manage Tests** for approved features. The new library can’t install arbitrary GitHub commits.
