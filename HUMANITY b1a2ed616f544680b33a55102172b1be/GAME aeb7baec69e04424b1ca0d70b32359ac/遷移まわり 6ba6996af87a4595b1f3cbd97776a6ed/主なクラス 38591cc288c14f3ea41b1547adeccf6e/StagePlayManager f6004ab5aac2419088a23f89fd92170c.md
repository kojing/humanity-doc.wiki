# StagePlayManager

各ステートを切り替えて、ステージの読み込み、UIの表示・非表示を行う。

## **主なステート**

- Starting：ステージ開始時（ステージをカメラが周回するところ）
- Playing：プレイ開始（犬、シナリオが始まる）
- Clear：ステージクリア時
- Disable：ステージ破棄

## **ステートについて**

各ステートに下記のの処理があり、

- OnEnter（ステータス変更直後）
- OnExit（ステータス離脱）
- OnUpdate（継続中）

UIについては、各ステートのOnEnter内で[EventManager](EventManager%201a6f68299b7448149b4a0fce2a2309a8.md)から

イベントを発行して切り替えを行っている。

## **StagePlayManagerのステートマシンについて**

ステートマシンはステージの開始元に応じて切り替わる。

- **StagePlayStateMachineBase**
    
    すべてのステートの元となるステートマシン
    
    各ステートマシンで必要な処理を各々記述している
    

- **StagePlayStateMachine_InDevelop**
    
    開発中にステージに入った場合
    
    StagePlayStateMachineBaseと同様の内容
    
- **StagePlayStateMachine_InStory**
    
    ストーリー中のステージに入った場合
    
    クリア状況の記録、クリア後の遷移等を判断
    
- **StagePlayStateMachine_InCreator**
    
    クリエイターからプレイをした場合
    
    クリア判定、クリア後にクリエイターに戻れるように判断
    
- **StagePlayStateMachine_InCommunity**
    
    コミュニティからステージを開始した場合、
    
    クリア後のポイント計算をする