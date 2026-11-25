---
title: Mimalloc 적용하기
description: ""
date: 2026-11-25T22:13:38+09:00
updated: 2026-11-25T22:35:17+09:00
draft: true
tags: []
---
## mimalloc

https://github.com/microsoft/mimalloc/releases/tag/v2.5.4

  

### 빌드하기 (dll 버전으로)

https://microsoft.github.io/mimalloc/build.html

  

Open ide/vs2022/mimalloc.sln in Visual Studio 2022 and build. The mimalloc-lib project builds a static library (in out/msvc-x64), while the mimalloc-override-dll project builds a DLL for overriding malloc in the entire program.

  

-> 프로그램 전체에서(라이브러리 포함) 해당 allocator를 쓰게 만들 것이므로  mimalloc-override-dll 구성으로 빌드한다.

-> 그냥 mimalloc-lib 은 정적 라이브러리 빌드

  
  
### 환경설정

참고: https://microsoft.github.io/mimalloc/overrides.html

https://learn.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp?view=msvc-170

1. 빌드한 결과물들을 프로젝트 의존성 path에 적절히 이동한다.

2. 프로젝트 설정에서 md/mdd 로 설정

3-1. 프로젝트 설정에서 mimalloc.dll.lib 을 추가 종속성으로 추가

3-2. mimalloc.dll이 가장 먼저 import 되도록 순서를 조정한다.

3-3. 링커-일반-추가 라이브러리 디렉터리에 mimalloc.dll.lib 이 위치한 경로를 추가한다
3-4. 나머지 dll들은 실행 파일과 같이 둡니다.
3-5. mimalloc.dll과 mimalloc-redirect.dll은 같은 위치에 있어야 한다.(의존성)

2. 프로그램 실행 시 mimalloc을 먼저 로드시켜 redirection 한다.

4-1. 링커-명령줄-추가옵션에 /include:mi_version (x64 기준), 저는 이걸로.

4-1-1. x86 이면, /include:_mi_version 를 입력한다.

4-2. main 함수에서 mi_version()을 호출한다.

4-3. 소스 파일에 #pragma comment(linker, "/include:mi_version") 를 추가한다.

5. 빌드하여 정상적으로 추가가 되었는지 확인.

6. 이 단계에서 지금까지 올바르게 따라가고 있는지 확인하려면 검증1, 검증2 문단 확인

7. c++ 프로젝트라면 <mimalloc-new-delete.h>를 인클루드하여 오버라이드 합니다.(new/delete 대체)

7-1. <mimalloc-new-delete.h> 는 소스파일 한 곳에서만 인클루드 되어야 합니다.(single(!) source file)
  
  

#### 검증1

mimalloc 소스의 bin 파일을 사용하여 검증을 진행합니다.(minject.exe)

1. 빌드한 프로그램(exe)를 cmd에서 아래 명령어를 돌린 뒤 mimalloc.dll이 리스트 첫번째에 위치하는지 확인합니다.

1-1. x64의 경우에는 cmd에서 `minject -l <my_exe> 실행

1-2. x86의 경우에는 cmd에서 `minject32 -l <my_exe> 실행

2. bin 파일을 my_exe로 가져와서 돌리는 게 좀 더 편함

  
  

Debug 경우
![[스크린샷 2026-11-25 221215.png]]

Release 경우
![[Pasted image 20261125221514.png]]
  



#### 검증2

redirect가 제대로 되었는지 확인.

1. 속성 -> 디버깅 -> 환경 -> MIMALLOC_VERBOSE=1  옵션 추가

2. 프로그램 실행 후, 출력 창에서 메세지 확인

3. mimalloc 관련 메세지들 중에서 mimalloc: malloc is redirected. 라는 문구가 있으면 redirected 동작.

4. 공식 문서에서도 나오는 것처럼 mt, mtd는 적용되지 않음. 타 라이브러리가 별도의 allocator를 사용 중이면 적용 안될 수도 있음.

  

#### 유의사항




