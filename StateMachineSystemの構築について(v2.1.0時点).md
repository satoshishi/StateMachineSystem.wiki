- StateMachineSystemを構築するための工程について説明します

## 1. StateMachineParameterSettingsの作成
- StateMachineParameterSettingsはScriptableObjectです。
- Projectビュー右クリックから、ServiceSettingsを選択しファイルを作成してください

<img width="613" alt="スクリーンショット 2021-03-30 12 35 53" src="https://user-images.githubusercontent.com/20067832/112930033-8afc4100-9154-11eb-8fb3-54a553d3ecee.png">

- StateMachineParameterSettingsにはStateNodeと、ServiceLocatorで管理するスクリプトをアタッチしているPrefabをアタッチする枠が存在します。

<img width="424" alt="スクリーンショット 2021-03-30 12 37 49" src="https://user-images.githubusercontent.com/20067832/112930167-c434b100-9154-11eb-8526-bc87ec4714dc.png">

## 2. StateNodeの作成
- StateNodeはPrefabに対象スクリプトをアタッチした状態で管理します
- 対象スクリプトにはIStateNodeServiceを継承させることが必須です。

``` c#

    public class AnyState : MonoBehaviour, IStateNodeService
    {
        public IServiceLocator Services{get{return services;}}
        private IServiceLocator services = null;

        // このStateスクリプトを初期化するタイミングで一度だけ呼ばれます。このタイミングでIServiceLocatorへのアクセスが可能になります
        // このメソッドが一番最初に呼びされます
        public void Initialize(IServiceLocator _services)
        {
            this.services = _services;
        }

        // IStateMachine.UpdateState<T>()で、このStateに遷移を要請されると、このメソッドが実行されます
        // fromにはこのstateの前にOnEnterを実行していたIStateNodeServiceが代入されています
        public void OnEnter(IStateNodeService from)
        {
            
        }

　　　　　// IStateMachine.UpdateState<T>()で、別のStateへの遷移が要請されると、このメソッドが呼び出されます
        // toにはOnExitを実行した後にOnEnterが呼びだされるIStateNodeServiceが代入されています
        public void OnExit(IStateNodeService to)
        {

        }
    }

```

- 対象スクリプトをアタッチしたprefabを作成後、1.で作成したStateMachineParameterSettingsのStaetNodeSettingsのlistに対象Prefabをアタッチすることで、登録完了です。

## 3. ServiceLocatorで管理するPrefabの作成

- システム実行時にServiceLocatorで参照を管理するPrefabを作成する場合も、対象スクリプトをアタッチする必要があります。
- まずServiceLocatorで管理する対象のスクリプトを作成し、prefabにアタッチします。
- 次にServiceLocatorへ登録する際に必要になるInstallerスクリプトを作成、アタッチします。
- InstallerスクリプトはIPrefabInstallerを継承し、大体以下のような記述になります。

``` c#

[RequireComponent(typeof(AnyScript))]
public class AnyScriptInstaller : MonoBehaviour,IPrefabServiceInstaller
{
    public KeyValuePair<Type,object> Install()
    {
        return new KeyValuePair<Type, object>(
            typeof(AnyScript),
            GetComponent<AnyScript>()
        );
    }
}

```

- 上記のスクリプトの場合、AnyScriptというTypeで登録しているため、ServiceLocatorからGetする場合は、ServiceLocator.Get<AnyScript>()という記述になります。
- Interfaceによる型の隠蔽を行いたい場合は、typeofからTypeをしている部分に対象のInterfaceを指定することで、Getの型引数にInterfaceを指定できるようになります。
- 対象スクリプトをアタッチしたprefabを作成後、1.で作成したStateMachineParameterSettingsのStaetParamterSettingsのlistに対象Prefabをアタッチすることで、登録完了です。

## 4. StateMachineの作成

- StateMachineに関しても手動で作成することは可能ですが、間違えがちなので[Editor拡張について](https://github.com/satoshishi/StateMachineSystem/wiki/Editor%E6%8B%A1%E5%BC%B5%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%28v2.1.0%E6%99%82%E7%82%B9%29/_edit#5-statemachine%E3%81%AE%E4%BD%9C%E6%88%90)の半自動でStateMachineを作成する方法を推奨します