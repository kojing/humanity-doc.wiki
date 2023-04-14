# 導入

USER STAGESは下記のような構成になっております。

Viewのオブジェクト内に各ページとヘッダー・フッター、

暗転用のプレファブが内包されています。

また、VRモードの切り替え時に最下部の`Canvas_Xr`に各オブジェクトが

移動する仕組みで、スケールを一括管理して表示するようにしております。

![Untitled](%E5%B0%8E%E5%85%A5%2035ee16a6c0ab4ceca5e922d11a84afdc/Untitled.png)

# データについて

USER STAGESのステージデータ、ユーザーデータ、サムネイルなど

すべて下記の３クラスが主軸で管理する思想になっています。

1. `APIRequest`でデータの取得
2. `DataObjectParser`でデシリアライズ化
3. `CommunityDataOperaion`でデータを管理
4. カードやユーザーの表示

# 主な遷移フロー

[`LabCommunityController](%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%20da46dc4fde3f468c81ce58f47ad950c0/LabCommunityController%20f1a10d004dd64fecb34047ce5e51e820.md).Load()`内の遷移フローにフォーカスして説明します。

この関数が呼ばれるとScene読み込みが始まり、

[`LabCommunityController](%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%20da46dc4fde3f468c81ce58f47ad950c0/LabCommunityController%20f1a10d004dd64fecb34047ce5e51e820.md).Awake`が呼ばれるタイミングで必要な処理が実行されます。

このとき、`LabCommunityController.isInitialized`のフラグが立つまで、

[`LabCommunityController](%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%20da46dc4fde3f468c81ce58f47ad950c0/LabCommunityController%20f1a10d004dd64fecb34047ce5e51e820.md).Load()`は待機状態になります。

Load時の実処理は`LabCommunityController.InitializeAsync()`になります。

ここでは、データや表示の初期化、TRCチェックやAPIで必要なデータの読み込みが行われ

問題がなければ任意のページへ遷移しています。

問題があれば[`CommunityException`](%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%20da46dc4fde3f468c81ce58f47ad950c0/CommunityException%20284228a6887f4f8cb789b02afc3b9d82.md)で宣言されているエラーをthrowして、

タイトルへ戻るようにしています。また、このとき`LabCommunityController.isInitialized`

は立つようにして、SceneTransitionの処理が終わるようにしています。

```csharp
//22.12.28時点

async UniTask InitializeAsync()
        {
            CancellationTokenSource cts = new CancellationTokenSource();

            try {
                def.Initialize();
                dissolve.Initialize();
                CommunityOperations.Initialize();
                await CommunityResource.Initialize();

                BWFManager.Instance.Load();
                await UniTask.WaitUntil(() => BWFManager.Instance.isReady, cancellationToken: cts.Token);

                if (!OfflineMode) {
                    background.Hide();

#if UNITY_PS4
                    //TRC R4209A PS4はNPチェックを行う必要がある
                    AgeRestrictonAvailablity available = await NPMainManager.CheckAvailablity(cts.Token);

                    switch (available) {
                        case AgeRestrictonAvailablity.CheckFailure:
                            throw CommunityException.NetworkConnectionNotConfirmed;

                        case AgeRestrictonAvailablity.Unavailable:
                            throw CommunityException.AgeRestriction;

                        case AgeRestrictonAvailablity.NetworkServiceNotAvailable:
                            throw CommunityException.NetworkServiceError;

                        case AgeRestrictonAvailablity.LatestPatchPackageExist:
                            throw CommunityException.LatestPatchPackageExist;
                    }
#endif

#if UNITY_PS4 || UNITY_PS5
                    //TRC R4061F/R5061Fの確認
                    CommunityDataOperation.CommsRestriction = await NPMainManager.GetCommunicationRestriction(cts.Token) || LabCommunityDef.ForceCommunicationRestriction;
#else
                    CommunityDataOperation.CommsRestriction = LabCommunityDef.ForceCommunicationRestriction;
#endif

                    if (CommunityDataOperation.CommsRestriction) {
                        throw CommunityException.CommunicationRestriction;
                    }

                    bool firstAccess = UserData.current.community.firstAccess;
                    if (firstAccess) {
                        await ShowFirstPopup(cts);
                    }
                    else {
                        await LabCommunityUtil.ServerLogin(cts.Token);
                        await LabCommunityUtil.CheckVersion(cts.Token);
                    }

                    if (cts.IsCancellationRequested) {
                        SceneTransition.LoadGameTitle().Forget();
                        return;
                    }

                    //ブロックユーザーの取得
#if UNITY_PS4 || UNITY_PS5
                    CommunityDataOperation.SetBlockedUsers(await NPMainManager.GetBlockingUsers(cts.Token));               
#endif
                    if (firstAccess) LoadingPanel.Show(LoadingPanel.Type.Center);
                    CommunityDataOperation.Initialize();

                    await CommunityDataOperation.LoadAsync(cts.Token);

                    if (CommunityDataOperation.PlayRestriction) {
                        firstPage = LabCommunityPage.MyStages;
                    }

                    if (firstAccess) LoadingPanel.Hide();
                }
                else {
                    CommunityDataOperation.Initialize();
                    CommunityDataOperation.LoadTrialData();
                    await CommunityDataOperation.CategoryDatas[0].LoadAsync(cts.Token);
                }

                //デバッグ用のブロックリストを生成
                if (LabCommunityDef.ForceBlockingUser) {
                    List<string> list = CommunityDataOperation.BlockedUsers;
                    if (list == null) list = new List<string>();

                    foreach (var cate in CommunityDataOperation.CategoryDatas) {
                        for (int i = 0; i < cate.FilterDatas.Count; i++) {
                            if (UnityEngine.Random.value < 0.75f) {
                                if (cate.FilterDatas[i].User.Platform.AccountId.Length > 0
                                && !list.Contains(cate.FilterDatas[i].User.Platform.AccountId)) {
                                    list.Add(cate.FilterDatas[i].User.Platform.AccountId);
                                }
                            }
                        }
                    }

                    CommunityDataOperation.SetBlockedUsers(list);
                }

                activeBehaviour.ForEach((module) => { module.Initialize(); });
                activeBehaviour.ForEach((module) => { module.OnChangeDevice(Control.CurrentControllerType, Control.UsePointer); });
                if (header != null) header.Show();
                await SetPage(firstPage, false);
                FirstAccess = false;
                isInitialized = true;

                //TRC R4061F/R5061Fのダイアログ
             
                //最初のアクセスはページ遷移後にチュートリアルの表示
                if (ShowTutorial) {
                    PopupCommunityTutorial popup = PopupManager.GetPopup<PopupCommunityTutorial>();
                    await popup.ConfirmAsync(cts.Token);
                }
              
                //最初のアクセスはページ遷移後にリワード獲得の確認
                await currentPage.CheckNotification(cts.Token);

            }
            catch (CommunityException e) {
                isInitialized = true;
                background.ShowDefault();

                if (e.ErrorCode == CommunityErrorCode.CommunityRestriction) {
                    await PSN.NPCommonDialog.ShowCommsRestrictDialog(cts.Token);
                }
                else {
                    PopupErrorMessage popup = PopupManager.GetPopup<PopupErrorMessage>();
                    popup.errorCode = e.ErrorCode;
                    await popup.ConfirmAsync(cts.Token);
                }

                SceneTransition.LoadGameTitle().Forget();
            }

#if HUMANITY_DEVELOP
            catch (Exception e) {

                LabCommunityUtil.ShowErrorPopupUseException(e);
            }
#else
            catch (Exception e) {
                PopupErrorMessage popup = PopupManager.GetPopup<PopupErrorMessage>();
                popup.errorCode = CommunityErrorCode.APIError;
                await popup.ConfirmAsync(cts.Token);
                SceneTransition.LoadGameTitle().Forget();
            }
#endif
        }
```