# 01-mini-browser 개발 환경

Windows 11 x64에서 독립 실행형 미니 브라우저를 만든다. HTML과 CSS 해석, 스타일 결정, 위치와 크기 계산은 직접 구현한다. Qt는 창, 입력, 글자와 도형 그리기에 사용한다.

## 1. 개발 도구 설치

1. [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) 2026 정식 버전 설치 관리자를 연다. 기존 VS Code는 그대로 둔다.
2. 워크로드(관련 도구 묶음)에서 **C++를 사용한 데스크톱 개발**을 선택한다.
3. 오른쪽 설치 세부 정보에서 **MSVC x64/x86 빌드 도구**, **Windows 11 SDK**, **Windows용 C++ CMake 도구**가 선택됐는지 확인한다. 해당 버전의 기본 권장 구성으로 설치한다.
4. 시작 메뉴에서 **x64 Native Tools Command Prompt for VS**를 열고 아래 명령을 한 줄씩 실행한다. 이 창에서는 개발 도구 경로가 자동 설정된다.

~~~text
cl
cmake --version
~~~

첫 명령은 Microsoft C/C++ 컴파일러 버전과 x64, 두 번째는 CMake 버전이 표시되면 된다. 일반 PowerShell에서만 cl을 못 찾으면 먼저 위 전용 터미널에서 확인한다.

## 2. 첫 프로젝트 설정

| 항목 | 권장값 |
|---|---|
| 작업 폴더 | D:\dev\03-toy\01-mini-browser |
| 프로젝트 형식 | CMake 프로젝트, 콘솔 실행 파일부터 시작 |
| 실행 대상 이름 | MiniBrowser |
| 언어 표준 | C++20 (CMake 대상에 cxx_std_20 지정) |
| 플랫폼과 구성 | 개발은 x64 Debug, 최적화 확인은 x64 Release |
| 소스 인코딩 | UTF-8, MSVC 컴파일 옵션 /utf-8 |
| 빌드 결과 | out/build 아래에 구성별로 분리 |

첫 실습 때 기존 프로젝트 폴더에 직접 CMakeLists.txt와 main.cpp를 작성한다. Visual Studio에서 **파일 → 열기 → 폴더**로 이 폴더를 연다. CMake 구성이 끝나면 MiniBrowser를 시작 대상으로 선택한다. 첫 출력문에 중단점을 걸고 F5로 실행해 해당 줄에서 멈추는지 확인한다. 계속 실행했을 때 예상한 문장이 콘솔에 나오면 첫 실습 성공이다.

다음에는 짧은 HTML 문자열을 태그와 글자로 분리하고 부모·자식 관계를 콘솔에 출력한다. 이 단계까지 Qt는 필요 없다.

## 3. 화면 출력 준비

한 번에 설치해 두려면 지금 진행해도 된다. 프로젝트에 연결하는 시점은 첫 창을 만들 때다.

1. [Qt Online Installer](https://www.qt.io/download-qt-installer)에서 사용자 지정 설치를 선택한다.
2. Qt 6.12.x의 **MSVC 64-bit** 데스크톱 패키지를 선택한다. Qt Widgets는 기본 모듈에 포함된다. MinGW, WebEngine, Android는 이 실습에 필요 없다.
3. Qt 설치 폴더에서 bin과 lib가 들어 있는 MSVC 키트 경로를 확인한다. Visual Studio의 로컬 CMake 설정에서 CMAKE_PREFIX_PATH에 이 경로를 지정한 뒤 다시 구성한다. 개인 PC의 절대 경로는 공용 빌드 파일에 넣지 않는다.
4. 빌드 대상에 Qt6::Widgets를 연결하고 실행 환경의 PATH에 해당 키트의 bin을 추가한다. 첫 확인은 빈 창을 띄우고 QPainter로 지정한 위치에 글자와 사각형을 그리는 것이다.

## 공식 문서

- [Microsoft C++ 설치](https://learn.microsoft.com/ko-kr/cpp/build/vscpp-step-0-installation)
- [Visual Studio에서 CMake 사용](https://learn.microsoft.com/ko-kr/cpp/build/cmake-projects-in-visual-studio)
- [Qt의 Windows 지원 환경](https://doc.qt.io/qt-6/windows.html)
- [Qt와 CMake 연결](https://doc.qt.io/qt-6/cmake-get-started.html)
