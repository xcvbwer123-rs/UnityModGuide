# 원하는 클래스와 메서드 찾기

`Assembly-CSharp.dll`을 열었다고 해서 처음부터 모든 코드를 하나씩 살펴볼 필요는 없다.

실제 게임에는 수많은 클래스와 메서드가 존재하기 때문에 **찾고 싶은 기능과 관련된 이름이나 문자열을 검색해서 범위를 좁혀가는 방식**으로 분석하면 된다.

---

## 검색할 단어 생각하기

먼저 분석하고 싶은 기능을 코드에서는 어떤 이름으로 작성했을지 생각해본다.

예를 들어 플레이어의 점프 기능을 찾고 싶다면 다음과 같은 단어를 검색해볼 수 있다.

```text
Jump
PlayerJump
TryJump
CanJump
isGrounded
jumpForce
```

체력이나 데미지와 관련된 기능이라면:

```text
Health
HP
Damage
TakeDamage
Hit
Die
Dead
```

인벤토리라면:

```text
Inventory
Item
AddItem
RemoveItem
UseItem
```

처음부터 정확한 클래스나 메서드 이름을 맞출 필요는 없다.

관련 있을 것 같은 단어를 여러 개 검색하면서 범위를 좁히면 된다.

??? tip "클래스 이름만 찾으려고 하지 말고 **Field와 Method 이름도 같이 살펴보는 것이 좋다.**"
    예를 들어 `PlayerController`라는 이름을 찾지 못하더라도 `jumpForce`나 `TakeDamage()` 같은 이름에서 플레이어 관련 클래스를 발견할 수도 있다.

!!! tip
    검색 설정에서 검색 범위를 `All Files`로 설정해야 모든 파일을 대상으로 검색을 할 수 있다.<br/>
    <small>(기본적으로는 `Selected Files`로 설정되어 있다.)</small>

    ![AllFiles](../assets/images/mono/allFiles.png)

---

## dnSpyEx에서 검색하기

dnSpyEx에서는 현재 열려 있는 어셈블리에서 클래스, 메서드, 필드, 문자열 등을 검색할 수 있다.

검색 창을 열고 원하는 키워드를 입력하면 된다.

예를 들어 `Jump`를 검색하면 다음과 비슷한 결과가 나올 수 있다.

```text
PlayerController.Jump()
PlayerController.CanJump()
PlayerJumpController.TryJump()
Enemy.JumpAttack()
jumpForce
```

검색 결과가 너무 많다면 결과의 이름과 클래스 위치를 보면서 원하는 기능과 관련 있어 보이는 항목부터 확인하면 된다.

---

## 문자열로 검색하기

클래스나 메서드 이름만으로 원하는 코드를 찾기 어려울 때는 **게임에서 실제로 표시되는 문자열**을 검색하는 것도 좋은 방법이다.

예를 들어 게임에서 다음 메시지가 표시된다고 해보자.

```text
Not enough stamina
```

검색할 타입을 `Number/String`으로 설정하고

![StringSearch](../assets/images/mono/searchOptionString.png)

이 문자열을 검색하면 해당 메시지를 사용하는 코드를 찾을 수 있다.

```csharp
if (stamina < jumpCost)
{
    ShowMessage("Not enough stamina");
    return;
}
```

그러면 해당 코드가 들어 있는 클래스나 주변 메서드를 확인하면서 스태미나와 관련된 로직을 찾아갈 수 있다.

다음과 같은 문자열들이 좋은 단서가 될 수 있다.

```text
UI 메시지
아이템 이름
스킬 이름
퀘스트 이름
오류 메시지
로그 메시지
```

!!! note "모든 게임에서 화면에 보이는 문자열을 코드에서 바로 찾을 수 있는 것은 아니다."
    다국어 시스템이나 별도의 데이터 파일에서 문자열을 관리하는 게임이라면 검색 결과가 나오지 않을 수도 있다.

---

## 관련 메서드 따라가기

원하는 메서드를 찾았다면 그 메서드 하나만 보고 끝내지 말고 **주변에서 어떤 코드가 연결되어 있는지 따라가면 된다.**

예를 들어 다음과 같은 코드를 찾았다고 해보자.

```csharp
public void TryJump()
{
    if (!CanJump())
        return;

    Jump();
}
```

여기서 바로 두 가지 메서드를 더 확인할 수 있다.

```text
TryJump()
├─ CanJump()
└─ Jump()
```

`CanJump()`를 열어보면 점프 가능한 조건을 확인할 수 있다.

```csharp
private bool CanJump()
{
    return isGrounded && stamina >= jumpCost;
}
```

`Jump()`를 열어보면 실제 점프 동작을 확인할 수 있다.

```csharp
private void Jump()
{
    rigidbody.AddForce(Vector3.up * jumpForce);
}
```

이런 식으로 **하나의 메서드에서 호출되는 다른 메서드를 계속 따라가면서 전체 동작을 파악하면 된다.**

---

## 어디에서 호출되는지 확인하기

반대로 해당 메서드를 **누가 호출하는지** 확인해야 할 때도 있다.

예를 들어 `Damage()`를 찾았는데 언제 호출되는지 모르겠다면 해당 메서드의 사용 관계를 확인한다.

dnSpyEx는 클래스와 메서드의 사용 관계나 호출 위치를 확인하기 위한 **Analyze** 기능이 제공된다.

![Analyze](../assets/images/mono/analyze.png)

메서드를 찾은 뒤 Analyze 결과에서 해당 메서드를 사용하는 코드를 살펴보면 관련 로직을 빠르게 추적할 수 있다.

![Analyze](../assets/images/mono/analyzerUsedBy.png)

이렇게 호출하는 코드를 따라가면 `Damage()`가 어떤 상황에서 실행되는지 알 수 있다.

---

## 원하는 코드가 바로 나오지 않는다면

항상 `Player`, `Jump`, `Damage`처럼 알아보기 쉬운 이름이 사용되는 것은 아니다.

검색 결과가 나오지 않는다면 다른 방향으로 접근해볼 수 있다.

예를 들어 점프를 찾는 경우:

```text
Jump 검색 안나옴
-> Ground 검색
-> isGrounded 발견
-> isGrounded를 사용하는 메서드 확인
-> CanMove / CheckGround / ApplyForce 발견
```

처럼 **관련된 값이나 동작을 기준으로 우회해서 찾으면 된다.**

게임에서 보이는 문자열을 먼저 찾은 뒤 주변 코드를 따라가는 방법도 사용할 수 있다.

---

## 정리

원하는 게임 코드를 찾을 때는 보통 다음 과정을 반복하게 된다.

```text
1. 분석할 기능 정하기
2. 관련 키워드 검색
3. 클래스 / 메서드 후보 찾기
4. 메서드 내부 코드 확인
5. 호출하는 메서드 / 호출되는 메서드 따라가기
6. 동작 파악
```

처음부터 정확한 코드를 찾으려고 하기보다는 **관련 있어 보이는 단서를 하나씩 따라가면서 범위를 좁혀가는 것이 중요하다.**

원하는 클래스와 메서드를 찾았다면 이제 해당 코드가 실제로 어떤 순서와 조건으로 동작하는지 자세히 분석하면 된다.