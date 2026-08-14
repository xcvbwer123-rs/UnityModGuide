# script.json 적용하기

앞에서 `ghidra.py`를 최신 PyGhidra에서 실행할 수 있도록 수정했다면 이제 Il2CppDumper가 생성한 `script.json`을 Ghidra에 적용한다.

`script.json`에는 Il2CppDumper가 분석한 **메서드 이름과 주소 등의 정보**가 들어 있으며, `ghidra.py`는 이 정보를 읽어서 Ghidra에 적용한다.

---

## ghidra.py 실행하기

CodeBrowser에서 다음 메뉴를 열어 Script Manager로 이동한다.

```text
Window
└─ Script Manager
```

앞에서 등록해둔 `ghidra.py`를 찾아 실행한다.

![RunGhidraPy](../assets/images/il2cpp/runGhidraPy.png)

정상적으로 실행되면 `script.json` 파일을 선택하는 창이 나타난다.

```text
script.json from Il2cppdumper
```

이 창이 나타난다면 앞에서 수정한 `ghidra.py`가 정상적으로 실행된 것이다. 

---

## script.json 선택하기

Il2CppDumper를 실행했을 때 생성된 다음 파일을 선택한다.

```text
script.json
```

![ScriptJSON](../assets/images/il2cpp/scriptJSON.png)

파일을 선택하면 `ghidra.py`가 `script.json`의 내용을 읽어서 Ghidra에 메서드 이름과 메타데이터 정보를 적용한다.

![BrowserConsole](../assets/images/il2cpp/browserConsole.png)

실행이 완료되면 Code Browser의 콘솔에 `Script finished!`가 출력된다.

Script Manager는 이제 닫아도 된다.

---

## 적용 결과 확인하기

`script.json`을 적용하기 전에는 함수가 다음과 같이 보일 수 있다.

```text
FUN_18068B7D0
```

적용이 끝나면 같은 위치에서 다음과 같이 원래 IL2CPP 메서드의 이름을 확인할 수 있다.

```text
PlayerController$$TryJump
```

즉, 기존에는 주소만 보고 추측해야 했던 함수에 Il2CppDumper가 복원한 이름 정보가 연결되는 것이다. 

---

## 함수 이름이 Functions에 보이지 않는 경우

`ghidra.py`가 모든 정보를 반드시 Ghidra의 **Function 이름으로 변경하는 것은 아니다.**

일부 정보는 Function rename이 아니라 **Label** 형태로 추가될 수 있다. 따라서 `Symbol Tree -> Functions`에서 원하는 이름이 바로 보이지 않는다고 해서 `script.json` 적용에 실패했다고 판단하면 안 된다. 

이후 함수를 찾을 때는 다음 방법들을 함께 사용하게 된다.

```text
Program Text 검색
Labels 확인
주소로 직접 이동
```

각 방법은 다음 페이지에서 자세히 다룬다.