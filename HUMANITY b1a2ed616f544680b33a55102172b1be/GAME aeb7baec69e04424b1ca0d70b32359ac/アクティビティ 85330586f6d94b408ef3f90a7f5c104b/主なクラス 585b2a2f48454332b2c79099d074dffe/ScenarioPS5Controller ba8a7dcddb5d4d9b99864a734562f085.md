# ScenarioPS5Controller

ゲームの進捗に合わせてNPMainManagerの関数を実行するクラス

ゲーム起動時や、ステージ開始/終了時にアクティビティの操作を行う

ステージプレイ中のアクティビティの操作はStagePlayStateMachine_InStoryを参照

主な関数

```csharp
//アクティビティの初期化、確認
//起動するアクティビティの状態をゲーム起動時に更新
public static async Task Initialize() 

//ステージIDから対象のアクティビティの開始
public static void StartActivity(int stageId)

//ステージIDから対象のアクティビティの状態を記録
public static void EndActivity(int stageId, OutCome outcome) 

//アクティビティIDをステージIDから取得
public static string GetActivityID(int stageId)

//起動するアクティビティの更新
public static void MpdifyActivities() 
```