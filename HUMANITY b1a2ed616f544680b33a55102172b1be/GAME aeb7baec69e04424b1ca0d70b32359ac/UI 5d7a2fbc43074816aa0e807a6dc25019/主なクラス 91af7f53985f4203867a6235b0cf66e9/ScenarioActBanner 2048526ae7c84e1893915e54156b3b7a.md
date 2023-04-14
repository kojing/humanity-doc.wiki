# ScenarioActBanner

ステージ開始時の表示UI。タイトルを表示している。

ScenarioController.hasActフラグがある時のみ動作する。

### **EndStart()**

GameStateEvent.Game_Stage_Play_Start発行時に開始される非表示アニメーション。

アニメーション終了時にGameStateEvent.Scenario_Act_Endを発行しシナリオ等へつなぐ。