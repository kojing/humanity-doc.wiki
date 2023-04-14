# PSVR2まとめ

## 検証結果：VR起動しないとコントローラーを認識しない。

PS5のプラグインがInputSystemとXRPluginManager前提で作られているので、
下記のコードでデバイスの追加/削除に反応してくれないと認識できない。

```csharp
void Awake()
{
		InputSystem.onDeviceChange += OnDeviceChange;
}

static void OnDeviceChange(InputDevice inputDevice, InputDeviceChange inputDeviceChange)
    {
        switch (inputDeviceChange) {
            case InputDeviceChange.Added:
                OnDeviceAdded(inputDevice);
                break;
            case InputDeviceChange.Removed:
                OnDeviceRemoved(inputDevice);
                break;
        }
    }

static void OnDeviceAdded(InputDevice inputDevice)
{
    PSVR2Controller device = inputDevice as PSVR2Controller;
    if (device != null) {
        Debug.LogError("psvr2 added : " + inputDevice.displayName);
    }
    else {
        Debug.LogError($"Device Added: {inputDevice.displayName}");
    }
}

static void OnDeviceRemoved(InputDevice inputDevice)
{
    PSVR2Controller device = inputDevice as PSVR2Controller;
    if (device != null) {
        Debug.LogError("psvr2 Removed : " + inputDevice.displayName);
    }
    else {
        Debug.LogError($"Device Removed: {inputDevice.displayName}");
    }
}
```

## InputSystemに認識されるタイミング

```csharp
yield return XRGeneralSettings.Instance.Manager.InitializeLoader();

if (XRGeneralSettings.Instance.Manager.isInitializationComplete) {
		XRGeneralSettings.Instance.Manager.StartSubsystems();//ここ
}
```

`UnityEngine.XR.PSVR2.PSVR2Loader`参照
VR起動 ＝ StartSubsystemsなので、デバイスだけ認識させることはできず。
PS5のもっと低レイヤーのAPIがあるかは未確認。
現状ゲーム側に認識させるのは困難そう。

## 手動追加できるか　→　意味なし

```csharp
void Awake()
{
			InputSystem.RegisterLayout<PSVR2Controller>(
			        matches: new InputDeviceMatcher()
			        .WithInterface(XRUtilities.InterfaceMatchAnyVersion)
			        .WithProduct("^(PSVR2 Controller)"));
			
			InputSystem.RegisterLayout<PSVR2HMD>(
			        matches: new InputDeviceMatcher()
			        .WithInterface(XRUtilities.InterfaceMatchAnyVersion)
			        .WithProduct("^(PSVR2 Headset)"));

			InputSystem.AddDevice<PSVR2Controller>();
			InputSystem.AddDevice<PSVR2HMD>();
}
```

## 回避策

DualSenseに持ち替えることを促す。

　→　DualSenseの加速度センサーは取れるので、揺れてないとき促す。

　→　ヘッドマウントディスプレイをかぶっているかのAPIが見つからず

2Dモードメモ

```csharp
if (GameUIStatus.VRMode) {
            if (Control.GetButtonDown(PadButton.LeftStickButton)) {
                PSVR2Loader psvr2Loader = XRGeneralSettings.Instance.Manager.ActiveLoaderAs<PSVR2Loader>();
                if(psvr2Loader != null) {
                    XRDisplaySubsystem displaySubsystem = psvr2Loader.displaySubsystem;
                    if (displaySubsystem != null)
                        toggle = !toggle;
                        displaySubsystem.SetEnabled2DReprojection(toggle);
                }
            }
}
```

ステージリストのポップアップからR1ー＞VRの切り替え

２D

keyboard

gamepad

sony

VR

keyboard

gamepad

sony

vrcontroller