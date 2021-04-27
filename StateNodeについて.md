- StateNodeは、ある一つの画面や状態を実装するための概念です。

![p1](https://user-images.githubusercontent.com/20067832/116179550-86767880-a752-11eb-8a93-9b0993ee237e.png)


## StateNodeクラスについて

- StateNodeはIStateNodeServiceというInterfaceを継承しており、対象に遷移してきたタイミング(OnEnter)と別のStateNodeに遷移したタイミング(OnExit)で各メソッドが実行されます。

- StateNodeのスクリプトは大体以下のような構成になっています。

``` c#

    public class AnyState : MonoBehaviour, IStateNodeService
    {
        public void Initialize()
        {

        }

        public void OnEnter(IStateNodeService from)
        {
            
        }

        public void OnExit(IStateNodeService to)
        {

        }
    }
```

- またStateMachineが管理するStateNodeの一覧は、StateNodeListがキャッシュしており、ServiceLocatorを経由して対象StateNodeを取得することができます。

``` c#

ServiceLocator.Get<IStateNodeList>().GetStateNode<AnyState>();

```


## StateNodeの遷移について

- 別のStateNodeへの遷移をする際は、ServiceLocatorからIStateMachineServiceを参照し、UpdateState<T>から遷移先のStateNodeクラスを指定することで、遷移(今のStateのOnExit実行から次のStateのOnEnter実行の流れ)が実行されます。

``` c#

//例1
var type = typeof(NextState);
ServiceLocator.Get<IStateMachineService>().UpdateState(type);

//例2
ServiceLocator.Get<IStateMachineService>().UpdateState<NextState>();

```

- 遷移は以下のようなシーケンスで処理されます。

  1. 現在CurrentになっているStateからUpdateStateを実行し、NextStateへの遷移をリクエストします

  2. PaupawsanStateMachineBaseのMoveStateから指定されたStateへの遷移をStateMachineCoreにリクエストします。この時指定したStateがStateMachineに登録されていない場合、この時点で遷移の処理が終了します
  3. StateMachineCoreではStartStateMachineコルーチンが常時ループしており、Stateの変化を検知したタイミングで現在CurrentになっているState(StateNodeCore)のStateExitコールバックを実行し、このコールバックの終了をyieldで待ちます。
  4. StateNodeCoreのコールバックには、PaupawsanStateMachineBaseのコルーチンが紐づけられており、StateMachineCoreで更新されたStateのStatusに基づき、CurrentState(IStateNodeSerivce)のOnExitを実行します。
  5. 4.を実行した後、yield return nullで1フレーム待機し、3.でyield待機していたStartStateMachineの処理が進みます。
  6. 新しいCurrentになったState(StateNodeCore)のStateEnterコールバックを実行し、このコールバックをyieldで待ちます。
  7. StateNodeCoreのコールバックには、PaupawsanStateMachineBaseのコルーチンが紐づけられており、StateMachineCoreで更新されたStateのStatusに基づき、新しいCurrentState(IStateNodeSerivce)のOnEnterを実行します。

![updateState_seq](https://user-images.githubusercontent.com/20067832/112840857-c78b5680-90da-11eb-9dac-e07fcc7e0a82.png)


## StateNodeの作成とStateMachineへの登録

- 流れは以下のようになります
  1. IStateNodeServiceを継承するクラスのスクリプトをアタッチしているPrefabを作成
  2. 作成したPrefabをStateNodeSettings(ScriptableObject)にアタッチ
  3. StateNodeSettingsをStateMachineのPrefabにアタッチしているStateNodeListのSettingsにアタッチする

- 1と2に関しては[Editor拡張](https://github.com/satoshishi/StateMachineSystem/wiki/Editor%E6%8B%A1%E5%BC%B5%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6(v2.1.7%E6%99%82%E7%82%B9)#3-statenode%E3%81%AE%E4%BD%9C%E6%88%90)からの設定が早いです。
