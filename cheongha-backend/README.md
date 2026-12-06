# 청하 백엔드 핵심 코드

## 1분 요약

- 무엇을 만들었나: 청년 정책을 한곳에서 찾고, 추천받고, 주제별로 이야기를 나누는 앱입니다. 2024.02–2025.06 운영 후 종료했고, Google Play·App Store에 출시했으며 다운로드는 100+입니다.
- 내 역할: 9인 팀(PM 2, 디자인 1, Android 2, iOS 2, 백엔드 2) 중 백엔드 2명 중 1명입니다. 아래 코드는 제가 작성한 부분입니다.
- 한 일: 인기 정책 조회가 느려서(p95 7.3초) Redis 캐시를 적용했습니다. K6, Staging, 100 VU, 2분 부하에서 p95 7.3초 → 129ms, 처리량 12.7 → 40.2 req/s였습니다. 운영 트래픽에서 잰 값은 아닙니다.
- 먼저 볼 코드 3개
  1. [`PolicyService.java`](./src/main/java/com/example/withpeace/service/PolicyService.java) `getHotPolicyList(Long userId)`: Redis Cache-aside와 장애 시 DB Fallback
  2. [`PolicyService.java`](./src/main/java/com/example/withpeace/service/PolicyService.java) `fetchAllPolicies`: 청년정책 Open API 수집
  3. [`RedisConfig.java`](./src/main/java/com/example/withpeace/config/RedisConfig.java): Lettuce 명령 타임아웃

원본은 팀 비공개 레포라 제가 작성한 핵심 코드 일부만 옮겼습니다. 설정 파일(yml)과 비밀값은 포함하지 않아 이 코드만으로는 빌드·실행되지 않습니다.

기술: Java 17, Spring Boot 3, JPA, MySQL, Redis, WebClient

## 왜 이렇게 했나

**인기 정책 조회: 캐시 적용**
- 문제: 인기 정책 조회 API의 p95가 7.3초였습니다(목표 500ms). 요청마다 조회수·찜 수를 집계하고 정렬해 상위 6개를 뽑고 있었고, 이를 병목으로 봤습니다.
- 선택: 모든 사용자에게 같은 결과이므로 Cache-aside로 Redis에 저장했습니다. 키는 `hot_policies`, TTL은 1시간입니다. 사용자마다 다른 찜 여부는 캐시에서 빼고, 조회할 때마다 따로 반영합니다(`PolicyCacheListResponseDto`).
- 한계: TTL 동안 조회수·찜 변화가 반영되지 않습니다. 캐시가 만료될 때 동시 요청을 제어하는 장치(락 등)는 넣지 않았습니다.

**Redis 장애: 예상과 달랐던 점**
- Redis가 멈추면 캐시 미스로 처리되어 DB로 갈 줄 알았는데, 예외가 그대로 전파됐고 명령 타임아웃이 없어 응답이 2분 이상 걸리기도 했습니다.
- 그래서 캐시 조회를 try-catch로 감싸 DB로 Fallback하게 하고, Lettuce 명령 타임아웃(500ms)을 설정했습니다. 역직렬화에 실패한 캐시는 삭제한 뒤 DB에서 다시 조회합니다.

**공공 Open API 수집**
- 청년정책 Open API를 50건씩 페이지별로 순서대로 수집합니다. 요청 간 0.5초 간격을 두고, 실패하면 2초 간격으로 3회 재시도하며, 빈 응답은 빈 목록으로 처리합니다.

## 파일별 설명

경로는 `src/main/java/com/example/withpeace/` 기준입니다. 맨 오른쪽 열은 지원서에 첨부한 포트폴리오의 해당 쪽입니다.

| 경로 | 푼 문제 | 포트폴리오 쪽 |
|---|---|---|
| [`service/PolicyService.java`](./src/main/java/com/example/withpeace/service/PolicyService.java) (`getHotPolicyList`) | 인기 정책 조회에 Redis Cache-aside 적용. Redis 장애 시 DB 조회, 역직렬화에 실패한 캐시는 삭제 후 DB 재조회 | 05, 06 |
| [`service/PolicyService.java`](./src/main/java/com/example/withpeace/service/PolicyService.java) (`fetchAllPolicies`) | 청년정책 Open API를 WebClient로 페이지별 수집 | 07 |
| [`config/RedisConfig.java`](./src/main/java/com/example/withpeace/config/RedisConfig.java) | Lettuce 연결과 명령 타임아웃 설정. 타임아웃 값(500ms)은 yml에 있어 이 레포에는 없음 | 06 |
| [`dto/response/PolicyCacheListResponseDto.java`](./src/main/java/com/example/withpeace/dto/response/PolicyCacheListResponseDto.java) | 찜 여부를 뺀 캐시 전용 DTO | 05 |
| [`repository/PolicyRepository.java`](./src/main/java/com/example/withpeace/repository/PolicyRepository.java) | 인기 정책 조회 쿼리(조회수·찜 수 집계) | 05 |

`PolicyService.java`는 원본 파일 전체라 위와 무관한 메서드도 들어 있습니다. 관련 메서드는 `getHotPolicyList(Long userId)`, `getFavoritePolicyIdsFromDtos`, `fetchAllPolicies`, `fetchTotalPolicyCount`입니다.

## 개발 기록

- [Redis 캐시 적용 전후 성능 비교 (1) 적용 전](https://lpromotion.tistory.com/245)
- [Redis 캐시 적용 전후 성능 비교 (2) 적용 후](https://lpromotion.tistory.com/246)
- [Redis 장애 시 fallback 및 장애 복구](https://lpromotion.tistory.com/247)
- 전체: https://lpromotion.tistory.com
