# PaletteDefについて

パレットに表示するボタンをタブ単位で設定しています。

![Untitled](PaletteDef%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%20c1a5f9cdc38c49519c8fcc3eed26eef8/Untitled.png)

各ボタンの設定をしているScriptableObjectは下記のフォルダに入っています。

Assets/LEVEL_CREATOR/_Defs/PalatteBtns

### ボタンの設定項目

![Untitled](PaletteDef%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%20c1a5f9cdc38c49519c8fcc3eed26eef8/Untitled%201.png)

| Name | ボタンの表示名 |
| --- | --- |
| Desc | フォーカスしたときに表示される説明 |
| Shape | Elementクラスを生成する設定 |
| DecoratorType | Elementクラスを生成する設定 |
| StructureType | Elementクラスを生成する設定 |
| Effectable | Elementクラスを生成する設定 |
| Properties | Elementクラスを生成する設定 |
| ChildrenItems | 選択したときに開くサブウインドウの設定 |
| BoxSize | 旧仕様。廃止予定 |
| BoxCenter | 旧仕様。廃止予定 |
| Id | ボタンのid |
| IconTexture | ボタンの画像 |
| IconTextureHilght | ボタンのフォーカス時に重ねる画像 |
| IsOverrideScale | スケール設定を変えるかどうか |
| UseNewLine | このボタンから改行を挟む場合にチェック |
| AvailableRole | 表示される対象の権限 |
| EditMatchCondition | 既存のelementデータから対応するボタンを検索する設定 |
| MatchShape | 既存のelementデータから対応するボタンを検索する設定 |
| MatchDecoratorType | 既存のelementデータから対応するボタンを検索する設定 |
| MatchStructureType | 既存のelementデータから対応するボタンを検索する設定 |
| MatchEffectable | 既存のelementデータから対応するボタンを検索する設定 |
| IsTrialUse | 体験版で表示するか |
| IsActiveForTutorial | チュートリアル中に表示するか |
|  |  |

# FQA

Q. 赤字のボタン(開発用)を白字のボタン(公開用)に変えたい
A. PaletteDef内から対応するボタンの設定ファイルを見つけます。そのファイルのAvailableRoleを変更します。公開用 = ALLです。開発用 = EditorLevelです。