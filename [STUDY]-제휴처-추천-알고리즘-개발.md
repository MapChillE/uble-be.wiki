✏️ 작성자: [@hayong39](https://github.com/hayong39)

<br>

<h2>1. 소개</h2>
<p>사용자의 관심사, 행동, 위치 등을 종합적으로 반영하여 <strong>개인화된 매장 추천</strong> 제공한다.</p>
<br><br>
<h2>2. 사용 데이터</h2>
<ul>
<li>user : 성별, 생년월일</li>
<li>user_category : 관심 카테고리</li>
<li>brand_click_log / store_click_log : 제휴처/매장 클릭 로그</li>
<li>usage_history : 매장 이용 기록</li>
<li>bookmark : 즐겨찾기</li>
<li>search_log : 검색 로그</li>
<li>brand_embedding / store_embedding : 제휴처/매장 정보 벡터</li>
</ul>
<br><br>
<h2>3. API 명세</h2>

Method | Endpoint | 설명
-- | -- | --
POST | /vectors/brand | 제휴처 정보 임베딩
POST | /vectors/store | 매장 정보 임베딩
GET | /recommend | 콘텐츠+행동+위치 기반 추천
GET | /recommend/hybrid | ALS+콘텐츠+위치 기반 추천

<br><br>

<h2>4. 추천 로직</h2>
<h3>📍 하이브리드 추천 필요성</h3>
<ul>
<li>벡터 기반 유사도 추천만 하는 경우
<ul>
<li>인기 없는 매장도 자주 노출</li>
</ul>
</li>
<li>인기 기반 추천만 하는 경우
<ul>
<li>모든 사용자에게 동일한 결과 추천</li>
</ul>
</li>
</ul>
<br><br>
<h3>📍 방법 1 : 콘텐츠 기반 필터링 + 행동 로그 분석 + 위치 필터링</h3>
<p><strong>✔️ 알고리즘 개요</strong></p>
<ol>
<li>Embedding 유사도 계산
<ol>
<li>사용자 정보를 통합하여 만든 텍스트를 SenetenceTransformer로 임베딩</li>
<li>매장 정보 임베딩과 코사인 유사도 계산</li>
</ol>
</li>
<li>행동 로그 기반 가중치 부여
<ol>
<li>클릭 수와 이용 내역을 활용하여 인기 보정</li>
<li>실제 가중치 : 0.7 * 유사도 + 0.3 * 인기 점수</li>
</ol>
</li>
<li>위치 기반 필터링
<ol>
<li>ST_DWithin을 사용하여 반경 내 매장 필터링</li>
</ol>
</li>
</ol>
<br>
<p><strong>✔️ 장점</strong></p>
<ol>
<li>cold start 사용자 대응 가능</li>
<li>실시간 반응성</li>
</ol>
<br>
<p><strong>✔️ 단점</strong></p>
<ol>
<li>협업 정보 반영 불가</li>
<li>제휴처 브랜드 중심 정보 손실
<ol>
<li>개별 매장 기준으로 추천되므로 제휴처 브랜드 차원의 사용자 선호가 반영되지 않음</li>
<li>지점 간 유사성이 무시되고, 인기 적은 지점은 누락될 수 있음</li>
</ol>
</li>
</ol>
<br><br>
<h3>📍 방법 2 :  콘텐츠 기반 필터링 + 협업 필터링 기반 ALS + 위치 필터링</h3>
<p><strong>✔️ ALS 도입 이유</strong></p>
<p>콘텐츠 기반 필터링만 사용하면 사용자의 명시적 특성만 반영된다.</p>
<p>다른 사용자들과의 행동 패턴 유사성을 기반으로 암묵적 선호도를 효과적으로 반영하기 위해 ALS를 도입했다.</p>
<br>
<p><strong>✔️ ALS 학습시킬 기준 선택</strong></p>
<ul>
<li>store 기준 ALS
<ul>
<li>매장 수가 많아 희소 행렬(sparse matrix)가 심화되어 ALS 학습이 불안정해질 수 있다.</li>
<li>동일 브랜드라도 지점마다 클릭로그와 이용내역이 분산되기 때문에 매장 단위 선호도 학습이 어렵다.</li>
<li>사용자의 일반적인 선호보다 지역 특성이 강조되는 결과가 나올 수 있다.</li>
</ul>
</li>
<li>brand 기준 ALS
<ul>
<li>브랜드 수는 상대적으로 적으므로 ALS 학습 안정성을 향상시킬 수 있다.</li>
<li>브랜드 정보는 주로 description, category 등에 담겨 있어, 벡터 기반 임베딩 정보와 결합이 더 자연스러움</li>
</ul>
</li>
</ul>
<br>
<p><strong>✔️ 결론</strong></p>
<p>ALS는 브랜드 기준으로 학습하고, 추천된 브랜드의 매장을 사용자 위치를 기준으로 필터링하여 최종 매장을 추천하도록 구현한다.</p>
<br>
<p><strong>✔️ 알고리즘 개요</strong></p>
<ol>
<li>사용자 정보 임베딩
<ol>
<li>관심 카테고리, 이용내역, 즐겨찾기 등에서 사용자 정보 텍스트 통합하여 user_vec 생성</li>
</ol>
</li>
<li>ALS 협업 필터링
<ol>
<li>매장/브랜드 클릭 로그를 기반으로 user-brand sparse matrix 생성</li>
<li>Implicit ALS로 잠재 벡터 학습</li>
<li>user_id에 대해 제휴처 추천</li>
</ol>
</li>
<li>벡터 유사도 계산
<ol>
<li>브랜드 설명 벡터와 user_vec의 코사인 유사도 계산</li>
</ol>
</li>
<li>Hybrid 점수 계산
<ol>
<li>score = 0.5 * als + 0.5*유사도</li>
</ol>
</li>
<li>위치 필터링
<ol>
<li>추천된 제휴처의 매장 중, ST_DWithin을 이용하여 현재 위치 기준 반경 내 매장만 필터링</li>
</ol>
</li>
</ol>
<br>
<p><strong>✔️ 장점</strong></p>
<ol>
<li>협업 정보와 콘텐츠 정보 모두 반영가능하다.</li>
<li>cold-start 사용자에 대응할 수 있다.</li>
</ol>
<br>
<p><strong>✔️ 단점</strong></p>
<ol>
<li>ALS/벡터 비율 고정되어 사용자 특성 반영이 어렵다</li>
<li>브랜드 단위 추천 후 매장은 위치 기반 임의 선택이라 지점 최적화가 부족하다.</li>
</ol>

<br><br>
<h2>5. 기타 고려 사항</h2>
<ul>
<li>향후 사용자별 가중치 조정 기능 고려 (행동 로그 vs 관심사)</li>
<li>LLM 기반 사용자 요약 벡터 도입 고려</li>
<li>Brand → Store 매핑 시, 사용자의 위치와 이용내역을 기반으로 Store 선택하는 로직 추가 고려</li>
</ul>