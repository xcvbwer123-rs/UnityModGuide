# Il2CppDumper 스크립트 등록하기

`GameAssembly.dll`의 기본 분석이 끝났다면 이제 Il2CppDumper의 정보를 Ghidra에 적용할 준비를 한다.

Il2CppDumper에는 `script.json`을 Ghidra에 적용하기 위한 여러 Python 스크립트가 포함되어 있다.

이 가이드에서는 그중 **`ghidra.py`**를 사용한다.

!!! info "이미 한번 폴더를 등록한적이 있다면 다음 페이지로 넘어가도 된다."

---

## Script Manager 열기

`GameAssembly.dll`을 열어둔 CodeBrowser에서 다음 메뉴를 선택한다.

```text
Window
└─ Script Manager
```

Script Manager에서는 Ghidra에서 사용할 Python 등의 스크립트를 등록하고 실행할 수 있다.

---

## Il2CppDumper 폴더 등록하기

Script Manager에서 **Script Directories** 설정을 연다.

<figure markdown="span">
  ![ScriptDirectories](../assets/images/il2cpp/scriptDirectories.png)
  <small><i>해당 버튼을 누르면 된다</i></small>
</figure>

여기에 `ghidra.py`가 들어 있는 **Il2CppDumper 폴더 자체**를 추가한다.

예를 들어 Il2CppDumper가 다음 위치에 있다면:

```text
C:\Users\<user>\Tool\Il2CppDumper\
```

이 폴더를 그대로 추가하면 된다.

![AddBundle](../assets/images/il2cpp/addBundle.png)

!!! note
    `ghidra.py` 파일 자체를 등록하는 것이 아니라 **스크립트가 들어 있는 폴더를 등록한다.**

---

## 스크립트 확인하기

폴더를 정상적으로 등록했다면 Script Manager에서 Il2CppDumper의 Ghidra 스크립트들을 확인할 수 있다.

![CodeBrowser](../assets/images/il2cpp/codeBrowser.png)

대표적인 파일은 다음과 같다.

| 파일                           | 용도                                       |
| ---------------------------- | ---------------------------------------- |
| `ghidra.py`                  | `script.json`의 함수 및 메타데이터 정보를 Ghidra에 적용 |
| `ghidra_with_struct.py`      | 구조체 정보까지 활용하는 확장 스크립트                    |
| `ghidra_wasm.py`             | WebAssembly 분석용                          |
| `il2cpp_header_to_ghidra.py` | `il2cpp.h`를 이용한 구조체 분석용 보조 스크립트          |

기존 정리에서도 이 네 가지 스크립트를 같은 용도로 구분하고 있다.

이 가이드에서는 기본적인 함수 분석이 목적이므로 다음 파일만 사용한다.

```text
ghidra.py
```

---

## ghidra.py 수정하기

Il2CppDumper 폴더의 `ghidra.py`를 코드 편집기로 연다.

원본 파일을 다시 사용할 수도 있으므로 수정하기 전에 복사본을 하나 만들어두어도 된다.

### print 문법 수정

맨 마지막줄의 Python 2 형식으로 작성된 `print` 문을 Python 3 형식으로 변경한다.

```python
# 기존
print 'Script finished!'

# 변경
print('Script finished!')
```

기존 스크립트에서는 이 코드 때문에 Python 3에서 `SyntaxError`가 발생할 수 있다.

---

### `.encode("utf-8")` 제거

다음과 같은 코드에서 `.encode("utf-8")`를 제거한다.

```python
# 기존
name = scriptMethod["Name"].encode("utf-8")
value = scriptString["Value"].encode("utf-8")

# 변경
name = scriptMethod["Name"]
value = scriptString["Value"]
```

`ScriptMetadata`, `ScriptMetadataMethod` 부분에서도 같은 형태가 있다면 동일하게 제거한다.

---

### SourceType 오류 수정

최신 PyGhidra에서는 다음 코드에서 `NameError`가 발생할 수 있다.

```python
USER_DEFINED = ghidra.program.model.symbol.SourceType.USER_DEFINED
```

상단 import 부분에 다음 코드를 추가한다.

```python
from ghidra.program.model.symbol import SourceType
```

그리고 기존 코드를 다음과 같이 변경한다.

```python
# 기존
USER_DEFINED = ghidra.program.model.symbol.SourceType.USER_DEFINED

# 변경
USER_DEFINED = SourceType.USER_DEFINED
```

기존 스크립트가 Jython의 전역 `ghidra` 네임스페이스를 전제로 작성되어 있기 때문에 발생하는 문제다.