# 게임 분석 준비

필요한 도구를 준비했다면 이제 분석할 Unity 게임의 기본 정보를 확인한다.

이 단계에서는 아직 게임 코드를 직접 분석하지 않는다.

먼저 게임이 **Mono인지 IL2CPP인지 확인하고**, 이후 분석에서 사용할 파일들이 어디에 있는지 알아두면 된다.

---

## 게임 폴더 찾기

먼저 분석할 게임이 설치된 폴더를 연다.

Windows용 Unity 게임은 보통 다음과 비슷한 구조를 가지고 있다.

```text
게임 폴더/
├─ <게임 이름>.exe
├─ <게임 이름>_Data/
└─ ...
```

게임에 따라 파일 이름은 다르지만 일반적으로 실행 파일과 같은 위치에 `<게임 이름>_Data` 폴더가 존재한다.

이 폴더 안에는 게임의 리소스와 코드 분석에 필요한 여러 파일이 들어 있다.

!!! note
    이 가이드에서는 Windows용 Unity 게임을 기준으로 설명한다.

---

## Mono / IL2CPP 판별

가장 먼저 게임이 **Mono** 방식인지 **IL2CPP** 방식인지 확인해야 한다.

두 방식은 사용하는 분석 도구와 분석 과정이 서로 다르기 때문이다.

=== "Mono"

    다음 폴더가 존재하는지 확인한다.

    ```text
    게임이름_Data/
    └─ Managed/
    ```

    그리고 그 안에 다음과 같은 DLL들이 있다면 Mono 게임일 가능성이 높다.

    ```text
    Assembly-CSharp.dll
    UnityEngine.dll
    UnityEngine.CoreModule.dll
    ...
    ```

    특히 `Assembly-CSharp.dll`이 존재한다면 대부분 Mono 방식으로 빌드된 게임이라고 생각하면 된다.

    Mono 게임은 이 파일을 `dnSpyEx`로 열어 바로 게임 코드 분석을 시작할 수 있다.

=== "IL2CPP"

    게임 폴더에 다음 파일이 있는지 확인한다.

    ```text
    GameAssembly.dll
    ```

    그리고 `<게임 이름>_Data` 안에 다음 경로가 존재하는지 확인한다.

    ```text
    게임이름_Data/
    └─ il2cpp_data/
    └─ Metadata/
        └─ global-metadata.dat
    ```

    `GameAssembly.dll`과 `global-metadata.dat`이 존재한다면 IL2CPP 방식으로 빌드된 게임이라고 보면 된다.

    IL2CPP 게임에서는 이 두 파일을 이용해 Il2CppDumper로 먼저 분석 정보를 추출하게 된다.

---

## Unity 버전 확인

게임이 어떤 Unity 버전으로 만들어졌는지도 알아두면 좋다.

Unity 버전은 단순히 게임 코드를 읽는 것만으로는 항상 필요한 정보는 아니지만, **IL2CPP 분석 도구의 호환성을 확인하거나 분석 중 문제가 발생했을 때 유용하다.**

예를 들어 다음과 같은 형태의 버전을 확인하게 된다.

```text
2021.3.18f1
2022.3.42f1
6000.0.58f2
```

Unity 버전은 여러 방법으로 확인할 수 있지만 가장 간단한 방법 중 하나는 게임 실행 파일이나 Unity 관련 파일의 정보를 확인하는 것이다.

정확한 확인 방법은 필요한 경우 이후 분석 과정에서 함께 다룬다.

??? tip "Mono 게임을 단순히 dnSpyEx로 분석하는 경우에는 Unity 버전을 크게 신경 쓰지 않아도 된다."
    반대로 IL2CPP 게임에서는 사용하려는 분석 도구가 해당 Unity 버전을 지원하는지 확인할 때 필요할 수 있다.

---

## 주요 파일 위치 알아두기

이후 가이드에서 자주 사용하게 될 파일들은 다음과 같다.

=== "Mono"

    ```text
    게임 폴더/
    └─ 게임이름_Data/
    └─ Managed/
        └─ Assembly-CSharp.dll
    ```

    `Assembly-CSharp.dll`에는 일반적으로 게임 개발자가 작성한 클래스와 메서드가 들어 있다.

    이후 이 파일을 `dnSpyEx`로 열어 게임 코드를 분석한다.


=== "IL2CPP"

    ```text
    게임 폴더/
    ├─ GameAssembly.dll
    │
    └─ 게임이름_Data/
        └─ il2cpp_data/
            └─ Metadata/
                └─ global-metadata.dat
    ```

    IL2CPP에서는 코드와 메타데이터가 서로 나누어져 있다.

    이후 `GameAssembly.dll`과 `global-metadata.dat`을 Il2CppDumper로 분석한다.


---

## 준비 완료

여기까지 확인했다면 분석을 시작할 준비가 끝났다.

게임 종류에 따라 이후 과정이 달라진다.

```text
Mono -> Assembly-CSharp.dll -> dnSpyEx -> C# 코드 분석
```

```text
IL2CPP -> GameAssembly.dll + global-metadata.dat
 -> Il2CppDumper -> DummyDll / Ghidra 분석
```

다음 단계부터는 실제 게임 코드를 열어 클래스와 메서드를 찾아본다.
