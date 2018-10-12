# 코틀린을 위한 유닛테스트. 

### 코틀린 장점 
- 간결함 : 간결한 표현으로 실수나 버그를 줄여준다. 
- 호환성 : 자바나 안드로이드와 완벽하게 호환된다. 
- 널 세이프티 : NPE 로 부터 자유로워질 수 있다.
- 강력한 IDE : IntelliJ 의 강력한 지원. 

### 설정
> 코틀린을 점차적으로 도입하는데 대해 테스트 코드로 시작하는 것이 매우 좋은 선택일 수 있다. 

```gradle
  testCompile 'org.jetbrains.kotlin:kotlin-stdlib:1.0.6'
  testCompile 'org.jetbrains.kotlin:kotlin-test-junit:1.0.6'
  testCompile "com.nhaarman:mockito-kotlin:1.1.0"
  testCompile 'org.amshove.kluent:kluent:1.14'
```

> [Kluent](https://markusamshove.github.io/Kluent/)는 Fluent Assertion 을 위한 코틀린 라이브러리다. 

