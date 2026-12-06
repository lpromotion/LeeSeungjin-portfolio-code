# 청하·젬맵 백엔드 핵심 코드

원본은 팀 비공개 레포이며, 제가 작성한 핵심 코드 일부만 옮겼습니다.

- 작성자: 이승진 ([github.com/lpromotion](https://github.com/lpromotion))
- 개발 기록: https://lpromotion.tistory.com
- 설정 파일(yml)과 비밀값은 포함하지 않았습니다. 이 코드만으로는 빌드·실행되지 않습니다.

## 프로젝트

- **청하**: 청년 정책 앱. 2024.02–2025.06 운영 후 종료. 9인 팀 중 백엔드 2명. (Spring Boot, Redis)
- **젬맵**: 사진 스팟 앱. 2025.08부터 운영 중. 5인 팀 중 백엔드 1명. (Spring Boot, MySQL)

## 청하 (`cheongha/`)

경로는 `cheongha/src/main/java/com/example/withpeace/` 기준입니다.

| 파일 | 어떤 문제를 푼 코드인가 | 포트폴리오 |
|---|---|---|
| `service/PolicyService.java` (`getHotPolicyList`) | 인기 정책 조회에 Redis Cache-aside를 적용. Redis 장애 시 DB로 조회하고, 역직렬화에 실패한 캐시는 삭제한 뒤 DB에서 다시 조회 | 05, 06 |
| `service/PolicyService.java` (`fetchAllPolicies`) | 청년정책 Open API를 WebClient로 페이지별 수집. 요청 간 0.5초 간격, 실패 시 2초 간격 3회 재시도, 빈 응답은 빈 목록으로 처리 | 07 |
| `config/RedisConfig.java` | Lettuce 연결과 명령 타임아웃 설정. 타임아웃 값(500ms)은 yml에 있어 이 레포에는 없음 | 06 |
| `dto/response/PolicyCacheListResponseDto.java` | 찜 여부를 뺀 캐시 전용 DTO. 찜 여부는 조회 때마다 따로 반영 | 05 |
| `repository/PolicyRepository.java` | 인기 정책 조회 쿼리 | 05 |

`PolicyService.java`는 원본 전체 파일이라 이 표와 무관한 메서드도 들어 있습니다.

## 젬맵 (`gemmap/`)

경로는 `gemmap/src/main/java/com/gemmap/gemmap/` 기준입니다.

| 파일 | 어떤 문제를 푼 코드인가 | 포트폴리오 |
|---|---|---|
| `spot/domain/repository/SpotPhotoRepository.java` | 지도 영역(bounding box) 안의 사진을 MySQL 공간 인덱스로 조회 (`ST_Contains`, SRID 4326) | 11 |
| `spot/application/service/MarkerService.java` | 줌 레벨에 따라 마커 최대 개수를 달리해 조회 | 11 |
| `spot/domain/entity/SpotPhoto.java` | `POINT SRID 4326` 컬럼과 촬영 시각·카메라 정보(EXIF 값) 저장 구조 | 09, 11 |
| `auth/infrastructure/oauth/AppleOAuth2Service.java` | Apple 로그인·탈퇴 연동. `.p8` 키의 `\n` 이스케이프를 복원해 키 로딩 오류를 수정 | 12 |
| `checkin/application/service/CheckinService.java` | 체크인 생성·취소. S3 업로드 후 DB 저장이 실패하면 업로드한 파일을 삭제 | 10 |
| `shared/util/DateTimeUtils.java` | 클라이언트가 보낸 촬영 시각(`takenAt`)을 KST로 변환 | 09 |

EXIF 값(촬영 시각, 위치, 카메라 정보)은 클라이언트에서 읽어 요청에 담아 보내고, 서버는 검증·변환 후 저장합니다.
