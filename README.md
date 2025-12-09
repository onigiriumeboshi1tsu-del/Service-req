# サービス窓口フロー

以下は電話窓口の業務フローを mermaid で表現した図です。オペレーターの対応手順（ヒアリング、内容分類、マニュアル回答、在庫確認・受注入力、発送手配）を示しています。

```mermaid
flowchart TD
    %% ノードのスタイル定義
    classDef customer fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef staff fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef system fill:#e0e0e0,stroke:#616161,stroke-width:2px;

    subgraph Customer [顧客のアクション]
        Start((トラブル発生<br>パーツ必要)):::customer --> Call[電話をかける]:::customer
        Call --> Wait[電話がつながるまで待機]:::customer
    end

    subgraph Support [サービス担当者 (電話窓口)]
        Wait -->Connect{担当者接続}:::staff
        Connect --> Hearing[状況ヒアリング<br>型番・症状の口頭確認]:::staff
        
        Hearing --> Branch{内容分類}:::staff
        
        Branch -- 使い方/トラブル --> ManualLook[マニュアル検索・回答]:::staff
        Branch -- パーツ注文 --> StockCheck[在庫確認・受注入力]:::staff
        
        ManualLook --> Solve[解決]:::staff
        StockCheck --> Ship[発送手配]:::staff
    end

    Solve --> End((対応終了)):::customer
    Ship --> End
```

## 説明
- この README は電話窓口の基本的な業務フローを可視化するためのものです。
- 必要に応じて docs/ 以下に詳細フローや例外処理、SLA を追加してください。

## 使い方
- GitHub 上で README を表示すると mermaid が有効な場合は図がレンダリングされます。
- mermaid がレンダリングされない環境では、上記コードブロックを mermaid 対応ビューアに貼り付けて表示してください。

(このファイルはリクエストに基づき自動で作成/更新されました)
