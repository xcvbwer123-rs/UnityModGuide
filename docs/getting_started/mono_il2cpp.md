# Mono와 IL2CPP

Unity 게임을 분석하거나 모드를 만들기 전에 먼저 알아야 하는 것이 **Mono**와 **IL2CPP**다.

둘 다 Unity에서 C#으로 작성된 게임 코드를 실행하기 위한 방식이지만, 게임 파일 안에 코드가 저장되는 형태와 분석 방법에 차이가 있다.

## Mono란?

Mono는 Unity에서 C# 코드를 실행하기 위해 사용하던 전통적인 방식이다.

개발자가 작성한 C# 코드는 빌드 과정에서 `.dll` 파일로 만들어지고, 게임 실행 중 Mono 런타임이 이 코드를 실행한다.

일반적으로 다음과 같은 위치에서 게임 코드를 확인할 수 있다.

```text
게임이름_Data/
└─ Managed/
   ├─ Assembly-CSharp.dll
   ├─ UnityEngine.dll
   └─ ...
```

이 중 `Assembly-CSharp.dll`에는 게임 개발자가 작성한 코드가 들어있는 경우가 많다.

Mono 게임의 DLL에는 클래스 이름, 메서드 이름, 필드 정보와 C# 코드 구조가 비교적 많이 남아 있기 때문에 **dnSpy**, **ILSpy** 같은 도구를 사용하면 원래 코드에 가까운 형태로 확인할 수 있다.

```csharp
public void TakeDamage(int damage)
{
    health -= damage;
}
```

따라서 처음 Unity 게임을 분석한다면 Mono 게임이 비교적 이해하기 쉽다.

---

## IL2CPP란?

IL2CPP는 **Intermediate Language To C++**의 약자다.

이름 그대로 C# 코드를 그대로 실행하는 대신, 빌드 과정에서 코드를 C++로 변환한 뒤 네이티브 코드로 컴파일한다.

대략적인 과정은 다음과 같다.

```
C# -> IL -> C++ -> Native Code
```

Windows 게임이라면 보통 다음과 같은 파일을 볼 수 있다.

```
GameAssembly.dll
```

그리고 게임 코드에 대한 여러 정보는 보통 다음 파일에 저장된다.

```
게임이름_Data/
└─ il2cpp_data/
   └─ Metadata/
      └─ global-metadata.dat
```

Mono처럼 `Assembly-CSharp.dll` 하나를 열어서 바로 코드를 확인할 수 있는 구조가 아니다.

게임의 실제 코드는 `GameAssembly.dll` 같은 네이티브 바이너리에 들어가고, 클래스나 메서드 등에 대한 정보는 `global-metadata.dat`에 따로 저장된다.

그래서 IL2CPP 게임을 분석할 때는 **Il2CppDumper**, **Ghidra** 같은 도구를 함께 사용하는 경우가 많다.

---

## 모드 제작에서는 어떤 차이가 있을까?

Mono와 IL2CPP는 모드 제작 방식에도 영향을 준다.

예를 들어 Mono 게임에서는 `Assembly-CSharp.dll`을 분석해서 원하는 클래스를 찾은 뒤 Harmony 등을 이용해 해당 메서드를 패치하는 방식이 비교적 간단하다.

```text
Assembly-CSharp.dll -> PlayerController -> Jump() -> Harmony Patch
```

IL2CPP에서도 비슷하게 메서드를 패치할 수 있지만, 원래 게임 코드가 네이티브 코드로 변환되어 있기 때문에 먼저 IL2CPP 정보를 다시 C#에서 사용할 수 있는 형태로 만들어주는 과정이 필요하다.

BepInEx의 IL2CPP 버전은 이 과정을 어느 정도 자동으로 처리해주기 때문에 실제 플러그인을 작성할 때는 Mono와 비슷한 형태로 코드를 작성할 수도 있다.

다만 게임 내부 동작을 더 깊게 분석해야 한다면 결국 `GameAssembly.dll`을 Ghidra 같은 도구로 분석해야 하는 경우도 생긴다.

---

## 정리

처음에는 다음 정도만 기억하면 된다.

> **Mono**
> - C# 코드가 DLL 형태로 비교적 그대로 남아 있어서 분석하기 쉽다.

> **IL2CPP**
> - C# 코드를 C++과 네이티브 코드로 변환하기 때문에 분석 과정이 조금 더 복잡하다.

따라서 Unity 게임 분석을 시작할 때 가장 먼저 해야 할 일 중 하나가 **이 게임이 Mono인지 IL2CPP인지 확인하는 것**이다.

다음 페이지에서는 실제 분석과 모드 제작에 사용할 도구들을 설치한다.