# Ghidra에 GameAssembly.dll 불러오기

Il2CppDumper로 필요한 분석 정보를 추출했다면 이제 Ghidra에서 실제 게임 코드가 들어 있는 `GameAssembly.dll`을 분석한다.

IL2CPP 게임에서는 `DummyDll/Assembly-CSharp.dll`이 아니라 **게임 원본의 `GameAssembly.dll`을 Ghidra에 불러와야 한다.**

---

## Ghidra 실행하기

```
Ghidra/
└─ support/
   └─ pyghidraRun.bat
```

이 위치에 있는 `pyghidraRun.bat`을 통해 Ghidra를 실행시킨다.

!!! note
    이 가이드에서는 이후 `ghidra.py`를 사용하기 때문에 일반 `ghidraRun.bat`이 아닌 `support/pyghidraRun.bat`으로 실행한다.

만약 PyGhidra를 처음 실행시키는거라면 다음과 같이 PyGhidra를 설치할껀지 물어보는 창이 나온다.

![PyGhidraInstall](../assets/images/il2cpp/pyghidraInstall.png)

둘다 y를 입력하고 PyGhidra가 설치될때까지 기다리면 된다.<br/><small>(설치가 완료되면 알아서 Ghidra가 실행된다.)</small>

!!! warning "설치되어이 있는 Python은 64비트여야 한다."
    Ghidra에서 사용하는 파이썬 라이브러리는 64비트의 파이썬을 요구하기 때문에 PyGhidra를 설치하는 도중 오류가 발생할 수 있다.

    ```bash
    python -c "import platform; print(platform.architecture())"
    ```

    해당 명령어를 cmd에 실행해서 지금 설치되있는 파이썬의 비트수를 알 수 있다.

??? failure "비트 수 문제로 PyGhidra 설치에 실패하고, 재설치를 시도해야 하는 경우"
    ++win+r++ 키를 입력하여 실행창을 띄우고

    ![GhidraPath](../assets/images/il2cpp/ghidraPath.png)

    ```
    %appdata%\ghidra
    ```

    를 입력하고 확인 버튼을 누른다.

    그러면 다음과 같은 폴더가 열리는데 여기서 `ghidra_<버전>_<빌드>` 폴더로 들어간다.

    ![GhidraFolder](../assets/images/il2cpp/ghidraFolder.png)

    만악 폴더 안에 다음과 같이 `venv` 폴더가 있다면 해당 폴더를 삭제하고 다시 `pyghidraRun.bat`를 실행하면 된다

    ![VenvFolder](../assets/images/il2cpp/venvFolder.png)

---

## 프로젝트 만들기

Ghidra를 실행한 뒤 상단 메뉴에서 `File` 버튼을 누르고 `New Project...` 버튼을 눌러 새로운 프로젝트를 생성한다.

![GhidraNewProject](../assets/images/il2cpp/ghidraNewProject.png)

프로젝트 형식은 일반적인 로컬 분석이라면 `Non-Shared Project`를 선택하면 된다.

프로젝트를 저장할 위치와 이름을 지정한 뒤 생성한다.

예를 들어:

```text
IL2CPP_Analysis/
└─ MyGame
```

처럼 게임별로 프로젝트를 따로 만들어두면 관리하기 편하다.

---

## GameAssembly.dll 불러오기

프로젝트를 만들었다면 상단 메뉴에서 `File` 버튼을 누르고 `Import File...` 버튼을 눌러 임포트 창을 띄운다.

그리고 게임 폴더에 있는 원본 `GameAssembly.dll`을 선택한다.

![GhidraImport](../assets/images/il2cpp/ghidraImport.png)

Windows용 Unity 게임이라면 대부분 Ghidra가 파일을 **PE(Portable Executable)** 형식으로 자동 인식한다.

파일 정보가 정상적으로 표시된다면 기본 설정 그대로 Import를 진행하면 된다.

??? warning "Il2CppDumper가 생성한 `DummyDll/Assembly-CSharp.dll`을 Ghidra에 넣는 것이 아니다."
    `DummyDll`은 클래스와 메서드 구조를 확인하기 위한 파일이고, 실제 IL2CPP 네이티브 구현은 게임 원본의 `GameAssembly.dll`에 들어 있다.

---

## CodeBrowser 열기

Import가 끝나면 임포트 결과창이 뜨고, 프로젝트 창에 `GameAssembly.dll`이 나타난다.

해당 파일을 더블 클릭하면 **CodeBrowser**가 열린다.

처음 파일을 열면 다음과 같이 분석을 진행할 것인지 묻는 창이 나타날 수 있다.

![GhidraAnalyze](../assets/images/il2cpp/ghidraAnalyze.png)

여기서 분석을 진행하면 된다.

만약 창을 닫았거나 직접 실행하고 싶다면 상단 메뉴에서 다음을 선택한다.

```text
Analyze
└─ Auto Analyze...
```

---

## Auto Analyze 실행하기

`Auto Analyze` 창에는 여러 분석 옵션이 표시된다.

![GhidraAnalyzeOptions](../assets/images/il2cpp/ghidraAnalyzeOptions.png)

처음에는 **기본 설정 그대로 진행해도 된다.**

분석을 시작하면 Ghidra가 `GameAssembly.dll` 내부를 살펴보면서 함수, 참조, 문자열 등의 정보를 찾아낸다.

`GameAssembly.dll`의 크기에 따라 분석에 다소 시간이 걸릴 수 있다.

또한 CodeBrowser의 우측 하단에서 Analyze 진행 상태를 확인할 수 있다.

![AnalyzeProgress](../assets/images/il2cpp/analyzeProgress.png)

??? info "분석 완료 후 PDB 경고가 나타나는 경우"

    분석 결과에서 다음과 비슷한 메시지가 나타날 수 있다.

    ![PDBError](../assets/images/il2cpp/pdbError.png)

    이 메시지는 **Auto Analyze 전체가 실패했다는 뜻이 아니다.**

    Ghidra가 원본 프로그램의 디버그 심볼인 PDB 파일을 찾지 못했다는 의미다.

    IL2CPP 게임을 분석할 때는 게임의 원본 PDB 파일이 함께 배포되지 않는 경우가 많기 때문에 이런 메시지가 나타날 수 있다.

    !!! warning ""
        `Could not find an appropriate PDB file` 메시지가 나타났다고 해서 분석을 처음부터 다시 할 필요는 없다.

---

## 분석이 완료됐는지 확인하기

Auto Analyze가 끝났다면 왼쪽의 **Symbol Tree**에서 `Functions`를 확인한다.

```text
Symbol Tree
└─ Functions
```

`GameAssembly.dll`처럼 함수가 매우 많은 파일을 분석하면 Ghidra가 모든 함수를 한 번에 나열하지 않고, **함수 이름의 앞부분이 같은 항목들을 계층적으로 묶어서 표시할 수 있다.**

예를 들어 다음과 비슷하게 보일 수 있다.

```text
Functions
└─ F
   └─ FUN_18
      └─ FUN_180
         └─ FUN_1800
            └─ FUN_18000
               ├─ FUN_180001...
               ├─ FUN_180002...
               └─ ...
```

따라서 `Functions` 바로 아래에서 `FUN_180...` 함수가 보이지 않더라도 이상한 것이 아니다.

`F` 폴더를 계속 펼쳐보면 `FUN_180...` 형태의 함수들을 확인할 수 있다.

![AnalyzeResult](../assets/images/il2cpp/autoResult.png)

??? note "`FUN_180...`을 묶어 보여주는 폴더는 게임 코드의 Namespace나 Class 구조를 의미하는 것이 아니다."
    Ghidra가 많은 Symbol을 보기 편하게 표시하기 위해 만든 계층이라고 생각하면 된다.

Il2CppDumper 정보를 아직 적용하지 않은 상태에서는 대부분의 함수가 다음과 같이 의미를 알기 어려운 이름으로 표시된다.

```text
FUN_18068B7D0
FUN_18068B830
FUN_18068B9A0
```

이처럼 `FUN_...` 형태의 함수들이 많이 생성되어 있다면 Ghidra의 기본 분석이 정상적으로 진행된 것으로 보면 된다.

현재 단계에서 함수 이름을 알아볼 수 없는 것은 정상이다.

다음 단계에서 Il2CppDumper가 생성한 `script.json`을 적용하면 이러한 함수에 원래 IL2CPP 메서드의 이름을 연결할 수 있다.

---

## 아직 함수 이름을 알 수 없는 이유

현재 Ghidra가 알고 있는 것은 `GameAssembly.dll` 안에 존재하는 **네이티브 함수**뿐이다.

예를 들어 실제 C# 코드에 다음 메서드가 있었다고 해보자.

```csharp
public void TryJump()
{
    // ...
}
```

현재 Ghidra에서는 이를 다음처럼 표시할 수도 있다.

```text
FUN_18068B7D0
```

하지만 Il2CppDumper는 이미 다음과 같은 정보를 알고 있다.

```text
PlayerController.TryJump()
VA: 0x18068B7D0
```

따라서 이후에는 Il2CppDumper가 생성한 `script.json`을 이용해서 두 정보를 연결한다.

```text
Ghidra

FUN_18068B7D0
      ↑
      │
script.json
      │
      ↓
PlayerController$$TryJump
```