# SRW F MOD Design Book + Prompt Collection (English summary)

This repository collects design notes and AI prompts for modifying the PlayStation versions of *Super Robot Wars F* and *F Final*.

**No patches, ROMs, disc images, game data, graphics, or music are distributed here.** Bring your own legitimate copy and build everything locally. Some unit graphics (S Gundam, Sirbine, Zwarth, etc.) additionally require a legitimate copy of *Super Robot Wars 4 S*.

## The idea

Two goals:

1. **System features only**: pick the feature you want (battle animation on/off, damage numbers during skipped battles, bulk weapon upgrades, taunt, terrain bonuses, and more), give that single prompt to an AI, and have it implement the feature on your own copy.
2. **Units and pilots your way**: the unit/pilot prompts describe methods only (transformation, separation, combination, silent roster additions, and so on). Names and stats are yours to decide in dialogue with your AI.

The full-reproduction prompt covers the port version only (F with F Final data ported in). The F Final version has barely been playtested, so it is not a reproduction target.

## How to use

You do not need to read everything. Pick one prompt from [`prompts/`](prompts/README.md) and paste it to an AI that can analyze data and write code. A copy-paste page (`index.html`) lists all prompts with one-tap copying.

Nothing here is guaranteed to work as-is. Treat it as a map: verify every number against your own copy's data, have a second AI check the calculations, and back up your original and save data before you start.

See the [disclaimer](docs/disclaimer.md) and [FAQ](docs/faq.md) (Japanese). The main documents are in Japanese; machine translation should be enough to follow the prompts.
