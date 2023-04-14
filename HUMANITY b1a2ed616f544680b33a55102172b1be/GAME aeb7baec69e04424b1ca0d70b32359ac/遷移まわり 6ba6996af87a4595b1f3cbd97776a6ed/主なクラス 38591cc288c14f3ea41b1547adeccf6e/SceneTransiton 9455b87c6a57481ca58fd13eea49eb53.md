# SceneTransiton

シーンを読み込むような大きい遷移をひとまとめにしたクラス。

どこのシーンからも遷移できるように必要な処理をまとめて行う設計思想。

（逆にある時の遷移には必要ない処理が含まれていることはある）

加えて、VRとの切り替えが発生するシーン移動にも対応。

例：GameTitle→VR起動→コミュニティー（2Dに遷移）→ステージ開始（VR起動）

- LoadGameTitle
- LoadDevMenuTitle
- LoadEnding
- LoadCommunityTitle
- LoadCommunityCategories
- LoadCommunityMyStages
- LoadCreator
- LoadStagePlay

VRとの切り替えは初期状態を記録するDefaultCameraModeを判定に使っている。

ChangeCameraMode(DefaultCameraMode)