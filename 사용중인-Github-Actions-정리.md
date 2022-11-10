### 현재 사용중인 Actions
- [add-to-project](https://github.com/apple-developer-academy-community/swift-programming/blob/main/.github/workflows/add-to-project.yml)

  Label 과 Pull Request에 자동으로 Project를 태깅해준다.
### 시행착오
- 테스트 하는 과정에서 지속적으로 아래 오류가 발생하였음.
  <img width="846" alt="image" src="https://user-images.githubusercontent.com/57349859/201105320-94d16265-9dd5-48e5-b1bb-eca811eaa4df.png">

### 결론
- Actions 제작자의 PR을 참고함. 
    - 문제가 있는걸 수정했으나 아직 최신 버전 release가 되지 않았다고함.
    - 아래 내용대로 수정하면 정상작동하겠지만 최신 버전이 release 되면 반영하는거로 결정.

      (uses: actions/add-to-project@51e172a520b4925f1909cbd44f0e991607db88a9 로 변경하면 됨)
    - 다음 PR을 참고바람. (Update @actions/core to 1.10.0 [#231](https://github.com/actions/add-to-project/pull/231))
