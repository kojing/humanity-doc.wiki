# 移動操作

### 主要クラス

- MoveOperations //共通の移動操作に関する実装
- PadMoveController //Gamepad中の入力処理
- MouseMoveController //マウス中の入力処理

# Gamepad利用時

### 処理の概要

1. PadMoveControllerでGamepadからの入力を処理を受付け
2. 移動が必要な入力が行われたら、MoveOperations.MoveTemp()を実行
3. コマンドによって、各SelectAreaに実装されたMovePos()が呼ばれる
4. 移動モードが終了時にモード中に発行されたコマンドをまとめたコマンドを発行してコマンドリストに積む。

### SelectArea.MovePos()

BoxSelectAreaの場合、

1. 移動量を引数にとる
2. 移動量をベースにDataHandlerのデータを変更する
3. DataHandelerのデータを元に見た目を更新する
4. SelectAreaのTransformを更新する
5. オーバーレイ表示を更新する
6. 移動後のイベントを発火する

WallSelectArea, ClimbeSelectArea, MachineSelectAreaでそれぞれ処理が異なります。