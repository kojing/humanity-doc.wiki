## UIMasterController
遷移時に必要なUIの追加（削除）と画面に合わせた表示非表示の管理を担う。  
初期画面をどうするかもUserRoleを見て判定している。　　
VR時は下記のセットをVR用のプレファブに切り替えている。


* InGameUI：ゲーム中表示する
* CommonUI：タイトルとゲーム共通のUI（オプション画面）
* InTitleUI：タイトル画面にひつようなUI

***

## UIBaseController

InGameUIプレファブなど各グループを管理しているベースクラス。  
配下のUIBasePanelBehaviour / UIBaseModuleBehaviourを操作。  
InGameUI、CommonUI、InTitleUI、それぞれに継承クラスを配置。　　


ゲームの保存の概要

* Initialize  
AwakeのタイミングがオブジェクトのSetActiveまわりでまちまちなので、配下にいるコンポーネントの初期化を担う。

* SetListner / RemoveListner  
Enable Disable のタイミングで問題ないイベントのリスナー管理。  
Initializeのタイミングで必要なリスナーはDestroyで破棄するようにしている

***

## UIBasePanelBehaviour / UIBaseModuleBehaviour

各UIの挙動を管理  
状態管理の共通としてInitialize / Add RemoveListnerなどをoverrideして使用する想定  
また、アニメーション用のコンポーネントも管理している

***

## UIBasePanel / UIBaseModule

UIの表示非表示のアニメーションを担うコンポーネント  
単体でも動くがUIBase〇〇Behaviourというコンポーネントとセットで使う想定

2つの違いとして

### UIBasePanel : 

このコンポーネントがついているオブジェクトは、表示の際、自身以外は非表示になるようにしています。

ex：ゲーム中オプション画面を表示するとアイテムなどのUIが非表示なる

### UIBaseModule : 

上記の機能を廃した、特に制約なく表示非表示をできるようにしています。


***

UIMasterController ->  
UIBaseController(InGameUI, CommonUIなど)->  
UIBasePanel(Module)Behaviour（各UI）->  
UIBasePanel(Module)
