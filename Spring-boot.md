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

### first your spring project ( gradle 버전으로 추가할 것. )

```java
import org.springframework.boot.*;
import org.springframework.boot.autoconfigure.*; 
import org.springframework.web.bind.annotation.*;
@RestController 
@EnableAutoConfiguration 
public class Example {
        @RequestMapping("/")
        String home() {
            return "Hello World!";
        }
        public static void main(String[] args) throws Exception { 
            SpringApplication.run(Example.class, args);
        } 
}
```
> Maven 은 컴파일 디펄트 폴더로 src/main/java 를 사용하기 때문에 위 코드는 src/main/java/Example.java 에 위치하면 된다. 

- @RestController / @RequestMapping
    - 클래스 어노테이션으로 @RestCotroller 를 추가하였는데, 가독성과 스프링에게 해당 클래스가 RestController 라는 힌트를 제공한다. ( 웹에서는 @Controller 를 사용한다 )
    - @RequestMapping("/") 은 라우팅 어노태이션으로 HTTP 리퀘스트의 경로와 메소드를 매핑한다. 
> @RestController 는 request 요청자에게 결과 스트링을 직접 돌려주는 것을 지시한다. 

- @EnableAutoConfiguration 은 사용자가 추가한 jar 디펜던시를 기반으로 스프링의 구성을 할수 있도록 지시한다. 
> 스타터들을 위해 AutoConfiguration 은 설계되었다. 

- main method
    - main() 메소드는 자바의 엔트리 포인트를 따르는 표준 메소드로서 스프링부트의 SpringApplication 클래스에 run 메소드를 호출하여 시작한다. 
    - 주요 스프링 컴포넌트인 SpringApplication 에게 알리기 위하여 run 메소드에 Example.claa 를 아규먼트로 넘겨야 한다. 

