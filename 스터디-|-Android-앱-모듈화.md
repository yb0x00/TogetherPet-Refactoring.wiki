> ⭐ 공부 필요성
- MVVM 아키텍처를 따름에도 페이지 수가 증가함에 따라 더 나은 폴더 구조에 대한 고민이 있었음
- 멘토링을 통해 Multi Module이라는 키워드를 처음 알게됨
- 프로젝트 당시에 어떤 기준으로 분리 시킬지, 중복된 코드는 어떤 식으로 처리할지 답을 내리지 못해 배포 일정상 적용하지 못했음
- 이번 스터디를 통해서 Multi Module을 적용하여 폴더 구조를 정리하는 것이 목표임

***
> 📘 멀티 모듈
- 멀티 모듈
    - 유지 관리, 품질을 위해 코드베이스를 구조화하는 방법
    - 각 기능은 별도 모듈 형태로 구성
        - 관심사 분리 원칙 참고
            - [WIKI-Separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns)
        - 각 모듈 별로 소유자 설정 가능
        - 캡슐화
        - 테스트 용이
        - 일부 Gradle 기능으로 빌드 시간 단축을 기대할 수 있음
    - 노출 여부에 대한 인터페이스 속성 간편하게 설정 가능
    - App Bundle 고급 기능 사용 가능
        - [[Android Developers]Play Feature Delivery 개요](https://developer.android.com/guide/playcore/feature-delivery?hl=ko) 참고
            - 사용자는 앱을 실행하는 데 필요한 코드와 리소스만 다운로
  
- 고려사항
    - 세분화 수준 결정

- 참고자료  
    - [[Android Developers]앱 모듈화 가이드](https://developer.android.com/topic/modularization?hl=ko)
***
> 기능 모듈 적용하는 방법
- Play Feature Delivery 참고
    - 모듈을 추가로 삭제, 설치 할 수 있게 설정이 가능 -> 고려 대상!
1. Gradle 플러그인을 모듈의 build.gradle에 적용  
`plugins {
  id 'com.android.dynamic-feature'
}
`
2. android.dynamicFeatures 속성을 기본 모듈의 build.gradle 파일에 추가하여 기능 모듈이 기본 모듈에 표시되게 함  
`android {
    ...
    dynamicFeatures = [":dynamic_feature", ":dynamic_feature2"]
}`
3. [[Android Developers]코드 축소](https://developer.android.com/build/shrink-code?hl=ko#shrink-code) 설정은 불가, proguardFiles 속성을 사용해 각 기능 모듈 맞춤 ProGuard 규칙 설정 가능