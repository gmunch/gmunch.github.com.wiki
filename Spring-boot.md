### Introducing Spring Boot
스프링부트는 스프링을 기반으로하는 어플리케이션을 stand-alone 형태로 쉽게 실행가능한 형태로 만들 수 있게 해준다. 
스프링 플랫폼과 서드파티 라이브러리들을 최소한의 설정과 노력으로 사용할 수 있도록 했다. 
스프링부트로 만들어진 자바 애플리케이션은 java -jar 나 war 배포를 통해 시작할 수 있고 명령프롬프트에서 스프링 스크립트를 통해 실행할 수 있다. 

### System Requirements 
Spring Boot 2.0.5 는 Java8 또는 Java 9 와 Spring Framework 5.0.9 나 그 상위 버전이 필요하다. 
Build Tool 로는 Maven 3.2+ 또는 Gradle 4.x 가 필요하다. 

### Servlet Containers 
스프링부트는 Tomcat / Jetty / Undertow 를 지원한다. 
> Servlet 3.1+ 호환 가능한 컨테이너를 스프링부트 애플리케이션에 배포할 수 있다. 

### Gradle Installation 
Spring Boot 는 gradle 4와 호환이 가능하고 Gradle 을 설치 또는 Gradle Wrapper 를 통해 가능하다. 
아래 build.gradle file 을 참고한다. 

```gradle
plugins {
        id 'org.springframework.boot' version '2.0.5.RELEASE'
        id 'java'
}

jar {
        baseName = 'myproject'
        version =  '0.0.1-SNAPSHOT'
}


repositories {
        jcenter()
}

dependencies {
        compile("org.springframework.boot:spring-boot-starter-web")
        testCompile("org.springframework.boot:spring-boot-starter-test")
}
```

