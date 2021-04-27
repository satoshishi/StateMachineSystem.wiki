![p3](https://user-images.githubusercontent.com/20067832/116179558-89716900-a752-11eb-965a-5196abcceae1.png)

- Stateの遷移処理の実行を主にになっている部分です。
- 遷移処理の呼び出しは[こちら]です。(https://github.com/satoshishi/StateMachineSystem/wiki/StateNode%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#statenode%E3%81%AE%E9%81%B7%E7%A7%BB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

## StateMachineの作成について
- 要素として以下が必要になります。
  - StateMachineとするPrefabを作成
  - PrefabにStateNodeListをアタッチ
    - StateNodeListにはStateNodeSettingsとStateNodeを生成するparentをアタッチ
  - Installerをアタッチ
    - Installerには、必要に応じた[設定](https://github.com/satoshishi/StateMachineSystem/wiki/ServiceLocator%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#installer%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)をこちらのように行う
  - StateMachineをアタッチ

- 上記の要素は[Editor拡張](https://github.com/satoshishi/StateMachineSystem/wiki/Editor%E6%8B%A1%E5%BC%B5%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6(v2.1.7%E6%99%82%E7%82%B9))から行うことを推奨します。