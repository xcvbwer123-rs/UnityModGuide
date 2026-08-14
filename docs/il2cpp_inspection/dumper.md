# Il2CppDumper로 분석 정보 추출하기

IL2CPP 게임은 Mono 게임처럼 `Assembly-CSharp.dll`을 열어서 실제 코드를 바로 확인할 수 없다.

게임의 실제 코드는 `GameAssembly.dll`에 네이티브 코드로 들어 있고, 클래스와 메서드 등의 정보는 `global-metadata.dat`에 저장되어 있다.

따라서 Ghidra를 사용하기 전에 먼저 **Il2CppDumper로 두 파일을 분석해서 필요한 정보를 추출한다.**

---

## 필요한 파일 찾기

Windows용 IL2CPP 게임에서는 다음 두 파일이 필요하다.

### GameAssembly.dll

보통 게임 실행 파일과 같은 폴더에 있다.

```text
게임 폴더/
├─ <게임 이름>.exe
├─ GameAssembly.dll
└─ <게임 이름>_Data/
```

이 파일에는 IL2CPP로 변환된 게임의 실제 네이티브 코드가 들어 있다.

### global-metadata.dat

보통 다음 경로에서 찾을 수 있다.

```text
게임 폴더/
└─ <게임 이름>_Data/
   └─ il2cpp_data/
      └─ Metadata/
         └─ global-metadata.dat
```

Il2CppDumper는 이 두 파일을 함께 사용해서 클래스, 필드, 메서드와 주소 등의 정보를 복원한다. 공식 사용법에서도 IL2CPP 실행 파일과 `global-metadata.dat`을 차례대로 선택하도록 안내한다.

---

## Il2CppDumper 실행하기

다운로드 받은 Il2CppDumper zip파일의 압축을 풀고, 폴더 안에있는 `Il2CppDumper.exe`를 실행한다.

처음 파일을 선택하라는 창이 나오면 게임 폴더의 다음 파일을 선택한다.

```text
GameAssembly.dll
```

![GameAssembly](../assets/images/il2cpp/gameAssembly.png)

그다음 다시 파일 선택 창이 나타나면 다음 파일을 선택한다.

```text
<게임 이름>_Data/il2cpp_data/Metadata/global-metadata.dat
```

![GlobalMetadata](../assets/images/il2cpp/globalMetadata.png)

정상적으로 인식되면 Il2CppDumper가 자동으로 분석을 진행하고 여러 결과 파일을 생성한다.

---

## 생성된 파일 확인하기

분석이 끝나면 `Il2CppDumper.exe`와 같은 위치에 여러 파일과 폴더가 생성된다.

![GeneratedFiles](../assets/images/il2cpp/generatedFiles.png)

이 가이드에서 주로 사용하는 것은 다음과 같다.

```text
DummyDll/
dump.cs
script.json
```

원래 정리해둔 분석 과정에서도 이후 Ghidra 작업에 `dump.cs`, `script.json`, `DummyDll`을 사용하도록 구성되어 있다.

### dump.cs

게임의 클래스, 필드, 프로퍼티, 메서드 등의 정보를 C#과 비슷한 형태로 확인할 수 있는 파일이다.

예를 들어 다음과 같은 형태로 나타난다.

```csharp
public class PlayerJumpController : MonoBehaviour
{
    // Fields
    private bool isJumping; // 0xXX
    private bool jumpingEnabled; // 0xXX
    private bool doubleJumpingEnabled; // 0xXX

    // Methods

    // RVA: 0xXXXXXX Offset: 0xXXXXXX VA: 0xXXXXXXXXx
    public void TryJump() { }
}
```

여기서 특히 중요한 것은 다음 정보다.

```text
클래스 이름
메서드 이름
필드 이름
필드 Offset
RVA
VA
```

나중에 Ghidra에서 코드를 분석할 때 `dump.cs`의 메서드 주소와 필드 Offset을 자주 참고하게 된다.

---

### DummyDll

`DummyDll` 폴더에는 복원된 `.NET` DLL들이 들어 있다.

```text
DummyDll/
├─ Assembly-CSharp.dll
├─ UnityEngine.dll
├─ UnityEngine.CoreModule.dll
└─ ...
```

이 파일들은 dnSpyEx 같은 .NET 디컴파일러로 열 수 있다. Il2CppDumper 공식 문서도 `DummyDll`을 dnSpy나 ILSpy 같은 도구에서 확인할 수 있다고 안내한다.

따라서 IL2CPP 게임에서도 클래스 구조를 둘러보거나 원하는 메서드 이름을 찾을 때 dnSpyEx를 사용할 수 있다.

!!! warning "`DummyDll/Assembly-CSharp.dll`에 실제 게임 로직이 복원되는 것은 아니다."

    예를 들어 다음처럼 메서드 이름과 구조는 확인할 수 있어도:

    ```csharp
    public void TryJump()
    {
    }
    ```

    원래 `TryJump()` 내부에서 수행되던 실제 로직까지 C#으로 돌아오는 것은 아니다.

    Il2CppDumper의 dump.cs와 DummyDll은 클래스/필드/메서드 이름과 오프셋을 복원하는 용도이고, 실제 함수 로직은 GameAssembly.dll 안의 네이티브 코드로 있다.

---

### script.json

`script.json`에는 Il2CppDumper가 찾아낸 메서드와 메타데이터의 주소 및 이름 정보가 들어 있다.

이후 Ghidra에서 `ghidra.py`를 실행할 때 이 파일을 불러오게 된다.

원래 `FUN_180...`처럼 표시되던 주소에 IL2CPP 메서드 이름을 연결하는 데 사용한다.

---

## Il2CppDumper가 실패한다면

정상적인 `GameAssembly.dll`과 `global-metadata.dat`을 선택했는데도 분석에 실패할 수 있다.

Il2CppDumper 공식 README에서는 잘못된 메타데이터 파일뿐 아니라 게임에서 메타데이터를 난독화하거나 보호한 경우에도 정상적으로 처리할 수 없다고 안내한다. 또한 공식적으로 명시된 Unity 지원 범위가 있기 때문에 최신 게임에서는 호환성 문제도 생길 수 있다.

따라서 오류가 발생했다고 해서 반드시 파일을 잘못 선택했다고 볼 수는 없다.

이 가이드에서는 <u>**Il2CppDumper가 정상적으로 결과물을 생성할 수 있는 게임**</u>을 기준으로 이후 과정을 진행한다.

---

## 준비 완료

다음 파일들이 생성되어 있다면 Ghidra 분석을 시작할 준비가 끝난 것이다.

```text
dump.cs
script.json
DummyDll/
```

다음에는 Ghidra 프로젝트를 만들고 **실제 게임 코드가 들어 있는 `GameAssembly.dll`을 불러와 기본 분석을 진행한다.**
