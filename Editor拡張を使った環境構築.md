- StateMachineSystemを構築するためのEditor拡張を用意しています。

## Scriptable Objectを作成する

- PrefabIntallerSettingsとStateNodeSettingsを右クリックから選択し、作成します。

![スクリーンショット 2021-04-28 11 27 32](https://user-images.githubusercontent.com/20067832/116338076-26490a80-a816-11eb-8072-900840afd120.png)

![スクリーンショット 2021-04-28 11 27 37](https://user-images.githubusercontent.com/20067832/116338090-29dc9180-a816-11eb-8aac-55c29347a11f.png)

##  Editor拡張を開く

- unityエディタのヘッダーから開くことができます。

<img width="1436" alt="スクリーンショット 2021-03-30 13 26 20" src="https://user-images.githubusercontent.com/20067832/112933835-8a1add80-915b-11eb-9447-a7bddb318522.png">

## 2. StateNodeSettingsの選択

- Settingsという欄からStateNodeSettingsのScriptableObjectをアタッチしてください。

<img width="823" alt="スクリーンショット 2021-03-30 13 28 18" src="https://user-images.githubusercontent.com/20067832/112933991-d2d29680-915b-11eb-9d0f-59b72b5e0632.png">

## 3. StateNodeの作成

- "2.作成する内容を選択する"というテキストの下のプルダウンから、StateNodeを選択してください。
- StateNodeNameという欄にNameSpaceの先頭の名前を記入してください。(例、Sampleとした場合、スクリプトにはSample.StateNodeというnamespaceがふられます)
- ScriptTempという欄にStateNodeService_TempというTextAssetをアタッチしてください
- StateNmaesという欄に、作成するStateの数だけ、名前を記入してください
- 緑色のpathボタンからスクリプトを作成するディレクトリ、黄色のpathボタンからprefabを作成するディレクトリを選択してください。
- 緑色のスクリプトを生成するボタンを押下すると、スクリプトが生成されUnityエディタがローディングを始めます。LogErrorが出ていないかConsoleビューから確認してください。
- 黄色のプレファブを生成するボタンを押下すると、プレファブが生成されます。
- 最後に2.で指定したStateNodeSettingsに生成したprefabがアタッチされていれば、正常に生成が完了しています。

![スクリーンショット 2021-04-28 11 29 18](https://user-images.githubusercontent.com/20067832/116338368-948dcd00-a816-11eb-9a83-262a2d2c33da.png)

## 4. StateMachineの作成

- "2.作成する内容を選択する"というテキストの下のプルダウンから、StateMachineを選択してください。
- StateNodeNameという欄に作成するスクリプト名を記入してください(Namespace名にもなります)。
- ScriptTemplate(STM)という欄に、StateMachineService_TempというTextAssetをアタッチしてください
- ScriptTemplate(Installer)という欄に、Installer_TempというTextAssetをアタッチしてください
- FirstStateという欄に、一番最初に遷移して欲しい3.等の方法で作成したStateNodePrefabをアタッチしてください。- 緑色のpathボタンからスクリプトを作成するディレクトリ、黄色のpathボタンからprefabを作成するディレクトリを選択してください。
- 緑色のスクリプトを生成するボタンを押下すると、スクリプトが生成されUnityエディタがローディングを始めます。LogErrorが出ていないかConsoleビューから確認してください。
- 黄色のプレファブを生成するボタンを押下すると、プレファブが生成されます。

![スクリーンショット 2021-04-28 11 29 42](https://user-images.githubusercontent.com/20067832/116338486-c4d56b80-a816-11eb-873d-e6d90dbf6155.png)

- 生成されたprefabに以下のようなスクリプトとアタッチが行われていれば、正常に動作しています。

![スクリーンショット 2021-04-28 11 31 16](https://user-images.githubusercontent.com/20067832/116338822-4e853900-a817-11eb-9f91-f6dd36f7933d.png)

- また実行した直後のConsoleビューを見たときに、指定したStateに遷移しているかが確認できます。

![スクリーンショット 2021-03-30 14 15 47](https://user-images.githubusercontent.com/20067832/112937355-77f06d80-9162-11eb-8f25-a4ed74112936.png)

