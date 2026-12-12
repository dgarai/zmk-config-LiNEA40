# zmk-config-LiNEA40

## DYA Studio（レベル2）

[DYA Studio](https://studio.dya.cormoran.works) で、ブラウザからキーマップ・マクロ・コンボ・トラックボール・BLE 接続などを変更できる。構成は [moNa2-v2](https://github.com/dgarai/zmk-config-moNa2-v2) と同じ。

- ZMK 本体は Custom Studio Protocol 対応の [cormoran/zmk `main+dya`](https://github.com/cormoran/zmk/tree/main+dya)（Zephyr 4.1）。実験的な fork なので、壊れたら以前のコミットに戻す
- 右手側（セントラル）を USB でつなぎ、Chrome / Edge で開いて「USB」を選ぶ（Bluetooth 接続も可）
- 接続前に Studio Unlock キーを押す（USB / Bluetooth とも）。Unlock キーは BT レイヤー（Q 長押し）の S と B
  - Bluetooth は、Unlock を押すと接続中でもアドバタイズが再開され、ブラウザの一覧に出るようになる
- トラックボールの感度・スクロール量・オートマウスは Trackball タブで変更できる。初期値は旧構成と同じ向き・量（`config/boards/shields/LiNEA40/LiNEA40_right.overlay`）
- Studio で変えた内容はキーボード本体に保存され、`config/LiNEA40.keymap` には戻らない。恒久的に残したい変更は keymap にも反映する
- 旧構成から書き換えた直後は、左右とも `settings_reset` を書き込んでから新しいファームを書き込む
