# 전력사용량 예측 모니터링 대시보드

> 전국 17개 시도의 **다음 달 전력 예측치**를 지역끼리 비교하고, 그 예측이 얼마나 정확한지까지 함께 보여 주는 대시보드

![Java](https://img.shields.io/badge/Java_17-437291?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

## 한눈에 보기

| 구분        | 내용                                                                     |
| ----------- | ------------------------------------------------------------------------ |
| 팀·기간     | 4인 · 2026.09.18 ~ 10.16 (상세 페이지 담당은 09.30 ~ 10.12)               |
| **내 담당** | **지역별 상세표 · 지역 선택창 · CSV 내려받기**                            |
| 기술        | Java 17 · Spring Boot · MyBatis · MariaDB · Thymeleaf · Chart.js          |
| 작업일지    | [Notion](https://scratched-ceramic-15c.notion.site/3e290bcc7b07808aae43ddc485a81614) |
| 시연 영상   | [YouTube](https://youtu.be/98vrJBLU5r8) |

예측값 옆에 **지난 12개월 정확도 지표(MAPE·RMSE·MAE)를 같은 표에** 놓았습니다. <br>
예측값을 보는 사람이 스스로 판단할 수 있도록 했습니다.

## 내가 담당한 부분

| 기능 | 하는 일 | 파일 |
| --- | --- | --- |
| **지역별&nbsp;상세표** | 17개 시도의 예측값과 정확도를 한 표에 보여 줍니다. | [`detail.js`](src/main/resources/static/js/detail.js) |
| **한&nbsp;쿼리로&nbsp;합치기** | 지역·예측·검증 세 테이블을 한 번에 가져옵니다. | [`DetailMapper.xml`](src/main/resources/mapper/DetailMapper.xml) |
| **지역&nbsp;A·B&nbsp;비교** | 최대 두 곳까지 골라 나란히 비교합니다. | [`detail.js`](src/main/resources/static/js/detail.js#L108) |
| **CSV&nbsp;내려받기** | 서버를 거치지 않고 브라우저에서 바로 받습니다. | [`detail.js`](src/main/resources/static/js/detail.js#L531) |
| **화면&nbsp;틀·스타일** | 표 배치와 비율 막대, 선택 상태 색을 짰습니다. | [`detail.css`](src/main/resources/static/css/detail.css) |

## 프로젝트 화면

<picture><img src="docs/demo-detail.gif" alt="지역별 상세표 — 비교 지역 추가" width="900"></picture>

17개 시도의 예측값과 정확도를 한 표에 놓았습니다. 예측량·MAPE 열에는 숫자 옆에 **비율 막대(스파크 바)** 를 그렸습니다.<br>
막대의 길이는 그 지역 값을 전체 최댓값으로 나눈 값이라, 표를 훑기만 해도 큰 지역이 보입니다.

표의 행을 누르면 **비교 지역으로 추가되고 오른쪽 차트가 함께 바뀝니다.** <br>
차트 코드를 직접 부르지 않고 `sessionStorage` 와 커스텀 이벤트로 이었습니다.

<picture><img src="docs/demo-filter.gif" alt="시도 검색창과 CSV 내려받기" width="900"></picture>

지역 칸을 누르면 시도 검색창이 열립니다. **「대」만 쳐도 대구·대전으로 좁혀집니다.** <br>
표에 보이는 내용은 그대로 CSV 파일로 내려받습니다.

## 핵심 코드

<table>
<thead><tr><th width="160">주제</th><th>판단</th><th width="150">코드</th></tr></thead>
<tbody>
<tr><td nowrap><b>세 테이블 한 쿼리</b></td><td>지역·예측·검증을 각각 부르지 않고 <b>JOIN 한 번으로</b> 가져왔습니다.<br>17행이라 화면에서 합치면 코드가 세 곳으로 흩어집니다.</td><td nowrap><a href="src/main/resources/mapper/DetailMapper.xml#L19"><code>DetailMapper.xml:19</code></a></td></tr>
<tr><td nowrap><b>정렬은 SQL 에서</b></td><td><code>ORDER BY predictedGwh DESC</code> 로 끝내고 <b>JS 는 다시 정렬하지 않습니다.</b><br> 두 군데서 정렬하면 기준이 어긋났을 때 찾기 어렵습니다.</td><td nowrap><a href="src/main/resources/mapper/DetailMapper.xml#L46"><code>DetailMapper.xml:46</code></a></td></tr>
<tr><td nowrap><b>셀마다 함수 하나</b></td><td><code>makeSidoCell</code> · <code>makeForecastCell</code> 처럼 <b>셀 종류별로 쪼갰습니다.</b><br>한 함수에서 if 로 나누면 열이 늘 때마다 길어집니다.</td><td nowrap><a href="src/main/resources/static/js/detail.js#L384"><code>detail.js:384</code></a></td></tr>
<tr><td nowrap><b>비율 막대</b></td><td>길이를 이 지역 예측값 ÷ <b>전체 최댓값</b>으로 잡았습니다.<br>절대값으로 그리면 경기도 하나 때문에 나머지가 전부 안 보입니다.</td><td nowrap><a href="src/main/resources/static/js/detail.js#L418"><code>detail.js:418</code></a></td></tr>
<tr><td nowrap><b>지역 A·B</b></td><td>세 번째를 고르면 <b>A 가 밀려나고 B→A, 새 지역→B</b> 로 옮겼습니다.<br>두 곳을 채운 뒤 막아 버리면 쓰는 사람이 먼저 지워야 합니다.</td><td nowrap><a href="src/main/resources/static/js/detail.js#L108"><code>detail.js:108</code></a></td></tr>
<tr><td nowrap><b>선택 상태 공유</b></td><td><code>sessionStorage</code> 와 <code>region:selected</code> 커스텀 이벤트를 썼습니다.<br>팀원 차트 코드와 <b>서로를 직접 부르지 않고</b> 느슨하게 이었습니다.</td><td nowrap><a href="src/main/resources/static/js/detail.js#L33"><code>detail.js:33</code></a></td></tr>
<tr><td nowrap><b>CSV</b></td><td><code>Blob</code> 과 <code>&lt;a download&gt;</code> 으로 만들었습니다.<br>서버에 파일을 만들지 않으니 <b>엔드포인트도 저장 공간도 필요 없습니다.</b></td><td nowrap><a href="src/main/resources/static/js/detail.js#L531"><code>detail.js:531</code></a></td></tr>
</tbody>
</table>

## 보완할 점

- 예측은 **과거 같은 달 평균 날씨**를 넣고 계산해서, 실제 날씨가 평년과 다르면 빗나갑니다.
- 지역 비교가 **두 곳까지**입니다. 셋 이상 겹쳐 보는 기능은 넣지 못했습니다.
- 표는 17행 고정이라 페이징·검색이 없습니다. 행이 늘면 다시 설계해야 합니다.

## 배운 점

1. **숫자 하나만 보여 주면 판단할 수 없습니다.** 예측값 옆에 정확도 지표를 같이 놓고 나서야 표가 쓸 만해졌습니다.
2. **같은 일을 두 군데서 하지 않습니다.** 정렬을 SQL 과 JS 양쪽에서 하면 기준이 어긋났을 때 어디가 맞는지 알 수 없습니다.
3. **팀원 코드와는 느슨하게 잇습니다.** 서로의 함수를 직접 부르는 대신 이벤트로 알려, 팀원 코드가 바뀌어도 제 쪽은 깨지지 않습니다.
