# 젬맵 백엔드 핵심 코드

사진의 촬영 위치로 지도에 사진 스팟을 남기고 찾는 앱입니다. 2025.08부터 운영 중이며, Google Play·App Store에 출시했고 가입 사용자는 30명입니다.

- 팀: PM·디자인·Android·iOS·백엔드 각 1명. 저는 백엔드와 인프라를 혼자 맡았습니다.
- 원본은 팀 비공개 레포이며, 제가 작성한 핵심 코드 일부만 옮겼습니다. 설정 파일(yml)과 비밀값은 포함하지 않아 이 코드만으로는 빌드·실행되지 않습니다.
- 기술: Java 17, Spring Boot 3, JPA, MySQL 공간 인덱스, AWS EC2·S3, Docker
- 개발 기록: https://lpromotion.tistory.com

## 파일별 설명

경로는 `src/main/java/com/gemmap/gemmap/` 기준입니다.

| 경로 | 푼 문제 | 포트폴리오 페이지 |
|---|---|---|
| `spot/domain/repository/SpotPhotoRepository.java` | 지도 영역(bounding box) 안의 사진을 MySQL 공간 인덱스로 조회 (`ST_Contains`, SRID 4326) | 11 |
| `spot/application/service/MarkerService.java` | 줌 레벨에 따라 마커 최대 개수를 달리해 조회 | 11 |
| `spot/domain/entity/SpotPhoto.java` | `POINT SRID 4326` 컬럼과 촬영 시각·카메라 정보(EXIF 값) 저장 구조 | 09, 11 |
| `auth/infrastructure/oauth/AppleOAuth2Service.java` | Apple 로그인·탈퇴 연동. `.p8` 키의 `\n` 이스케이프를 복원해 키 로딩 오류를 수정 | 12 |
| `checkin/application/service/CheckinService.java` | 체크인 생성·취소. S3 업로드 후 DB 저장이 실패하면 업로드한 파일을 삭제 | 10 |
| `shared/util/DateTimeUtils.java` | 클라이언트가 보낸 촬영 시각(`takenAt`)을 KST로 변환 | 09 |

## 핵심 포인트

1. 지도 영역 조회: `ST_Contains`와 `POINT SRID 4326` 공간 인덱스를 사용합니다.
2. 앱이 EXIF에서 읽은 위치·시간을 보내면, 서버가 KST로 변환하고 POINT로 저장합니다. EXIF 추출 자체는 앱이 합니다.
3. Apple 로그인 `.p8` 키의 줄바꿈(`\n`)을 복원하는 한 줄 수정으로 500 에러를 해결했습니다.
4. 체크인으로 같은 장소에서 찍은 여러 사람의 사진을 모읍니다.
