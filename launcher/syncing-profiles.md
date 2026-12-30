---
description: Keep settings profiles the same across Fuzzy Macro instances, and move them between computers.
---

# Sharing profiles between instances

Each instance has its own [profiles](../using-the-macro/importing-a-profile.md). The launcher's **Profiles** tab keeps them the same across instances, so you can change versions without setting everything up again.

Launch Fuzzy Macro once in an instance before you look for its profiles here.

If either instance has the Testing Library, both need to run the same build to sync. This keeps an older build from opening a newer profile format. Update both instances, then choose **Sync Now**. Test selections stay with each installation.

## Sync a profile

Click an instance next to a profile to sync that profile with it. Right-click for one-way sync:

| Choice | What it does |
| --- | --- |
| Two-way | Changes go in both directions |
| Send changes only | This instance updates the others and ignores their changes |
| Receive changes only | This instance takes changes and never sends its own |
| Don't sync | This instance keeps its own copy |

Profiles sync when you press **Sync Now**. Turn on **Sync when a macro launches or closes** to have it happen by itself.

## Export, import or delete

**Back Up or Restore** exports an instance's profiles to a zip and imports them into another, including on a different computer. The launcher asks before it replaces a profile.

To delete a profile, close the macro, then right-click the profile. It moves to the Trash and that instance stops sharing it. Other instances keep their copies.
