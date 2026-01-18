This page describes new functionality and workflow changes in v-1.910

# For Everyone
- Bug fixes only, notes only for GM


# For Players
- N/A

# For GMs
- Several Oggdude data importer bugs have been corrected. It is recommended that you re-import (and re-apply) all `species` and `talents` data.

# Known Issues
The following issues are known to be present in 1.910
1. `defense` mods apply to both melee and ranged, even if a specific one is chosen
2. XP total/available can be quite messed up if XP is spent while `edit mode` is enabled. Please be sure to disable edit mode before spending any XP!
3. `edit mode` can cause issues with stats if >1 person has the sheet open at a time while it's enabled. Make sure to coordinate with GM & players when enabling / disabling it!
4. migrations from a system version of <= 1.903 sometimes results in stats forever going up. I recommend you create a new world or create new actors/items if you experience this
5. Using custom oggdude datasets sometimes results in Active Effects not being properly created (e.e.g, species do not modify stats)