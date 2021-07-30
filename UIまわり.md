== UIMasterController
ゲームに必要なUIの追加（削除）と画面に合わせた表示非表示の管理を担う。  
初期画面をどうするかもUserRoleを見て判定している。

* InGameUI：ゲーム中表示する
* CommonUI：タイトルとゲーム共通のUI（オプション画面）
* InTitleUI：タイトル画面にひつようなUI

VR時は上記のセットをVR用のプレファブに切り替えている。

== UIBaseController

InGameUIプレファブなど各グループを管理している。

* Initialize
AwakeのタイミングがオブジェクトのSetActiveまわりでまちまちなので、配下にいるコンポーネントの初期化を担う。

* SetListner / RemoveListner
Enable Disable のタイミングで問題ないイベントのリスナー管理。  
Initializeのタイミングで必要なリスナーはDestroyで破棄するようにしている


== UIBasePanel / UIBaseModule

UIの表示非表示のアニメーションを担うコンポーネント
これと合わせてUIBase〇〇Behaviourというコンポーネントで

2つの違いとして

=== UIBasePanel : 

このコンポーネントがついているオブジェクトは、表示の際、自身以外は非表示になるようにしています。

ex：ゲーム中オプション画面を表示するとアイテムなどのUIが非表示なる

=== UIBaseModule : 

上記の機能を廃した、特に制約なく表示非表示をできるようにしています。

