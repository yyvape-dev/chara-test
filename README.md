# chara-test
自作3Dキャラを、スマホのブラウザで動かして速さを測るためのテスト置き場です。Godot 4.7.2 の書き出しだけを置いています。

- root: version 51, neck, head and shoulders carried as the motion says, level shoulders, a flat collar, light and shade put right on sleeves, belt and skirt
- `v50/`: stand, guard, walk, hook and two kicks from Mixamo, cheaper shade on the skin
- `v49/`: the new body, clothes and light models in the game
- `v48/`: the version before the new body and clothes
- `trial/`: trial, Lily's head on the body of "Vita" (VRoid Project sample model, CC0 1.0) with its own outfit
- `v47/`: the version before the designed body form (bone lengths and part thickness only)
- `v46/`: the version before the body went back to the clean anatomy (no slice fitting) and the hair to version 42
- `v45/`: the version before the hair was cut from the drawn head sheet and the collarbone followed the arm
- `v44/`: the version before the hair was drawn anew from the head sheet
- `v43/`: the version before the figure was refitted to the second body drawing
- `v42/`: the version before the hair was redrawn as Bezier curves
- `v41/`: the version before the figure was taken from the five-view drawing
- `v40/`: the version before the trunk was reshaped and the check wear was cut smaller
- Kicks start from motion-capture data obtained from mocap.cs.cmu.edu (created with funding from NSF EIA-0196217)

Jab and kicks: animations from Mixamo (Adobe), retargeted and edited; only the built game contains them.

Body form: shaped after "Vita" (VRoid Project sample model, CC0 1.0), laid onto our own mesh.

## Version 49 to 51

3Dモデル: anime-body（モデルデータ利用条件 1.0）
https://github.com/aigamedev916/anime-body

Terms: https://github.com/aigamedev916/anime-body/blob/main/LICENSE-MODEL.ja.md
The body is built into the game (changed in shape, packed and encrypted). It is not offered as model data: please do not extract it. Clothes, hair and face are our own work.

Motion since version 50: stand, guard, walk, jab, hook and kicks are edited from Mixamo (Adobe) and packed into the game; the original files are not in this repository.
