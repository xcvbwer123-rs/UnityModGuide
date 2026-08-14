# 원하는 함수 찾기

`script.json`까지 적용했다면 이제 Ghidra에서 실제로 분석하고 싶은 메서드를 찾을 수 있다.

IL2CPP에서는 `dump.cs`에서 메서드의 이름과 주소를 확인하고, 그 정보를 이용해 Ghidra의 실제 네이티브 함수로 이동하는 방법이 가장 확실하다.

---

## dump.cs에서 메서드 찾기

먼저 Il2CppDumper가 생성한 `dump.cs`를 열고 분석하고 싶은 클래스나 메서드 이름을 검색한다.

예를 들어 `TryJump()`라는 메서드를 찾았다면 다음과 같은 형태로 표시된다.

```csharp
// RVA: 0x68B7D0 Offset: 0x68A7D0 VA: 0x18068B7D0
public void TryJump() { }
```

여기서 확인할 수 있는 값은 다음과 같다.

```text
RVA:    0x68B7D0
Offset: 0x68A7D0
VA:     0x18068B7D0
```

Ghidra에서 함수를 찾을 때는 특히 **VA와 RVA**를 참고하게 된다. 원본 정리에서도 메서드를 찾은 뒤 이 두 값을 주요 정보로 사용하고 있다.

---

## 방법 1: Program Text에서 이름 검색하기

`script.json`이 정상적으로 적용되어 있다면 Ghidra에서 메서드 이름을 직접 검색할 수 있다.

상단 메뉴에서 다음을 선택한다.

```text
Search
└─ Program Text
```

검색창에 전체 이름을 입력할 필요는 없다.

예를 들어 다음처럼 메서드 이름 일부만 검색해도 된다.

```text
JumpAble
```

![ProgramTextSearch](../assets/images/il2cpp/programTextSearch.png)

검색을 했을때 일치하는 결과가 있으면 해당 위치로 이동된다.

![PTSearchResult](../assets/images/il2cpp/ptSearchResult.png)

왼쪽에 Decompiler에 찾는 함수가 나올때까지 Next를 누르면서 검색하면 된다.

!!! tip "클래스 이름과 메서드 이름을 알고 있다면 먼저 Program Text 검색을 사용하면 편하다."
    검색 결과가 나오지 않는 경우에는 아래의 주소 이동 방법을 사용하면 된다.

---

## 방법 2: VA로 직접 이동하기

이름으로 원하는 함수를 찾기 어렵다면 `dump.cs`에 적힌 **VA**를 이용해서 직접 이동할 수 있다.

예를 들어 `dump.cs`에 다음과 같이 VA값이 적혀 있다고 하자.

![DumpCS](../assets/images/il2cpp/dumpCS.png)

Ghidra에서 ++g++ 키를 눌러 **Go To** 창을 연다.

그리고 `0x`를 제외한 주소를 입력한다.

![Goto](../assets/images/il2cpp/goto.png)

그러면 해당 주소로 바로 이동할 수 있다.

!!! note "함수 이름이 검색되지 않더라도 주소가 정확하다면 VA를 이용해 직접 이동할 수 있다."
    따라서 원하는 메서드를 찾았을 때는 `dump.cs`의 주소 정보를 함께 확인해두는 것이 좋다.