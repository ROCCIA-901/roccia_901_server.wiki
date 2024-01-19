# GitHub 마일스톤 및 이슈 생성 단계별 가이드

## 마일스톤 설정하기

1. Issues 탭에서 Milestones 선택
<img width="1421" alt="image" src="https://github.com/ROCCIA-901/roccia_901_server/assets/74606041/ff26309e-89f7-48b8-936e-6379a6cf08cd"><br>


2. 개발할 내역 확인 후 마일스톤 선택
<img width="1420" alt="image" src="https://github.com/ROCCIA-901/roccia_901_server/assets/74606041/2f10f4ac-8481-40d0-9e3d-3837710ffd44"><br>

## 이슈 생성하기

1. `Create new issue` 또는 `New issue`

2. 사전에 생성된 이슈 템플릿 선택
<img width="1435" alt="image" src="https://github.com/ROCCIA-901/roccia_901_server/assets/74606041/c48e462f-cb00-4477-985c-392c1bcf8e0a"><br>

   - ⛔︎ Bug report: 버그 리포트 이슈 템플릿으로, 버그를 해결할 때 사용할 템플릿이다.
   - ✅ FEATURE: 기능 추가 이슈 템플릿으로, 기능 개발과 관련된 템플릿이다.
   - 📌 ETC template: 위 두 가지 상황을 제외한 모든 이슈는 해당 템플릿을 사용한다. (예: 테스트 코드 작성, 문서 수정, Swagger로 API 문서화 등)

<br>
3. 템플릿에 따라 이슈 상세 작성

예시엔 없지만 이슈의 제목 앞에는 해당 이슈의 특성이 들어날 수 있는 접두어를 붙인다.

- [FEAT]: 새로운 기능 추가
- [FIX]: 버그 수정
- [DOCS]: 문서 작업(예: README 업데이트)
- [STYLE]: 코드 스타일링 변경(기능이나 로직 변경 없음)
- [REFACTOR]: 코드 리팩토링(기능 변경 없음)
- [TEST]: 테스트 코드 추가, 수정
- [CHORE]: 기타 작업, 빌드 태스크 또는 패키지 매니저 설정 변경
- [PERF]: 성능 개선 관련 변경
- [CI]: CI 구성 파일 및 스크립트 변경

<img width="1422" alt="image" src="https://github.com/ROCCIA-901/roccia_901_server/assets/74606041/5a60d7f9-8b15-4268-85bf-cd0da20a5196"><br>
<br>
4. 생성된 이슈 확인
<img width="1421" alt="image" src="https://github.com/ROCCIA-901/roccia_901_server/assets/74606041/ca1dc9c9-5761-473a-8a35-628d6af34f2f"><br>

`#3`의 새로운 이슈가 생성됐다. 우측 하단의 Milestone 부분을 보면 선택한 마일스톤에 이슈가 정상적으로 할당된 것을 볼 수 있다. 하나의 이슈를 닫는 방법에는 두 가지가 있다.
- 하단의 Close issue 버튼을 누르기.
- 커밋 메세지의 하단 footer에 Issue Closing Keywords를 작성하기. (예시:  Fixed #3) 자세한 내용은 위키의 '[Git 커밋 메시지 컨벤션 가이드](https://github.com/ROCCIA-901/roccia_901_server/wiki/Git-%EC%BB%A4%EB%B0%8B-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%BB%A8%EB%B2%A4%EC%85%98-%EA%B0%80%EC%9D%B4%EB%93%9C)'를 통해 확인한다.

<br>
참고로 커밋 중 footer에 Issue Closing Keywords가 하나라도 존재하면, master 브랜치에 병합될 시 이슈가 닫힌다. 따라서 한 가지 예로, `회원가입 기능 테스트 관련 이슈`를 생성했다고 가정하자. 테스트에는 성공 상황과 여러 예외 상황에 대한 테스트가 진행될 수 있다. 각 테스트 코드를 작성 후 'tese: ~" 포맷으로 커밋 메세지를 작성한다. 하나의 기능에 대한 마지막 커밋의 footer에는 Issue Closing Keywords를 작성하자. (예시:  Fixed #3) 이후 master 브랜치에 병합 시 이슈는 자동으로 닫힌다. 실수로 누락한 경우는 수동으로 닫는다.

## 정리
하나의 기능 개발 순서를 정리를 해보자면, 한가지 마일스톤에는 여러개의 이슈가 속할 수 있다.(이슈를 개별적으로 생성할 수도 있지만, 마일스톤 내부에서 생성한 이유는 좀 더 체계적인 프로젝트 관리를 위함이다. bug issue 같은 경우는 마일스톤에 없기 때문에 따로 생성해야 한다.) 마일스톤을 선택 후 이슈를 생성한다. 생성된 이슈 번호를 참고해 새로운 브랜치를 생성한다.(이와 관련된 내용은 [해당 링크](https://github.com/ROCCIA-901/roccia_901_server/wiki/GitHub-Flow%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%9C-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%A7%84%ED%96%89-%EB%B0%A9%EB%B2%95)를 참고한다.) 기능 개발의 마지막 커밋의 footer에 Issue Closing Keywords를 포함시킨다. 한 가지 기능 개발이 끝날 시 브랜치를 master 브랜치로 병합한다. 이슈가 닫혔는지 확인하고, 닫히지 않았으면 수동으로 닫으며 특이사항이 있으면 Comment를 남긴다.

