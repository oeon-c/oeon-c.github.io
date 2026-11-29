---
title: "Broken Access Control"
slug: "owasp-a01"
category: "tech-writing"
date: "2026-11-29"
---

# A01:2025 Broken Access Control
이 주제는 2025년 OWASP에서 선정한 10개의 보안 취약점 중 2025년에 1번 순위를 차지한 보안 취약점이다. 

2017년에는 A05단계였으나, 2025년에는 4단계가 상승하였다. 그만큼 Broken Access Control의 발생 빈도와 영향도가 상승했다는 것을 추측해 볼 수 있다. 실제로, 데이터 수집을 위해 테스트 된 모든 applicaiton에서 최소 한 가지 이상의 Broken Access Control이 발견되었다고 나와 있는 것을 알 수 있다.

## Broken Access Control이란?
한국어로 Access Control은 권한 관리이다. 즉, 로그인에 성공한 사용자가 있다고 하자. 이때 이 사용자가 어떤 행위까지 해도 되는지, 하려고 하는 행위를 허용할지 결정하는 것을 권한 관리라고 한다. 여기에 Broken이 붙었으니, 우리는 이 권한 관리가 실패한 경우를 의미하는 취약점임을 알 수 있다. 

### 정상적으로 Access control이 되었을 경우(예시)
- 일반 사용자 -> 자신의 프로필 접근 가능, 타인의 것 불가능
- 관리자 -> 관리자 기능에 접근 가능, 일반 사용자는 관리자 기능에 접근 불가능
- 프리미엄 사용자 -> 유료 결제 시 접근 가능한 프리미엄 기능에 접근 가능, 무료 플랜 사용자는 불가능

### 공격자가 할 수 있어지는 것
- 다른 사용자의 계정을 보거나 수정하기
- 민감한 정보에 접근하기(민감한 정보란, 개인정보나 금융정보를 뜻한다)
- 관리자 단계에서의 기능을 사용하기

### 유형
1. Violation of the principle of lease privilege(최소 권한 원칙 위반):
특정 역할/사용자에게만 허용되어야 할 접근 권한이 누구에게나 열려 있는 경우
2. Bypassing access contrl checks(접근 제어 우회): 
URL 변조, 애플리케이션 내부 상태 변경, HTML 수정 요청 또는 API 요청 변조 공격 도구 사용
3. Insecure Direct Object Reference(IDOR, 안전하지 않은 직접 개체 참조):
어떠한 계정의 고유한 식별자를 입력하는 것 만으로 타인의 계정을 조회하거나 수정할 수 있음
4. An accessible API(API 접근 제어 누락):
POST, PUT, DELETE 요청에 대해 접근 제어가 없는 API 노출
5. Elevation of privilege(권한 상승):
로그인하지 않고 일반 사용자로 활동하거나, 일반 사용자가 관리자 권한 등을 획득하는 경우
6. Metadate manipulation(메타데이터 조작): 
JWT 재전송 및 변조, 쿠키/숨겨진 필드 조작을 통한 권한 상승, JWT 무효화 악용
7. CORS misconfiguration(CORS 설정 오류): 
신뢰할 수 없거나, 권한이 없는 출처에서의 API 접근 허용
8. Force browsing(강제 브라우징):
비인증 사용자가 인증된 페이지 URL을 추측해 접근하거나, 일반 사용자가 관리자 페이지 URL에 접근하는 경우

### 방지 방법
#### 전제
Access control을 공격자가 위조하거나 접근할 수 있는 영역에서 하게 되면 당연히 공격자가 자신에게 유리하도록 조작할 수 있다. 그러므로, Access control은 반드시 신뢰 가능한 서버 측/serverless API에서만 구현해야 한다.
#### 방지 방법
1. Deny by default
2. Implement access control mechanisms once and reuse them throughout the application, minimizing Cross-Origin Resource Sharing
3. Model access controls should enforce record ownership
4. Unique application business limit requirements should be enforced
5. Disable web server directory listing and ensure file metadata and backup files are not present within web roots
6. Log access control failures, alert admins when appropriate
7. Implement rate limits on API and controller access
8. Session and token lifetimes shoud be properly managed
9. Use well-established toolkits or patterns

### 실 사례
1. 한 블로거의 글에서 회사에서 사용 중인 서비스에서 개발자 도구를 열고 해당 서비스를 사용할 시, 사용 중인 다른 직원의 ID를 볼 수 있고, 해당 값을 바꾸어 특정한 API를 호출하면 다른 직원들의 근태 정보까지 조회되는 것을 발견함. 
-> 이 사례는 위의 유형 중 2 에 해당한다. 왜냐하면, 서버에서는 요청자의 신원 확인 외에 해당 신원을 가진 사용자가 어떤 데이터까지 볼 수 있는가에 대한 검증을 하지 않았기 때문이다.




참고 출처:
https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/
https://ggonmerr.tistory.com/59
https://www.geeksforgeeks.org/cybersecurity/how-to-prevent-broken-access-control/
https://maicoding.tistory.com/129
https://medium.com/@vedanthore/broken-access-control-the-1-vulnerability-on-the-web-e54b306c546b