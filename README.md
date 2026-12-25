# Retro Cyber Game SFX — Free 15 WAV Pack

[![License: Royalty-free](https://img.shields.io/badge/license-royalty--free-3df0ff.svg)](LICENSE.txt)
[![Format: WAV](https://img.shields.io/badge/format-WAV%2044.1kHz%2016--bit%20mono-ff4fd8.svg)](#file-list)
[![Sounds: 15](https://img.shields.io/badge/sounds-15%20free-7dff6a.svg)](#file-list)
[![Full pack](https://img.shields.io/badge/full%20pack-80%20WAV%20·%20€2.90-ffd24a.svg)](https://lackin-sfx-pack-2027.vercel.app/)

15 free, royalty-free **retro cyber sound effects** by **Lackin Studio**, picked from the 80-sound Retro Cyber SFX Mega-Pack. Lasers, explosions, coins, power-ups, UI clicks, jumps, hits and a boss victory fanfare, ready for Godot, Unity, Unreal, GameMaker and HTML5.

![Retro Cyber Game SFX preview](cover-16x9.png)

**Listen to the sounds and see the full pack:** [https://lackin-sfx-pack-2027.vercel.app/](https://lackin-sfx-pack-2027.vercel.app/)

## File list

All files are WAV, 44.1 kHz, 16-bit, mono.

| # | File | Category | Length | Suggested use |
| --- | --- | --- | --- | --- |
| 1 | [`01_lasers/laser_01_classic_pew.wav`](01_lasers/laser_01_classic_pew.wav) | Lasers | 0.18 s | Player shot |
| 2 | [`01_lasers/laser_02_high_zap.wav`](01_lasers/laser_02_high_zap.wav) | Lasers | 0.12 s | Fast / enemy shot |
| 3 | [`02_explosions/explosion_02_medium_boom.wav`](02_explosions/explosion_02_medium_boom.wav) | Explosions | 0.45 s | Enemy destroyed |
| 4 | [`02_explosions/explosion_06_electronic.wav`](02_explosions/explosion_06_electronic.wav) | Explosions | 0.40 s | Sci-fi blast |
| 5 | [`03_coins_pickups/coin_01_classic.wav`](03_coins_pickups/coin_01_classic.wav) | Coins & pickups | 0.29 s | Coin collect |
| 6 | [`03_coins_pickups/coin_10_jackpot_coins.wav`](03_coins_pickups/coin_10_jackpot_coins.wav) | Coins & pickups | 0.40 s | Big reward |
| 7 | [`04_powerups_levelup/powerup_01_rising_arp.wav`](04_powerups_levelup/powerup_01_rising_arp.wav) | Power-ups | 0.44 s | Power-up collected |
| 8 | [`04_powerups_levelup/powerup_06_extra_life.wav`](04_powerups_levelup/powerup_06_extra_life.wav) | Power-ups | 0.62 s | Extra life |
| 9 | [`05_ui_clicks_menus/ui_01_soft_click.wav`](05_ui_clicks_menus/ui_01_soft_click.wav) | UI & menus | 0.04 s | Button hover / click |
| 10 | [`05_ui_clicks_menus/ui_05_confirm.wav`](05_ui_clicks_menus/ui_05_confirm.wav) | UI & menus | 0.20 s | Menu confirm |
| 11 | [`06_jumps_movement/jump_01_classic_hop.wav`](06_jumps_movement/jump_01_classic_hop.wav) | Jumps & movement | 0.18 s | Jump |
| 12 | [`06_jumps_movement/jump_04_spring_boing.wav`](06_jumps_movement/jump_04_spring_boing.wav) | Jumps & movement | 0.32 s | Spring / bounce pad |
| 13 | [`07_hits_damage/hit_01_punch.wav`](07_hits_damage/hit_01_punch.wav) | Hits & damage | 0.12 s | Hit impact |
| 14 | [`07_hits_damage/hit_03_metal_clang.wav`](07_hits_damage/hit_03_metal_clang.wav) | Hits & damage | 0.35 s | Metal impact / shield |
| 15 | [`08_boss_fanfares/boss_04_victory_fanfare.wav`](08_boss_fanfares/boss_04_victory_fanfare.wav) | Boss & fanfares | 0.84 s | Victory / boss defeated |

## Usage

### Godot 4 (GDScript)

```gdscript
extends Node

@onready var sfx_coin: AudioStreamPlayer = $SfxCoin

func _ready() -> void:
    sfx_coin.stream = load("res://sfx/03_coins_pickups/coin_01_classic.wav")

func collect_coin() -> void:
    sfx_coin.play()
```

Copy the folders into your project (for example `res://sfx/`). For overlapping sounds, use an `AudioStreamPlayer` per sound or set **Max Polyphony** on the player.

### Unity (C#)

```csharp
using UnityEngine;

public class SfxPlayer : MonoBehaviour
{
    public AudioClip coin;
    public AudioClip laser;
    private AudioSource source;

    void Awake() { source = GetComponent<AudioSource>(); }

    public void PlayCoin()  { source.PlayOneShot(coin); }
    public void PlayLaser() { source.PlayOneShot(laser); }
}
```

Drag the WAV files into `Assets/Audio/`, add an `AudioSource` to a GameObject, and assign the clips in the Inspector. `PlayOneShot` lets sounds overlap.

### HTML5 / JavaScript (Web Audio API)

```html
<script>
const ctx = new (window.AudioContext || window.webkitAudioContext)();
const buffers = {};

async function loadSfx(name, url) {
  const res = await fetch(url);
  buffers[name] = await ctx.decodeAudioData(await res.arrayBuffer());
}

function playSfx(name, volume = 0.8) {
  if (!buffers[name]) return;
  const src = ctx.createBufferSource();
  const gain = ctx.createGain();
  gain.gain.value = volume;
  src.buffer = buffers[name];
  src.connect(gain).connect(ctx.destination);
  src.start();
}

// Call ctx.resume() inside a click or key handler first (browser autoplay rules).
loadSfx("coin", "03_coins_pickups/coin_01_classic.wav").then(() => playSfx("coin"));
</script>
```

For simple one-off playback, `new Audio("03_coins_pickups/coin_01_classic.wav").play()` also works.

## Full packs from Lackin

| Pack | Contents | Price | Link |
| --- | --- | --- | --- |
| **Retro Cyber SFX Mega-Pack** | All 80 WAV sound effects in 8 categories, commercial royalty-free license | €2.90 | [lackin-sfx-pack-2027.vercel.app](https://lackin-sfx-pack-2027.vercel.app/) |
| **Complete 4-Pack Indie Dev Mega-Bundle** | 6 HTML5 games + 80 WAV SFX + 15 BGM loops + 128 UI/HUD assets (save 35%) | €8.90 | [lackin-ui-hud-2027.vercel.app/#bundle](https://lackin-ui-hud-2027.vercel.app/#bundle) · [Buy on Stripe](https://buy.stripe.com/9B65kE0x741r9Bu3kb9oc0p) |

Also: [HTML5 Neon Arcade Starter](https://lackin-dev-kit-2027.vercel.app/) · [Cyber Synthwave BGM Pack](https://lackin-bgm-pack-2027.vercel.app/) · [Lackin Arcade](https://lackin-arcade.vercel.app/)

## License

Royalty-free for personal and commercial projects, including games you sell. No attribution required. Please do not resell or redistribute the files themselves as a sound pack. See [LICENSE.txt](LICENSE.txt).
