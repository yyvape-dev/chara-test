# chara-test
自作3Dキャラを、スマホのブラウザで動かして速さを測るためのテスト置き場です。Godot 4.7.2 の書き出しだけを置いています。

- root: version 52, blows about 1.7 times quicker with wind-up and hold, taps kept in advance, a held blow in three strengths, painted effects from our own earlier game
- `v51/`: neck, head and shoulders carried as the motion says, level shoulders, a flat collar, light and shade put right on sleeves, belt and skirt
- `v50/`: stand, guard, walk, hook and two kicks from Mixamo, cheaper shade on the skin
- `v49/`: the new body, clothes and light models in the game
- `v48/`: the version before the new body and clothes
- `trial/`: trial, Lily's head on the body of "Vita" (VRoid Project sample model, CC0 1.0) with its own outfit
- Kicks start from motion-capture data obtained from mocap.cs.cmu.edu (created with funding from NSF EIA-0196217)

Jab and kicks: animations from Mixamo (Adobe), retargeted and edited; only the built game contains them.

Body form: shaped after "Vita" (VRoid Project sample model, CC0 1.0), laid onto our own mesh.

## Version 49 to 52

3Dモデル: anime-body（モデルデータ利用条件 1.0）
https://github.com/aigamedev916/anime-body

Terms: https://github.com/aigamedev916/anime-body/blob/main/LICENSE-MODEL.ja.md
The body is built into the game (changed in shape, packed and encrypted). It is not offered as model data: please do not extract it. Clothes, hair and face are our own work.

Motion since version 50: stand, guard, walk, jab, hook and kicks are edited from Mixamo (Adobe) and packed into the game; the original files are not in this repository.
