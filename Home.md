# ECS Fargate Spot 利用方法

### 1. ECSクラスターへキャパシティプロバイダーを追加

**クラスターへの設定はインフラ保守側で対応**

例 usonar-baseの場合

* usonar-base.ymlの修正

```
  EcsCluster01:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: !Join [ "-", [ !Ref EnvTagPrefix, !Ref ProjTagPrefix,  cluster ] ]
```

↓ 以下追加

```
  EcsCluster01:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: !Join [ "-", [ !Ref EnvTagPrefix, !Ref ProjTagPrefix,  cluster ] ]
      CapacityProviders:
       - FARGATE
       - FARGATE_SPOT
```

* クラスターへ反映

```
$ cf_changeset.sh {ENV} usonar-base 
```

実行後、AWSコンソールにてCloudFormation、該当のStackの「変更セット」を確認して、ECSクラスターのみ変更対象であることを確認の上、実行する。

**ECSクラスター以外の変更点があった場合は要確認**


***


### 2. ECSサービスへキャパシティプロバイダー戦略を追加

**こちらは各サービス管理者にて適宜実施頂く想定**

例、オンデマンドコンテナが必ず１つ起動し、かつ、オンデマンド:Spot = 1:1 の割合で稼働する場合の戦略

* 対象ymlを修正

修正部分だけを記載

対象指示子 `Type: AWS::ECS::Service`

* LaunchTypeをコメントアウト

```
      #LaunchType: FARGATE
```

その下に以下を追加

```
      PlatformVersion: 1.4.0
      CapacityProviderStrategy:
       - CapacityProvider: FARGATE_SPOT
         Base: 0
         Weight: 1
       - CapacityProvider: FARGATE
         Base: 1
         Weight: 1
```

通常Fargateコンテナを最低1台は起動 (Base)
通常FargateとSpotFargateコンテナの重み=Weightは「1:1」

上記の設定で、DesiredCount = 2　の場合は、通常/Spotが1コンテナずつ起動する。
