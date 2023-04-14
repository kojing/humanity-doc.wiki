# NPMainManager

実機のAPIをまとめているクラス。

アクティビティの他にAuthまわりも管理している。

主な関数

```csharp
//ゲームが起動していないときに
//アクティビティからゲームを起動した場合に実行される関数
void OnGameIntentNotice(GameIntentSystem.GameIntent gameIntent)

//アクティビティを起動（対象のラボの直近を開始する時に使用）
static public void LaunchActivity(string activityId) 

//アクティビティ（サブも含め）のスタート
public static void StartActivity(string activityId) 

//アクティビティ（サブも含め）の終了
public static void EndActivity(string activityId, OutCome outcome)

//全アクティビティの終了（下記のResumeとの組み合わせで使用）
public static void TerminateActivity()

//ストーリーの進捗からアクティビティの起動内容を再開
public static void ResumeActivity(string activityId, List<string> completedActivities, List<string> inProgressActivities)

//アクティビティの表示非表示の切り替え（今は上記のResumeのみで大丈夫そう？挙動不明瞭です）
public static void ActivityAvailabilityChange(List<string> availableActivities, List<string> unavailableActivities, string mode = "full") 

```