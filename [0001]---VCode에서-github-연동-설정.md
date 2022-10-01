# VScode에서 Github 연동

이 문서에서는 VScode에서 Github 저장소에 연결 후 코드를 업로드하는(`push`라고 함) 과정을 설명합니다.

1. Github에 가입후
1. 테스트용 저장소를 생성한 후
1. Vscode에서 원격 저장소에 연결한 다음
1. 코드를 업로드(push라고 함)해봅니다.

## 1. Github 계정 만들기

Github 계정이 있으면 section 2로 이동합니다.

## 2. Github에 저장소 생성

여기서는 Vscode에서 연결하기 위한 **새로운 저장소**를 만듭니다.

> 이미 존재하는 Github저장소를 내 PC에 내려받은 후 작업을 할 수도 있습니다(다른 문서에서 설명함)

테스트에 사용할 저장소를 생성합니다.

<img width="500" alt="pic001" src="https://user-images.githubusercontent.com/114559160/193184756-03e7471a-488e-4e46-bff3-670f09b4e69e.png">

[그림 01]

다음과 같이 맥락에 맞는 이름을 입력합니다.

<img width="500" alt="pic002" src="https://user-images.githubusercontent.com/114559160/193185341-384a04a7-b02f-4ce8-bede-13f95d067e92.png">

[그림 02]

- **Public**/Private - 불특정 다수에게 저장소를 공개할 것인지를 나타냄 (Public 선택)
- Add a README file - 저장소를 설명하는 마크다운 페이지를 자동으로 만들 것인지 나타냄.(체크 해제)
- Add .gitignore - 이 파일에 적힌 디렉토리 경로나 파일들은 git에서 이력을 추적, 관리하지 않습니다. VScode에서 프로젝트를 만들면 자동으로 생성되므로 필요없음(None으로 선택)
- License - 일단 선택 안해도 됨.

`Create Repository`를 누르면 다음과 같이 저장소가 생성된 화면이 나옵니다.

<img width="600" alt="pic003" src="https://user-images.githubusercontent.com/114559160/193186892-bfef593a-0971-4223-b97d-eb93b89c3cee.png">

[그림 03]

- 새로운 저장소라서 내용이 없음.
- 위처럼 내 PC에서 어떻게 연동할 수 있는지 설명 문서가 나옵니다.

이제 vscode에서 github에 생성한 저장소에 코드를 업로드하기 위한(commit + push) 설정을 추가합니다.

## 3. VScode 에서 연결

여기서는 Git SCM과 VScode가 설치되었다고 가정합니다.

> Git SCM 을 설치하지 않았다면 [https://git-scm.com/](https://git-scm.com/)에서 설치함.
> VScode가 설치되지 않았다면 [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)에서 다운로드한 후 설치함.

### 3.1. 로컬에서 프로젝트 준비

아래와 같은 vue 프로젝트를 github의 저장소에 업로드하려고 합니다.

<img width="380" alt="pic004" src="https://user-images.githubusercontent.com/114559160/193190082-84aba0b6-6612-4b40-87ee-726282dc8302.png">

[그림 04]

> 편의상 **업로드**라고 썼으나, 공식 용어로는 **commit** 과 **push**를 한다고 말합니다.

> commit - 작업한 후 변경 이력(파일 생성, 수정, 삭제)을 내 PC에 저장함

> push - 연결된 중앙저장소(여기서는 위에서 만든 github 저장소)에 내 PC의 변경 이력(commit들)을 업로드함

## 3.1. .gitignore 파일

앞에 점(.)이 붙은 파일이름임(오타 아님).

리눅스 계열에서는 파일 이름 맨 앞에 점(.)이 붙어있으면 **_숨김파일_**로 처리합니다.

`.gitignore` 파일은 맥락상 소스코드가 아니기때문에 저장소에서 이력을 관리할 필요가 없는 파일들을 써넣는 곳입니다.

- 특정 편집기 실행에 사용되는 설정 파일들
- 배포를 위해 따로 만든 스크립트 및 키값이나 비밀번호가 담긴 민감한 파일들
- 개인적인 메모나 요약들을 정리한 문서

`.gitignore`에 적힌 디렉토리나 파일들은 수정하거나 삭제해도 변경 이력을 알려주지 않습니다.

> [그림 04]에서는 `node_modules`라는 디렉토리가 git에서 관리할 필요가 없는 대상입니다. 이 파일의 경로가 `.gitignore`에 적혀있습니다.

## 3.3. commit 하기

편집기 왼쪽에 **Source Control** 아이콘을 클릭하면 다음 그림처럼 commit할 수 있는 파일 목록이 보입니다.

<img width="380" alt="pic005" src="https://user-images.githubusercontent.com/114559160/193190889-8560ef80-db46-45b4-a948-0a9b7c394805.png">

[그림 05]

### 3.3.1 Changes

git에서 이력을 추적하는 파일들의 변경 형태가 오른쪽에 알파벳으로 표시됩니다.

[그림 05]에서는 현재 모든 파일 오른쪽에 **U** 가 나타납니다.

- **U** - git에 등록되지 않은 새로운 파일이 나타났음.

<img width="750" alt="pic006" src="https://user-images.githubusercontent.com/114559160/193192007-6bf1fc76-dde9-4e38-affa-1a05c6dab40a.png">

[그림 06]

위 그림에서 main.js 파일 옆에 더하기[+]를 클릭합니다.

이제 **Changes** 목록 위에 아래 그림처럼 **Staged Changes** 가 나타납니다.

<img width="750" alt="pic007" src="https://user-images.githubusercontent.com/114559160/193192362-dda0aa12-a4e7-4b20-9507-ce96a9540dc0.png">

[그림 07]

### 3.3.2. Staged Changes

**Changes**는 현재 변경 이력이 발생한 파일들을 나타냅니다.

**Staged Changes**는 [그림 07]에서 **_Commit_** 을 누를때 이력을 저장할 파일들을 나타냅니다.

- changes - 마트에 진열된 다양한 물건들
- Staged Changes - 장바구니에 담은 물건들
- Commit - 물건을 결제함

> 실제로 작업을 하다보면 요구사항A를 코딩하다가 요구사항B를 먼저 구현해야할 때가 있음. 또 요구사항B를 구현하다보니 버그C를 고치게 됨. 이렇게 변경이력(Changes)에 세가지 작업 내용이 전부 들어있게 됩니다.

> 이런 경우 각 작업에 해당하는 변경이력을 **Staged Changes**에 올려둔 후 논리적인 단위로 commit을 합니다.

> 근데 실제로는 다 때려넣고 한 번에 commit하기도 함(귀찮아서)

### 3.3.3. commit 하기

테스트 삼아 커밋할 대상(staged changes)에 main.js 파일을 올려뒀습니다.

간단히 커밋 메세지를 입력 후 **commit** 버튼을 누릅니다.

<img width="380" alt="pic008" src="https://user-images.githubusercontent.com/114559160/193193983-78706f62-be22-40bd-9ce4-90edbab3068d.png">

[그림 08]

- 메세지는 간단히 내용만 적을 수도 있고 제목/본문으로 나눠서 적을 수도 있음.
- 제목 본문 형식을 입력할때는 중간에 빈 줄을 입력합니다.
- 커밋은 버튼을 누르거나 상단 [v]를 누르면 됨
- 커밋 대상은 `Staged Changes`입니다. 밑에 있는 `Changes`는 커밋 안됨.

### 3.3.4. committer 정보 설정

커밋 버튼을 누르면 다음과 같은 팝업이 나올 수 있습니다.

<img width="440" alt="pic009" src="https://user-images.githubusercontent.com/114559160/193194451-21977f1a-ba85-4da2-96a1-0f025160b601.png">

[그림 09]

> 위와같은 팝업이 나오지 않고 커밋이 되면 다음 섹션으로 넘어가도 됨

커밋을 만들때마다 커밋한 사람의 정보가 필요합니다.

따로 설정한 커미터 정보가 없으면 위와같이 커밋 메세지에 기록할 사용자 정보를 입력하라고 나옵니다.

Github에 가입할때 사용한

- 이메일 - gegoori@gmail.com
- 사용자 이름 - 개굴이

...을 각자 준비합니다.

Vscode에서 터미널을 열어줌

- 메뉴에서 > View > Terminal 클릭
- 또는 **Ctrl+`**(백팃이라고 함, 탭 키위에 있음) 누름

터미널에서 사용자 이름과 이메일을 설정해 줍니다.

```
$ git config --global user.name 개굴이
```

- 커밋 메세지에 보여질 이름
- 이름에 공백이 포함되는 경우(외국 애들) 쌍따옴표로 묶어줍니다.

```
$ git config --global user.email gegoori@gmail.com
```

설정이 잘 되었는지 다음과 같이 확인해봅니다.

```
$ git config --list --global
user.email=gegoori@gmail.com
user.name=개굴이

$
```

다시 섹션 3.3.3. 으로 돌아가서 커밋을 합니다.

## 3.4. 원격 저장소 등록

위에서 생성한 commit은 현재 내 PC에만 저장된 상태입니다.

```
프로젝트 폴더에서 숨김 파일 보기를 체크하면 .git이라는 설정 폴더가 나타남.
이곳 어딘가에 커밋들이 담겨있습니다.
```

이제 내 PC에서 쌓여있는 커밋들을 섹션2에서 준비한 저장소에 업로드하려고 합니다.

> 이 과정을 push라고 함(공식 용어)

여러 사람이 함께 작업하는 경우 각자의 PC에 커밋들이 쌓일테고 변경 이력들을 한군데 모아둬야 다른 사람들이 내려받을 수 있습니다. 이러한 저장소를 **중앙 저장소**라고 부르는 경우가 많습니다.

그리고 이러한 중앙 저장소를 git에서 설정할때에는 관행적으로 **_origin_**이라고 이름을 붙입니다(관행적으로 붙여줌. 꼭 origin이라고 정할 필요는 없음)

### 3.4.1. Add remote

여기서 `remote`는

- 내 커밋을 push하거나
- 다른 사람의 push한 커밋을 내려받을(fetch라고 함, 공식용어)

저장소를 의미합니다.

내 PC의 커밋을 올릴 위치를 정해주기 위해 아래 그림과 같이 `Add Remote...` 메뉴를 클릭합니다.

<img width="580" alt="pic010" src="https://user-images.githubusercontent.com/114559160/193198959-c0a24e38-c58c-45c6-a95c-e0d8b775c5d2.png">

[그림 10] 원격 저장소 추가하기

아래와 같이 저장소의 url을 물어봅니다.

<img width="480" alt="pic011" src="https://user-images.githubusercontent.com/114559160/193198962-2f92d52e-c62f-4925-926c-eec6efa93334.png">

[그림 11] 저장소 경로를 입력 후 엔터

섹션2의 [그림 03]에서 `https` 오른쪽에 있는 저장소 경로를 복사한 후 [그림 11]처럼 붙여넣은 후 **엔터**를 입력합니다.

다음과 같이 방금 입력한 저장소에 적절한 이름을 입력하라고 나옵니다.

<img width="480" alt="pic012" src="https://user-images.githubusercontent.com/114559160/193198963-4ed13fdd-1d4e-4903-a0a9-4b58e6742086.png">

[그림 12] 이 저장소의 이름을 입력하시오.

관행적으로 `origin`이라고 붙입니다.

엔터를 눌러서 원격 저장소 위치를 등록했습니다.

## 3.5. Push

이제 아래와 같이 현재 쌓여있는 1개의 커밋을 원격 저장소에 push(업로드)합니다.

<img width="480" alt="pic013" src="https://user-images.githubusercontent.com/114559160/193198964-f0eec731-b6ac-463f-83fe-4925287f164e.png">

[그림 13] 원격 저장소에 대응하는 branch가 없으니 새로 만들어야 함

섹션2에서 새로운 저장소를 만들었기때문에 아무것도 없는 상태입니다. 다음과 같이 브랜치를 만든다는 팝업이 뜹니다.

<img width="550" alt="pic014" src="https://user-images.githubusercontent.com/114559160/193198966-9a41003c-f29f-4cc3-99be-3188bf4a1e6a.png">

[그림 14] 원격 저장소는 비어있어서 브랜치를 만들어야 함

### 3.5.1. 인증 과정

OK 를 누르면 아래와 같은 인증 화면이 나올 수 있습니다.

<img width="420" alt="pic015" src="https://user-images.githubusercontent.com/114559160/193198967-ab511145-531b-496a-be1d-8b8b852e6c2b.png">

[그림 15] 작업을 편하게 하려면 github에 로그인 한 번만 해달라

commit을 push하는건 원격 저장소에 파일을 업로드하는 것과 마찬가지이므로 아무나 업로드할 수 없습니다.

별도의 인증 과정이 없으면 다음과 같은 동작을 매번 반복해야 합니다.

```
1. Vscode에서 코드를 수정 후 commit을 만들고
2. 이메일과 비번을 입력 후
3. push를 해야 함
```

- 2번에서 push할때마다 이메일/비번 넣는게 매우 귀찮다!

그래서 [그림 15]에서 한번 인증을 한 후에 VScode 인증 정보를 보관해두면 [그림 13]에서처럼 push를 할때 인증 정보를 이용해서 곧바로 저장소에 commit을 push합니다.

> 인증 정보는 `Git Credential Manager`라는 별도의 애플리케이션에서 관리합니다. 현재 과정에서는 표면적으로 드러나지 않음(vscode가 인증 등록을 뒤에서 해줌).

이제 [그림 15]에서 **Sign in with your browser** 를 클릭하면 브라우저에 다음과 같은 인증 화면이 나타납니다.

<img width="360" alt="pic016" src="https://user-images.githubusercontent.com/114559160/193202305-ed9f51f4-1f3c-45f6-8476-119a6155e325.png">

[그림 16] 여기서 로그인 한 번만 해주자

Github 계정으로 로그인을 해줍니다.

로그인에 성공하면 [그림 16]에서 브라우저에 빈 화면이 나타납니다.(이미 인증이 끝났다는 뜻)

이제 [그림 13]에서 push가 성공했는지 섹션2에서 만들었던 github 저장소에 접속해봅니다.

<img width="570" alt="pic017" src="https://user-images.githubusercontent.com/114559160/193204283-db12dd65-64bd-4f0a-bec4-cb49aa917415.png">

[그림 17] 방금 push한 1개의 커밋

이제 커밋 후 원격 저장소에 push하면 곧바로 저장소에 반영됩니다.
