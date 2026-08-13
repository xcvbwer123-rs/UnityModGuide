# 필요한 도구 설치

Unity 게임의 코드를 분석하기 위해 필요한 프로그램을 준비한다.

**Mono 게임**은 기본적으로 `dnSpyEx`만 있으면 분석을 시작할 수 있다.
**IL2CPP 게임**은 코드가 네이티브 코드로 변환되어 있기 때문에 `Il2CppDumper`와 `Ghidra`를 추가로 사용한다.

---

## 공용 도구

### **dnSpyEx**

dnSpyEx는 `.NET` 어셈블리를 열어 내부의 클래스, 필드, 메서드 등을 확인할 수 있는 디컴파일러이자 디버거다.

기존 dnSpy 프로젝트를 이어서 개발하고 있는 프로젝트이며 Unity 게임의 코드를 분석할 때 유용하게 사용할 수 있다.

Mono 게임에서는 주로 다음 파일을 열어 게임 코드를 확인한다.

```text
게임이름_Data/
└─ Managed/
   └─ Assembly-CSharp.dll
```

IL2CPP 게임에서도 Il2CppDumper로 생성한 `DummyDll`을 확인할 때 사용하게 된다.

[**dnSpyEx 다운로드**](https://github.com/dnSpyEx/dnSpy/releases){ .md-button }

다운로드 페이지의 **Assets**에서 자신의 환경에 맞는 압축 파일을 받은 뒤 원하는 위치에 압축을 풀면 된다.

별도의 설치 과정은 필요하지 않으며 압축을 푼 폴더의 `dnSpy.exe`를 실행하면 된다.

!!! tip
    여러 파일이 있어 어떤 것을 받아야 할지 모르겠다면 일반적인 64비트 Windows 환경에서는 x64 버전을 선택하면 된다.

---

## IL2CPP용 추가 도구

IL2CPP 게임을 분석하려면 아래 두 프로그램도 추가로 준비한다.

Mono 게임만 분석할 예정이라면 이 부분은 건너뛰어도 된다.

---

### **Il2CppDumper**

Il2CppDumper는 IL2CPP로 빌드된 Unity 게임에서 클래스, 메서드, 필드 등의 정보를 추출하기 위한 도구다.

일반적인 Windows IL2CPP 게임에서는 다음 두 파일을 사용한다.

```text
게임 폴더/
├─ GameAssembly.dll
│
└─ 게임이름_Data/
   └─ il2cpp_data/
      └─ Metadata/
         └─ global-metadata.dat
```

두 파일을 Il2CppDumper로 분석하면 다음과 같은 분석용 파일을 얻을 수 있다.

```text
DummyDll/
dump.cs
script.json
ghidra.py
...
```

`DummyDll`은 dnSpyEx에서 게임의 클래스와 메서드 구조를 확인할 때 사용하고, `script.json`과 `ghidra.py`는 이후 Ghidra 분석에 사용할 수 있다. Il2CppDumper의 공식 Releases 페이지에서 배포본을 받을 수 있다.

[**Il2CppDumper 다운로드**](https://github.com/Perfare/Il2CppDumper/releases){ .md-button }

압축 파일을 다운로드한 뒤 원하는 위치에 압축을 풀면 된다.

실제 `GameAssembly.dll`과 `global-metadata.dat`을 분석하는 방법은 이후 IL2CPP 분석 페이지에서 다룬다.

??? warning "Il2CppDumper는 모든 Unity 버전을 지원하는 것은 아니다."
    특히 최신 Unity 버전이나 새로운 IL2CPP 메타데이터 형식을 사용하는 게임에서는 분석에 실패할 수 있다. 공식 저장소의 최신 배포본도 2024년 7월 공개된 v6.7.46이므로, 최신 Unity 게임을 분석할 때는 호환 여부를 확인하는 것이 좋다.

---

### **Ghidra**

Ghidra는 실행 파일이나 DLL과 같은 네이티브 바이너리를 분석하기 위한 리버스 엔지니어링 도구다.

IL2CPP 게임에서는 주로 다음 파일을 분석한다.

```text
GameAssembly.dll
```

Il2CppDumper에서 얻은 정보를 Ghidra에 적용하면 게임의 메서드와 실제 네이티브 코드를 연결해서 분석할 수 있다.

```text
GameAssembly.dll + Il2CppDumper 결과 -> Ghidra -> 실제 함수 코드 분석
```

[**Ghidra 다운로드**](https://github.com/NationalSecurityAgency/ghidra/releases){ .md-button }

Ghidra는 설치 프로그램을 사용하는 방식이 아니라 Releases 페이지에서 배포용 `.zip` 파일을 다운로드하고 압축을 풀어 사용하는 방식이다.

!!! info "Java 설치 필요"
    현재 공식 Ghidra 배포본을 실행하려면 **64비트 JDK 21**이 필요하다. 다만 실행할때 JDK가 설치되어 있지 않다면 설치 페이지로 이동시키는 팝업창이 나오므로 직접 설치할 필요는 없다.

압축을 푼 뒤 Windows에서는 다음 파일을 실행하면 된다.

```text
ghidraRun.bat
```

!!! note "Releases 페이지에서 `Source code` 파일을 받으면 안 된다."
    `Assets`에 있는 다음 형태의 Ghidra 배포 파일을 다운로드하면 된다. 공식 설치 안내에서도 이 형태의 파일을 사용하도록 안내한다.

    ```text
    ghidra_<버전>_<릴리스>_<날짜>.zip
    ```