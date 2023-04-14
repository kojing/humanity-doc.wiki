# ScenarioController

ステージ中のシナリオとハブワールドのイベント再生の管理を行っている。

## ストーリーの進捗について

ステージのクリア状況に合わせて下記GameProgress.Statusの

ステータスの進捗が同期されている。

```csharp
public enum Status
{
   Prologue = -1,    //ハブワールド開放前
   Intro = 0,        //ハブワールドの開放
   
	 A_01_Clear = 1,   //ラボ1クリア
   A_02_Clear = 2,   //ラボ2クリア
   A_Boss_Clear = 3, //ボス1クリア
   
	 B_01_Clear = 4,   //ラボ3クリア
   B_02_Clear = 5,   //ラボ4クリア
   B_Boss_Clear = 6, //ボス2クリア
   
	 C_01_Clear = 7,   //ラボ5クリア
   C_02_Clear = 8,   //ラボ6クリア
   C_Boss_Clear = 9, //ボス3クリア
   
	 D_01_Clear = 10,  //ラボ7クリア
   D_Boss_Clear = 11 //ボス4クリア(エンディング)
}
```

各ラボの進捗については、[HubWorldData](HubWorldData%E3%81%BE%E3%82%8F%E3%82%8A%200480e92a69a24dd1b03ffc46122d0bad.md)のWorldDataで管理。

[ScenarioUtil](ScenarioUtil%2067ca9fad83914cc2b70c1bfe96493909.md)から進捗について取得できるよう、関数がまとまっている。

## HubWorldについて

各ラボの最終ステージクリア時にステータスに合わせて

イベントが設定されているHubWorldのへステージデータを読み込む

HubWorldのイベントが設定しているステージは**HUB_WORLD_V05**タグにまとまっている

![スクリーンショット 2021-11-08 181026.png](ScenarioController%20b8d0c442324343a39ad335d91656dd00/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_2021-11-08_181026.png)

主な関数

```csharp
//ステージの進捗から最終ステータスを取得
static public void CheckLatestStatus()

//読み込むハブワールドのステージIDを取得
static public int GetHubWorldStageId() 

//イベント再生済みのとき、イベントないハブワールドのステージIDを取得
static public int GetDefaultHubWorldId() 

//ハブワールドを再生済みにする
static public void AddStatus(GameProgress.Status status)
```