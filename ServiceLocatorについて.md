![p2](https://user-images.githubusercontent.com/20067832/116179555-88d8d280-a752-11eb-9fb6-24a09bdaff0b.png)

## ServiceLocatorについて

- 各インスタンスの取得する方法としてServiceLocatorを採用しています。
- ServiceLocatorはStaticクラスです。

## ServiceLocatorへの登録

- ServiceLocatorへの登録はRegister関数を呼び出します。

``` c#

public interface IInfo
{
}

public class AnyInfo : IInfo
{
}

ServiceLocator.Register<IInfo>(new AnyInfo());

```

# ServiceLocatorから取得

- ServiceLocatorからの取得はGet関数を呼び出します。

``` c#

ServiceLocator.Get<IInfo>();

```

## Installerについて

- StateMachineのPrefabにはInstallerスクリプトがアタッチされており、このスクリプトから実行直後から必要になるPrefabやインスタンスの登録処理が実行されます。
- またInstallerの処理はStateMachineやStateNodeの初期化処理よりも先に実行されます。
- Installerの処理はDefaultExecutionOrder-9999のAwakeで実行されます。
- Installerの処理の中で、StateMachine(IStateMachineServiceで登録)とStateNodeList(IStateNodeListで登録)をServiceLocatorへ登録します。

### Installerの処理から全体初期化までのながれ

![initSTM_seq](https://user-images.githubusercontent.com/20067832/116184272-65b22100-a75a-11eb-86fa-b02cdb27542d.png)

### PrefabをInstallerへ登録する

- StateMachineのPrefabにアタッチされているInstallerスクリプトにはPrefab Settings(Scriptable Object)がアタッチされているので、そのSettingsのGameObjectListに対象Prefabをアタッチすることで、登録することができます。

![p1](https://user-images.githubusercontent.com/20067832/116185272-369caf00-a75c-11eb-8aa7-cbcb3c64eb8a.png)

- また対象PrefabにアタッチされているスクリプトにはAutoRegistOnPrefabScriptAttributeが付与されている必要があり、引数TypeをキーとしてInstallerはServiceLocatorへ登録処理を実行します

```c#

[AutoRegistOnPrefabScript(typeof(IService))]
public class AnyService : IService
{

}

```

### ヒエラルキーのオブジェクトをInstallerへ登録する

- AutoInstallHierarcyObjectに対象GameObjectをアタッチすることで、登録することができます。
- またこちらに関しても、GameObjectにアタッチされているScriptにAutoRegistOnPrefabScriptAttributeを付与する必要があります。

![p2](https://user-images.githubusercontent.com/20067832/116186869-68fbdb80-a75f-11eb-917a-caa0c2883982.png)

### Install処理後にコールバックを受け取る

- OnInstalledというUnityEventに登録することで、確実にServiceLocatorへの登録が完了した後のタイミングで処理を実行することができます。

![p3](https://user-images.githubusercontent.com/20067832/116187500-9b5a0880-a760-11eb-9384-6fcdadf9cea0.png)

### その他のInstanceの登録処理について

- その他のMonoBehaviourを継承していないクラス等の登録処理に関しては、Installer.csのInstall_Instance関数内で記述することを推奨します。
- またInstaller.csのInstall_Instanceに直接記述することも可能ですが、Installerクラスを継承したスクリプトを作成し、そちらでOverrideして実装記述することを推奨します。