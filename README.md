# Travelidge

여행·체험 상품을 고르고, 날짜를 정해 예약하고, 결제까지 하는 모바일 웹 서비스입니다.
업체는 관리자 페이지에서 상품을 등록하고, 자체 판매 채널과 네이버 스마트스토어 주문을 함께 관리합니다.

<!-- 개발 기간, 팀 구성(프론트 n명·백엔드 n명), 맡은 역할을 여기에 적어 주세요 -->

| 페이지 | 주소 |
| :--- | :--- |
| 사용자 페이지 | https://travelidge.store |
| 관리자 페이지 | https://admin.travelidge.store |
| API 명세서 | https://api.travelidge.store/swagger-ui |

## 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| 화면 | React 18, TypeScript, Vite, styled-components |
| 데이터 | TanStack Query v5 (서버 데이터), Zustand (화면 상태), Axios |
| 라우팅 | React Router |
| 결제 | 토스페이먼츠 결제창 SDK |
| 배포 | AWS EC2, Caddy (정적 파일 서빙·HTTPS) |

## 문제를 풀어 간 과정

### 1. 결제: 금액 검증과 중복 승인 막기

**문제**
토스 결제위젯은 백엔드의 결제 API 구조와 맞지 않았습니다. 또 결제를 끝낸 뒤 뒤로가기를 누르면 이미 결제한 주문서로 돌아갈 수 있었습니다.

**해결**
- 결제창 방식으로 바꾸고 순서를 이렇게 정했습니다. 서버에 결제 금액 저장 → 결제 요청 → 성공 주소로 결제 정보 전달 → 서버가 저장된 금액과 비교한 뒤 승인 → 화면에 결과 표시. 화면에서 금액을 바꿔도 서버 검증에서 걸립니다.
- 주문서를 상품별 주소로 띄우지 않고 `/product/orderform` 한 곳에서 가장 최근 주문만 보이게 했습니다. 장바구니 구매와 바로 구매도 이 주문서 하나로 합쳤습니다.
- 성공 화면에서 승인 요청은 한 번만 보냅니다. 화면이 다시 그려져도 같은 결제를 두 번 승인하지 않습니다.
- 서버 승인이 끝나기 전에는 "결제 완료"를 보여 주지 않습니다. 승인에 실패하거나 연결이 끊기면 실패 화면으로 보내고, 실패 화면에서 뒤로가기를 누르면 홈으로 이동합니다.

### 2. 관심상품 하트: 여러 목록을 한 번에 맞추기

**문제**
홈의 추천·베스트·전체 목록과 상세 화면에 같은 상품이 동시에 보입니다. 한 곳에서 하트를 누르면 다른 목록의 같은 상품은 새로고침해야 바뀌었습니다.

**해결**
- 하트를 누르는 순간 React Query 캐시 전체에서 같은 상품을 찾아 하트 상태만 바꿉니다(낙관적 업데이트). 목록(배열·페이지)과 상세(단일 객체)처럼 응답 모양이 달라도 같은 함수로 처리합니다.
- 바꾸기 전 값을 저장해 두었다가 요청이 실패하면 원래대로 되돌립니다.
- 해당 상품이 없는 캐시는 건드리지 않아 관계없는 화면이 다시 그려지지 않습니다.

### 3. 첫 로딩 줄이기와 캐시 전략

**문제**
모든 화면 코드가 JS 파일 하나(2.1MB, 압축 후 약 580KB)에 들어 있어서 홈만 열어도 결제·마이페이지 코드까지 받았습니다. 또 서버 데이터 캐시 시간이 전부 0이라 탭을 오갈 때마다 같은 데이터를 다시 요청했습니다.

**해결**
- 홈을 뺀 화면을 `React.lazy`로 나눠 처음 받는 JS를 **압축 후 약 580KB → 150KB**로 줄였습니다. 화면 코드를 받는 동안에도 헤더와 하단 탭은 그대로 두고 본문에만 스켈레톤을 보여 줍니다.
- 1.3MB인 HEIC(아이폰 사진) 변환 라이브러리는 리뷰에 HEIC 사진을 고를 때만 받습니다.
- 캐시 시간을 데이터 성격에 맞춰 나눴습니다. 상품 목록·후기는 1분, 상세는 30초, 거의 안 바뀌는 사유 목록은 30분입니다. 장바구니·관심상품·주문서는 항상 최신이어야 해서 0으로 두었습니다.
- 결제를 마치거나 리뷰를 쓰고 지운 뒤에는 상품 캐시를 바로 무효화해 재고와 후기 수가 늦게 바뀌지 않게 했습니다.
- 캐시가 길어지면서 다른 상품의 문의·후기가 섞여 보일 수 있던 캐시 키를 상품별로 나눴습니다.

### 4. 디자인 통일과 접근성

**문제**
화면마다 카드 모양, 여백, 버튼 스타일이 달랐습니다. 클릭할 수 있는 카드 대부분이 `div`라 키보드나 스크린리더로는 쓸 수 없었습니다.

**해결**
- 색·모서리·그림자를 디자인 토큰으로 모으고, 회색 바탕 위 흰 카드와 누르면 들어가는 점토(clay) 버튼으로 모든 화면을 맞췄습니다.
- 카드 안에 하트 같은 다른 버튼이 있어 `<button>`으로 바꿀 수 없는 곳은 `role`·`tabIndex`·Enter/Space 처리를 묶은 공통 함수로 키보드 조작을 지원했습니다.
- 키보드로 이동할 때만 포커스 테두리를 보여 주고, 움직임 줄이기 설정을 켠 사용자에게는 애니메이션을 끕니다.
- 320px 화면에서 달력 토요일이 잘리거나 긴 주문번호가 화면 밖으로 나가던 문제를 고쳤습니다.

### 5. 실제 사용 흐름으로 QA

버튼이 눌리는지만 보지 않고 실제 기능 흐름(담기 → 구매 → 결제 → 취소, 리뷰·문의 작성, 회원정보 수정, 로그아웃 상태 접근)을 따라가며 확인했습니다. 이 과정에서 찾아 고친 문제입니다.

- 재고보다 많은 수량을 고를 수 있던 문제
- 날짜가 지난 장바구니 상품을 바로 구매할 수 있던 문제
- 장바구니 담기가 실패해도 "담겼습니다"가 먼저 뜨던 문제
- 닉네임 중복 확인 뒤 글자를 바꿔도 그대로 저장되던 문제
- 공백만 입력한 문의·리뷰가 글자 수 검사를 통과하던 문제
- 별점이 "4.8.0"처럼 보이던 표시 오류

### 6. 배포: Jenkins·Docker에서 EC2 정적 배포로

처음에는 Jenkins와 Docker로 빌드·배포했는데, 프론트엔드 빌드와 배포 시간이 길었습니다. 지금은 빌드한 정적 파일을 AWS EC2에 올리고 Caddy가 직접 서빙합니다. Caddy가 HTTPS 인증서 발급과 갱신을 맡고, SPA 새로고침은 `try_files {path} /index.html`로 처리합니다.

## 화면

<details open>
<summary><b>메인, 탐색, 상세</b></summary>
<br />
<table width="100%">
  <tr align="center">
    <td width="50%"><img src="docs/screens/01-home.jpg" width="65%" alt="메인" /></td>
    <td width="50%"><img src="docs/screens/02-search.jpg" width="65%" alt="검색" /></td>
  </tr>
  <tr align="center"><td><sub>메인: 추천·인기 상품</sub></td><td><sub>검색: 최근 검색어·후기 좋은 체험</sub></td></tr>
  <tr align="center">
    <td width="50%"><img src="docs/screens/03-favorite.jpg" width="65%" alt="관심상품" /></td>
    <td width="50%"><img src="docs/screens/04-detail.jpg" width="65%" alt="상품 상세" /></td>
  </tr>
  <tr align="center"><td><sub>관심상품</sub></td><td><sub>상품 상세</sub></td></tr>
  <tr align="center">
    <td width="50%"><img src="docs/screens/05-detail-inquiry.jpg" width="65%" alt="상품 문의" /></td>
    <td width="50%"><img src="docs/screens/06-detail-review.jpg" width="65%" alt="상품 후기" /></td>
  </tr>
  <tr align="center"><td><sub>상품 문의</sub></td><td><sub>상품 후기</sub></td></tr>
</table>
</details>

<details>
<summary><b>장바구니, 결제</b></summary>
<br />
<table width="100%">
  <tr align="center">
    <td width="50%"><img src="docs/screens/07-cart.jpg" width="65%" alt="장바구니" /></td>
    <td width="50%"><img src="docs/screens/08-orderform.jpg" width="65%" alt="주문서" /></td>
  </tr>
  <tr align="center"><td><sub>장바구니</sub></td><td><sub>주문서</sub></td></tr>
  <tr align="center">
    <td width="50%"><img src="docs/screens/09-toss.jpg" width="65%" alt="토스 결제창" /></td>
    <td width="50%"><img src="docs/screens/10-pay-success.jpg" width="65%" alt="결제 완료" /></td>
  </tr>
  <tr align="center"><td><sub>토스페이먼츠 결제창 (테스트)</sub></td><td><sub>결제 완료</sub></td></tr>
</table>
</details>

<details>
<summary><b>마이페이지, 회원정보</b></summary>
<br />
<table width="100%">
  <tr align="center">
    <td width="50%"><img src="docs/screens/11-mypage.jpg" width="65%" alt="마이페이지" /></td>
    <td width="50%"><img src="docs/screens/12-myinfo.jpg" width="65%" alt="회원정보" /></td>
  </tr>
  <tr align="center"><td><sub>마이페이지</sub></td><td><sub>회원정보</sub></td></tr>
  <tr align="center">
    <td width="50%"><img src="docs/screens/13-name.jpg" width="65%" alt="이름 변경" /></td>
    <td width="50%"><img src="docs/screens/14-nickname.jpg" width="65%" alt="닉네임 변경" /></td>
  </tr>
  <tr align="center"><td><sub>이름 변경</sub></td><td><sub>닉네임 변경·중복 확인</sub></td></tr>
  <tr align="center">
    <td colspan="2"><img src="docs/screens/15-phone.jpg" width="32%" alt="전화번호 변경" /></td>
  </tr>
  <tr align="center"><td colspan="2"><sub>전화번호 변경</sub></td></tr>
</table>
</details>

<details>
<summary><b>주문, 리뷰, 문의</b></summary>
<br />
<table width="100%">
  <tr align="center">
    <td width="50%"><img src="docs/screens/16-orders.jpg" width="65%" alt="주문 내역" /></td>
    <td width="50%"><img src="docs/screens/17-order-detail.jpg" width="65%" alt="주문 상세" /></td>
  </tr>
  <tr align="center"><td><sub>주문 내역</sub></td><td><sub>주문 상세</sub></td></tr>
  <tr align="center">
    <td width="50%"><img src="docs/screens/18-cancel.jpg" width="65%" alt="취소 신청" /></td>
    <td width="50%"><img src="docs/screens/19-claims.jpg" width="65%" alt="취소·반품 내역" /></td>
  </tr>
  <tr align="center"><td><sub>취소 신청</sub></td><td><sub>취소·반품 내역</sub></td></tr>
  <tr align="center">
    <td width="50%"><img src="docs/screens/20-claim-detail.jpg" width="65%" alt="환불 상세" /></td>
    <td width="50%"><img src="docs/screens/21-my-reviews.jpg" width="65%" alt="내 리뷰" /></td>
  </tr>
  <tr align="center"><td><sub>환불 상세</sub></td><td><sub>내 리뷰</sub></td></tr>
  <tr align="center">
    <td width="50%"><img src="docs/screens/22-review-write.jpg" width="65%" alt="리뷰 작성" /></td>
    <td width="50%"><img src="docs/screens/23-my-inquiry.jpg" width="65%" alt="내 문의" /></td>
  </tr>
  <tr align="center"><td><sub>리뷰 작성</sub></td><td><sub>1:1 문의 내역</sub></td></tr>
</table>
</details>

## 주요 기능

**사용자**
| 기능 | 설명 |
| :--- | :--- |
| 로그인 | 카카오·구글 OAuth2 로그인, 회원정보(이름·닉네임·전화번호) 수정 |
| 탐색 | 추천·베스트·전체 상품 목록, 키워드 검색, 최근 검색어 |
| 예약·결제 | 달력으로 날짜 선택, 장바구니, 단일 주문서, 토스 결제 (카드·계좌이체·가상계좌·휴대폰·문화상품권) |
| 주문 관리 | 주문 내역·상세, 취소·반품 신청과 환불 내역 |
| 리뷰 | 별점과 사진 첨부(아이폰 HEIC 자동 변환), 내 리뷰 관리, 부적절한 리뷰 신고 |
| 문의 | 상품 문의, 1:1 문의 작성과 답변 확인 |
| 관심상품 | 하트로 저장, 모든 목록에 즉시 반영 |

**공통 구조**
| 구분 | 설명 |
| :--- | :--- |
| 오버레이 | `openAlert`, `openConfirm`, `openToast` 함수 호출만으로 띄우는 공통 모달·토스트 |
| 상태 분리 | 서버 데이터는 TanStack Query, 화면 상태는 Zustand |
| 주문 상태 표시 | 서버의 영문 상태 코드(`CANCEL_REQUEST` 등)를 한 곳에서 한글 문구와 색으로 변환 |
| 공통 화면 | 빈 목록·불러오기 실패(다시 시도)·404·스켈레톤을 공통 컴포넌트로 통일 |
| 페이지 이동 | 페이지네이션 로직을 공통 훅으로 분리 |

## 로컬 실행

```bash
npm install
npm run dev
```

`.env`에 아래 값이 필요합니다.

| 이름 | 설명 |
| :--- | :--- |
| `VITE_SERVER_IP` | API 서버 주소 |
| `VITE_TOSS_CLIENT_KEY` | 토스페이먼츠 클라이언트 키 |
