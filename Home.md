![logo](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F90a5e098-dce9-443a-a280-7e460669bdb9%2Fimage.png?table=block&id=6022e379-172b-43cc-898e-3a89bd406dfb&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1420&userId=&cache=v2)
## 📃 서비스 소개 (FQS)

*많은 트래픽을 받아야 하는 서비스를 개발할 때,
개발자가 대기열에 대한 고민을 덜하게 되면 개발에 더 집중 할 수 있지 않을까 ?*
<p><strong>대기열 고민은 저희가 하겠습니다 !</strong></p>
<p><strong>FQS는 대규모 트래픽 처리가 가능한 대기열 기능을 제공해주는 B2B SaaS 플랫폼입니다.</strong></p>
<p><strong>Flexible Queue Service</strong> 는 <strong>대기열 서비스</strong>를 사용하는 <strong>개발자들에게</strong> <strong>유연한 대기열 관리</strong>를
제공하고자 하는 목표를 담은 이름입니다.</p>

## 🏆 서비스의 목표

![logo-small](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F5e1230b7-f3d3-4e9d-8c9c-1e2ac36847b6%2Fimage.png?table=block&id=4a56d577-a652-44fc-9517-a35c9a381a4e&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=380&userId=&cache=v2)

<ul>
<li><strong>티켓팅</strong>과 같은 대규모의 트래픽이 몰리는 도메인을 개발하는 <strong>개발자를 대상</strong>으로 합니다.</li>
<li>편리한 대기열 서비스를 백앤드 개발자에게  <a href="https://github.com/kimgunwooo/FQS-sdk">**라이브러리</a>** 형태로 제공합니다.
</ul>
<h2>🖼 인프라 설계도</h2>

![](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2Fa934b857-3745-4a5c-8f89-7f528f52301b%2Fimage.png?table=block&id=24cafc37-ba15-4b34-adc0-97cc5486f019&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1420&userId=&cache=v2)

<h2>👨‍💻 서비스 주요 기능</h2>
<ul>
<li>
<p><strong>AWS IAM 정책의 회원 체계</strong></p>

![](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2Fdb356857-1915-470d-ab41-e330bc787a5c%2Fimage.png?table=block&id=bb507868-69fe-4a8f-a3a1-415f243f69f8&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=2000&userId=&cache=v2)

<ul>
<li>AWS의 회원체계를 벤치마킹하여 Root 사용자와 IAM 사용자로 로그인이 가능합니다.</li>
<li>Root 사용자는 IAM계정을 생성 및 조회할 수 있습니다.</li>
</ul>
</li>
<li>
<p><strong>인스턴스 동적 생성과 동적 라우팅</strong></p>

![dynamic-instance](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2Fcaf68edc-5cd9-49d9-b11b-628b495bbb94%2Fimage.png?table=block&id=49657329-55e2-4a80-a223-b2d253446597&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1280&userId=&cache=v2)

<ul>
<li>DooD(Docker Out Of Docker) 를 활용하여 인스턴스를 동적으로 생성 후,
각 사용자별로 최대한 독립된 환경을 제공합니다.</li>
<li>라우팅 정보를 별도의 DB 에서 관리해 각 대기열 애플리케이션의 상태 변화 시에
DB 의 라우팅 정보를 수정하고, Gateway 라우팅 정보를 갱신합니다.</li>
</ul>
</li>
<li>
<p><strong>대기열 서비스 제공</strong></p>

![queue](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F53540dc5-f456-43d0-b3d6-9b7b4f843554%2Fimage.png?table=block&id=cb9a379d-04b1-40c5-a4ce-0a48de8936b0&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1280&userId=&cache=v2)

<ul>
<li>대기열 생성 및 추가, 삭제 기능을 제공해서 개발자의 대기열에 대한 고민을 줄여줍니다.</li>
<li>본인 순서 조회를 통해 최종 사용자에게 대기순서를 제공할 수 있습니다.</li>
</ul>
</li>
<li>
<p><strong>Replay</strong></p>

![replay-1](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F76cf25f7-f021-443b-bc92-acdcfb82454a%2Fimage.png?table=block&id=f16b258c-61c4-4bc4-8935-ea78dae76859&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1280&userId=&cache=v2)

![replay-2](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F65a109b5-1b14-4ed4-b698-2a58f59b635c%2Fimage.png?table=block&id=ce24af2e-83f8-4d73-97ec-3421239c6118&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1280&userId=&cache=v2)

<ul>
<li>예기지 못한 문제로 대기열 정보를 관리하고 있는 Redis 가 중단되었을 때 복구가 가능합니다.</li>
<li>대기열의 특정 시점의 상태를 재현해 제공합니다.</li>
</ul>
</li>
<li>
<p><a href="https://github.com/kimgunwooo/FQS-sdk">**SDK</a> 지원**</p>
<ul>
<li>
<p>sdk docs 스크린샷</p>
<ul>
<li>사진 클릭시 크게 보실 수 있습니다😁</li>
</ul>

![library-1](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2Fcb9506c7-8569-4eaf-afad-84d7154a37ec%2Fimage.png?table=block&id=fd220653-a89d-4c4e-907d-b57f31aa78ad&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1230&userId=&cache=v2)

</li>
<li>
<p>프로젝트 적용에 용이하게 서비스 SDK를 지원합니다.</p>
</li>
<li>
<p>SDK 형태로 서비스를 제공하여 단순히 메소드 호출만으로 기능 구현이 가능합니다.</p>
</li>
<li>
<p>기본 사용법에 대한 문서를 제공하여 쉽게 사용이 가능합니다.</p>
</li>
<li>
<p>서비스 버전이 업그레이드 되면 SDK 업데이트를 통해 쉬운 유지보수가 가능합니다.
</p>
</li>
</ul>
</li>
</ul>
<h2>🖥 적용 기술</h2>

<ul>
<li><strong>BackEnd</strong>
<ul>
<li>Java 17</li>
<li>SpringBoot, Spring Cloud, Spring Data JPA</li>
<li>WebMVC &amp; WebFlux</li>
</ul>
</li>
<li><strong>Cache</strong>
<ul>
<li>Redis</li>
</ul>
</li>
<li><strong>DataBase</strong>
<ul>
<li>RDS ( MySQL )</li>
</ul>
</li>
<li><strong>MessageBroker</strong>
<ul>
<li>Kafka</li>
</ul>
</li>
<li><strong>Test</strong>
<ul>
<li>Jmeter, Postman</li>
</ul>
</li>
<li><strong>Infra &amp; Deploy</strong>
<ul>
<li>AWS (VPC, EC2, ALB, RDS, NAT Gateway, Endpoint)</li>
<li>Docker, Docker-compose</li>
<li>Jitpack</li>
</ul>
</li>
</ul>
<h2>✔ 기술적 의사결정</h2>
<blockquote>
<p><strong>Redis</strong></p>
</blockquote>
<ul>
<li>Redis는 메모리 기반으로 데이터를 저장하고 빠른 I/O 싱글스레드 기반으로 동작하여 순서가 보장됩니다.
→ 단기간에 다수의 입출력이 일어나고 순서보장이 필요한 대기열 서비스에 적합합니다.
</li>
</ul>
<blockquote>
<p><strong>Kafka</strong></p>
</blockquote>
<ul>
<li>Kafka 는 데이터를 디스크에 로그 형태로 관리해 순차적 읽기, 쓰기 성능에 최적화 되어있기 때문에 이벤트를 저장하고 읽어오는 데에 적합하고, 순서보장, 비휘발성의 강점을 가지고 있어 Event Store로 적합합니다.
</li>
</ul>
<blockquote>
<p><strong>Kafka Streams</strong></p>
</blockquote>
<ul>
<li>Kafka Stream 는 실시간 데이터 스트리밍 처리를 지원하기 때문에 Event Store 로 발송되는 메세지들의 대기열 별 관리를 위해 별도의 토픽으로 메세지를 전송하는데 편리하고 상태 관리, 다양한 데이터 처리 기능(조인, 집계 등)으로 확장이 용이합니다.
</li>
</ul>
<blockquote>
<p><strong>Spring Webflux</strong></p>
</blockquote>
<ul>
<li>단기간 많은 부하가 발생될 수 있는 대기열의 특성상 비동기 처리가 중요했고, 이에 특화되어있는 Webflux를 부하가 발생되는 각 서비스에 적용했습니다.
</li>
</ul>
<blockquote>
<p><strong>Docker</strong></p>
</blockquote>
<ul>
<li>인스턴스를 동적으로 생성하는 과정에서 배포환경에서도 쉽게 동작할 수 있도록 Docker를 사용했습니다. Docker Out Of Docker를 활용해 보안 문제를 최소화하였고, 각 서비스에 맞게 환경 변수를 주입할 수 있어서 좋은 선택이였다고 생각합니다. 또한 추후 k8s 로 리팩토링할 여지를 남겨놓았습니다.
</li>
</ul>
<h2>🛸 성능(부하) 테스트 결과</h2>
<ul>
<li>
<p><strong>요약 표</strong></p>

![test-1](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2Fa10f70bd-9491-4a52-b508-25046bfea7ce%2F%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-10-22_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_6.58.45.png?table=block&id=37f73226-3a8f-4ec5-99a5-4e5e41d342f0&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1280&userId=&cache=v2)

<ul>
<li><strong>처리량(초당)</strong>
<ul>
<li>목표 : 2000건</li>
<li>결과 : <strong>≒ 4200건</strong></li>
</ul>
</li>
<li><strong>에러율</strong>
<ul>
<li>목표 : 0%</li>
<li>결과 : <strong>0%</strong></li>
</ul>
</li>
<li><strong>최대 처리시간</strong>
<ul>
<li>목표 : 3초</li>
<li>결과 :  <strong>2.968초</strong>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<ul>
<li>
<p><strong>응답속도 그래프</strong></p>

![test-2](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F9d784a81-9238-4915-9ccc-62647710aae7%2F%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-10-22_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_6.57.47.png?table=block&id=68a8acfe-4817-4985-9c67-fefa6fa03cbb&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=1280&userId=&cache=v2)

<ul>
<li><strong>응답속도</strong>
<ul>
<li>목표 :  1초</li>
<li>결과 : <strong>≒ 0.9초</strong>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>🔥 트러블슈팅</h2>
<ul>
<li>
<p><strong>Create Dynamic Instance (동적 인스턴스 생성)</strong></p>
<ul>
<li><strong>문제</strong>
<ul>
<li>서비스 정책이 <strong>Kafka 토픽 동적 생성</strong>에서 <strong>대기열 서버</strong>와 대기열 환경인 <strong>Redis</strong> 쌍을 <strong>동적</strong>으로 띄워줘야 하는 상황이 발생했습니다.
</li>
</ul>
</li>
</ul>

<ul>
<li><strong>연구</strong>
<ol>
<li><strong>Docker</strong>
<ul>
<li>장점
<ul>
<li><strong>비교적 낮은 러닝커브</strong>입니다.</li>
<li>환경변수 주입을 통한 여러 <strong>유연한 처리</strong>가 가능합니다.</li>
</ul>
</li>
<li>단점
<ul>
<li>한 서버내에서 자원을 공유하기에 완전히 독립된 환경을 제공할 수 없습니다.</li>
</ul>
</li>
</ul>
</li>
<li><strong>EC2</strong>
<ul>
<li>장점
<ul>
<li>사용자마다 <strong>완전히 독립된 환경</strong>을 제공할 수 있습니다.</li>
</ul>
</li>
<li>단점
<ul>
<li>SDK 를 제공하지만, 많은 레퍼런스는 존재하지 않습니다.</li>
<li>높은 비용이 부과될 것으로 예상됩니다.</li>
</ul>
</li>
</ul>
</li>
<li><strong>Kubernetes</strong>
<ul>
<li>장점
<ul>
<li>Spring 대기열 서버와 Redis를 Pod 단위로 관리할 수 있기 때문에 편리합니다.</li>
<li>Port 번호 할당에 대한 문제를 생각하지 않아도 됩니다. (자동 관리)</li>
<li>Pod 별 오토 스케일링이나 라우팅 문제에 대한 해결을 제공하고 있기에 컨테이너 관리가 수월합니다.</li>
</ul>
</li>
<li>단점
<ul>
<li>기존 Spring-Cloud-Eureka, Gateway 를 사용하고 있는 개발 환경에서 k8s를 도입하기에 서비스 디스커버리 통합이 필요했습니다. 하지만, 러닝커브가 너무 높기 때문에 시도할 엄두가 나지 않았습니다.
</li>
</ul>
</li>
</ul>
</li>
</ol>
</li>
</ul>
<ul>
<li><strong>해결</strong>
<ul>
<li>결국 <strong>Docker</strong>를 사용한 방법을 선택했습니다.
<ul>
<li><strong>Docker-Compose</strong> 이용하는 방법
<ul>
<li>docker-compose를 사용하면 spring(대기열 서버) - redis(대기열) 인스턴스를 한 파일 내에서 작성할 수 있고, 하나의 서비스로 정의하고 구성해 묶음으로 관리할 수 있습니다.</li>
<li>하지만, 매번 yml 파일을 작성해줘야 하는 번거로움이 있었고, 대기열 이름을 prefix로 사용해 spring-redis 쌍을 관리할 수 있었기에 cli를 통해 docker run 을 이용하기로 결정했습니다.</li>
</ul>
</li>
<li><strong>DinD or DooD</strong> 를 이용하는 방법
<ul>
<li>사실 대기열 관리 서버도 docker container 환경에서 띄워지기 때문에 docker container 안에서 docker 명령어를 실행하는 꼴이 됩니다.
이에 대한 방법으로 DinD(Docker in Docker), DooD(Docker Out Of Docker) 가 존재합니다.</li>
<li>그래서 어떤 방법을 사용했을까요?
<ul>
<li>DinD 방식은 도커 컨테이너 내부에 호스트 도커 데몬과는 별개의 새로운 도커 데몬을 실행하는 방식으로 <code>--privileged</code> 설정이 필요하기에 컨테이너가 호스트 머신의 대부분의 권한을 얻을 수 있게 해 보안상 매우 좋지 않습니다.</li>
<li>DooD는 호스트 도커 데몬이 사용하는 소켓을 공유하여 도커 클라이언트 컨테이너에서 컨테이너를 실행시키는 방식을 사용했습니다.
<ul>
<li>물론 이 방법도 <strong>컨테이너의 이름 충돌</strong>이나 <strong>마운트 경로, 포트 맵핑</strong> 에 대해 고민해줘야 하는 불편함도 있지만, DinD 보다 권장되는 방법입니다.
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>결과</strong>
<ul>
<li>DooD 방식을 통해 spring(대기열 서버) 과 redis(대기열) 쌍을 대기열 이름을 prefix로 활용해 cli 를 통한 실행 및 제거 관리에 성공했습니다.
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Gateway Dynamic Routing (게이트웨이 동적 라우팅)</strong></p>
<ul>
<li><strong>문제</strong>
<ul>
<li>대기열 별 별도의 컨테이너 생성으로 애플리케이션 서버도 분리되어 고객이 직접 애플리케이션에 접근해야 하는 상황에서 경로를 인식하지 못했습니다.
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>원인</strong>
<ul>
<li>Euraka 에는 등록되었지만 Gateway 에 라우팅 정보가 없었기 때문에 이 후 프로세스를 진행하지 못했습니다.
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>연구</strong>
<ul>
<li>Gateway 런타임 도중 라우팅 정보를 업데이트 하는 방법을 강구했고, <strong>RouteLocator</strong> 를 활용해서 런타임 중 라우팅 정보를 갱신할 수 있는 방법을 알아냈습니다.
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>해결</strong>
<ul>
<li>라우팅 정보를 별도의 DB 에서 관리해 각 대기열 애플리케이션의 상태 변화 시에 DB 의 라우팅 정보를 수정하고 Gateway 라우팅 정보를 갱신했습니다.
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>결과</strong>
<ul>
<li>성공적으로 동적 라우팅 관리를 할 수 있게 되었습니다.
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Event-Store Synchronization (이벤트 스토어 동기화)</strong></p>
<ul>
<li><strong>문제</strong>
<ul>

![스크린샷 2024-11-04 오후 5 09 31](https://github.com/user-attachments/assets/179c42f7-7937-42b4-951c-e523025f3de0)

<li>
기존 애플리케이션에서 통합 Event-Store와 대기열 별도의 두 개의 토픽으로 이벤트를 발송하는 과정에서, 각 로직 실행 중간에 중단이 발생하여 두 곳의 메시지 동기화가 이루어지지 않았습니다. 또한, 대용량 트래픽이 빈번히 발생하는 상황에서 애플리케이션의 역할이 많았습니다.
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>원인</strong>
<ul>
<li>첫 번째 발송 이 후 즉시 중단되면 이후 프로세스를 진행할 수 없어 메시지 발송이 이루어지지 않는 문제가 발생했습니다. 또한, 해당 메소드 내에서 처리해야 할 작업이 많았습니다.
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>연구</strong>
<ul>

![image](https://github.com/user-attachments/assets/aae564bb-3145-4227-a125-60d6b137d8c4)

<li>Kafka에서 특정 토픽에 들어가는 메시지를 필터링하여 다른 토픽으로 전송하는 기술을 찾던 중, Apache에서 공식 지원하는 스트림 프로세싱 프레임워크인 <strong>Kafka Streams</strong>를 알게 되었습니다.
</li>
</ul>
</li>
</ul>
<ul>
<li><strong>해결</strong>
<ul>

![image](https://github.com/user-attachments/assets/f969814b-b5e9-4035-a70e-79fa8570a2d4)

<li>해당 프레임워크를 사용하여 통합 Event-Store로 들어오는 메시지를 스트림 처리하고, 대기열별 이벤트 저장 토픽에 전송합니다. 스트림 처리가 중단되더라도 마지막 offset을 기억하여 재실행 시 해당 offset을 기준으로 동작함으로써 동기화 문제를 해결했습니다.
</li>
</ul>
</li>
</ul>

<ul>
<li><strong>결과</strong>
<ul>
<li>별도 토픽으로의 메시지 발송이 애플리케이션의 개입 없이 이루어지게 되었고, 예기치 못한 상황에서 발생하는 메시지 동기화 문제를 효과적으로 해결했습니다.
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>👨‍👨‍👧‍👦 CONTRIBUTORS</h2>

팀원명 | 팀 포지션 | 주요 기능 | Git
-- | -- | -- | --
김건우 | 팀장 | QueueManage | [kimgunwooo GitHub](https://github.com/kimgunwooo) 

- 대기열 CRUD 기능 개발
- Docker Out Of Docker 를 통한 동적 인스턴스 생성 기능 개발
- 배포 및 라이브러리화
- Java, Spring 버전 SDK 를 제작
- 사용하기 쉽도록 docs를 제작 
 

팀원명 | 팀 포지션 | 주요 기능 | Git 
-- | -- | -- | --
조민수 | 부팀장 | Queue | [J0minsu GitHub](https://github.com/J0minsu)

- 각 대기열 사용 기능 개발
- Event Sourcing
  - event store 개발 완료
  - Kafka Streams 로 대기열 별 메세지 분리 보관
  - replay 기능 개발
- 서비스 설명 docs 제작


팀원명 | 팀 포지션 | 주요 기능 | Git 
-- | -- | -- | --
김준현 | 팀원 | Gateway | [whitejh GitHub](https://github.com/whitejh)

- Gateway 라우팅 정보 동적 관리 기능 구현
  - 대기열 큐 생성될 때마다 새로운 경로 생성되게끔 필터링 처리 개발
- Gateway 필터에서 JWT 검증
  - JWT 토큰의 유효성을 검증하고, 토큰에서 Claims 정보를 추출. 추출한 사용자 정보는 헤더에 저장하여 각 서비스로 전달
- 모니터링
  - Prometheus를 통해 메트릭 데이터 수집하여 Grafana로 시각화
  - Loki를 통해 로그 수집하여 Grafana로 시각화


팀원명 | 팀 포지션 | 주요 기능 | Git 
-- | -- | -- | --
김정용 | 팀원 | Auth, User | [dragon0622 GitHub](https://github.com/dragon0622)

- jwt 를 이용한 인증/인가 구현
  - 계정 권한 분리 및 계정 권한에 따른 계정 생성 및 조회 api 구현
- 결제
  - 카카오페이 단건 결제 api 연동 및 결제 정보 저장
  - 결제 페이지 개발