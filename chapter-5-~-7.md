### 1팀 질문 리스트 공유
> 참가자: 아키, 파랑, 렉스, 연로그, 레오

1. @Component vs @Repository vs @Controller vs @Service  
➕ 문서 자동화 라이브러리에서 해당 어노테이션을 이용하기도 함

2. application 내에서 싱글톤으로 관리하는 파일들을 @Component로 만들어서 관리해도 괜찮은가?

3. 프로토타입 빈은 왜 쓸까?  
👉 의존 관계를 편하게 하기 위해. 순수 자바 코드로도 해결할 수 있는 부분이기도 해서 실무에서 자주 사용하지는 않는 듯

4. 왜 @EnableAspectJAutoProxy를 안붙여도 돌아갈까?  
👉 spring-boot-starter-aop 의존성 있으면 @EnableAspectJAutoProxy가 자동으로 설정해준다.