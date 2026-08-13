# dnSpyEx로 게임 코드 열기

Mono 방식으로 빌드된 Unity 게임은 대부분 `Assembly-CSharp.dll` 안에서 게임 코드를 확인할 수 있다.

이제 dnSpyEx를 사용해서 실제 게임 코드를 열어본다.

---

## **Assembly-CSharp.dll 찾기**

먼저 게임이 설치된 폴더를 연다.

일반적으로 다음 경로에서 `Assembly-CSharp.dll`을 찾을 수 있다.

```text
게임 폴더/
└─ 게임이름_Data/
   └─ Managed/
      └─ Assembly-CSharp.dll
```

`Managed` 폴더 안에는 Unity와 게임에서 사용하는 여러 DLL이 들어 있다.

그중 `Assembly-CSharp.dll`에는 보통 게임 개발자가 직접 작성한 코드가 들어 있다.

!!! note
    게임에 따라 `Assembly-CSharp-firstpass.dll`이나 다른 이름의 DLL에도 게임 코드가 들어 있을 수 있다.

    하지만 대부분은 먼저 `Assembly-CSharp.dll`부터 확인하면 된다.

---

## **dnSpyEx로 DLL 열기**

dnSpyEx를 실행한 뒤 `Assembly-CSharp.dll`을 열면 된다.

상단 메뉴에서 다음을 선택한다.

![dnSpyOpen](../assets/images/mono/dnSpyOpen.png)

그다음 게임의 `Assembly-CSharp.dll`을 선택한다.

파일을 직접 dnSpyEx 창으로 드래그해도 된다.

DLL을 정상적으로 열었다면 왼쪽 **Assembly Explorer**에 다음과 비슷한 항목이 나타난다.

![dnSpyOpen](../assets/images/mono/dnSpyLoadedDll.png)

실제 구조와 이름은 게임마다 다르다.

---

## **클래스 열어보기**

왼쪽 목록을 펼쳐보면 여러 Namespace와 Class가 보인다.

예를 들어 다음과 같은 클래스가 있다고 해보자.

```text
Assembly-CSharp
└─ Game.Player
   └─ PlayerController
```

`PlayerController`를 선택하면 오른쪽에 해당 클래스의 코드가 표시된다.

```csharp
public class PlayerController : MonoBehaviour
{
    private float health;

    private void Update()
    {
        HandleMovement();
    }

    public void TakeDamage(float damage)
    {
        health -= damage;
    }
}
```

실제 게임에서는 코드가 훨씬 복잡할 수 있지만 기본적으로 이런 형태로 확인하게 된다.

dnSpyEx가 DLL 안의 코드를 분석해서 사람이 읽기 쉬운 C# 코드 형태로 보여주는 것이다.

---

## **원본 소스 코드와 완전히 같을까?**

dnSpyEx에서 보이는 코드는 개발자가 작성한 원본 `.cs` 파일을 직접 보여주는 것이 아니다.

컴파일된 DLL을 다시 분석해서 **원래 코드와 비슷한 C# 코드로 복원한 결과**다.

따라서 원본과 비교하면 다음과 같은 차이가 있을 수 있다.

* 주석이 사라져 있다.
* 지역 변수 이름이 달라질 수 있다.
* 코드 구조가 약간 다르게 보일 수 있다.
* 컴파일러가 자동으로 만든 코드가 함께 나타날 수 있다.

그래도 Mono 게임은 클래스 이름, 메서드 이름, 필드 이름 등이 상당 부분 남아 있는 경우가 많아서 게임 동작을 분석하기에는 충분하다.

---

## **다른 DLL은 무엇일까?**

`Managed` 폴더에는 `Assembly-CSharp.dll` 이외에도 많은 DLL이 존재한다.

예를 들어 다음과 같은 파일을 볼 수 있다.

```text
UnityEngine.dll
UnityEngine.CoreModule.dll
UnityEngine.UI.dll
System.dll
Assembly-CSharp.dll
```

`UnityEngine`으로 시작하는 DLL들은 Unity 엔진에서 사용하는 코드다.

게임 자체의 기능을 찾는 것이 목적이라면 처음에는 대부분 `Assembly-CSharp.dll`을 중심으로 보면 된다.

!!! tip "처음부터 모든 DLL을 살펴볼 필요는 없다."
    우선 `Assembly-CSharp.dll`에서 원하는 기능을 찾아보고, 코드에서 다른 DLL의 클래스가 사용될 때 필요한 경우에만 따라가면 된다. <small>(dnSpy가 알아서 참조중인 dll들을 로드해준다.)</small>

---

## **코드가 너무 많다면?**

실제 게임의 `Assembly-CSharp.dll`에는 수백 개에서 수천 개 이상의 클래스가 들어 있을 수도 있다.

모든 코드를 위에서부터 읽는 방식으로는 원하는 기능을 찾기 어렵다.

예를 들어 점프 기능을 찾고 싶다고 해서 모든 클래스를 하나씩 열어볼 필요는 없다.

```text
Jump
PlayerJump
TryJump
CanJump
isGrounded
```

처럼 기능과 관련 있을 것 같은 단어를 검색해서 범위를 좁혀가면 된다.

검색을 이용해 원하는 클래스와 메서드를 찾는 방법은 이후 페이지에서 자세히 다룬다.

---

## **정리**

Mono 게임 분석의 시작은 간단하다.

```text
게임이름_Data/ -> Managed/ -> Assembly-CSharp.dll
-> dnSpyEx -> 게임 클래스와 메서드 확인
```

`Assembly-CSharp.dll`을 dnSpyEx에서 정상적으로 열고 클래스의 C# 코드가 보인다면 분석 준비가 끝난 것이다.

다음에는 dnSpyEx에서 보이는 **클래스, 필드, 프로퍼티, 메서드가 각각 무엇을 의미하는지** 알아본다.