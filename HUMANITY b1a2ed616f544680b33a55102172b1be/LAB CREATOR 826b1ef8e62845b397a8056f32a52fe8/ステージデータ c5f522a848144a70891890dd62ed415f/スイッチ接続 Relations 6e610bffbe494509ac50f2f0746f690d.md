# スイッチ接続/Relations

何かしらの関連性を定義するためのデータ構造です。

```csharp
public class Relations
{
    public TriggerRelation[] triggers; //スイッチの接続関係を定義したデータです。
}
```

### スイッチの接続関係のデータについて

「接続元と接続先の1セット = 1 TriggerRelarion」とイメージしてもらうと良いです。

```csharp

public class RelationBase
{
    public int UniqueID = -1; //旧仕様
    public int ArrayIndex = -1; //接続元のstagedata.elementsのインデックス
}

public class TriggerRelation : RelationBase
{
    public RelationEventType triggerEventType; //イベントの種別

    public RelationContent[] outputElements; //ステージエレメントの接続先情報
    public RelationContent[] outputGroups; //グループの接続先情報
}

public class RelationContent
{
    public int uniqueID = -1; //旧仕様
    public int arrayIndex = -1; //接続先のstagedata.elementsのインデックス。グループであれば、stagedata.groupsのインデックス。

    public OutputType outputType = OutputType.Default; //イベントのトリガーが来たとき、反転させるか。スイッチがオンでブロックが消えるなど。
}
```

![1628835386486.jpg](%E3%82%B9%E3%82%A4%E3%83%83%E3%83%81%E6%8E%A5%E7%B6%9A%20Relations%206e610bffbe494509ac50f2f0746f690d/1628835386486.jpg)

### RelationEventType

```csharp
public enum RelationEventType : int
{
    NONE = 0,

    OnSwitchEnabled = 1 << 0, //スイッチが起動したとき。
    OnDestroy = 1 << 1, //破壊されたとき。エントランスやマシンが破壊されたとき。
    OnDead = 1 << 2, //死亡したとき。エントランスの人が死んだときなど。
    OnFind = 1 << 3, //発見時. マシンが人を見つけたときなど。
    Collector = 1 << 4, //コネクトスイッチ
    OnEnd = 1 << 5
}
```