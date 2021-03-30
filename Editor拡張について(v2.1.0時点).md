- StateMachineSystemを構築するためのEditor拡張を用意しています。
- 以下の手順で作成することで、最低限の構築を半自動で実行できます。


## 1. Editor拡張を開く

- unityエディタのヘッダーから開くことができます。

<img width="1436" alt="スクリーンショット 2021-03-30 13 26 20" src="https://user-images.githubusercontent.com/20067832/112933835-8a1add80-915b-11eb-9447-a7bddb318522.png">

## 2. StateMachineParameterSettingsの選択

- STMSettingsという欄からStateMachineParameterSettingsのScriptableObjectをアタッチしてください。
- StateMachineParameterSettingsについては[こちら](https://github.com/satoshishi/StateMachineSystem/wiki/StateMachineSystem%E3%81%AE%E6%A7%8B%E7%AF%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6(v2.1.0%E6%99%82%E7%82%B9)#1-statemachineparametersettings%E3%81%AE%E4%BD%9C%E6%88%90)で説明しています。

<img width="823" alt="スクリーンショット 2021-03-30 13 28 18" src="https://user-images.githubusercontent.com/20067832/112933991-d2d29680-915b-11eb-9d0f-59b72b5e0632.png">

## 3. StateNodeの作成

- "2.作成する内容を選択する"というテキストの下のプルダウンから、StateNodeを選択してください。
- StateNodeNameという欄にNameSpaceの先頭の名前を記入してください。(例、Sampleとした場合、スクリプトにはSample.StateNodeというnamespaceがふられます)
- ScriptTempという欄にStateNodeService_TempというTextAssetをアタッチしてください
- StateNmaesという欄に、作成するStateの数だけ、名前を記入してください
- 緑色のpathボタンからスクリプトを作成するディレクトリ、黄色のpathボタンからprefabを作成するディレクトリを選択してください。
- 緑色のスクリプトを生成するボタンを押下すると、スクリプトが生成されUnityエディタがローディングを始めます。LogErrorが出ていないかConsoleビューから確認してください。
- 黄色のプレファブを生成するボタンを押下すると、プレファブが生成されます。
- 最後に2.で指定したStateMachineParameterSettingsに生成したprefabがアタッチされていれば、正常に生成が完了しています。

<img width="661" alt="スクリーンショット 2021-03-30 13 32 32" src="https://user-images.githubusercontent.com/20067832/112934296-6d32da00-915c-11eb-840d-9a5418ce403c.png">

## 4. ServiceLocatorで管理するPrefabの作成

- "2.作成する内容を選択する"というテキストの下のプルダウンから、Serviceを選択してください。
- StateNodeNameという欄に作成するスクリプト名を記入してください(Namespaceではありません)。
- ServiceTypeNameという欄に、作成するスクリプトを参照するためのType名を記入してください(ServiceLocator.Get<T>の型引数となるTypeです)
- ServiceScriptTemplateという欄に、Service_TempというTextAssetをアタッチしてください
- ServiceScriptTemplateという欄に、ServiceInstaller_TempというTextAssetをアタッチしてください
- 緑色のpathボタンからスクリプトを作成するディレクトリ、黄色のpathボタンからprefabを作成するディレクトリを選択してください。
- 緑色のスクリプトを生成するボタンを押下すると、スクリプトが生成されUnityエディタがローディングを始めます。LogErrorが出ていないかConsoleビューから確認してください。
- 黄色のプレファブを生成するボタンを押下すると、プレファブが生成されます。
- 最後に2.で指定したStateMachineParameterSettingsに生成したprefabがアタッチされていれば、正常に生成が完了しています。

![スクリーンショット 2021-03-30 14 01 59](https://user-images.githubusercontent.com/20067832/112936646-2693ae80-9161-11eb-8e67-e2e549658d53.png)

## 5. StateMachineの作成

- "2.作成する内容を選択する"というテキストの下のプルダウンから、StateMachineを選択してください。
- StateNodeNameという欄に作成するスクリプト名を記入してください(Namespace名にもなります)。
- ScriptTemplateという欄に、StateMachineService_TempというTextAssetをアタッチしてください
- FirstStateという欄に、一番最初に遷移して欲しい3.等の方法で作成したStateNodePrefabをアタッチしてください。- 緑色のpathボタンからスクリプトを作成するディレクトリ、黄色のpathボタンからprefabを作成するディレクトリを選択してください。
- 緑色のスクリプトを生成するボタンを押下すると、スクリプトが生成されUnityエディタがローディングを始めます。LogErrorが出ていないかConsoleビューから確認してください。
- 黄色のプレファブを生成するボタンを押下すると、プレファブが生成されます。
- 生成したPrefabをシーンに配置し実行し、LogErrorが出力されない場合は、正常に構築ができています。

![スクリーンショット 2021-03-30 14 09 32](https://user-images.githubusercontent.com/20067832/112937350-758e1380-9162-11eb-941d-e34991e158f6.png)

- また実行した直後のConsoleビューを見たときに、指定したStateに遷移しているかが確認できます。

![スクリーンショット 2021-03-30 14 15 47](https://user-images.githubusercontent.com/20067832/112937355-77f06d80-9162-11eb-8f25-a4ed74112936.png)

