# 👤 개인 기여 README - [iOS] WAY (Where Are You)

> 팀 공통 README에 추가한 개인 기여 섹션입니다.

## 🙋 담당 파트

**팀 구성:** iOS 2 · AOS 2 · Backend 2 · 기획 1 · 디자인 1 (총 8인)  
**역할:** iOS Developer
**기간:** 2024.06 ~ 2025.02 (약 8개월)
**주요 기술:** SwiftUI, MVVM, Alamofire, FCM

<br>

### 담당 화면 & 기능

| 카테고리 | 내용 |
|---|---|
| 🗺 **실시간 위치 지도** | 카카오맵 SDK 연동, 실시간 위치 추적, 커스텀 마커(프로필 사진), POI 렌더링 최적화 |
| 📅 **캘린더** | 일정 CRUD, 연속 일정 시각화, 네이버 지도 API 기반 장소 검색 |
| 🔔 **알림** | FCM 푸시 알림, 읽음/안읽음 상태 관리, 커스텀 토스트 알림창 |
| 👥 **친구 탭** | 친구 목록 조회·검색, 친구 신청·수락·거절·삭제, 상세 프로필 페이지 |
| 🔐 **로그인 & 인증** | 카카오 소셜 로그인, 토큰 기반 인증, 자동 로그인 |
| 🌐 **네트워크 레이어** | Alamofire 기반 공통 네트워크 레이어, Response 모델링, 에러 핸들링 |
| ✨ **UI/UX 개선** | 키보드 인터랙션 최적화, 탭바 Dim 처리, SwiftUI 프리뷰 환경 안정화 |

---

## 🔧 기술적 의사결정

### 1. 네트워크 레이어: Moya → Alamofire 직접 구현
초기에는 Moya를 사용했으나, 팀 내 추상화 레벨에 대한 이해 부족과 커스터마이징의 어려움으로 인해 **Alamofire 기반의 네트워크 레이어를 직접 설계**하는 방향으로 전환했습니다.  
Router 패턴으로 엔드포인트를 관리하고, 공통 에러 핸들링 및 토큰 갱신 인터셉터를 직접 구현하여 **재사용성과 유지보수성**을 확보했습니다.

### 2. 지도 SDK: 카카오맵 선택
Google Maps, Naver Maps, Kakao Maps 중 **국내 POI 데이터의 정확도**와 **커스텀 마커 지원 수준**을 비교한 결과 카카오맵 SDK를 채택했습니다.  
장소 검색 기능은 네이버 지도 API와 혼용하여 각 API의 강점을 활용했습니다.

### 3. 클린 아키텍처 도입 (API Response → App Domain 분리)
서버 응답 모델을 뷰에서 직접 사용할 경우 서버 스펙 변경 시 전체 코드에 영향을 주는 문제가 발생했습니다.  
이를 해결하기 위해 **DTO → Domain Model 변환 레이어**를 분리하여 서버와 UI 계층 간 의존성을 낮췄습니다.

---

## 🚨 트러블슈팅

<details>
<summary><b>1. 카카오맵 뷰가 연두색으로만 표시되는 문제</b></summary>

**문제**  
카카오맵 SDK를 연동했으나 지도가 렌더링되지 않고 연두색 화면만 표시됨

**원인**  
SwiftUI에서 `UIViewRepresentable`로 래핑 시 뷰의 생명주기 처리가 누락되어 SDK 초기화가 완료되기 전에 뷰가 그려지는 문제

**해결**  
`makeUIView`에서 SDK 인증 완료 콜백 이후 지도 뷰를 초기화하도록 순서를 조정하고, `updateUIView`에서의 불필요한 재초기화 제거

</details>

<details>
<summary><b>2. 사용자 실시간 위치가 지도에 표시되지 않는 문제</b></summary>

**문제**  
`CLLocationManager`로 위치를 받아오지만 지도 마커가 갱신되지 않음

**원인**  
위치 업데이트 콜백이 메인 스레드가 아닌 백그라운드 스레드에서 실행되어 UI 업데이트가 반영되지 않음

**해결**  
`DispatchQueue.main.async`로 위치 업데이트 시 마커 갱신 로직을 메인 스레드에서 실행하도록 수정

</details>

<details>
<summary><b>3. 커스텀 마커에 프로필 사진 표시 (비동기 이미지 처리)</b></summary>

**문제**  
카카오맵 마커는 `UIImage`만 허용하는데, 프로필 사진을 URL에서 비동기로 받아와 마커에 적용해야 하는 상황

**원인**  
이미지 다운로드가 완료되기 전에 마커가 렌더링되어 기본 이미지가 표시되거나 마커가 나타나지 않음

**해결**  
이미지 다운로드 완료 후 마커를 생성하는 방식으로 순서를 변경하고, 캐싱을 적용하여 동일 프로필 사진의 중복 네트워크 요청 제거

</details>

<details>
<summary><b>4. POI 마커 렌더링 최적화</b></summary>

**문제**  
지도에 다수의 POI 마커를 한 번에 렌더링할 경우 스크롤/줌 시 프레임 드랍 발생

**원인**  
마커 객체를 매번 새로 생성하고 지도에 추가하는 방식으로, 화면에 보이지 않는 마커까지 모두 렌더링

**해결**  
현재 지도 영역(bound) 내의 마커만 렌더링하도록 필터링하고, 마커 객체를 재사용하는 방식으로 개선

</details>

<details>
<summary><b>5. 연속된 일정의 캘린더 시각화 (scheduleBar 이어 그리기)</b></summary>

**문제**  
시작일과 종료일이 다른 일정을 캘린더에서 연속 바(bar) 형태로 표현할 때, 주(week)가 바뀌는 시점에서 바가 끊기거나 겹치는 렌더링 오류 발생

**원인**  
주 단위로 행을 나누는 과정에서 일정의 연속성 계산 로직이 주 경계를 고려하지 않음

**해결**  
일정을 주 단위로 분할하여 각 행에 독립적으로 렌더링하는 로직으로 재설계, 주 경계에서 바의 시작/끝 스타일(모서리 처리)을 별도 분기하여 처리

</details>

<details>
<summary><b>6. 하루종일 토글 ON 상태에서 시작일 변경 시 종료일 미연동 문제</b></summary>

**문제**  
하루종일 토글을 켠 상태에서 일정 시작일을 변경해도 종료일이 자동으로 갱신되지 않아 시작일 > 종료일이 되는 상황 발생

**원인**  
하루종일 토글 상태와 날짜 변경 이벤트 간의 의존 관계가 ViewModel에서 처리되지 않고 뷰에만 분산되어 있었음

**해결**  
ViewModel에서 시작일 변경 시 하루종일 토글 상태를 확인하고 종료일을 자동 동기화하는 로직 추가

</details>

<details>
<summary><b>7. 키보드 등장 시 스크롤 위치 초기화 문제</b></summary>

**문제**  
텍스트 필드 포커스 시 키보드가 올라오면서 `ScrollView`의 스크롤 위치가 최상단으로 초기화됨

**원인**  
SwiftUI의 `ScrollView`가 키보드 등장에 따른 safeArea 변경을 감지하여 레이아웃을 재계산하면서 스크롤 오프셋이 초기화되는 동작

**해결**  
`ScrollViewReader`와 `scrollTo`를 활용하여 키보드 등장 전 스크롤 위치를 저장하고, 키보드 이벤트 이후 해당 위치로 복원

</details>

<details>
<summary><b>8. 일정 삭제 시 하단 탭바 Dim 처리 미적용 문제</b></summary>

**문제**  
일정 삭제 확인 모달 노출 시 탭바에 Dim 처리가 적용되지 않아 UX 불일치 발생

**원인**  
SwiftUI의 sheet/overlay는 탭바 위에 올라가지 않고 탭바 콘텐츠 영역 내에서만 동작하여, 탭바가 Dim 영역 밖에 존재

**해결**  
탭바를 포함하는 루트 뷰 레벨에서 Dim 레이어를 오버레이로 추가하고, 삭제 모달 상태를 앱 전역 상태로 관리하여 탭바까지 Dim 처리

</details>

<details>
<summary><b>9. 알림 아이콘 읽음/안읽음 상태 실시간 관리</b></summary>

**문제**  
알림 탭 진입 전에는 새 알림 여부를 알 수 없어, 사용자가 알림 탭을 열어봐야만 상태 확인 가능

**원인**  
알림 상태가 탭 진입 시점에만 서버에서 조회되는 구조로, 탭바 아이콘에 뱃지를 표시할 수 있는 시점의 상태 값이 없음

**해결**  
FCM 수신 시 로컬에서 읽지 않은 알림 카운트를 즉시 업데이트하고, `@AppStorage` 또는 전역 상태로 탭바 뱃지와 연동하여 실시간 반영

</details>

<details>
<summary><b>10. SwiftUI 프리뷰 충돌 문제</b></summary>

**문제**  
특정 뷰에서 Xcode 프리뷰가 빌드 중 크래시 발생, 팀원 환경에서만 재현되는 경우도 존재

**원인**  
프리뷰 환경에서 실제 앱 의존성(네트워크, 위치 서비스 등)을 초기화하려 해 런타임 에러 발생

**해결**  
프리뷰 전용 Mock 데이터 및 Mock 서비스 객체를 주입하는 구조로 분리하고, `#if DEBUG` 분기를 활용하여 프리뷰 환경에서는 실제 의존성을 사용하지 않도록 처리

</details>

<details>
<summary><b>11. 스크롤 위치에 따라 토스트 알림이 가려지는 문제</b></summary>

**문제**  
`ScrollView` 내에서 토스트 알림을 띄울 때, 스크롤 위치에 따라 토스트가 콘텐츠 뒤에 가려지거나 보이지 않는 현상

**원인**  
토스트 뷰가 `ScrollView` 내부의 레이어에 추가되어 스크롤 콘텐츠와 같은 z-axis 레벨에 존재

**해결**  
토스트 뷰를 `ScrollView` 외부, 화면 최상위 레이어에 `ZStack`으로 오버레이하여 항상 콘텐츠 위에 표시되도록 구조 변경

</details>

---

## 📈 성과 & 회고

### 잘한 점
- 단순 화면 구현에 그치지 않고 **클린 아키텍처를 직접 고민하고 적용**하며 유지보수성을 개선했습니다.
- 15건의 트러블슈팅을 문서화하여 팀 내 지식 공유와 개인 성장에 활용했습니다.
- 실제 사용자 트래픽을 받으며 이론이 아닌 **실전 환경에서의 문제 해결 경험**을 쌓았습니다.

### 아쉬운 점 & 개선 계획
- 초기 설계 단계에서 아키텍처를 충분히 논의하지 못해 중간에 리팩토링 비용이 발생했습니다. → 다음 프로젝트에서는 초기 설계 문서를 먼저 작성 후 개발을 시작할 계획입니다.
- 유닛 테스트가 부재합니다. → Mock 객체 구조를 이미 갖춰두었으므로 주요 비즈니스 로직에 대한 테스트 코드 작성을 진행할 예정입니다.

---

# ✨ Where-Are-You 지금어디
<img width="206" alt="image" src="https://github.com/WhereAreYouPJ/.github/assets/103410386/4f29e42f-0143-47c0-b045-c4620666c9ea"> <img width="206" alt="image" src="https://github.com/WhereAreYouPJ/.github/assets/103410386/6e5b1c9d-72aa-48cb-9241-1dbf064c73b5"> <br>
<br/>

<img width="206" alt="image" src="https://github.com/WhereAreYouPJ/.github/assets/103410386/07bbf61f-9085-4a97-834d-c96ea167590a"> <img width="207" alt="image" src="https://github.com/WhereAreYouPJ/.github/assets/103410386/de641260-553c-493f-bb18-34cfca6260cd"> <img width="207" alt="image" src="https://github.com/WhereAreYouPJ/.github/assets/103410386/73e3f89d-bfa3-4ab9-9b0a-42231304c47c"> <img width="206" alt="image" src="https://github.com/WhereAreYouPJ/.github/assets/103410386/c4cf9505-8f8b-43b4-a144-c67aa37f38b3">



## 👉🏻 프로젝트 소개 <br>
#### 약속 시간에 늦는 친구들을 위해 공유 일정을 잡고 약속 시간 1시간 전부터 친구의 위치를 확인할 수 있는 앱을 기획 및 개발하였습니다.
#### AWS 기반 Cloud 환경과 백엔드에 대한 학습에 초점을 맞추어 개발을 진행하였습니다. 또한, 실제 사용자를 통한 트래픽을 경험하고자 앱 유지보수 및 기능 추가 작업을 진행하고 있습니다.
- 친구와 공유 일정을 잡고 싶을 때 🚲
- 같이 일정 잡은 친구의 위치를 확인하고 싶을 때 🔌
- 일정의 추억을 피드로 공유하고 싶을 때 👾

✨ GPS기반 공유일정 플랫폼, 지금어디 입니다! 🥳
<br>

## ⚙ 기술 스택

### ✔ Frond-end
<div>
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=Swift&logoColor=white)
<img src="https://img.shields.io/badge/Android-34A853?style=for-the-badge&logo=Android&logoColor=white"/> <!-- Android -->
</div>

### ✔ Back-end
<div>
<img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=for-the-badge&logo=SpringBoot&logoColor=white"/> <!-- SpringBoot -->
<img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=Gradle&logoColor=white"/> <!-- Gradle -->
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white"/> <!-- MySQL -->
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=Redis&logoColor=white"/> <!-- Redis -->
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=Firebase&logoColor=white"/> <!-- Firebase -->
</div>

### ✔ DevOps
<div>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white"/> <!-- Docker -->
</div>

<br><br>

## 💡 주요 기능
1. 메인 홈(함께한 추억 확인 및 일정 확인) ♾
2. 공유 일정 🆙
3. 친구 기능 💬
4. 친구 위치 확인 및 채팅 🔍
5. 추억 공유 피드 🗓
6. 회원 정보 조회 🚦

<br>

| **메인 홈(함께한 추억 확인)** | **일정 및 위치 확인** | **일정 초대 및 친구 신청 알림** |
| :---: | :---: | :---: |
| <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/ffa6b19f-edd5-412c-a87b-01cccdad22be" width="230" height="600"/>| <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/55fc64ae-27dc-4bd6-988f-6af5cf8f66bb" width="230" height="600"/> | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/457983f5-f78d-48d9-9a88-cb8013a233ba" width="230" height="600" />
| **캘린더** | **일정 추가** | **캘린더 조회** |
| <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/594d281b-8c16-43a2-9f83-829ea59fa712" width="230" height="500" />  | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/28154d95-e33e-4604-af4f-1afc09719d64" width="230" height="500" />  | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/682aa899-b63c-430d-a40e-b91359f70e04" width="230" height="500" /> |
| **친구 목록** | **친구 추가** | **친구 관리** |
| <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/686eab49-ede6-4130-a3e8-1eed3dbfa2a0" width="230" height="500" />  | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/1ca8a308-a740-4d40-8bf0-b42787ba0c91" width="230" height="500" />  | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/53bc895c-c802-450d-b832-752bcba96f82" width="230" height="500" /> |
| **실시간 채팅(1)** | **실시간 채팅(2)** | **친구 위치 확인** |
| <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/f26ff1ee-7172-4a32-901e-f7fda85d7efa" width="230" height="500" />  | <img src ="https://github.com/WhereAreYouPJ/.github/assets/103410386/78752a4d-df4e-411d-8b6a-9e3f704a1636" width="230" height="500" />  | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/f9fc1b06-89b0-490c-b134-15cac4331e47" width="230" height="500" /> |
| **추억공유 메인 피드** | **새 피드 작성** | **새 피드 작성 완료 페이지** |
| <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/a8711f64-3a76-4ba7-b6f4-be081e3c0a8d" width="230" height="500" />  | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/6cbe9270-9597-43c6-a288-081b5e976ce4" width="230" height="500" />  | <img src ="https://github.com/FootballManagementMSA/.github/assets/103410386/f65efae3-50b9-4b90-b56d-87123edd6e9e" width="230" height="600" /> |
| **마이페이지** | **위치 즐겨찾기(1)** | **위치 즐겨찾기(2)** |
| <img src ="https://github.com/WhereAreYouPJ/.github/assets/103410386/603b8cb9-ccf3-4a08-ad26-3501b43ef830" width="230" height="500" />  | <img src ="https://github.com/WhereAreYouPJ/.github/assets/103410386/c71c0963-c492-457e-9b2e-f557996d3225" width="230" height="500" />  | <img src ="https://github.com/WhereAreYouPJ/.github/assets/103410386/092b94e4-498c-4c87-8930-7cf56232700c" width="230" height="500" /> |

