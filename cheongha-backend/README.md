# 청하 백엔드 핵심 코드

청년 정책을 한곳에서 찾고, 추천받고, 주제별로 이야기를 나누는 앱입니다. 2024.02–2025.06 운영 후 종료했고, Google Play·App Store에 출시했으며 다운로드는 100+입니다.

- 팀: PM 2, 디자인 1, Android 2, iOS 2, 백엔드 2명. 저는 백엔드 2명 중 1명입니다.
- 원본은 팀 비공개 레포이며, 제가 작성한 핵심 코드 일부만 옮겼습니다. 설정 파일(yml)과 비밀값은 포함하지 않아 이 코드만으로는 빌드·실행되지 않습니다.
- 기술: Java 17, Spring Boot 3, JPA, MySQL, Redis, WebClient
- 개발 기록: https://lpromotion.tistory.com

## 파일별 설명

경로는 `src/main/java/com/example/withpeace/` 기준입니다.

| 경로 | 푼 문제 | 포트폴리오 페이지 |
|---|---|---|
| `service/PolicyService.java` (`getHotPolicyList`) | 인기 정책 조회에 Redis Cache-aside를 적용. Redis 장애 시 DB로 조회하고, 역직렬화에 실패한 캐시는 삭제한 뒤 DB에서 다시 조회 | 05, 06 |
| `service/PolicyService.java` (`fetchAllPolicies`) | 청년정책 Open API를 WebClient로 페이지별 수집. 요청 간 0.5초 간격, 실패 시 2초 간격 3회 재시도, 빈 응답은 빈 목록으로 처리 | 07 |
| `config/RedisConfig.java` | Lettuce 연결과 명령 타임아웃 설정. 타임아웃 값(500ms)은 yml에 있어 이 레포에는 없음 | 06 |
| `dto/response/PolicyCacheListResponseDto.java` | 찜 여부를 뺀 캐시 전용 DTO. 찜 여부는 조회 때마다 따로 반영 | 05 |
| `repository/PolicyRepository.java` | 인기 정책 조회 쿼리 | 05 |

## 핵심 포인트

1. 인기 정책은 Cache-aside로 Redis에 저장하고, Redis 장애 시 DB로 Fallback합니다. 깨진 캐시는 삭제한 뒤 DB에서 다시 조회합니다.
2. Open API 수집은 요청 간격, 재시도, 빈 응답 처리를 직접 정했습니다.
3. 성능: K6로 Staging에서 측정했을 때 p95 7.3초 → 129ms, 처리량 12.7 → 40.2 req/s.

## PolicyService.java 참고

`PolicyService.java`는 원본 파일 전체라 위 표와 무관한 메서드도 들어 있습니다. 관련 메서드는 다음과 같습니다.

- `getHotPolicyList(Long userId)`: 인기 정책 조회, Redis 조회·Fallback·캐시 저장
- `getFavoritePolicyIdsFromDtos`: 캐시 DTO에 찜 여부 반영
- `fetchAllPolicies`, `fetchTotalPolicyCount`: Open API 수집
