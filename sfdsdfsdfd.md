# 주요 기능 문서

## 1. 문서 개요

- 개발자: 구성연

## 2. 프로젝트 개요

- 프로젝트 명: Twogether
- 설명: Next.js 쇼핑몰에서 상품 조회 및 관리 기능

## 3. 주요 기능 목록

<div align="center">

| No  | 기능명                   | 간략 설명                                    |                            우선순위                             |
| :-: | ------------------------ | -------------------------------------------- | :-------------------------------------------------------------: |
|  1  | 상품 조회                | 상품을 리스트로 조회                         | ![0순위](https://img.shields.io/badge/0%EC%88%9C%EC%9C%84-blue) |
|  2  | 상품 내역 조회           | 상품 이름과 가격, 세일 정보와 찜 여부를 확인 | ![0순위](https://img.shields.io/badge/0%EC%88%9C%EC%9C%84-blue) |
|  3  | 상품 상세 조회           | 상품 이미지, 디테일, 리뷰, Q&A 정보를 조회   | ![0순위](https://img.shields.io/badge/0%EC%88%9C%EC%9C%84-blue) |
|  4  | 상품 공지, Q&A 조회      | 쇼핑몰의 공지와 Q&A를 조회함                 | ![0순위](https://img.shields.io/badge/0%EC%88%9C%EC%9C%84-blue) |
|  5  | 구매한 상품의 리뷰 조회  | 상품의 리뷰를 조회함                         | ![0순위](https://img.shields.io/badge/0%EC%88%9C%EC%9C%84-blue) |
|  6  | 찜 조회                  | 찜 목록을 조회 페이지                        | ![0순위](https://img.shields.io/badge/0%EC%88%9C%EC%9C%84-blue) |
|  7  | 찜 추가/삭제 (Like 기능) | 관심 상품을 찜 목록에 추가/삭제 및 조회      | ![0순위](https://img.shields.io/badge/0%EC%88%9C%EC%9C%84-blue) |

</div>

---

## 4. 기능 상세

### 4.1 상품 조회

- 설명: 전체 상품 목록을 무한스크롤 방식으로 불러옵니다.
- 사용자 스토리:

  - 사용자는 메인 화면에서 BEST, SALE 목록을 조회할 수 있다.
  - 사용자는 하단 메뉴바를 통해 원하는 카테고리로 진입할 수 있다.
  - 카테고리에 진입한 사용자는 해당 카테고리의 상품 목록을 무한 스크롤 방식으로 확인할 수 있다.
  - 상품 미리보기에서는 이미지 슬라이드를 통해 다양한 이미지를 확인할 수 있다.
  - 각 상품 항목에는 이름, 가격, 찜(하트) 버튼이 함께 제공된다.
  - 상품 이름 또는 이미지를 클릭하면 상세 페이지로 이동된다.

- 주요 흐름:

  1. 페이지 진입 시 `GET {{url}}/products?custom=${customQuery}` 호출

  ```ts
  const customQuery = encodeURIComponent(
    JSON.stringify({
      _id: id,
      'extra.category': productType,
    })
  );
  const data = await getProducts(customQuery);
  ```

  2. 응답으로 받은 상품 데이터를 화면에 렌더링

- 예외/오류 처리:
<table>
  <tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/8c4411c1-cb33-4c4c-bb32-b9e43611db03" width="300" height="650" alt="상품 전체 목록" /></td>
    </tr>
    <tr>
      <td align="center">네트워크 오류, 데이터가 없을 경우</td>
    </tr>
  </tbody>
</table>

- 화면 시안:
<table>
  <tbody>
    <tr>
      <td><img  width="300" height="650" alt="메인 화면 BEST, SALE" src="https://github.com/user-attachments/assets/79b71716-55dd-49e8-8182-052490a772a2" /></td>
      <td><img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/478813ec-aa53-4b2d-8312-ee95c9f3b14a" /></td>
      <td>
        <img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/b0f11a1f-b069-4bab-b8f2-af39e872d709" />
      </td>
      <td>
        <img width="300" height="650"  alt="image" src="https://github.com/user-attachments/assets/358bfc19-a592-4bbe-9807-943874afcc6f" />
      </td>
    </tr>
    <tr>
      <td align="center">메인 화면에서 BEST, SALE 항목 조회</td>
      <td align="center">상품 전체 목록 조회</td>
      <td align="center">카테고리 별 목록 조회(ACC)</td>
      <td align="center">카테고리 별 목록 조회(ROBE)</td>
    </tr>
  </tbody>
</table>

- 우선순위: 필수

### 4.2 상품 상세 조회

- 설명: 선택한 상품의 상세 정보를 한 페이지에서 모두 확인할 수 있습니다.
- 사용자 스토리:

  - 사용자는 상품 카드를 클릭하면 해당 상품의 상세 페이지로 이동된다.
  - 상세 페이지 상단에는 Swiper를 활용한 이미지 슬라이더가 제공된다.
  - 이미지 하단에는 상품의 가격, 옵션(사이즈 등)을 선택할 수 있는 버튼이 표시된다.
  - 상품 정보, 원단 정보, 세탁 방법 등은 ‘디테일’, ‘리뷰’, ‘Q&A’ 탭으로 구분되어 있으며, 각 탭 클릭 시 해당 내용으로 전환된다.
  - 페이지 하단에는 상품 소개 이미지가 추가로 제공되어 상품에 대한 이해를 돕는다.

- 주요 흐름:

  1. 클릭한 상품 ID로 `GET /api/products/{productId}` 호출
  2. `GET {{url}}/replies/products` 호출 후 리뷰 렌더링
  3. `GET {{url}}/posts?type=qna` 호출 후 Q&A 렌더링

- 예외/오류 처리:
  - 404 응답 → “상품을 찾을 수 없습니다.” 표시
  - 리뷰/문의 로드 실패 → 해당 섹션에 “불러올 수 없습니다.” 표시
- 화면 시안:
  - 404
    (이미지 추가)
  - 리뷰/문의 로드 실패
    (이미지 추가)
- 우선순위: 필수

### 4.3 찜 조회/추가/삭제 (Like 기능)

- 설명: 사용자가 관심 상품을 ‘찜’할 수 있도록, 찜 상태에 따라 추가·삭제 API를 호출합니다.
- 사용자 스토리:

  - 사용자는 상품 상세 페이지에서 하트 아이콘을 클릭하여 관심 상품을 찜 목록에 추가하거나 삭제할 수 있다.
  - 하트 아이콘 클릭 시 로그인 여부를 먼저 확인하며, 비로그인 상태에서는 로그인 유도 창이 표시된다.
  - 로그인 상태인 사용자는 자신의 찜 목록을 별도의 페이지에서 조회할 수 있다.
  - 찜 상태에 따라 하트 아이콘이 활성화(ON) 또는 비활성화(OFF)되며, 클릭 시 서버에 찜 추가 또는 삭제 요청이 전송된다.

- 주요 흐름:

  1. 하트 클릭 → 로그인 여부 확인
  2. 비로그인 상태일때

  - 경고창에 로그인이 필요한 서비스입니다 표시 후 로그인 할 것인지 확인함

  3. 로그인 상태일 때

  - 찜 페이지에 접근 하면 추가한 찜 목록 조회 `GET {{url}}/bookmarks/product`호출
  - 찜 상태가 아니면 `POST {{url}}/bookmarks/product` 호출
  - 찜 상태이면 `DELETE {{url}}/bookmarks/{likeId}` 호출

  4. API 응답에 따라 아이콘 토글 및 카운트 업데이트

- 예외/오류 처리:
  - 인증 오류 → 로그인 페이지로 리디렉트
  - 요청 실패 → “찜 기능을 사용할 수 없습니다.” 알림
- 화면 시안: (하트 온/오프 토글 이미지)
- 우선순위: 필수

---

## 5. 용어 정의

- **상품(Product)**: 쇼핑몰에 등록된 아이템
- **찜(Like)**: 사용자가 관심 상품을 저장하는 기능
- **리뷰(Review)**: 구매자가 남기는 상품 평가
- **Q&A**: 상품 문의 및 답변

---

## 6. 부록

- **API 목록**
  | 페이지 | 기능 | 메서드 | 엔드포인트 |
  | ---------------- | ---------------------------------- | :---------: | -------------------------------- |
  | 메인 페이지 | 상품 조회 | ![GET](https://img.shields.io/badge/GET-blue) | `/api/products?custom=${customQuery}` |
  | 상품 상세 페이지 | 상품 상세 조회 | ![GET](https://img.shields.io/badge/GET-blue) | `/api/products/{id}` |
  | 상품 상세 페이지 | 리뷰 조회 | ![GET](https://img.shields.io/badge/GET-blue) | `/api/replies/products/${_id}` |
  | 상품 상세 페이지 | Q&A 조회 | ![GET](https://img.shields.io/badge/GET-blue) | `/api/posts?type=qna` |
  | 상품 상세 페이지 | 찜 한 건 조회 | ![GET](https://img.shields.io/badge/GET-blue) | `/api/bookmarks/product/${id}` |
  | 찜 페이지 | 찜 조회 | ![GET](https://img.shields.io/badge/GET-blue) | `/api/bookmarks/product` |
  | 메인 페이지, 상품 상세 페이지, 찜 페이지, 검색 페이지 | 찜 추가 | ![POST](https://img.shields.io/badge/POST-green) | `/api/bookmarks/product` |
  | 메인 페이지, 상품 상세 페이지, 찜 페이지, 검색 페이지 | 찜 삭제 | ![DELETE](https://img.shields.io/badge/DELETE-red) | `/api/bookmarks/${id}` |

- **외부 연동**
  - Kakao SDK (공유 기능)
