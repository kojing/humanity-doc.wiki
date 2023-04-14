# UIClearAfterMenu

クリア後のUI管理クラス。

ストーリー、コミュニティー、クリエイター用のUI出し分けも担う。

- **UIClearAfterPanel_FromGame** : gamePanel
- **UIClearAfterPanel_FromCommunity**  : communityPanel
- **UIClearAfterPanel_FromCreator** : creatorPanel
- **UIClearAfterPanel_FromDebug** : debugPanel

### ShowPanel()

クリア後の遷移をまとめたコルーチン関数

```csharp
public IEnumerator ShowPanel() {
				
				//UI非表示
        text.text = ScenarioUtil.GetStageSubTitle();
        showing = true;
        commonPanel.Hide();
        communityPanel.Hide();
        creatorPanel.Hide();
        debugPanel.Hide();
        SetGoldmanIcon();

        UILocker.Lock(true);
        GameUISoundManager.Mute = true;
        GoldmanCapture.CaptureStart();
        yield return WaitForSeconds(delay);
        GameUISoundManager.Mute = false;
        
        panel.Show(0);
        commonPanel.Show(0.5f);
        UILocker.Lock(false);

        //ゴールドマン獲得状況アニメーション
        float waitTime = 0f;
        for (int i = 0; i < goldmanIcons.Length; i++) {
            waitTime = 0.5f + sprit * i + 0.25f;
            goldmanIcons[i].Show(0.25f, 0.5f + sprit * i);
        }

        //コミュニティ結果確認画面
        if (SceneState.InCommunity) {
            yield return WaitForSeconds(waitTime);
            communityPanel.Show();
            yield return communityPanel.Confirm();
        }

        //クリエイト中
        else if (SceneState.InCreating) {

        }

        //ゲーム結果画面
        else {
            if (!ScenarioUtil.IsDevelopStage) {
                RewardCounter.Show();
                yield return WaitForSeconds(waitTime);
                yield return gamePanel.Confirm();
            }
        }

        //次の画面（ステージマップの表示など）
        ShowNextPanel();
        showing = false;
    }
```