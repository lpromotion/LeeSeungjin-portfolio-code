# 젬맵 백엔드 핵심 코드

## 1분 요약

- 무엇을 만들었나: 사진의 촬영 위치로 지도에 사진 스팟을 남기고 찾는 앱입니다. 2025.08부터 운영 중이며, Google Play·App Store에 출시했고 가입 사용자는 30명입니다. 출시 전 128명을 대상으로 사전 설문을 했습니다.
- 설문에서 옮긴 것: "가다가 즉흥적으로 찍는다"(93%) → 찍은 사진의 위치·시간으로 스팟 등록, "위치·동선을 모른다" → 지도에서 스팟 위치 확인, "사진과 실제가 다르다" → 체크인으로 같은 장소에서 찍은 여러 사람의 사진을 함께 보기. 니즈 1위였던 구도·포즈 가이드와 인스타 연동은 첫 버전에서 미뤘습니다.
- 내 역할: 5인 팀(PM·디자인·Android·iOS·백엔드 각 1명)에서 백엔드와 인프라(AWS EC2·S3, Docker)를 혼자 맡았습니다.
- 한 일: 지도 영역 조회를 MySQL 공간 인덱스로 구현했고, Apple 로그인이 운영에서만 500 에러가 나는 원인을 찾아 한 줄로 고쳤습니다.
- 먼저 볼 코드 3개
  1. [`SpotPhotoRepository.java`](./src/main/java/com/gemmap/gemmap/spot/domain/repository/SpotPhotoRepository.java) `findWithinBoundingBox`: `ST_Contains` 공간 조회
  2. [`AppleOAuth2Service.java`](./src/main/java/com/gemmap/gemmap/auth/infrastructure/oauth/AppleOAuth2Service.java) `loadPrivateKey`: `.p8` 키 로딩 오류 수정
  3. [`CheckinService.java`](./src/main/java/com/gemmap/gemmap/checkin/application/service/CheckinService.java) `createCheckin`: S3 업로드 후 DB 저장 실패 시 파일 삭제

원본은 팀 비공개 레포라 제가 작성한 핵심 코드 일부만 옮겼습니다. 설정 파일(yml)과 비밀값은 포함하지 않아 이 코드만으로는 빌드·실행되지 않습니다.

기술: Java 17, Spring Boot 3, JPA, MySQL 공간 인덱스, AWS EC2·S3, Docker

## 왜 이렇게 했나

**지도 영역 조회: 공간 인덱스**
- 문제: 좌표가 위도·경도 두 DECIMAL 컬럼에 따로 있어, 지도 영역 조회는 두 범위 조건을 따로 걸어야 했습니다. 스팟이 쌓이면 조회 비용이 늘 것으로 봤습니다.
- 선택: `POINT SRID 4326` 컬럼과 공간 인덱스를 추가하고 `ST_Contains`로 조회합니다. `EXPLAIN`에서 공간 인덱스를 타는 것(`type = range`)을 확인했습니다. 기존 위도·경도 컬럼은 다른 API가 쓰고 있어 남겼습니다. 줌 레벨에 따라 최대 마커 수(100~5000)도 달리합니다(`MarkerService`).
- 버린 대안: PostGIS는 DB를 옮겨야 해서, Redis GEO는 DB와 동기화하고 운영할 대상이 늘어서 제외했습니다. 백엔드와 인프라를 혼자 맡아 관리 대상을 늘리지 않으려 했습니다. 서버 클러스터링은 앱 SDK가 처리하고 있어 하지 않았습니다.

**Apple 로그인 500 에러**
- 증상: 서버를 OCI에서 AWS EC2로 옮긴 뒤 카카오 로그인은 되는데 Apple 로그인만 500이 났고, 로컬에서는 재현되지 않았습니다.
- 추적: 처음엔 Apple 서버의 `invalid_grant`를 의심했지만, 로그에는 Apple 응답 없이 `Illegal base64 character 5c`만 있었고 실패 지점은 `loadPrivateKey()`였습니다. Apple에 요청하기 전 단계라는 뜻입니다.
- 원인: 여러 줄짜리 `.p8` 키를 GitHub Secret에 한 줄(`\n` 문자)로 넣었는데, 코드는 공백만 지워서 백슬래시가 남았습니다.
- 선택: `.replace("\\n", "\n")` 한 줄을 추가했습니다. 키를 Base64로 바꾸는 방법은 CD·Compose·Spring 설정 세 곳을 고쳐야 해서 택하지 않았습니다.

**체크인: 파일과 DB 정합성**
- S3 업로드는 DB 트랜잭션에 묶이지 않아, DB 저장이 실패하면 올라간 파일을 직접 삭제합니다. 체크인 취소 때의 S3 삭제는 실패해도 넘어가는 방식(best effort)이고, 삭제가 실패하면 파일이 남을 수 있습니다.

## 알고 있는 한계

- EXIF 추출은 앱이 하고, 서버는 받은 촬영 시각을 KST로 변환하고 위치를 POINT로 저장합니다. 시간대가 없는 값은 KST로 간주하므로 해외에서 찍은 사진은 시각이 다를 수 있습니다(`DateTimeUtils`).
- 체크인 위치 검증은 앱이 하고, 서버는 받은 좌표를 저장합니다.

## 파일별 설명

경로는 `src/main/java/com/gemmap/gemmap/` 기준입니다. 맨 오른쪽 열은 지원서에 첨부한 포트폴리오의 해당 쪽입니다.

| 경로 | 푼 문제 | 포트폴리오 쪽 |
|---|---|---|
| [`spot/domain/repository/SpotPhotoRepository.java`](./src/main/java/com/gemmap/gemmap/spot/domain/repository/SpotPhotoRepository.java) | 지도 영역(bounding box) 안의 사진을 MySQL 공간 인덱스로 조회 (`ST_Contains`, SRID 4326) | 11 |
| [`spot/application/service/MarkerService.java`](./src/main/java/com/gemmap/gemmap/spot/application/service/MarkerService.java) | 줌 레벨에 따라 마커 최대 개수를 달리해 조회 | 11 |
| [`spot/domain/entity/SpotPhoto.java`](./src/main/java/com/gemmap/gemmap/spot/domain/entity/SpotPhoto.java) | `POINT SRID 4326` 컬럼과 촬영 시각·카메라 정보(EXIF 값) 저장 구조 | 09, 11 |
| [`auth/infrastructure/oauth/AppleOAuth2Service.java`](./src/main/java/com/gemmap/gemmap/auth/infrastructure/oauth/AppleOAuth2Service.java) | Apple 로그인·탈퇴 연동. `.p8` 키의 `\n` 이스케이프를 복원해 키 로딩 오류를 수정 | 12 |
| [`checkin/application/service/CheckinService.java`](./src/main/java/com/gemmap/gemmap/checkin/application/service/CheckinService.java) | 체크인 생성·취소. S3 업로드 후 DB 저장이 실패하면 업로드한 파일을 삭제. 체크인으로 같은 장소에서 찍은 여러 사람의 사진을 모음 | 10 |
| [`shared/util/DateTimeUtils.java`](./src/main/java/com/gemmap/gemmap/shared/util/DateTimeUtils.java) | 클라이언트가 보낸 촬영 시각(`takenAt`)을 KST로 변환 | 09 |

## 개발 기록

- [마커 조회 최적화: MySQL 공간 인덱스를 고른 이유](https://lpromotion.tistory.com/248)
- [Apple .p8 Private Key 환경변수 주입 트러블슈팅](https://lpromotion.tistory.com/249)
- [AWS 서버 스펙 점검과 Prod 환경 플랜](https://lpromotion.tistory.com/250)
- 전체: https://lpromotion.tistory.com
