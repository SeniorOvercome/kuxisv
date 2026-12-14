> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <img src="assets/safety-wall-mascot.webp" width="180"
       alt="Mage mascot with cross-shaped pupils and a violet Safety Wall forming at their feet">
</p>

<h1 align="center">Smarter Safety Wall</h1>

A plugin for [OpenKore](https://github.com/OpenKore/openkore) for characters that can cast Safety Wall (`MG_SAFETYWALL`). It places walls against configured monsters, estimates when protection will run out, and moves the character onto a confirmed replacement. OpenKore handles targeting, combat, healing, and buffs.

Use `kite` to move away from a monster, `around` to move close to it, or `hold` to stay on a fixed cell or a short stretch along a map wall. Set a pattern and an attack budget for each monster. The beta supports solo wall management.

## Requirements

- OpenKore at [commit `1c49aede4`](https://github.com/OpenKore/openkore/commit/1c49aede4f6132cf40e272c1d7859c3b0c512eee) or newer.
- Perl 5.12 or newer and a character that has learned Safety Wall.

OpenKore versions with [PR #4639](https://github.com/OpenKore/openkore/pull/4639) use native attack deferral; older supported versions use the plugin's fallback.

## Quick start

1. Clone the repository into OpenKore's `plugins` directory.

   ```sh
   cd openkore/plugins
   git clone https://github.com/baphomello/openkore_smarterSafetyWall.git smarterSafetyWall
   ```

2. Enable `smarterSafetyWall` in `control/sys.txt`. With `loadPlugins 2`, append `smarterSafetyWall` to the comma-separated `loadPlugins_list`.
3. Copy `plugins/smarterSafetyWall/smarterSafetyWall.example.txt` to `smarterSafetyWall.txt` in the active control folder. This is normally `control/` or the folder selected by `--control`. In your monster block, use the numeric ID from the `ID` column of OpenKore's `ml` command.

   ```text
   monster 1234 {
       pattern around
   }
   ```

   If `hits` is omitted, the cast Safety Wall level plus one is used.
4. Start OpenKore with enough SP and Blue Gemstones to cast Safety Wall. Apply settings edits with `plugin reload smarterSafetyWall`.

If you already have a settings file, see the [migration instructions](docs/configuration.md#migrating-existing-settings).

## Documentation

| Guide | What it covers |
| --- | --- |
| [Configuration](docs/configuration.md) | Global settings, monster profiles, placement examples, and integration with OpenKore combat and eventMacro |
| [Troubleshooting](docs/t
Smarter Safety Wall is licensed under the [GNU General Public License version 2](LICENSE).
Keep the existing copyright and license notices when redistributing copies.


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
