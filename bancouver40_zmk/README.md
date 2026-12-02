# bancouver40 (Vial / QMK) → CLine38 (ZMK) 変換

`bancouver40/keymaps/vial` のファームウェア機能とキーマップを、
[takamaru-fpv/zmk_config_CLine38](https://github.com/takamaru-fpv/zmk_config_CLine38) 用の ZMK 設定に変換したものです。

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
レイヤー番号を変えたので、書き込み前に一度 `settings_reset` を両側に焼くか、
DYA Studio / ZMK Studio で保存済みキーマップを "Restore Stock Settings" してください。

## 機能の対応表 (ファームウェア)

| QMK / Vial | ZMK での実装 | 備考 |
|---|---|---|
| `IME_ENTER` (カスタムキーコード) | `&ime_enter 0 0` (hold-tap + マクロ) | タップ(200ms未満): `LANG1`→`Enter` / ホールド: 押下中 `LANG1`、離すと `LANG2`。QMK と同じく時間だけで判定 (`tap-preferred`) |
| `IME_SPACE` (SandS 風カスタムキーコード) | `&ime_space 0 0` (hold-tap + マクロ) | 単独で離す: `Space` / 押下中に他のキー: 先に `LANG1`、離すと `LANG2` (`hold-preferred`)。QMK 版同様、初期キーマップには未配置 |
| Vial のカスタムキーコード割り当て | ZMK Studio / DYA Studio | 上記 2 つは `display-name` 付きなので Studio のビヘイビア一覧から割り当て可能 |
| `TAPPING_TERM 200` | `#define IME_TAPPING_TERM 200` | keymap 先頭で変更可 |
| `MO(1)` / `MO(2)` | `&mo LOWER` / `&mo RAISE` | |
| `MO(3)` (Lower/Raise 上に配置) | conditional layer (LOWER+RAISE → ADJUST) | 押し方は同じ (両方押しで Adjust) |
| `QK_BOOT` | `&bootloader` | 分割なので左右それぞれに配置 (Adjust の Q 位置=左、P 位置=右) |
| `QK_MAGIC_SWAP_LCTL_LGUI` / `UNSWAP` | `&swap_on SWAP` / `&swap_off SWAP` | ZMK にキーコード入替機能がないため、Ctrl と GUI を入れ替えた SWAP レイヤーの ON/OFF で代替。**電源を切ると OFF に戻る** (QMK は EEPROM に保存) |
| `VIAL_UNLOCK_COMBO` (Q+W) | `&studio_unlock` | Adjust の W 位置 |
| Bootmagic Lite | オミット | XIAO のリセットボタンをダブルクリックでブートローダーに入れます |
| `DYNAMIC_KEYMAP_LAYER_COUNT 5` | Spare レイヤーを 1 枚用意 | Studio で自由に編集可 |
| `LAYER_STATE_8BIT`, `NO_ACTION_ONESHOT`, `NO_MUSIC_MODE`, `LTO_ENABLE` など | 不要 | ZMK に相当する設定がない / 必要ない |

## キーマップ

bancouver40 (4x10 = 40 キー) を CLine38 (38 キー) に載せています。上 3 段はそのまま、最下段のみ調整しています。

```
bancouver40 最下段:  LCTL LGUI LALT LSFT MO(1) | SPC BSPC MO(2) RALT IME_ENTER
CLine38 最下段:        LCTL LGUI LALT LSFT LOWER | SPC BSPC                RAISE
                       (30   31   32   33   34)  (35  36)                (37)
```

- `IME_ENTER` … 置き場所がないため、**右親指 2 キー (SPC + BSPC) の同時押しコンボ**にしました
- `RALT` … オミット (必要なら Spare レイヤーやコンボに追加してください)
- TAB / Shift+TAB コンボ (D+F / S+D) は元の CLine38 の設定を残しています (bancouver40 には TAB キーが無いため)

### レイヤー構成

| # | 名前 | 内容 |
|---|---|---|
| 0 | Base | bancouver40 layer 0 |
| 1 | Swap | Ctrl ⇔ GUI 入替 (Adjust から ON/OFF) |
| 2 | Lower | bancouver40 layer 1 (数字) |
| 3 | Raise | bancouver40 layer 2 (記号) |
| 4 | Adjust | bancouver40 layer 3 + CLine38 用の BT 操作 |
| 5 | Mouse | トラックボールを動かすと自動で ON (J/K/L = 左/中/右クリック、M/, = 戻る/進む、`/` 長押しでスクロール) |
| 6 | Scroll | この間トラックボールがスクロールになる |
| 7 | Spare | 空き |

Adjust (Lower + Raise):

```
BOOT(L) Unlock  -      BT全消去 BT消去 |  -     -     -     -     BOOT(R)
F1      F2      F3     F4      F5     |  F6    F7    F8    F9    F10
-       Swap ON -      Swap OFF -     |  BT0   BT1   BT2   BT3   BT4
```

### CLine38_R.overlay の変更点

- スクロールのレイヤーを `3` → `6` (Scroll) に変更
- オートマウスレイヤー (temp-layer) を既定で有効化し、Mouse レイヤー (5) を指定
  - DYA Studio から無効化・変更できます
  - bancouver40 にはマウス操作キーが無いため、トラックボールのクリックを使えるようにする目的です

## 検証

- `zmk_config_CLine38` の west.yml (cormoran/zmk `v0.3-branch+dya`) でローカルに `CLine38_R` / `CLine38_L` ともビルド成功を確認
- ZMK のテスト機構 (native_posix) で IME キーの出力順を確認

| 操作 | 出力 |
|---|---|
| IME Enter をタップ | `LANG1` → `Enter` |
| IME Enter を 300ms 押したまま A | `LANG1` → `A` → (離す) `LANG2` |
| IME Space を 1 秒押して離す | `Space` |
| IME Space を押したまま A, B | `LANG1` → `A` → `B` → (離す) `LANG2` |

## QMK 版との細かな違い

- IME Enter: QMK は押した瞬間に `LANG1` を送りますが、ZMK はタップ/ホールドが確定した時点 (離した時か 200ms 経過時) に送ります。押下中に打った他のキーは確定まで待たされ、その後 `LANG1` の後に送られるので、入力順は同じです
- IME Space: QMK は押していた時間に関係なく「他のキーを押したか」だけで判定します。ZMK では 10 秒 (`IME_SPACE_TERM`) 押し続けると、他のキーを押さなくてもホールド扱い (`LANG1`→`LANG2`、Space なし) になります
