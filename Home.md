# **Apron** Scene Set Manager 
## 概要
Apronはマルチシーン管理を行いやすくする機能を提供します。
複数のSceneをまとめて**SceneSet**として扱い、**SceneSet**単位でロード/アンロードを行うことができます。

## インストール方法


## How To Use
### SceneSetCatalogの準備
SceneSetはSceneSetCatalogというScriptableObjectに保存されます。  
Apron導入後、ダイアログに従って"MainSceneSetCatalog.asset"を作成してください。これはResourcesフォルダ以下にあれば移動しても問題ありません。`SceneSetManager.Initialize();`の際に読み込まれます。

また、Proejct Viewで右クリックのメニューから "Create/ICKX/SceneSetCatalog" を選択すると作成することができます。   
![SceneSetCatalogの作成](wiki/Image/Apron_Doc_HowToUse00.PNG)

この方法で作った追加のSceneSetCatalogは明示的に読み込む必要があります。
```
SceneSetCatalog addonCatalog = assetBundle.LoadAsset<SceneSetCatalog>("AddOnSceneSetCatalog");
ICKX.Apron.SceneSetManager.AddCatalog (addonCatalog);
```

SceneをAssetBundleに含めて配信したい場合に、SceneSetCatalogもAssetBundleに含めて動的に更新するなどの利用が可能です。

###

![SceneSetCatalogの選択](wiki/Image/Apron_Doc_HowToUse01.PNG)

![SceneInfoの設定](wiki/Image/Apron_Doc_HowToUse02.PNG)

![SceneSetの設定](wiki/Image/Apron_Doc_HowToUse03.PNG)

![SceneSetCatalogの扱い](wiki/Image/Apron_Doc_HowToUse04.PNG)