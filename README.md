# Mods by overbait

Use the [Garrison catalog](https://github.com/AOE-Garrison/garrison-mod-catalog) for reviewed updates. Earlier versions hosted by the central catalog keep their original download links. An author release can appear here before catalog approval.

| Mod | Version | Category | Catalog status |
|---|---|---|---|
| [Brass: Birmingham](https://github.com/overbait/garrison-mods/releases/download/brass_birmingham_p0-v0.0.45/brass_birmingham_p0-0.0.45.zip) | 0.0.45 | games-scenarios | In catalog |
| [OverFootball](https://github.com/overbait/garrison-mods/releases/download/football_45_bundle-v0.9.5/football_45_bundle-0.9.5.zip) | 0.9.5 | games-scenarios | In catalog |
| [For the Gods](https://github.com/overbait/garrison-mods/releases/download/for_the_gods_archipelago-v0.3.10/for_the_gods_archipelago-0.3.10.zip) | 0.3.10 | games-scenarios | In catalog |
| [Game Enhancements+](https://github.com/overbait/garrison-mods/releases/download/game_enchancements_r06-v0.0.30/game_enchancements_r06-0.0.30.zip) | 0.0.30 | enhancements | In catalog |
| [Zombie Plague](https://github.com/overbait/garrison-mods/releases/download/halloween_research_combat_02-v0.23.4/halloween_research_combat_02-0.23.4.zip) | 0.23.4 | games-scenarios | In catalog |
| [Modding Showcase](https://github.com/overbait/garrison-mods/releases/download/modding_showcase_full-v0.2.2/modding_showcase_full-0.2.2.zip) | 0.2.2 | games-scenarios | In catalog |
| [Player Colors](https://github.com/overbait/garrison-mods/releases/download/player_colors-v0.1.2/player_colors-0.1.2.zip) | 0.1.2 | ui | In catalog |
| [Ram Napkin Race](https://github.com/overbait/garrison-mods/releases/download/ram_napkin_race-v0.11.0/ram_napkin_race-0.11.0.zip) | 0.11.0 | games-scenarios | In catalog |
| [Santa Claus in Trouble](https://github.com/overbait/garrison-mods/releases/download/santa_level_1_movement_lab-v0.1.2/santa_level_1_movement_lab-0.1.2.zip) | 0.1.2 | games-scenarios | In catalog |
| [Spherical World](https://github.com/overbait/garrison-mods/releases/download/spherical_world-v0.1.4/spherical_world-0.1.4.zip) | 0.1.4 | enhancements | In catalog |
| [Taunt Wheel](https://github.com/overbait/garrison-mods/releases/tag/taunt_wheel-v0.4.2) | 0.4.2 | ui | In catalog |
| [UI Colors](https://github.com/overbait/garrison-mods/releases/download/ui_colors-v0.1.2/ui_colors-0.1.2.zip) | 0.1.2 | ui | In catalog |
| [Ultimate Skies](https://github.com/overbait/garrison-mods/releases/download/ultimate_skies-v0.1.7/ultimate_skies-0.1.7.zip) | 0.1.7 | enhancements | In catalog |

For Taunt Wheel 0.4.2, update Garrison to 0.2.7 or later and sync the catalog. Install it through **Catalog → UI**. If the wheel is already installed, switch it off under **Installed**, choose **Update mod** and enable it again. Your shortcut carries over. Restart the game to use Home with the bundled renderer.

## Publishing a new version

The [catalog registry](https://github.com/AOE-Garrison/garrison-mod-catalog/blob/main/publishers.json) defines which IDs this repository can offer. Each new version goes through a separate review. Other authors can [request enrollment](https://github.com/AOE-Garrison/garrison-mod-catalog/issues/new?template=publisher.yml) for their own repository.

Keep your project private if you prefer. This distribution repository holds a list of the exact versions you choose to offer. Players continue to use the normal Garrison catalog. Only a public distribution repository with public stable release assets can supply new downloads to players.

### Release steps

1. Package your mod in Blender Tools. Set the version, summary, credits, changes and cover in **Mod Project → Build & Package**. Keep the ZIP outside this checkout.
2. Select that ZIP with **Author repository → Select Packaged ZIP** in Blender or the following command. Python 3.11+ is sufficient for the scripts. Use a valid Garrison ZIP with its original name.
3. Review the selection and upload the exact ZIP with GitHub CLI signed into your repository. The upload is a separate, explicit action. Replace the example ID, version and repository below.
4. Commit and push `garrison-publish.json` on your default branch after the release is available. You may instead upload the asset through GitHub Releases. The example tag is `river_crossing-v1.2.0` and the asset is `river_crossing-1.2.0.zip`.

```sh
python scripts/author_release.py select ../river_crossing-1.2.0.zip --tags co-op,river
python scripts/author_release.py check
git diff -- garrison-publish.json
python scripts/author_release.py upload ../river_crossing-1.2.0.zip --repo overbait/garrison-mods
git add garrison-publish.json
git commit -m "Offer River Crossing 1.2.0"
git push
```

Ask catalog maintainers to enroll the repository and intended mod IDs once. Include the category, credits and distribution permission. They verify the GitHub identity and approve each update. Do not send access tokens. A new ID needs its own approval. Later releases of an approved ID follow the same steps without another enrollment.

Keep the mod ID stable. Increase the version whenever bytes change. Use up to eight optional lowercase tags. The ZIP supplies the card details and cover. Experiments, unrelated release tags and unlisted mods stay out of the catalog. Removing a selection pauses offers and preserves the last accepted release. Contact maintainers to withdraw a release.

The selection is metadata. It grants no install permissions and cannot run a script on a player's PC. Never commit game data, build tools, credentials or ZIPs here.
