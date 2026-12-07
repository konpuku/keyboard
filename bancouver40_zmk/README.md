# bancouver40 (Vial / QMK) → CLine38 (ZMK) 変換

`bancouver40` の Vial ファームウェア (`keymaps/vial/keymap.c`) と、実際に使っている Vial 設定 ([`bancouver40.vil`](bancouver40.vil))
を [takamaru-fpv/zmk_config_CLine38](https://github.com/takamaru-fpv/zmk_config_CLine38) 用の ZMK 設定に変換したものです。

> bancouver40 本体は ATmega32U4 (Pro Micro) なので ZMK は動きません。
> 変換先は CLine38 (XIAO nRF52840 / 分割 / トラックボール付き) です。

## 使い方

`zmk_config_CLine38` リポジトリに以下の 2 ファイルを上書きコピーして push すれば、GitHub Actions で
`CLine38_L` / `CLine38_R` / `settings_reset` がビルドされます。

| このフォルダ | コピー先 (zmk_config_CLine38) |
|---|---|
| `config/CLine38.keymap` | `config/CLine38.keymap` |
| `boards/shields/CLine38/CLine38_R.overlay` | `boards/shields/CLine38/CLine38_R.overlay` |

その他のファイル (west.yml、build.yaml、shield 定義、.conf) は変更不要です。
キーマップが大きく変わるので、書き込み前に一度 `settings_reset` を両側に焼くか、
DYA Studio / ZMK Studio で保存済みキーマップを "Restore Stock Settings" してください。

OS のキーボード配列は **JIS** のまま使う前提です。キーはすべて HID コード単位で変換しているので、
Vial のときと同じ文字が出ます (例: `LBKT` = `@`、`RBKT` = `[`、`NUHS` = `]`、`INT_YEN` = `¥`、`INT_RO` = `\`)。

## Vial 機能の対応表

| Vial / QMK | ZMK での実装 | DYA Studio での扱い |
|---|---|---|
| レイヤー 0〜4 | レイヤー 0〜4 (同じ番号) | キー割り当て・レイヤー編集可 |
| マクロ M0〜M15 | `zmk,behavior-macro` (`&m0` など) | **中身の編集は不可**。名前付きのキーとして割り当ては可 |
| コンボ 8 個 | `zmk,combos` | **編集不可** (キーマップを書き換えてビルド) |
| Key Override (有効な 5 個) | `zmk,behavior-mod-morph` (`&ko_*`) | **編集不可**。名前付きのキーとして割り当ては可 |
| タップダンス TD2/3/4/7 | `zmk,behavior-tap-dance` (`&td2` など) | 編集不可。割り当ては可 (Vial 同様、初期配置なし) |
| `USER00` IME Enter | `&ime_enter 0 0` | 割り当て可 (Vial 同様、初期配置なし) |
| `USER01` IME Space | `&ime_space 0 0` | 割り当て可 |
| QMK 設定 | `&mt` / `&lt` / コンボの設定値 | — |
| Vial アンロック | `&studio_unlock` (Layer 3) | — |
| Bootmagic Lite | オミット (`&bootloader` キー、または XIAO のリセットボタンをダブルクリック) | — |

### QMK 設定 (.vil の settings)

| Vial の設定 | 値 | ZMK |
|---|---|---|
| Tapping Term | 200 | `tapping-term-ms = 200` (`&mt` / `&lt`) |
| Permissive Hold | ON | `flavor = "balanced"` (ZMK での Permissive Hold 相当) |
| Quick Tap Term | 200 | `quick-tap-ms = 200` |
| Flow Tap | 80 | `require-prior-idle-ms = 80` (**ホームポジションの mod-tap のみ**。親指のレイヤーキーに付けると、文字の直後にレイヤーが効かなくなるため) |
| Combo Term | 50 | コンボの `timeout-ms = 50` |
| Hold On Other Key Press / Retro Tapping / Chordal Hold / Auto Shift | OFF | 未設定 (ZMK の既定も OFF) |

### マクロ

| # | 内容 | 配置 |
|---|---|---|
| M0 | `()` → 半角/全角 ×2 → ← | Base 右下 (CLine38 では削除) / コンボ I+O |
| M1 | `[]` → Enter → ← (途中の `KC_TRNS` は無視) | コンボ Y+X |
| M2 | `{}` → Enter → ← | コンボ Z+/ |
| M3 | `->` | なし |
| M4 / M5 | Shift+← ×7 / Shift+→ ×7 | なし |
| M6 / M7 | ← ×7 / → ×7 | Layer 1 |
| M8 | text `@` | なし ※ |
| M12 | 左クリックを押しっぱなし | なし |
| M13 / M14 / M15 | Alt+A→U / Ctrl+Enter→Alt+F4 / Alt+A→C | Layer 1 |

※ Vial の text マクロは US 配列で送るため、`@` は Shift+2 になり、JIS の OS では `"` が出ます。
ZMK 版も同じ動作にしています。`@` を出したい場合は `&kp LBKT` に変えてください。

### コンボ

| # | キー | 出力 |
|---|---|---|
| 0 | I + O | M0 `()` |
| 1 | Y + X | M1 `[]` |
| 2 | Z + / | M2 `{}` |
| 3 | Q + X | Esc |
| 4 | T + I | Tab (Key Override #5 も効く) |
| 5 | P + Y | Delete |
| 6 | Enter(LT1) + IME Space (32 + 36) | LANG1 (かな) |
| 6 (追加) | Tab(LT2) + IME Space (33 + 36) | LANG1 (かな)。**このコンボだけ判定 30ms** |
| 7 | Tab(LT2) + Tab(LT3) (33 + 35) | LANG2 (英数) |
| 7 (追加) | Mouse(34) + Tab(LT3) (34 + 35) | LANG2 (英数) |

QMK のコンボは「キーコード」で判定するので、実際には Base レイヤーでしか発動しません。ZMK 版も `layers = <BASE>` にしています。

### Key Override → mod-morph

| # | 入力 | 出力 (JIS) | 備考 |
|---|---|---|---|
| 0 | Shift + `,` | `!` | |
| 1 | Shift + `.` | `?` | Base と Layer 3 の `.` |
| 2 | Shift + `@` | `~` | |
| 3 | Shift + `/` | `#` | Base / Layer 1 / Layer 3 の `/` |
| 5 | Shift + Tab | `*` | `LT2(Tab)` `LT3(Tab)` のタップとコンボ #4 |
| 4 | Alt + I → Tab | — | .vil で**無効**なので未変換 |
| 7 | Ctrl + V → Ctrl+Shift+V | — | .vil で**無効**なので未変換 |

QMK の Key Override はキーコードを見て全キーに効きますが、mod-morph はキーごとに設定します。
上の「備考」の位置に配置済みです。Layer 2 の `RSFT(KC_COMMA)` などの明示的な Shift 付きキーは、QMK でも対象外なのでそのままです。

## キーマップ

上 3 段は Vial のまま、最下段だけ CLine38 (左 5 + 右 3) に合わせています。

```
Vial 最下段:  PgUp PgDn LT1(BS) LT1(Ent) LT2(Tab) | LT3(Tab) IME_S LT2(F2) PgUp M0
CLine38:      PgUp LT3(BS) LT1(Ent) LT2(Tab) MO(Mouse) | LT3(Tab) IME_S          LT2(F2)
              (30    31      32       33       34)        (35      36)            (37)
```

- 左親指は CLine38 用に並べ替えています (`LT3(BS)` / `LT1(Ent)` / `LT2(Tab)` / Mouse レイヤーの長押しキー)
- 34 の「LT5(空き)」は、タップ時の出力がないので `&mo MOUSE` (押している間だけ Mouse レイヤー) にしています。タップ判定の待ちがないぶん、`&lt` より反応が速くなります
- `PgDn` はどのレイヤーにもなくなりました

- 右下の `PgUp` (左にもある) と `M0` (コンボ I+O でも出せる) を削除しました
- 他のレイヤーも同じ位置関係で、右下 2 キーを削除しています。Layer 3 の `RSFT(KC_MINUS)` (`=`) と `RSFT(KC_SCOLON)` (`+`) が対象ですが、同じ文字が Layer 3 の右側内側の列にもあります

### レイヤー構成

| # | 名前 | 内容 |
|---|---|---|
| 0 | Base | Vial layer 0 |
| 1 | Layer 1 | Vial layer 1 (カーソル / 数字 / マクロ) |
| 2 | Layer 2 | Vial layer 2 (記号) |
| 3 | Layer 3 | Vial layer 3 (F キー / マウス) + CLine38 用のシステムキー |
| 4 | Layer 4 | Vial layer 4 (空き。Studio で自由に編集可) |
| 5 | Mouse | トラックボールを動かすと自動で ON。左親指 34 の長押しでも ON (H/E/I = 左/中/右クリック、V/@ = 戻る/進む、`/` 長押しでスクロール) |
| 6 | Scroll | この間トラックボールがスクロールになる |

Layer 3 の空き (`KC_NO`) の位置に、CLine38 で必要なキーを追加しています。

```
BT0      BT1     BT2   BT3   BT4      | Unlock  F7   F8   F9   BOOT(右)
-        ←       ↑     →     |        | +       F4   F5   F6   *
BOOT(左) BT消去  ↓     -     _        | -       F1   F2   F3   /
         -       -     -     LClick RClick | =    F10            .
```

(マウス移動キー `KC_MS_*` は `&mmv`、`KC_BTN1/2` は `&mkp` に変換)

DYA Studio / ZMK Studio のアンロックは、右手だけで操作できるように右側に置いています
(右親指の `LT3(Tab)` を長押ししながら、右手上段の一番内側のキー = Base の `B`)。

### CLine38_R.overlay の変更点

- スクロールのレイヤーを `3` → `6` (Scroll) に変更
- オートマウスレイヤー (temp-layer) を既定で有効化し、Mouse レイヤー (5) を指定
  - DYA Studio から無効化・変更できます

## 検証

- `zmk_config_CLine38` の west.yml (cormoran/zmk `v0.3-branch+dya`) でローカルに `CLine38_R` / `CLine38_L` ともビルド成功を確認
- ZMK のテスト機構 (native_posix) でキー入力をシミュレーションし、出力を確認

| 操作 | 出力 |
|---|---|
| Shift(S 長押し) + `,` | Shift + `1` → `!` |
| `,` | `,` |
| Shift + `LT3(Tab)` タップ | Shift + `:` → `*` |
| `LT2(Tab)` タップ | Tab |
| N(Ctrl) を 300ms 押して C | Ctrl + C |
| R の直後 (10ms) に N を 300ms 押す | `n` (Flow Tap) |
| Q + X 同時押し | Esc |
| I + O 同時押し | Shift+8, Shift+9, 半角/全角 ×2, ← |
| `LT1(Ent)` 長押し + Q 位置 | Alt+A, C (M15) |
| `LT1(Ent)` + IME Space 同時押し (40ms 差) | LANG1 |
| `LT2(Tab)` + IME Space 同時押し (20ms 差) | LANG1 |
| `LT2(Tab)` → 40ms 後に IME Space | Tab, Space (30ms を超えたのでコンボにならない) |
| `LT2(Tab)` + `LT3(Tab)` / Mouse + `LT3(Tab)` 同時押し | LANG2 |
| `LT3(BS)` タップ / `LT3(BS)` 長押し + 33 | Backspace / 左クリック (Layer 3) |
| Mouse(34) 長押し + H | 左クリック |
| IME Space 単押し | Space |
| IME Space を押したまま R | LANG1 → R → (離す) LANG2 |
| TD2 タップ | `o` |
| TD2 タップ → 長押し | Shift + `[` → `{` |

## QMK 版との細かな違い

- コンボ・マクロ・Key Override は DYA Studio では編集できません。変更するときは `config/CLine38.keymap` を書き換えてビルドし直してください (DYA Studio でコンボ・マクロを編集できるモジュールは ZMK main 系専用で、今の v0.3 系では使えません)
- IME Enter: QMK は押した瞬間に `LANG1` を送りますが、ZMK はタップ/ホールドが確定した時点で送ります (入力順は同じ)
- IME Space: ZMK では 10 秒 (`IME_SPACE_TERM`) 押し続けると、他のキーを押さなくても Space が出ません
- Flow Tap は ZMK の `require-prior-idle-ms` で代替しています。QMK は「直前のキーが文字キーのときだけ」効きますが、ZMK は直前のキーの種類を問いません
