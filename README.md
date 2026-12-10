 # 안녕하세요, 정다희입니다 👋                                                                                                                                                                                                     
                                                                                                                                                                                                                                    
B2B 메신저 서비스를 개발하고 운영하는 **백엔드 개발자**입니다.                                                                                                                                                                    
레거시 시스템을 안전하게 바꿔 나가는 일, 여러 DB와 여러 고객사(테넌트) 환경에서                                                                                                                                                   
똑같이 동작하는 서버를 만드는 일에 관심이 많습니다.                                                                                                                                                                               
                                                                                                                                                                                                                                
- 📝 Blog: https://devje8.tistory.com/                                                                                                                                                                                            
- 📫 Contact: jungdahee0108@gmail.com                                                                                                                                                                              
                                                                                                                                                                                                                                
##  Tech Stack                                                                                                                                                                                                                                                                                                                                                                                 
- **Backend** · Java 17, Spring Boot 2.7 / 3.4, Spring Security, MyBatis, JPA, Flyway
- **Database** · MySQL/MariaDB, Oracle, SQL Server, PostgreSQL
- **Messaging/Search** · RabbitMQ, OpenSearch/Elasticsearch, Redis
- **Infra/DevOps** · Docker, Docker Compose, HAProxy, Terraform, OCI SDK, GitLab CI
- **Observability** · Prometheus, Grafana, Grafana Alloy, Micrometer
- **Architecture/Test** · Hexagonal Architecture, ArchUnit, JUnit 5, Mockito
- **Cloud** · AWS, OCI
                                                                                                                                                                                                                                
## 💼 Work                                                                                                                                                                                                                        
                                                                                                                                                                                                                                
**파수에이아이 · 사내 B2B 메신저** (2020.07 ~ 현재)                                                                                                                                                                                                                                                                                                                                                       
#### 🏢 멀티테넌트 관리 서버 — 설계부터 구현까지 주도 (2025.06 ~)
테넌트 생성·삭제·동기화를 자동화하는 프로비저닝 서버 (Spring Boot 3, MyBatis, Flyway)
- **테넌트 프로비저닝 자동화**: 테넌트별 DB 스키마와 권한, RabbitMQ vhost와 계정, DNS 레코드를 한 번의 요청으로 생성하고 정리
- **DNS 자동화 전환**: Terraform CLI로 시작해 OCI SDK 직접 연동으로 바꿔 처리 흐름을 단순화
- **동적 DataSource**: 파라미터로 넘기던 방식을 `AbstractRoutingDataSource`와 ContextHolder 기반으로 리팩터링
- **스키마·설정 마이그레이션**: Flyway를 도입해 버전별 스키마 변경을 멱등으로 처리하고, 실패 시 복구(repair) API 제공. 설정 버전 관리와 private/public 설정 분리
- **다중 인스턴스 운영**: 관리 서버를 여러 대 띄울 때의 테넌트 동기화 전략 설계
- **관측성**: Actuator·Prometheus 메트릭(테넌트 상태, 스키마 버전, 마이그레이션, DB 크기, 외부 의존성 헬스), 로그 MDC(tenant, traceId) 적용
- **보안**: 서비스 간 관리 API 호출에 공유 비밀 헤더 인증 추가, 테넌트별 암호화 키 분리

#### 🐳 Docker Compose 배포 구성 (2025.10 ~)
- 온프레미스·클라우드 배포 구성을 공통 구조와 `docker-compose.yml` 하나로 통합하고, 설치 스크립트(`install.sh`)와 패키징 스크립트 작성
- 배포·롤백 스크립트, Redis와 파일 서버를 구성별로 선택하는 compose 분리, 설치 가이드 작성
- HAProxy 라우팅 설정과, 내부 서비스 간 권한 확인을 우회하지 못하게 막는 게이트 추가
- Prometheus·Grafana Alloy로 메트릭과 로그 수집, 조치 필요 항목 중심의 알림 규칙과 대시보드 구성
- 컨테이너 이미지 빌드와 OCI Container Registry 푸시 CI 구성

#### 💬 메신저 서버 (Spring Boot 2.7, 헥사고날 아키텍처)
- **멀티테넌시**: 테넌트별 암호화 키 관리(싱글·멀티 테넌트 모두 DB를 단일 출처로), 테넌트별 RabbitMQ 리스너 등록, 봇 쿼리 멀티테넌트 대응
- **다중 DB**: MySQL·Oracle·SQL Server에 이어 PostgreSQL 지원 추가
- **AI Agent 기능**: Agent 관리와 피드백 로그 API, AI 서비스 연동(테넌트 헤더 전달, API 키 동기화)
- **기능 개발**: Room 보관·만료 처리, 문서 결재 연동 API, 관리자 보안 정책 API
- **보안**: 콘솔 로그에 토큰과 민감 데이터가 남지 않도록 개선
- Dockerfile 구성과 빌드 시 버전 정보 주입                                                                                                                                      
                                                                                                                                                                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                
## 📌 Other Projects                                                                                                                                                                                                                    
                                                                                                                                                                                                                                
| 프로젝트 | 설명 | 스택 |                                                                                                                                                                                                        
|---|---|---|                                                                                                                                                                                                                                                                                                
| [sai](https://github.com/Jungdahee/sai) | 지하철 이동 시간 기반 약속 장소 추천 (한이음 2018 공모전) · PM·백엔드·DB | Java, MySQL, 공공데이터 API |                                                                              
| [jjngmore](https://github.com/Jungdahee/jjngmore) | 관심 자격증 일정 알림 포털 | JSP/Servlet, MySQL, Q-net API |                                                                                                                
| [aduehome](https://github.com/Jungdahee/aduehome) | 소프트웨어 경진대회 출품 안드로이드 앱 | Android, Java |
