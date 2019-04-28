* redux thunk
  - ajax를 사용할 때는 거의 필수
  - actions(i.e. `sentText`)가 function object를 리턴하더라도 처리할 수 있게 해준다..? 코드를 좀 더 functional style로 쓸 수 있게 도와주는 helper

* js {id, text} ... dictionary comprehension??

* event loop architecture가 대세; 각 분야(UI, network, ...) 별로 event loop architecture의 specification이 정의해나가고 있다(project reactor, ...); 각각의 spec마다 구현체 library 등이 다양하게 만들어지고 있다 (spring webflux, ...)
  - reactive streams (specification) 읽어보자 https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.2/README.md
  - 기존 MVC servlet stack은 tomcat 등을 주로 썼으나, reactive stack은 netty 등을 사용
    - https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html
* gradle, spring boot
* redux의 specification은 flux라고 https://haruair.github.io/flux/docs/overview.html
* java classpath https://opentutorials.org/module/516/5527
* https://developer.github.com/apps/building-oauth-apps/
* axios: javascript에서 ajax call 할 때 주로 쓰는 library. jquery가 너무 무거워서 이걸 쓰는 경향이 많아짐.
* javascript import 원리
* jwt
* client에서 websocket session이 살아있는지는 어떻게 확인하는가? (구글링 해도 안 나오는 내용 ㅠㅠ)
  - 일단 websocket 기본지식 https://d2.naver.com/helloworld/1336
* osi layer3의 IP table (=routing table) http://www.scs.stanford.edu/10au-cs144/notes/
* redux의 dynamic(동적) state binding: https://reactjs.org/docs/context.html#when-to-use-context

### 설치 및 실행
* intelliJ 설치
  - gradle은 자동 설치됨
  - Edit Configurations > Add New Configuration > Application
    - Main class, Working directory, Use classpath of module 설정
  - File > Settings > Build, Execution, Deployment > Compiler > Annotation Processs
    - Enable annotation processing에 체크
* mongodb는 PC에 적절히 설치, mongod 띄워두기
* npm, webpack 설치
```shell
# npm은 apt나 brew 등으로 설치
cd mychat/client
npm install
#npm install babel-loader@next  # https://github.com/FormidableLabs/spectacle/issues/522
npm run dev
```
