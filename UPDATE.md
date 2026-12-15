# 업데이트 기록

## 2026-11-03 · 로렘 입숨 생성기 신규 등록

- 새 독립 저장소 `lorem-ipsum-generator`의 실제 생성 기능·공개 주소·원본 공유 이미지를 확인하고 한국어 대표 카드 1개를 추가했다. GitHub 저장소 생성 시각 `2026-11-03T12:46:39Z`로 정렬해 최신 앱을 상단에 표시한다. 기존 262개 앱 기록은 그대로다.
- 앱은 한국어 루트와 영어·일본어·중국어·스페인어·프랑스어의 6개 생성 화면 및 각 개인정보 페이지를 제공한다. 메인 사이트 8개 번역 카탈로그에도 이름·설명을 추가하고 기존 디자인으로 18개 메인/앱 목록을 생성했다.
- 앱 12개 HTML의 GA4·GTM+noscript·AdSense·Cloudflare·공통 도서 배너와 공개 파일 내용을 검증했다. 기존 로더를 유지하며 미리보기는 외부 추적 요청을 차단한다. 생성 내용과 설정은 브라우저 안에서만 처리한다. 앱 회귀검사 13개 통과.
- 루트 사이트맵 인덱스에 앱의 sitemap.xml을 연결하고 메인 leaf에 6개 언어 진입 주소를 추가했다. 이전 메인 leaf의 1,419개 URL과 메타데이터를 보존했다. 전체 앱 API·RSS·JSON Feed 및 robots를 재생성했다.
- 빌드 멱등성·9개 언어 검사·RSS/JSON Feed·상호작용·언어 선택·저장소 그룹 검사 통과. 신규 카드 중복 없음·18개 페이지 최신 상단 노출·언어별 목적지·사이트맵 연결 별도 검사 통과.
- `check_site.py` 전체 범위 검사는 이전 정리에서 삭제한 world-law-de/world-law-kr-acts/world-law-kr-orders 형제 체크아웃 부재로 제한된다. 규칙을 완화하지 않았다. 브라우저가 Work 설정에서 비활성화돼 실제 UI 실측은 미검증이다.
- 공개 배포·하위 사이트맵 검사 결과와 커밋은 workspace `.tools/lorem-ipsum-20261103/` 및 `updateque.md`에 기록한다.

## 2026-10-29 · Says 카드·앱 홈 공유 이미지에 인물 사진

- Says 25개 중 재사용 조건을 확인한 24명의 기존 인물 사진을 메인과 앱 목록 카드에 적용했다. 9개 언어의 메인·앱 목록 18페이지에 사진 카드 432개를 생성한다. 가로 카드에서도 사진 전체와 얼굴을 보존하도록 `object-fit:contain`을 사용하며 기존 1열 배치와 디자인을 유지한다.
- 사진 JPEG 24개와 원본 credit JSON 24개는 각 앱의 자산을 바이트 그대로 복사했다. 사진마다 원작가·필수 귀속 표기·원출처·사진별 라이선스 링크·기존 수정 공지를 접이식 출처에 표시하고, 공개 API와 구독 피드에도 귀속 정보를 보존한다. CC BY-SA 사진 4개는 해당 사진의 기존 라이선스를 유지한다. Takaichi의 `首相官邸ホームページ` 표기도 보존한다.
- 각 Says 앱 홈 24곳의 OG·Twitter 공유 이미지도 같은 인물의 기존 JPEG URL로 연결했다. 실제 JPEG 치수와 alt를 제공하고 메타 중복을 방지하며 생성기 재실행에도 유지한다. 생성 HTML 변경 범위는 앱별 홈 한 개다. 본문·피드·비홈 HTML 178,076개·canonical·GA4·GTM 및 noscript·AdSense·Cloudflare를 보존했다. SNS가 이미 저장한 미리보기 캐시의 즉시 갱신까지 뜻하지 않는다.
- Tibo는 상업적 재배포가 허용된 실제 인물 사진을 확보하지 못해 기존 대체 이미지를 유지했다. 공개 프로필 사진이나 2차 사이트의 불확실한 라이선스 라벨을 재사용 허가로 간주하지 않았다.
- 기존 260개 앱의 ID·주소·게시 시각·순서·설명·번역을 보존했다. 사진 외 236개 레코드 및 4,248개 생성 카드는 동일하다. 공유 CSS 버전만 갱신해 오래된 출처 스타일 캐시를 분리한다. 사이트맵 동기화 source 243개·앱 leaf 271개와 기존 루트 사이트맵·robots 내용은 그대로다.
- 사진·귀속·생성 카드 전수 대조와 표준 검사 9개가 통과했다. 로컬 전체 검사 2개는 이전과 동일하게 삭제된 과거 형제 체크아웃 때문에 제한되며 검사 규칙을 완화하지 않았다. 원본 사진의 인물·무결성을 확인하고 로컬 모바일에서 사진 로딩·검색·출처 펼치기를 관찰했다. 최종 공개 커밋·Pages·HTTP 응답 대조와 운영 화면 검증은 워크스페이스 `UpdateQue.md` 및 `.tools/says-faces-20261029/` 릴리스 기록에 연결한다.

## 2026-10-29 · 메인 대기열 1회 동기화·검증

- 사용자 요청에 따라 UpdateQue.md 전체와 현재 카탈로그를 한 번 대조했다. 새로 추가할 공개 앱 0개·필수 설명 변경 0개다. 과거 대기·미체크 항목은 후속 완료 기록과 실제 등록 상태로 해소돼 있으며 중복 카드를 만들지 않았다. 기존 260개 카드의 ID·URL·이미지·게시 시각·순서·언어 경로·번역을 보존했다.
- Says 25개는 최신 텍스트 우선 앱과 기존 카탈로그 설명을 대조했다. 상세의 공식 임베드는 계속 제공되므로 현재 설명과 충돌하지 않는다. 선택적 카피 확장은 이번 필수 갱신으로 간주하지 않았다. 미공개 후보 6명과 preparing 자식 저장소는 새 카드에 등록하지 않았다.
- 사이트맵 소스를 동기화하고 전체 사이트를 재생성했다. 등록 source 243개·앱 leaf 271개이며 생성물 90개는 기존 커밋과 바이트/줄바꿈 기준 동일하다. 9개 언어 메인·앱 목록 18페이지의 4,680개 생성 카드와 기존 사이트 디자인·주요 섹션·검색/분류·언어 선택·피드/API를 보존했다.
- 빌드 최신성·현지화·canonical·syndication·저장소 그룹·JS 구문·상호작용·언어 선택·사이트맵 회귀 검사 9개가 통과했다. 기존 로컬 전체 검사 2개는 삭제된 과거 형제 체크아웃 때문에 제한된다. 검사 규칙을 완화하지 않았고 최종 공개 전체 지도 검증은 별도 릴리스 기록에 연결한다.
- 운영 브라우저에서 모바일 260개·가로 넘침 없음, 검색 1개/빈 결과 0개/초기화, 데스크톱 1열 배치와 연결 URL을 확인했다. 마지막 이미지 표시 확인 도중 브라우저 연결이 중단돼 이미지 페인팅 완료는 주장하지 않는다. 대신 대상 SVG의 HTTP 200·Git 바이트 동일성과 XML 유효성을 확인했다. 이번 작업에는 UI·이미지·게시자 통합 변경이 없다.
- 이 커밋은 UPDATE.md의 1회 처리 기록만 추가한다. 앱 25개 원본 저장소나 기존 카탈로그 데이터는 수정하지 않았다. 최종 커밋·푸시·동일 커밋 GitHub Pages·공개 파일·사이트맵 결과는 워크스페이스 UpdateQue.md와 `.tools/catalog-once-20261029/`에 별도 기록한다. 새 Search Console 제출·색인 완료는 주장하지 않는다.

<!-- says-text-first-20261029:released-apps -->
## 2026-10-29 · Says 25개 텍스트 우선 목록·상세 본문과 임베드

- 사용자 정정에 따라 메인·인기/최신 목록·정적 HTML 피드·연월일 탐색·Shuffle·검색 결과는 게시물 임베드와 원문 로드 버튼을 제거했다. 출처 본문 미리보기를 바로 표시하며 텍스트 링크를 누르면 기존 상세 페이지로 이동한다. 상세에는 확보된 전체 출처 텍스트와 공식 원문 임베드를 함께 표시한다.
- 목록은 최대 800 Unicode codepoints이며 넘으면 원문 앞 799자와 생략 부호를 사용한다. 새 요약·윤문·번역을 만들지 않는다. 부분 본문·공식 메타 설명·출처 자체 빈 본문·미디어·미확보 상태를 구분하고 없는 본문을 생성하지 않는다. 원자료 ID·날짜·시각·원본 데이터와 기존 178,403개 HTML/사이트맵 URL을 보존했다.
- Python 앱 24개는 원자료를 덮어쓰지 않는 원문 overlay 61,624건(비어 있지 않은 원문/공식 메타 설명 61,603건·출처 빈 본문 21건)을 연결했다. Trump는 기존 90,390건의 본문을 보존하고 공식 공개 UI에서 확인한 77건의 본문·8건의 미디어 전용 기록을 별도 overlay로 추가했다. 원문 재현 정확성과 출처 상태 검증을 권리 보유 또는 플랫폼 전문 수집 완료 주장으로 바꾸지 않는다.
- 최대 100개 인기 글·좋아요 스냅샷 순서·인기 글과 중복되지 않는 최신순 HTML 무한스크롤·우측 연월 메뉴·원문 링크를 유지했다. 정확한 좋아요 수가 없는 Zuckerberg는 최신순 표시를 유지한다. 24개 독립 사진의 출처·라이선스와 Tibo 대체 안내를 보존했다. 메인에는 프로필용 게시물 임베드도 로드하지 않는다.
- 이전 임베드 목록/월 JSON 캐시가 재사용되지 않도록 HTML·메뉴 fetch의 no-store, 월 JSON 버전 쿼리·동일 호스트 요청, JS/CSS 버전을 반영했다. Trump 검색 생성 및 source ID 규약을 고쳤고 새 원문 overlay도 검색에 포함한다. 상세 설정 중복을 줄여 Trump 출력 981,005,326 bytes를 확인했다.
- 25개 앱의 커밋·푸시와 동일 커밋 GitHub Pages main:/docs built 및 공개 537개 리소스를 대조했다. HTML은 줄바꿈·동일 토큰 Cloudflare edge beacon과 공식 이메일 난독화의 정확한 원문 복원만 정규화하고 나머지 내용의 동일성을 요구했다. JS/CSS·JSON·이미지는 원시 바이트 대조다. 실제 화면에서 이메일을 포함한 본문과 상세 링크 일치도 확인했다.
- GA4·GTM+noscript·AdSense·Cloudflare·canonical·More Apps는 전 178,403 HTML 검사 근거를 유지한다. 로컬 광고·분석·임베드 요청 차단, 사용자 입력의 custom analytics 전송 금지와 Astra 광고 예외를 보존했다.
- 최종 런타임 테스트 963개 통과. 독립 원문/HTML/validator 검토와 모바일 25개 운영 홈에서 본문 링크·메타데이터·상태 고지 및 게시물 임베드 0개를 확인했다. 대표 무한스크롤 20→40개, Shuffle 50개, 메뉴·본문 클릭 이동, X/Truth 상세의 텍스트와 실제 공식 임베드를 확인했다. 전면 광고는 Close ad로 닫았고 광고 대상은 클릭하지 않았다. 실물 기기·OS 공유 송신·검색엔진 색인 완료는 주장하지 않는다.
- 본사이트 변경은 이 UPDATE.md뿐이다. 대표 카드 260개·기존 번역·순서·게시 시각·설명·아이콘·디자인·CSS/JS·카탈로그·피드/API·사이트맵·robots를 바꾸지 않았다. 사이트맵은 기존 루트 참조 272개·앱 leaf 271개·메인 1,417 URL·고유 전체 213,174 URL 구조를 유지한다. 추가 후보 6명의 앱이나 새 번역은 만들지 않았다.
- 최종 메인 커밋·Pages·공개 파일/전체 사이트맵 검증 및 모든 앱 최종 SHA는 워크스페이스 UpdateQue.md와 `.tools/says-text-first-20261029/`의 publish.json·live-check.json·browser-local.json·browser-live.json·final-runtime.json·text-first-source-review.json·catalog-release.json·completion.json에 기록한다. 이 문서 자체는 메인의 후속 배포·검색엔진 색인 완료를 대신하지 않는다.

## 2026-10-29 · Says 25개 피드·사진·사이트맵 갱신

- 기존 Says 앱 25개의 새 피드 버전 커밋·푸시 및 동일 커밋 GitHub Pages 배포를 확인했다. 앱 공개 HTML·사이트맵·JSON·JS/CSS·사진 등 506개 응답을 푸시한 Git 원본과 대조했다. HTML은 검증한 동일 토큰 Cloudflare edge beacon 및 줄바꿈만 구분한다.
- 새 피드 HTML 7,016개와 별도 `archive-menu.html` 25개, 합계 7,041개 URL을 기존 앱 leaf 사이트맵에 추가했다. 대상 25개 앱의 전체 HTML/사이트맵 URL은 178,403개다. 전역 루트 색인에는 기존 앱 leaf를 그대로 직접 연결하며 앱 색인을 중첩하지 않는다.
- 기존 연·월·일·개별 게시물 탐색을 보존하면서 앱 홈에서 피드와 최대 100개 인기 글, 좋아요 메타데이터·원문 임베드·원문 링크를 제공한다. 좋아요는 출처 스냅샷 수치이며 미확보 값을 0으로 만들지 않는다. 본사이트의 대표 카드 260개, 순서·게시 시각·설명·아이콘·기존 번역과 원래 디자인은 유지했다. 대상 앱의 사이트맵 갱신일만 필요한 범위에서 2026-10-29로 맞췄다.
- 앱 24개에는 재사용 권리를 확인한 인물 사진과 저작자·원본 출처·라이선스·수정 고지를 유지했다. Tibo는 검증된 재사용 가능 사진을 확보하지 못해 공식 X 게시물 임베드의 프로필 사진을 표시한다. 사진·프로필 임베드는 인물의 제휴나 보증을 뜻하지 않는다. 본사이트 카드 이미지는 기존 자체 SVG를 유지한다.
- 원문 TXT 작업은 로컬 전용이다. 25개 앱 기록 159,261건 중 비어 있지 않은 TXT 자료 151,993건, 출처 자체 빈 본문 21건, 확보하지 못한 본문 7,247건을 구분해 저장했다. TXT 자료에는 출처 원문과 공식 메타 설명이 섞여 있다. 머스크 자료의 생략 표시 1,260건과 저커버그의 공식 메타 설명 1,128건을 각각 구분하며 완전한 본문으로 간주하지 않는다. 원문을 추정 복구하거나 번역하지 않았으며 TXT 묶음을 공개 앱 저장소·배포에 추가하지 않았다.
- 앱 HTML의 GA4, GTM+noscript, AdSense, Cloudflare, canonical·More Apps 통합과 로컬 요청 차단을 유지한다. 사용자 입력을 앱의 custom analytics 이벤트로 전송하지 않는다. Astra 광고 예외와 본사이트 원래 CSS·검색/분류·언어 선택·주요 섹션을 변경하지 않았다.
- 운영 브라우저에서 하단 자동광고가 Archive 열기 버튼을 덮는 사례를 확인해 앱의 플로팅 버튼을 우측 중간으로 옮기는 위치 보정을 포함한다. 광고 클릭 없이 탐색 기능을 검사하며, 실제 운영 광고 배치와 겹침은 브라우저 결과에 별도 기록한다.
- 브라우저에 남아 있는 이전 정적 에셋 캐시를 갱신하도록 대상 178,403 HTML의 JS/CSS URL에 새 해시·버전 쿼리를 반영했다. 기존 본문·게시물 메타데이터·canonical·탐색 URL 보존 여부와 전체 에셋 버전 치환 결과는 앱 릴리스 근거에서 별도 검증한다.
- 이번 변경은 기존 25개 앱의 사이트맵 갱신과 문서 기록이다. 이재명·윤석열·홍준표·이준석·빌 게이츠·사티아 나델라 6명은 별도 후보이며 새 앱·카드·사이트맵을 추가하지 않았다. 새로운 번역도 만들지 않았다.
- 빌드 최신성·현지화·canonical·피드/API·repository groups·JS 구문·상호작용·언어 선택·사이트맵 회귀검사 등 표준 검사 9개가 통과했다. 기존 전체 로컬 workspace/앱 지도 검사 2개는 삭제된 과거 형제 체크아웃 때문에 제한되며 규칙을 완화하지 않는다. 본사이트의 로컬 지도와 공개 앱 leaf 271개를 함께 검사해 루트 참조 272개·메인 1,417 URL·고유 전체 213,174 URL을 확인했다. 기존 카드/원본 보존도 별도 대조한다. 최종 메인 커밋·푸시·Pages·공개 응답/전체 사이트맵 검사 및 운영 브라우저 결과는 워크스페이스 UpdateQue.md와 `.tools/says-feed-20261029/catalog-*` 근거에 별도 기록한다. 이 준비 기록만으로 메인 배포·검색엔진 색인 완료를 주장하지 않는다.

## 2026-10-29 · 정치인 Says 앱 20개 등록

- Zelenskyy, Mélenchon, Milei, Petro, Bukele, Wilders, AOC, Sanders, Vance, Newsom, Cruz, Farage, Kono, Takaichi, Modi, Macron, Lula, Le Pen, Bardella, Sánchez Says의 대표 카드 20개를 추가했다. 기존 240개 원본 항목·게시 시각·이미지·설명을 보존해 총 260개다. 검증한 GitHub 저장소 생성 시각으로 최신순 정렬한다.
- 원본 앱 20개는 각각 커밋·푸시했으며 동일 커밋 GitHub Pages main:/docs built와 공개 496개 응답을 대조했다. 부분 스냅샷 5,152건·6,668 HTML이다. 원문 4,158건, 본인 설명이 붙은 인용 938건, 답글 56건을 수록했다. 출처 361페이지에서 관측한 native repost 카드 발생 1,828건을 제외했으며 전역 고유 리포스트 수로 해석하지 않는다.
- 작성자·최상위 원문 링크·timeline-item 작성자 3개 표식과 리포스트 헤더를 독립 검토했다. 자기 글 리포스트·타인 글·불명확 항목을 제외했다. 계정 운영과 인물의 직접 타이핑 여부, 전체 이력과 수집 범위를 구분한다.
- 사용자 요청대로 번역을 새로 만들지 않았다. 신규 카드와 보조 8언어 카탈로그에는 동일 영어 이름·설명을 사용하고, 기존 번역과 기존 언어 경로는 보존했다. 신규 앱 UI는 영어뿐이며 모든 본사이트 언어에서 검증한 앱 루트로 연결한다. 본문·번역·인물 사진·타인 요약을 복제하지 않고 공식 X 임베드·원문 링크와 자체 제작 이니셜 SVG를 사용한다.
- 9개 언어의 메인/앱 목록 18페이지·4,680개 생성 카드를 검사했다. 기존 디자인·CSS·검색/분류·언어 선택·홈 셸·저장소 그룹 소스를 보존했다. 기존 index 기반 tone 클래스는 생성 규칙대로 유지한다.
- 신규 앱의 sitemap.xml 색인을 중첩하지 않고 leaf 40개를 전역 색인·robots에 직접 연결했다. 루트 참조 272개·앱 leaf 271개·메인 지도 1,417 URL. 기존 URL·메타데이터를 보존하고 RSS·JSON Feed·공개 API도 갱신했다.
- 모든 신규 앱 HTML의 GA4·GTM+noscript·AdSense·Cloudflare, canonical·More Apps를 전수 검사했다. 앱별 collector 9개·publisher/runtime 13개 회귀검사가 통과했다. 로컬 게시자 요청과 외부 임베드는 hostname guard 및 preview CSP로 차단한다. 입력값을 custom analytics로 전송하지 않는다. Astra 광고 예외는 그대로다.
- 원본 앱의 로컬 모바일 20개 홈·월별 랜덤/일별 탐색 검증을 보존하고 운영 브라우저 검증을 별도로 기록한다. 실물 기기·OS 공유 대상 송신·검색엔진 색인 완료를 주장하지 않는다.
- 메인 빌드 최신성·현지화·canonical·피드/API·repository groups·JS 구문·상호작용·언어 선택·사이트맵 회귀검사를 수행한다. 전체 로컬 workspace/앱 지도 검사는 삭제된 과거 형제 체크아웃 때문에 제한되며 검사 규칙은 완화하지 않는다. 원본/생성 카드 보존과 배포 후 전체 공개 leaf 검사로 보완한다.
- 이 항목은 검증한 원본 앱 공개 상태와 본사이트의 준비된 변경을 설명한다. 본사이트 최종 커밋·동일 커밋 Pages·공개 파일 대조·사이트맵 검사 결과는 워크스페이스 UpdateQue.md와 `.tools/politician-says-20261029/catalog-release.json`에 별도 기록한다. 새 Search Console 재제출은 수행하지 않았다.

## 2026-10-29 · Says 앱 4개 등록

- Musk Says, Zuckerberg Says, Tibo Says, Sam Altman Says의 대표 카드 4개를 추가했다. 기존 236개 항목·게시 시각·이미지·설명을 보존해 총 240개다. 검증한 GitHub 저장소 생성 시각으로 최신순 정렬한다.
- 네 앱의 실제 저장소·현재 Pages 커밋·공개 진입점·자체 SVG·사이트맵을 재확인했다. 모두 영어 UI이므로 모든 본사이트 언어에서 확인된 앱 루트로 연결한다. 인물 사진을 새로 복제하지 않고 앱의 자체 SVG 아이콘을 사용했다.
- 머스크 55,099건, 저커버그 1,681건, Thibault Sottiaux(@thsottiaux) 195건, 샘 올트먼 선별 50건의 부분 수집임을 설명에 반영했다. 공식 원문 링크·플랫폼 임베드 방식과 전체 이력·실시간 수집의 차이를 보존했다. 게시물 본문을 본사이트에 가져오지 않았다.
- 한국어와 보조 8언어의 설명 32건, 메인/앱 목록 18페이지의 4,320개 생성 카드를 검사했다. 기존 항목과 원래 디자인·CSS·검색/분류·언어 선택 코드를 유지했다. index 기반 tone 클래스는 기존 생성 규칙을 따른다.
- 앱 sitemap.xml 색인을 중첩하지 않고 leaf 9개를 전역 색인과 robots에 직접 연결했다. 신규 앱 페이지 62,243 URL, 메인 지도 1,397 URL, 루트 참조 232개·앱 leaf 231개. 기존 사이트맵 URL·메타데이터·등록 정보를 보존했다. RSS·JSON Feed·공개 API도 갱신했다.
- 브라우저 375px에서 9개 언어의 240개 카드·최신순·실제 링크·1컬럼·가로 넘침 없음을 확인했다. 새 아이콘은 검색으로 실제 표시한 뒤 36건 모두 로드를 확인해 지연 로딩과 로드 실패를 구분했다. 검색·분류 조합·빈 결과·초기화 및 1280px 데스크톱도 검사했다.
- 빌드 최신성·현지화·canonical·피드/API·repository groups·JS 구문·상호작용·언어 선택·사이트맵 회귀검사 통과. 전체 로컬 workspace와 로컬 앱 사이트맵 검사는 삭제된 과거 체크아웃 때문에 제한되며 검사 규칙을 완화하지 않았다. 기존 236개와 생성 카드 보존 검사를 보완하고 배포 후 전체 공개 사이트맵을 검증한다.
- 네 원본 앱의 커밋과 소스는 그대로 유지하며 게시자 통합 및 Astra 광고 예외를 변경하지 않았다. 로컬 미리보기는 CSP로 추적·광고 요청을 차단했다. 실제 기기·검색엔진 색인 완료·OS 공유 대상 전송은 이번 목록 갱신 검증에 포함하지 않는다.
- 정확한 푸시 커밋·동일 커밋 Pages 완료·공개 파일 대조·전체 공개 지도 결과는 워크스페이스 `UpdateQue.md`와 `.tools/catalog-says-20261029/release.json`에 후속 기록한다.

## 2026-10-28 · 성경 뷰어 등록

- 신규 공개 앱 `bible-viewer`의 한국어 대표 카드 1개를 추가했다. 기존 235개 항목과 게시 시각·이미지·설명을 보존해 총 236개다. 실제 저장소 생성 시각 `2026-10-28T13:08:30Z`에 따라 최신순 상단에 표시한다.
- 앱의 공개 커밋 `b28db733c659e50ef21f76261d627bcd0f8dd159`과 GitHub Pages main:/docs built, 한국어·영어 진입점, 자체 SVG, 출처 페이지와 사이트맵을 재확인했다. 6개 성경 판본과 UI 2개 언어를 구분한다. 원본 성경 앱은 수정하지 않았다.
- 본사이트 9개 언어 메인/앱 목록 18페이지의 설명·아이콘·링크를 생성했다. 영어 카드는 실제 `/bible-viewer/en/`으로, 나머지는 기본 한국어 주소로 연결한다. 검색·분류·빈 결과·초기화와 모바일 375px 1컬럼 배치·가로 넘침 없음을 확인했다. 데스크톱 1280px도 검사했다.
- 앱의 sitemap.xml은 색인이므로 전역 색인에 중첩하지 않고 한국어·영어 leaf 2개를 직접 연결했다. 각 7,143개, 총 14,286개 앱 URL이다. 기존 연결·메타데이터를 보존해 루트 참조 223개·앱 leaf 222개·메인 지도 1,393 URL로 갱신했다. robots·RSS·JSON Feed·공개 API도 재생성했다.
- 기존 시각 디자인·CSS·메인 섹션·검색/필터 코드·언어 선택 코드를 보존했다. 기존 카드의 index 기반 tone 클래스는 기존 생성 규칙을 따른다. 게시자 통합과 Astra 광고 예외를 변경하지 않았다.
- 빌드 최신성·9언어·canonical·피드/API·repository groups·JS 구문·상호작용·언어 선택·사이트맵 회귀검사 통과. 기존 전체 workspace inventory와 로컬 앱 사이트맵 검사는 삭제된 과거 체크아웃 때문에 제한되며 규칙을 완화하지 않았다. 기존 원본 항목·생성 카드 보존 검사를 보완했고 배포 후 전체 공개 사이트맵 검사를 수행한다.
- 이번 기록은 검증된 로컬 변경을 설명한다. 최종 커밋·동일 커밋 Pages 완료·공개 파일 대조·전체 공개 사이트맵 결과는 워크스페이스 `UpdateQue.md`와 `.tools/catalog-bible-20261028/release.json`에 별도 기록한다. 검색엔진 색인 완료나 OS 공유 대상 동작은 주장하지 않는다.

## 2026-10-28 · NOCTURNE 한국어 작품 확장 반영

- 원본 앱은 `0f0ec9d17a872713c2cb7e8171f60c245bb68d62`로 커밋·푸시했고, GitHub Pages `main:/docs`의 동일 커밋 built를 확인했다. 공개 HTML·JSON·TXT·에셋 91개를 그 Git 커밋과 대조했다(HTML은 알려진 동일 토큰 Cloudflare edge beacon 및 줄바꿈만 구분). 공개 카탈로그 22편·자체 사이트맵 28 URL 확인. 이 카탈로그 저장소의 최종 배포 및 전체 사이트맵 검사 결과는 후속 릴리스 기록에 연결한다.
- 기존 `nocturne-library` 카드의 설명을 한국어 10편·영어 원작 12권으로 갱신했다. 원본 앱의 `APP_PUBLIC.json`과 실제 22편 카탈로그·출력 사이트맵 28 URL을 대조했다. 동명일기는 앱 본문 수록이 아닌 별도 외부 원문 안내이므로 22편에 포함하지 않는다.
- 한국어 대표 카드 1개와 보조 8언어 설명을 갱신했다. 실제 리더의 기존 6개 언어 경로(ko·en·es·zh·ja·de)를 명시했다. 지원하지 않는 fr·pt·ru 카드의 링크는 앱 기본 주소를 유지한다.
- 기존 235개 카드의 ID·순서·게시 시각·이미지를 유지했다. 다른 234개 카드와 대상 카드 밖의 생성 페이지 바이트가 그대로임을 18개 메인·앱 목록에서 검증했다. 원래 사이트 디자인·CSS·스크립트를 수정하지 않았다.
- 메인 사이트맵 1,391 URL과 앱 sitemap source 연결을 보존했다. NOCTURNE 6개 언어 URL의 `lastmod`만 `2026-10-28`로 갱신했다. 작품별 22개 상세 URL은 기존에 연결된 앱 자체 사이트맵을 통해 발견한다.
- 사이트맵 동기화·빌드 최신성·9언어·canonical·RSS/JSON Feed/API·repository groups·JavaScript 구문·검색/분류·언어 선택·사이트맵 source 회귀검사 통과. 원래 `check_site.py`는 삭제된 `world-law-kr-orders`, `world-law-kr-acts`, `world-law-de` 체크아웃 누락으로 실패한다. 일반 로컬 사이트맵 검사도 삭제된 과거 앱 체크아웃 때문에 중단된다. 이 검사 규칙은 완화하지 않았다.
- `check_sitemaps.py --remote-leaves`는 로컬 메인 출력과 현재 공개된 앱 leaf 220개의 연결을 검증해 통과했다(루트 참조 221개). NOCTURNE의 신규 작품 페이지 공개 후 전체 공개 검사와 새 URL 수 확인을 별도로 수행해야 한다.
- 앱의 4종 게시자 통합은 앱 소스 빌드와 전 페이지 출력 검사에서 별도로 확인한다. 카탈로그 변경은 게시자 코드나 Astra 예외를 수정하지 않는다. 배포·공개 응답 확인은 별도 릴리스 단계이며, 이 기록은 로컬 반영과 생성 카드 검증 결과다.
- 근거: 워크스페이스 `.tools/nocturne-expansion-20261028/catalog-validation.json`, `catalog-checks.json`, `catalog-*.log`. 최종 커밋·배포 결과는 워크스페이스 `UpdateQue.md`의 후속 릴리스 기록에 연결한다.

## 2026-10-28 · 앱 대기열 1회 반영

### 반영 내용

- 신규 한국어 대표 카드 8개: 시대 환생, 신분 환생, 이세계 전생 치트 뽑기, 강아지로 환생하기, 고양이 환생게임, 도장 만들기, PDF 색상 반전, Trump Says.
- 기존 227개 카드 보존. 총 235개. 기존 환생 여권·생물등록증은 ID·게시 시각·이미지·설명을 유지하고 실제 8개 언어 경로를 추가했다.
- 기존 본사이트 9개 언어의 메인·앱 목록 18페이지에 반영. 보조 8개 언어의 신규 카드 64건 번역. 앱이 지원하지 않는 언어는 확인한 기본 공개 주소로 연결한다.
- 각 저장소의 생성 시각·현재 origin/HEAD·공개 파일·지원 언어·실제 사이트맵을 확인했다. 신규 카드 이미지는 자체 SVG 8개이며, 외부 초상이나 추가 폰트 자산을 사용하지 않았다.
- 메인 히어로·사업 섹션·원래 CSS·검색 및 분류 코드·문의 폼을 보존했다. 카드 1컬럼 구조를 유지한다.
- RSS·JSON Feed·공개 API도 같은 원본에서 다시 생성했다.

### 사이트맵

- 기존 URL·메타데이터·source 행 보존. 메인 지도 1,332개에서 1,391개 URL로 증가.
- `url` + 선택 `additional_urls` 구조로 앱 하나의 여러 leaf를 지원한다. sync·빌드·robots·검사기가 같은 공유 함수를 사용한다.
- Trump Says의 자체 색인을 중첩하지 않고 leaf 3개를 직접 연결했다. 각 leaf는 50,000개 URL 및 50 MiB 이하이며, 앱 경로 이탈·중복·자기참조·중첩 색인을 거부한다.
- 루트 색인 참조 221개, 앱 source 218개, 앱 leaf 220개. 전체 고유 URL 122,914개.
- `check_sitemaps.py --remote-leaves` 추가. 본사이트 생성물은 로컬 원본을 검사하고, 앱 leaf는 공개 HTTP로 읽는다. 기존 로컬·전체 공개 검사 모드는 유지한다.

### 검증

- 빌드 최신성·canonical·다국어·RSS/API·repository groups·JavaScript 구문·검색/분류·언어 선택 검사 통과.
- 다중 leaf 회귀검사 15개 통과. 잘못된 경로·범위 초과·중첩·중복·local/remote/live 모드 포함.
- 18개 생성 카탈로그의 카드 235개·순서·신규 링크·번역·이미지 검사. 전체 72개 HTML의 생성 최신성·링크·제목·ID 검사.
- 기존 227개 원본 데이터 보존과 현존 로컬 앱 저장소 등록을 확인했다. 삭제된 과거 형제 체크아웃 때문에 기존 `check_site.py`의 전체 workspace coverage 검사는 실행 경계가 남는다. 이 규칙을 완화하지 않았으며, Git baseline 데이터 보존·현재 저장소 검사·전체 공개 leaf 검사로 별도 검증했다.
- 실제 CUA 브라우저에서 9개 언어 모바일 앱 목록, 검색·분류·빈 결과·초기화, 1컬럼 배치와 가로 넘침을 확인했다. 실물 모바일 기기 검증과 검색엔진 색인 확인은 포함하지 않는다.
- 모든 원본 앱의 4종 publisher 통합은 유지했다. 이 변경은 카탈로그·사이트맵 반영이며 Astra에 광고를 추가하지 않는다. 로컬 브라우저 검사는 미리보기 전용 CSP로 외부 추적·광고 요청을 차단한다.

GitHub Pages 최종 커밋·공개 파일 대조·공개 전체 사이트맵 검사 결과는 워크스페이스 `UpdateQue.md`와 `.tools/catalog-update-20261028/` 릴리스 기록에 연결한다.


## 2026-10-31 — 악보 앱 2개 연결

- 악보 암기(memorize_socre)·초견 도우미(score_reading)를 실제 저장소·기능·한국어 공개 주소·생성일 확인 후 대표 카드 각 1개로 추가했다. 기존 260개 원본 항목 보존, 총 262개. 저장소 생성 시각 기준 최신순과 1컬럼 디자인을 유지했다.
- 보조 8개 언어의 카드 설명·이름을 추가했다. 앱 자체는 한국어만 제공하므로 모든 카드가 검증된 기본 주소로 연결된다. 자체 SVG 아이콘을 연결했다.
- 두 앱의 canonical 홈 URL과 sitemap.xml leaf를 메인 페이지 목록·루트 sitemapindex·robots에 연결했다. 기존 leaf 271개와 메인 URL을 보존하고 앱 leaf 2개를 추가했다. RSS·JSON Feed·공개 앱 API도 재생성했다.
- 9언어 메인/앱 목록 18페이지의 4,716개 카드와 첫 항목 memorize_socre, 중복 없음, 기존 260개 데이터 불변을 검사했다. 빌드 최신성·현지화·상호작용·언어 선택·canonical URL·구독 피드·저장소 그룹·사이트맵 회귀 등 표준 9개 검사 통과.
- 기존 로컬 전체 검사 2개는 삭제된 이전 형제 체크아웃(world-law-kr-acts/world-law-kr-orders/world-law-de 및 appliance-error-guide 등) 때문에 제한된다. 규칙을 완화하지 않고 기존 카드/사이트맵 보존 검사와 공개 지도 순회로 보완한다.
- 앱의 GA4·GTM+noscript·AdSense·Cloudflare 통합을 확인했다. 메인의 기존 게시자 설정과 Astra 광고 금지 예외는 변경하지 않았다.
- Windows 브라우저 제어가 현재 URL 확인 실패로 중단되어 실제 브라우저 레이아웃·파일 업로드·오디오 검증은 완료로 주장하지 않는다. 소스 보존, 런타임 mock, 정적 검사 및 공개 HTTP 배포 대조 결과를 별도로 기록한다. 검색엔진 색인 완료/재제출은 이번 범위에 포함하지 않는다.
- 증거: workspace .tools/music-apps-20261031/의 baseline.json, static-check.json, checks-main.json, publish.json, live-check.json, sitemaps-live.log, completion.json.

## 2026-11-02 — Shared book banner

- Connected all public page types to `https://nanalab.kr/src_cdn/banner/astra.js`. Campaign, design, translated controls and the supplied YES24 book destination are maintained centrally in src_cdn.
- Shared archive assets load the banner on detail/list pages; other HTML and source templates include the stable deferred loader. HTML-only generator adapters retain the connection after rebuilds and pass non-HTML values through unchanged.
- The component is closable for the tab session, clears detected bottom navigation, and hides for modals/fullscreen/mobile input. The Astra practice site remains excluded. No additional analytics or ad-network requests are introduced by the component.
- Existing content, routes and publisher integrations are preserved. Direct HTML changes restore exactly to the baseline when the marked loader is removed. Workspace validation/deployment evidence: `.tools/shared-book-banner-20261102/`.

## 2026-11-12 — 에러 코드 포털 연결

- 새 앱 error-code-directory를 대표 한국어 카드 1개로 추가. 공식 출처 84건, 14개 제품, 코드 4,836개. 실제 GitHub 저장소 생성시각 2026-11-12T00:32:03Z를 사용해 최신순 정렬.
- 기존 앱 264개와 기존 사이트맵 출처 249개·메타데이터 보존. 8개 보조 언어의 이름·설명과 자체 제작 공유 이미지를 추가. 9언어 메인/앱 목록 18곳에서 카드 1개·맨 위 노출 검증.
- 메인 URL 목록에 앱 메인 주소를, 루트 sitemapindex·robots에 앱 sitemap.xml을 연결. 앱 하위 지도에는 코드·탐색·고지 페이지 5,086개 URL이 기재됨. RSS·JSON Feed·앱 API 갱신.
- 앱 전 HTML 5,087개에 GA4·GTM+noscript·AdSense·Cloudflare와 중앙 도서 배너를 소스 빌더로 삽입. 검색어 전송 없음. 앱 회귀 8개·재빌드·내부 링크 135,945개·전 HTML 태그 검증 통과. 기존 DLL/Windows 오류 앱은 변경하지 않음.
- 메인 빌드 최신성·언어 9개·상호작용·구문·구독 피드 검사 통과. 기존 전체 로컬 검사 2개는 삭제된 law 그룹 체크아웃 5개와 aoc-says 등의 부재로 제한됨. 검사 규칙을 완화하지 않음. 신규 카드와 모든 기존 카탈로그 항목·지도 메타데이터 보존 검사는 별도 통과.
- 공개 배포 대조·루트/앱 사이트맵 연결 확인 결과는 workspace .tools/error-code-portal-20261112/ 및 UpdateQue.md에 기록. 실제 브라우저 접근은 채팅에서 비활성화되어 화면 실측을 완료로 주장하지 않음.

## 2026-11-12 — 에러 코드 포털 9개 언어 주소·사이트맵 확장

- 기존 error-code-directory 카드 1개의 languages/language_paths를 한국어(root)·영어·일본어·중국어·스페인어·독일어·프랑스어·포르투갈어·러시아어로 확장. 등록일·생성시각·카드 ID·원래 최신순을 보존. 보조 8개 언어의 설명에서 한국어 전용 안내를 갱신.
- 앱 상세 4,836개 × 9개 언어 = 43,524개 세부페이지. 전체 HTML 45,783개 모두 GA4·GTM+noscript·AdSense·Cloudflare·공유 도서 배너와 self canonical·reciprocal hreflang 유지. 자동 번역 표시·영문 원문·출처·적용 조건·레거시 코드 주의 보존.
- 앱의 언어별 leaf 지도 9개를 메인 인덱스와 robots에 직접 연결. 앱 sitemap.xml 인덱스를 중첩하지 않음. 메인 URL 목록에 검증된 언어별 landing 8개 추가. RSS·JSON Feed·공개 앱 API 갱신.
- 앱 커밋 fca2e22ba518bfb5e4a72ec77b17ac9e43e4eb62, 동일 SHA Pages built 및 workflow43160428043 success. 전체 배포 산출물 45,845개 파일 SHA 대조 통과, 9개 언어/14개 제품군의 대표 공개 파일431개 대조 통과. app 회귀11개·전HTML 원문/번역/태그/언어 전환·1,635,615개 내부 링크·생성파일 재빌드 검증 통과.
- 원문 카탈로그와 기존 메인 디자인·다른 앱 기록은 보존. 브라우저 접근 비활성화로 실제 화면/모바일 실측은 미검증. 검증 상세와 최종 메인 배포 readback은 workspace .tools/error-code-i18n-20261112/ 및 UpdateQue.md에 기록.

## 2026-12-13 — Connect the verified JP03 law shard

- Added world-law-jp-03 to the existing world-law-portal repository group after commit d8e3ff2592e5e6263c15ed5146b672f773010c14 was Pages built and all 521 public files matched committed bytes. Its 500 law snapshots and four interface routes are covered by the new leaf sitemap.
- Kept the existing app card, original app dates, ordering and all app catalog bytes. Added four child landing routes and one leaf reference to the sitemap index/robots discovery. Existing route metadata is retained.
- Build freshness, split-repository tests, nine-language localization, syndication, JavaScript syntax/interactions and all 288 sitemap leaves passed. The full local workspace coverage check remains limited by the existing absent world-law-kr-acts, world-law-kr-orders and world-law-de checkouts; its assertions were preserved.
## 2026-12-13 — Connect verified Japanese law shard JP04

- Associated world-law-jp-04 with the existing world-law-portal app only after exact child/parent Pages builds and public byte verification. Child 58e6c345ad9e11ad5ee1d5bb0f5814018a9dcf3f contains 500 verified MinisterialOrdinance snapshots and 504 HTML pages; official sources, reuse, dated revision/body metadata, omissions and global duplicate checks passed.
- All four publisher integrations, GTM noscript, local-preview guard and the stable shared book banner checked on every new HTML page. Earlier legal pages and provenance pins remain in their existing shards.
- Added four verified language landing routes and the direct JP04 leaf sitemap to host-root discovery. Existing app JSON bytes, dates/order and all 18 homepage/app-directory HTML routes are unchanged; no duplicate app card. Previous sitemap-source records retained exactly. No national completeness, independent legal-force, search indexing or browser-rendering claim.
- Validation: build freshness, repository groups, localization, syndication, JavaScript, interactions and language preference passed. Local generated main/index/robots plus all 289 sitemap files passed using the supported --remote-leaves mode. Full local workspace coverage remains unavailable because the earlier world-law-de/world-law-kr-acts/world-law-kr-orders checkouts are absent; fully local leaf lookup first stops at the deleted aoc-says checkout. Original assertions remain unchanged. Live deployment readback follows publication.

## 2026-12-13 — Link verified machine-translated law pages

- Added a localized machine-translations action to the existing world-law-portal card, eight verified translation hubs, the published world-law-i18n-01 repository group and its direct leaf sitemap. Japanese UI falls back to the verified English translation hub until a Japanese translation exists. No extra card; original app publication dates, ordering, descriptions, design and other repository/source records are preserved. Public app JSON includes the verified translation URLs.
- Translation baseline: 6 deployed Japanese source documents, 48 non-source-language body translations and 58 HTML pages; exact Pages commit ea780dd19f2226b382be2a2125534c685813497f and all 112 public files verified. Every HTML has GA4, GTM/noscript, Cloudflare Web Analytics, AdSense, the local-preview guard and shared book banner. Every translated law retains source revision, official attribution/reuse and omission notices, links its original and marks LLM machine translation in a small footer. Original law body bytes and canonical URLs are unchanged.
- Translation generation continues in a separate repository/work area. Machine translations have no independent human legal review; no national completeness, legal-force, indexing, browser-rendering or actual ad-delivery claim.

## 2026-12-13 — Connect verified Japanese law translations

- Replaced the English fallback in the Japanese world-law-portal card action with the verified /world-law-i18n-01/ja/ hub, exposed it in public app JSON and the existing published repository group, and added its URL to the main sitemap. All original app fields/dates/order, other cards and old sitemap entries/metadata remain unchanged.
- Baseline 2fe7387836646382c45f3e157840256258b05454: 128 translations of 16 source documents, 139 HTML pages and 273 public files, exact Pages built and HTTP/archive-byte verified. Per document, eight target languages exclude its actual original language; English sources therefore add Japanese while preserving existing Japanese-source translation routes. LLM machine-translation footer, sources/reuse/edition/omission notices, four publisher integrations/GTM noscript/local guard and shared banner retained. No human legal review, completeness, indexing or browser-rendering claim.

## 2026-12-13 — Connect verified Japanese law shard JP04

- Associated world-law-de with the existing world-law-portal app only after exact child/parent Pages builds and public byte verification. Child 43d663a7169d8720aecd1568b20cdbc911932fc1 contains 100 verified German legislative snapshots and105 HTML pages; official sources, reuse, dated revision/body metadata, omissions and global duplicate checks passed.
- All four publisher integrations, GTM noscript, local-preview guard and the stable shared book banner checked on every new HTML page. Original German wording, non-authentic consolidation status, source/reuse, execution/build/retrieval distinctions and omission notices retained. Earlier legal pages and provenance pins remain in their existing shards.
- Added five verified language landing routes and the direct German leaf sitemap to host-root discovery. Existing app JSON bytes, dates/order and all 18 homepage/app-directory HTML routes are unchanged; no duplicate app card. Previous sitemap-source records retained exactly. No national completeness, independent legal-force, search indexing or browser-rendering claim.

## 2026-12-13 — Verify500 additional German source pages

- Existing world-law-portal German child now points to verified commit 1d069a26a4db50f93c3cccf99b95ab393b642b4b with600 original-language snapshots/605 HTML and a direct leaf sitemap. Exact child and parent Pages/HTTP checks completed before updating this verification pin.
- No app card, app JSON/date/order,18 homepage/directory HTML routes, language routes, sitemap source records, root sitemap entries or design changed. Existing291-map discovery reaches the updated605-URL German leaf. All publisher integrations, banner, source/edition/omission notices checked; prior100 original pages and catalog pins retained. No national completeness, legal-force, browser rendering or indexing guarantee.

## 2026-12-13 — Verify500 additional German source pages

- Existing world-law-portal German child now points to verified commit 7c2db4a2da173c4a3b8bfebd9c81e0ad4df51f0d with1100 original-language snapshots/1105 HTML and a direct leaf sitemap. Exact child and parent Pages/HTTP checks completed before updating this verification pin.
- No app card, app JSON/date/order,18 homepage/directory HTML routes, language routes, sitemap source records, root sitemap entries or design changed. Existing291-map discovery reaches the updated1105-URL German leaf. All publisher integrations, banner, source/edition/omission notices checked; prior600 original pages and catalog pins retained. No national completeness, legal-force, browser rendering or indexing guarantee.

## 2026-12-13 — Verify500 additional German source pages

- Existing world-law-portal German child now points to verified commit b9974edccd706e093effda0f9c98e960c4ee6b4e with1600 selected official-source snapshots/1605 HTML (including individually labelled source excerpts and three factual-only headings) and a direct leaf sitemap. Exact child and parent Pages/HTTP checks completed before updating this verification pin.
- No app card, app JSON/date/order,18 homepage/directory HTML routes, language routes, sitemap source records, root sitemap entries or design changed. Existing291-map discovery reaches the updated1605-URL German leaf. All publisher integrations, banner, source/edition/omission notices checked; prior1100 original pages and catalog pins retained. No national completeness, legal-force, browser rendering or indexing guarantee.

## 2026-12-13 — Verify12 corrected German text-only renderings

- Existing German child verification points to 671632d52bd2081035c756c02b615378a27acdb8 after exact child/parent Pages and HTTP verification.1600 distinct official-source snapshots remain;12 additive processing corrections produce1612 rendering records/1617 HTML. This is not12 new laws or official amendments. Earlier1600 HTML and four source catalogs remain immutable.
-42 source-bound ASCII table/formula/diagram blocks omitted;23 prose/list/plain form/empty pre nodes retained. Country directory prefers corrected renderings and preserves earlier-rendering links. Four publisher integrations/noscript, central banner and local guard preserved. Main cards/dates/order,18 HTML routes and existing291 sitemap addresses remain unchanged. No national completeness, current-force, browser rendering or indexing guarantee.

## 2026-12-14 — Connect500 additional German official-source records

- Existing German child verification points to faf96211d2b03d11e633f31cb628fa3a5b34d9c7 after exact child and parent Pages/HTTP checks.2100 distinct official-source snapshots/2112 rendering records/2117 HTML, including12 preserved processing corrections.2079 preferred retained normative bodies/21 labelled source-only excerpts, including4 factual-only headings. All1612 older law/rendering pages and five older catalogs preserved.
-22 source-bound pre cases reviewed:11 tables and2 formulas omitted,9 textual form/list cases retained. Official statutory/ordinance annex adoption and2 state-agreement publication facts preserved. Four publisher tags/noscript, shared banner and local guard maintained. App cards/order/dates,18 main routes and all existing291 sitemap addresses unchanged. No national completeness, current force or indexing guarantee.

## 2026-12-14 — Register verified German capacity split2

- world-law-de-02 d961bdde239c35b666b3f9f9c9413ec2359df8fe exact Pages and every1027 public file verified before registration;500 new source records/505 HTML with498 normative bodies and2 source-only excerpts. Existing world-law-de and its2112 rendering records/six catalogs remain unchanged. Germany totals2600 distinct sources/2612 renderings/2622 HTML across2 repositories.
- Existing world-law-portal app card owns the new child repository; no duplicate app card. App dates/order/content and18 HTML routes are byte-identical. Existing291 sitemap entries preserved, index292 entries adds the new505-URL leaf; sitemap-main adds only its5 verified language landing routes. Root robots advertises the new map and preserves prior policies/maps.
- Four publisher integrations/noscript, stable book banner/local guard, source/edition and explicit omission notices preserved. Official-source partial reproduction, no national completeness/current force, human legal review, actual ad delivery or indexing guarantee.

## 2026-12-14 — Connect500 more verified German originals

- Existing de02 grouped repository verification pin refreshed after exact child/parent Pages and HTTP checks. German totals3100 distinct sources/3112 rendering records/3122 HTML across2 repositories;3074 preferred retained normative bodies/26 explicit source excerpts including4 factual-only headings. Prior de1 repository, de02500 earlier law HTML and all7 old catalogs/descriptors preserved; eighth immutable catalog added.
- New500 records:497 retained bodies/3 excerpts, of which2 actual absent bodies and1 source-noindex exclusion-empty body.16 source-bound pre cases:11 table/compound-form blocks omitted with internal instructions/footnotes,5 plain forms/narrative list blocks retained. Full source/adoption/promulgation/reuse/edition/duplicate/independent leaf projection checked. No missing wording reconstructed.
- Exact verified de02 commit: a22354d4d4dee206ec5ae4cb7592da95f920f6d3.
- App cards/order/dates,18 main routes, source list, robots and all292 sitemap index entries unchanged. Existing de02 leaf expands505→1005 canonical URLs; no duplicate leaf/card added. All4 publisher integrations/noscript, central book loader and local guard preserved. No national completeness/current legal force, independent human legal review, actual ad delivery or indexing guarantee.

## 2026-12-14 — Connect another 500 reviewed German official-source records

- Existing de02 grouped-repository pin refreshed after exact child/parent Pages and public-file checks. German totals: 3,600 distinct sources / 3,612 renderings / 3,622 HTML across two repositories; 3,472 preferred normative bodies / 128 explicit source excerpts, including six factual-only headings. All earlier 3,100 source identities, 1,000 de02 law HTML, eight catalogs/descriptors, historical editions and twelve processing corrections preserved.
- New batch: 398 retained bodies / 102 actual-source-absent records, comprising 100 flight-procedure ordinances and two factual-only Mosel tariff/implementation headings. No missing body reconstructed or counted as a translation. Eight source-bound pre cases: three tables / one formula omitted with internal instructions/variable definitions, four plain certificate/heading blocks retained. All source/reuse/own form/incorporation/publication/version/body projection and duplicate checks passed.
- Exact child commit: 417c59ff7a6fc7c728f0239a88d236b80537b232.
- Existing app cards/order/dates, 18 main HTML routes, sitemap source list, robots and all292 sitemap index entries remain byte-identical. Existing de02 leaf expands1,005→1,505 canonical URLs without duplicate cards or index entries. Every generated page retains four publisher integrations/noscript, central book loader and local guard. No national completeness, present legal force, independent human legal review, actual ad delivery or indexing certification.

## 2026-12-14 — Connect 500 more reviewed German official-source records

- Existing de02 grouped-repository pin refreshed after exact child/root Pages and public-file checks. Germany: 4,100 distinct source identities / 4,112 renderings / 4,122 HTML; 3,956 preferred normative body records / 144 excerpts, including seven factual-only headings. All earlier 3,600 identities, 1,500 de02 law HTML, nine immutable catalogs/descriptors and twelve processing corrections preserved.
- New batch: 484 retained normative body records / 16 genuinely absent-source excerpts, including one factual-only order heading. One equal-body pair preserves different official identifiers/publication citations and reciprocal links; 483 distinct nonempty retained body hashes, no new legal amendment inferred. Three source-bound pre blocks: one table omitted, two plain bilingual security-certificate blocks retained. Exact source/reuse/own form/assent/issuing authority/version/projection/duplicates reviewed.
- Exact child commit: bf725a810ee9653674461b31edce763728c63e5c.
- App cards/order/dates, 18 main HTML routes, sitemap source list, robots and all292 index entries remain byte-identical. Same de02 leaf expands1,505→2,005 canonical URLs without duplicate index entries/cards. Every new HTML retains four publisher integrations/noscript, central book loader and local-host guard. No national completeness, present legal force, independent human legal review, actual ad delivery or indexing certification.

## 2026-12-14 — Connect500 additional reviewed German official-source snapshots

- Existing de02 verification pin refreshed only after exact child/root Pages and all archived HTTP/public bytes matched. Germany4600source identities/4612renderings/4622HTML,4443preferred body records/157excerpts including15factual-only headings. New500:487retained bodies/13actually absent originals including8strict factual-only headings. All prior4100identities/2000de02lawHTML,10catalogs/descriptors,12processing corrections and equal-wording publication crosslinks preserved.
- Every500source XML/ZIP/own form/official citation/issuing/adoption/application/reuse/date/duplicate independently checked.28pre:16actual table-form layouts omitted at source positions,12plain certificates/register/signatures retained. Seven annexes link actual parent clauses and private future-amendment limits;one official award procedure linked to its governmental authority and signature. The inspected23MB passport ZIP contributes only193716-byte XML;172JPEGs unextracted/unpublished,generic guard unchanged.
- Exact child commit: 4c0c8cc241ab31d12386f0fd852c2f922571cd06.
- Cards/order/dates/18mainHTML,sitemap source list,robots and292index entries remain byte-identical. Same de02leaf expands2005→2505URLs without duplicate cards/maps. EverynewHTML retains4publisher integrations/GTMnoscript/stablebookloader/localguard. No national completeness,present force,human legal review,actualad delivery or search indexing certification.

## 2026-12-14 — Connect verified German capacity split3

- New world-law-de-03 contains500source records/505HTML:496retained normative bodies,3actual-source absences and1source-noindex-policy exclusion. All selected public files and exactGit/Pages verified before integration; sources remain distinct from complete translations. Both prior German repositories and all11catalog descriptors/pins unchanged. Germany5100distinct sources/5112renderings/5127HTML across3repos.
- Existing world-law-portal app card owns the new child; no duplicate card. App dates/order/content and18HTML routes remain byte-identical. All292previous sitemap entries preserved;293-entry index adds the new505-URL leaf, sitemap-main adds its5verified landing routes, robots retains prior policies/maps.
-4publisher tags/GTMnoscript,stable central banner/local guard and exact source/edition/omission notices preserved. Partial non-authentic text reproduction; no national completeness,current force,human legal review,actual ad delivery or indexing guarantee.

Verified child: bc0a837f58ba03a2bdae9111a3abcee389f7fb33

## 2026-12-14 — Record500 more verified German source records

- Existing world-law-de-03 adds500records:497retained bodies/3actual-source absent excerpts;local1000records/1005HTML. Exact child/rootGit/Pages and public entities checked before recording the new verification pin. Germany5600source identities/5612renderings/5627HTML,5436preferred body records/164excerpts. Earlier source/history/processing/equal-publication records and12old catalog descriptors remain unchanged.
- Only the existing grouped repository verification pin/release note changes. App content/dates/order,18directory routes,all293sitemap addresses,main URL list and robots policies remain byte-identical;existingde03leaf now1005URLs. No duplicate app card.
-4publisher integrations/noscript,centralbookloader/localguard and source/edition/omission notices retained. No national completeness,current force,human legal review,actual ad delivery or indexing guarantee.

Verified child commit: bc3f064ad3476eba29597fd7449e49112af6f532

## 2026-12-14 — Record500 further verified German source records

- Existingde03adds500records:493retained bodies/6actual source absences/1bilingual-table policy exclusion;1500records/1505HTML. Germany6100source identities/6112renderings/6127HTML,5929preferred bodies/171excerpts. Historical1919constitution and different1987country scopes explicitly labelled. Exact child/rootGit,Pages and public entities checked before updating the verification pin.
- Prior13catalog descriptors/rawpins,all history/source dates,maincards/order/dates/18HTML,293sitemap addresses,main URL list and robots remain unchanged. Only existing grouped verification pin and this release note change.4tags/noscript/banner/localguard retained. No national completeness,currentforce,humanlegalreview,ad delivery or indexing guarantee.

Verified child commit: 43de64a9e4f6c80ffb1b5b23f28e98bb0af055ee

## 2026-12-14 — Record55further verified German source snapshots

- De03adds55records:52retained bodies/3actual absences including2factual-only headings,local1555records/1560HTML. Germany6155source identities/6167renderings/6182HTML,5981preferred bodies/174excerpts including17factual headings. Retained6155-row inventory processed,not national completeness. Exact child/rootGit/Pages/public entities checked first.
- Prior14catalogdescriptors/rawpins,all original histories/dates/WRVpartialconstitution/1987country-scope distinctions,maincards/order/dates/18HTML,293map addresses/mainURLlist/robots remain unchanged. Only existing grouped verification pin and release note change.4tags/noscript/banner/localguard retained. No currentforce,humanlegalreview,ad delivery or indexing guarantee.

Verified child commit: 6b57be4ea7aaf632ca8ab000bcd91e31458a733a

## 2026-12-14 — Record3reviewed official-announcement recoveries

-3separate processing corrections recover own official announcement wording from source-bound XMLmarkup;all prior officialsource/edition facts and oldHTML unchanged. Germany6155source identities/6170renderings/6185HTML,5984preferred bodies/171excerpts including17factual headings;15processing corrections,no newsource IDs/legal amendments. Exact child/rootGit/Pages/publicentities checked first.
- Prior15descriptors/rawpins/all histories/partialconstitution/scope distinctions preserved. Existing293sitemap addresses/mainURLlist/robots/cards/order/dates/18HTML remain unchanged;de03leaf grows1560to1563URLs. Only existing grouped verification pin/release note change.4tags/noscript/banner/localguard retained. No currentforce,nationalcompleteness,humanlegalreview,ad delivery or indexing guarantee.

Verified child commit: 19af0520cd4e079ca1c9ce1e42eba78daa8caa20

## 2026-12-14 — Connect original English U.S. Code sections

- Added the published world-law-us repository beneath the existing world-law-portal app and its verified leaf sitemap. The39own Title1sections,43HTML pages and103public files passed source,Git,exactPages and actualHTTPS entity checks before connection. Source:OLRCOnline@119-154. Fourteen note-contained section elements do not inflate the page count.
- All existing appcards,IDs,dates,order and18HTML routes remain unchanged. Preserved all293prior sitemap entries,the metadata for1476mainURLs,and the exact previous group/source records and ordering. The sitemap index has294entries;four new USlanguage landings bring the mainURLlist to1480. No duplicate appcard. All four publisher integrations,GTMnoscript,stable central book banner and local-host guard retained. No national completeness,current-force,human legal-review,ad-delivery or indexing certification.
Verified UScommit: cbf7cb1904bdbbda7717c6798cae8278e912a40d

## 2026-12-14 — Expand verified original English U.S. Code source

- Existing world-law-us grouped source updated to 12d40d4b78c289c66ef3f3cc16fbc14dd2651beb after child221publicfiles and parent20publicfiles passed exactGit/Pages/canonicalHTTP verification. Added58Title3own statutory sections;97owncode sections/101HTMLtotal.6empty repealed placeholders and24note-contained sections are not new body pages. SourceOLRCOnline@119-154,ownenactment/scopedreuse/official58HTML/XML/body/projection/edition/duplicates reviewed. No nationalcompleteness/currentforce/humanreview/ad delivery/indexing guarantee.
- Existing card IDs/dates/order/appsJSON/18HTML,all257source rows/order,294sitemap addresses,1480mainURLmetadata androbots remain byte-identical. ExistingUSsitemapleaf expands43to101URLs;no newcard or duplicate source. All4publisher integrations/noscript/stablebookbanner/localguard retained.

## 2026-12-14 — Expand verified original English U.S. Code source

- Existing world-law-us grouped source updated to 2f9fccd9e2b68aaad429fbd8396cbe88a48da130 after child318publicfiles and parent20publicfiles passed exactGit/Pages/canonicalHTTP verification. Added47Title4own statutory sections;144owncode sections/148HTMLtotal.4note-contained sections are not new body pages. SourceOLRCOnline@119-154,ownenactment/scopedreuse/official47HTML/XML/body/projection/edition/duplicates reviewed. No nationalcompleteness/currentforce/humanreview/ad delivery/indexing guarantee.
- Existing card IDs/dates/order/appsJSON/18HTML,all257source rows/order,294sitemap addresses,1480mainURLmetadata androbots remain byte-identical. ExistingUSsitemapleaf expands101to148URLs;no newcard or duplicate source. All4publisher integrations/noscript/stablebookbanner/localguard retained.

## 2026-12-14 — Add verified Title 5 source snapshots

- Existing world-law-us grouped source updated to 4efef2769d50fa2c8e18ac44c83f024db3f3cd5d after all 2,581 child and 20 parent public files passed exact Git/Pages/canonical HTTP verification. Added 1,129 original-English source snapshots / 1,127 code identifiers. Nine partial pages explicitly omit normative tables. Separate same-numbered enactments and same wording in distinct legal contexts remain preserved. US directory now has 1,273 source records / 1,277 HTML. Existing histories, source attributions, publisher integrations, GTM noscript, central book banner and local guard retained. No national completeness, current legal force, human legal review or indexing guarantee.
- Existing cards, dates, order, apps JSON, 18 directory HTML, all 257 source rows/order, 294 sitemap addresses, 1,480 main URL metadata and robots remain byte-identical. Existing US leaf expands 148 to 1,277 URLs; no new app card.

## 2026-12-14 — Add verified Title6 compilation snapshots

- Existing world-law-us group updated to bb7cf50da700189bb22fa72693250d80efa9e9dc after all3,691child and20selectedparent publicHTTPentities passed exactGit/Pages/HTTP verification. Added552original-English nonpositive Title6code snapshots with officialbody/sourceCredit/rights/context/edition/dedup/projection checks. No enacted-whole-title/currentforce claim. Existing1273body pages/fourcatalogs/history/oldvalidators preserved. USdirectory1825source records/1829HTML;9earlier table-partial pages remain marked. All4publisher integrations/GTMnoscript/banner/localguards retained.
- Existingappcards/date/order/appsJSON/18directoryHTML/all257source rows/order/294sitemapaddresses/1480mainURLmetadata/robots remain byte-identical. SameUSleaf expands1277to1829URLs. No newcard or newmapaddress. No nationalcomplete/humanlegalreview/ad delivery/indexing guarantee.

## 2026-12-14 — Verified Title 7 compilation extension

- Existing world-law-us group updated to 9ac918443f1ba69d2fbf1c52f934a36d67d7da19 after all 8,627 child and 20 selected parent public HTTP entities passed exact Git/Pages/content verification. Added 2,465 original-English Title 7 snapshots, with scoped reuse, official body/citation, context, version, duplicate, structure and projection checks. Non-positive-law title status is explicit; seven new normative-table partial pages marked. All 1,825 earlier body pages, five catalogs, source renderers/helpers and history preserved. U.S. directory:4,290 source records/4,294 HTML. Publisher integrations/noscript/central banner/local guards retained. No national-completeness,current-force,human-review,ad-delivery or indexing guarantee.
- Existing cards,dates,order,apps JSON,18 directory HTML,257 source rows/order,294 sitemap addresses,1,480 main URL metadata and robots remain byte-identical. Same U.S. leaf expands1,829to4,294URLs;no new app card.

## 2026-12-14 — Verified Title8 compilation extension

- Existing world-law-us group updated to 0c59775bec5ae594f0adfd2a291f55f38f486521 after all9,205child and20selectedparent publicHTTPentities passed exactGit/Pages/contentverification. Added286original-English Title8snapshots with scopedreuse, actualofficialbody/credits/context/version/dedup/structure/projection checks. Non-positive-law compilation status explicit. No new normative-table partial pages; all16earlier partial pages and4290earlier bodyHTML/sixcatalogs/renderers/helpers/history preserved. US directory4576sources/4580HTML. Allpublisherintegrations/noscript/banner/localguards retained. No nationalcomplete/currentforce/humanreview/ad delivery/indexingguarantee.
- Cards,dates,order,appsJSON,18HTML,257sourcerows/order,294sitemapaddresses,1480mainURLmetadata androbots byte-identical. ExistingUSleaf4294to4580URLs;no new appcard.

## 2026-12-14 — Verified Title 9 code extension

- Existing world-law-us group updated to 037ec6e921358600f7b9a68568ea3172af5a9c91 after exact child and parent Pages/Git/publicHTTP verification. Added33 original-English positive-law Title9 snapshots with official body/credits, scopedreuse, context, edition, deduplication and exact projection checks. The title codification Act1947 and each later section citation are distinct. Earlier4576bodies/sevencatalogs/renderers/helpers/history and16partial pages preserved. US directory4609source snapshots/4613HTML. All four publisher integrations, GTMnoscript, centralbanner andlocalguard retained. No national completeness/currentforce/humanreview/ad delivery/indexing guarantee.
- Existing cards, dates, order, appsJSON,18HTML,257source rows/order,294map addresses,1480main URLmetadata androbots byte-identical. ExistingUSleaf4580to4613URLs;no new appcard.

## 2026-12-14 — Verified original Title10 law extension

Existing world-law-us group updated to 202d886cec61ff1a9c8ca648ec9dc345febbb2f2 after exactchild/rootPages and completechanged/publicHTTP proofs. Added3518originalEnglish positive-lawTitle10 snapshots,3517codeidentifiers/3507wordinghashes;8,127USsources/8,131HTML. Allofficialbodies/3517originalcredits/separate6302enactedbasis/scopedreuse/context/versions/duplicates/strictprojection checked. Two130genactmentsseparate.32tables/22newpartialpages,includingfiveomittedformulatableswithreducedHTMLandcompleteXMLlinks. Earlier4609bodies/eightcatalogs/stricthelpers/historypreserved. Allfourpublishers/noscript/banner/localguardretained. Existingappcards/dates/order/18HTML/257sourcerows/294mapaddresses/1480mainURLs/robots unchanged;onlyexistingUSleafgrows4613to8131URLs. No nationalcompleteness/currentforce/humanreview/addelivery/indexingguarantee.

## 2026-12-14 — Verified Title 11 law extension

Existing world-law-us group updated to e8a25d989feed59cefb3858582e20380258bac0f after exact child/root Pages and public HTTP verification. Added278 original-English positive-law Title11 source snapshots,278 identifiers and277 retained body hashes. All actual bodies/source credits,scoped reuse,context,version,duplicates and strict projection checked. The1978 codification and later citations are distinct. One bounded factual reference presentation case; original wording unchanged. No new normative media/table/formula partial page; two status-only/two note-contained source sections are not body pages. Earlier8127 bodies,nine catalogs,renderers,helpers and history preserved. US directory8405 snapshots/8409HTML. All four publisher integrations,noscript,shared banner and local guard retained. Existing cards,dates,order,18HTML,257 source rows,294 map addresses,1480 main URLs and robots unchanged. Existing US leaf8131to8409URLs. No national completeness,current-force,human review,ad delivery or indexing guarantee.

## 2026-12-14 — Title 2 law storage shard

Added world-law-us-02 under the existing World Law Portal group after exact child/root Pages and public HTTP checks. Child f05a277f078a86dd5fe2c2cc568ff67f8fec3889:1,028 original-English non-positive-law code snapshots,1,032HTML,2table-partial pages. Every own source body/credit,scoped reuse,context,edition,dedup and exact projection checked. Existing8,405 US pages/history preserved;empty584statusblocks/26note-contained sections are not new bodies. All four publisher integrations,noscript,central book banner and local guard verified. Added one sitemap leaf and four language landing URLs;all previous294map addresses/1,480URLmetadata/source rows/cards/dates/order/18HTML preserved. No duplicate app card. No national completeness,current-force,human review,ad delivery or indexing guarantee.

## 2026-12-14 — Verified Title12 law source expansion

Existing world-law-us-02 group refreshed to de6653e29ec00400c81584508fb34b58554c83cc after exact child/root Pages and public HTTP checks. Added1685 original-English non-positive-law Title12 snapshots/1685identifiers/1674bodyhashes. US02total2713source/2717HTML;bothUSrepos11118source/11115identifiers/11056bodyhashes. All own body/credit,reuse,context,edition,dedup and exact projection verified.39exact factual citation dashes and4empty repealed subdivision labels use comparison-only policies;original XML words/labels preserved with disclosure. Four tables/3partial pages omitted,314empty statuses/81note-contained notbodies. Prior9433sources/history/strict guards preserved. Four publisher integrations,noscript,book banner and local guard retained. Original sync observation preserved;original source row order restored with unchanged contents. Cards,dates,order,18HTML,all258source rows,295map addresses,1484URLmetadata and robots byte-identical. US02leaf1032to2717URLs. No national completeness,currentforce,humanreview,ad delivery,indexing guarantee.

## 2026-12-14 — Verified Title13 law source expansion

Existing world-law-us-02 group refreshed to c749837c3900a582690bf55dbd5f8b10a633c630 after exact child/root Pages and public HTTP checks. Added65 original-English positive-law Title13 snapshots/65identifiers/65bodyhashes. US02total2778source/2782HTML;bothUSrepos11183source/11180identifiers/11121bodyhashes. All own body/credit,reuse,context,edition,dedup and exact projection verified.1954positive-law codification verified separately from later source credits and individual commencement. No tables or partialpages in this batch;5empty repealed statuses notbodies. Prior11118sources/history/strict guards preserved. Four publisher integrations,noscript,book banner and local guard retained. Original sync observation preserved;original source row order restored with unchanged contents. Cards,dates,order,18HTML,all258source rows,295map addresses,1484URLmetadata and robots byte-identical. US02leaf2717to2782URLs. No national completeness,currentforce,humanreview,ad delivery,indexing guarantee.

## 2026-12-14 — Verified Title14 law source expansion

Existing world-law-us-02 group refreshed to 3828f13a9dacb5f759916f982b2c9a468c96d0d0 after exact child/root Pages and public HTTP checks. Added446original-English positive-lawTitle14snapshots/446identifiers/446bodyhashes. US02total3224sources/3228HTML;bothUSrepos11629sources/11626identifiers/11567bodyhashes. Allownbody/credit,reuse,context,edition,dedup/exactprojectionverified.1949codificationandlatersectioncreditsdistinct. Threepinnedfactualrepealreference mappings/sourceCredit1411mappingscomparison-only,sourcewordsretained.27items/17subitems/239omittedXHTMLreviewed. No newtables/partialpages;3emptystatusesincludingTransferred/3note-containednotbodies. Prior11183sources/history/strictguardspreserved. Four publisher integrations,noscript,book banner and local guard retained. Original sync observation preserved;original source row order restored with unchanged contents. Cards,dates,order,18HTML,all258source rows,295map addresses,1484URLmetadata and robots byte-identical. US02leaf2782to3228URLs. No national completeness,currentforce,humanreview,ad delivery,indexing guarantee.

## 2026-12-14 — Verified Title 15 law source expansion

Existing world-law-us-02 group refreshed to e7dd0ec4f60684efea87b4ac7d580e537af2219b after exact child/root Pages and public HTTP checks. Added 2,505 original English non-positive-law Title 15 snapshots, 2,505 identifiers and 2,502 body hashes (2,500 new wordings). US02 now has 5,729 sources and 5,733 HTML pages; the two US repositories have 14,134 sources, 14,131 identifiers and 14,067 body hashes. Official body, credit, reuse, edition, context and exact projection checks passed. Three partial pages omit two tables and eight figure references. Empty status blocks (197) and note-contained sections (94) are not body pages. Source wording, prior sources, history and strict guards are preserved. New root discovery uses verified child hubs while preserving old direct links. Four publisher integrations,noscript,book banner and local guard retained. Original sync observation preserved;original source row order restored with unchanged contents. Cards,dates,order,18HTML,all258source rows,295map addresses,1484URLmetadata and robots byte-identical. US02 leaf grew from 3,228 to 5,733 URLs. No national completeness,currentforce,humanreview,ad delivery,indexing guarantee.

## 2026-12-15 — Verified Title 16 source shard connection

Added the verified world-law-us-03 shard to the existing world-law-portal group after exact child/root Pages and HTTP checks. Child 885d47dd729c75b010facf2c12befb48a87ed79a contains 4,461 original English code snapshots, 4,432 body hashes and 4,422 wordings new to the US directory. Five partial pages omit 13 tables; 645 empty statuses and 303 note-contained sections are not body pages. Existing 14,134 US originals and all historical source records remain unchanged. All four publisher integrations, GTM noscript, the shared book banner and localhost protection were checked on all 4,470 HTML pages. No extra app card or date/order change. The existing 18 directory HTML and apps.json bytes are unchanged. All 258 prior sitemap source rows and their order are preserved; one verified source row and one leaf map added, with 296 index entries total. The existing 1,484 main URL records and metadata remain;4 verified US03 language landing URLs added. Host robots policy is unchanged except the new sitemap declaration. Immutable source-release discovery is linked by the parent. No completeness, current-force, human-review, indexing or ad-delivery certification.

## 2026-12-15 — Verified Title 17 law source extension

Refreshed the existing world-law-us-03 group to 81ff5b8f8932c94f0b89b0a6a12274b4faeb90cc after exact child and portal Pages builds and public HTTP checks. Added 150 original English positive-law Title 17 snapshots with 150 new code identities and retained body wordings. US03 now has 4,611 sources and 4,625 HTML pages; the three US source repositories have 18,745 source snapshots, 18,742 identifiers and 18,639 retained body hashes. The 1947 codification, 1976 entire revision and later legislative credits remain distinct. Official bodies, credits, scoped reuse, edition, context, deduplication and exact projection checks passed. Three empty repeal/renumbered blocks and two note-contained sections are excluded from body counts. No normative media occurred. One exact factual repeal-reference comparison and 409 separate sourceCredit comparisons preserve original punctuation. Mentioned private creative works, recordings, specifications and proceeding records are not reproduced or licensed. All 71 source and 8 actual-public-body corruption checks passed. The old Title 16 bodies, fixed directories/sitemap, catalogs, renderers, pins, templates and strict assertions remain unchanged. Every HTML retains GA4, GTM plus noscript, Cloudflare Web Analytics, AdSense, shared book banner and localhost protection. Cards, dates, order, 18 HTML pages, apps.json, all 259 source rows, 296 sitemap addresses, 1,488 main URL records and metadata, and robots are byte-identical. The existing US03 leaf now exposes 4,625 URLs; separate Title 17 fixed release sitemap has 154 URLs. No extra app card or sitemap address is needed. No national completeness, current force, human review, indexing or ad delivery is certified.

## 2026-12-15 — Verified Title 18 law source extension

Refreshed the existing world-law-us-03 group to c44249f4b2da51895abf00d46e0160b42d293878 after exact child and portal Pages builds and public HTTP checks. Added 1,252 original English positive-law Title 18 code snapshots: 1,252 new identities, 1,251 distinct body hashes and 1,250 wordings new to the previous directory. US03 now has 5,863 sources and 5,882 HTML pages; three US repositories contain 19,997 source snapshots, 19,994 identifiers and 19,889 body hashes. The 1948 codification, later individual credits, source XML creation, release, retrieval and commencement remain distinct. Verified official bodies, credits, scoped reuse, edition, context, duplicate contexts and exact projections. Section 1162 omits a jurisdiction table and is marked partial. Excluded 78 empty statuses, 69 rule-reference placeholders and 32 note-contained sections from own-body counts; actual rules require separate intake and old reference numbers are not current-rule mappings. Six short factual repeal-content references, one separately bounded bold Appendix A repeal reference and 3,409 sourceCredit citation comparisons preserve original source/rendered characters and operative hierarchy. No private works, software, recordings, labels or other referenced underlying material is copied or licensed. All 132 source corruption and 15 actual public body corruption checks passed. Previous Title 16 and 17 fixed discovery, bodies, catalogs, modules, pins, templates and assertions are unchanged. Every HTML retains all four publisher integrations, GTM noscript, central book banner and localhost guard. Cards, dates, order, all 18 directory HTML pages, apps.json, 259 source rows, 296 sitemap addresses, 1,488 main URL records and robots remain byte-identical. Existing US03 leaf now has 5,882 URLs and the separate fixed Title 18 sitemap has 1,256 URLs; no extra card or sitemap address is needed. No national completeness, current force, human review, indexing or ad delivery is certified.

## 2026-12-15 — Verified Title 18 Appendix source extension

Refreshed existing US03 group to 6720c2c303dae8d8ba75812f4e27030389593e13 after exact child and portal Pages and public HTTP checks. Added26 enacted compiled-Act sections and73 Federal Rules of Criminal Procedure snapshots,with99 new source identities and wordings. US03 now holds5,962 source snapshots:5,863 code sections,26 Act sections and73 court rules,with5,986 HTML pages. The three US repositories hold20,096 source snapshots,20,093 source identifiers and19,988 body hashes;code-section snapshots remain19,997. There are18 code-title packages andone Appendix package. The Appendix compilation is non-positive-law;individual Act enactments,original1944 rule-set adoption,1945 transmittal,1946 effect,later credits,current28USC2072/2074 authority,XML creation,release,retrieval and commencement are distinct. A December1,2026 compilation label is not a2026 rule amendment;the official Judiciary reports last criminal-rule amendments2023 andnone in2026. All99 own bodies and credits matched official sources without punctuation normalization. The99 bodies contain no normative media;notes and media remain omitted at marked positions. Four empty rule statuses,one outside repealed range andone note-contained section are not body pages. Prior Title18 code references are not automatic current-rule mappings. Current17USC105 and Copyright Office government-edicts guidance were checked for bounded government legal wording;private underlying materials are not copied or licensed. All80 source corruption checks and23 actual public-body corruption checks passed;previous builders,renderers,pins,templates,source/history and fixed Title16/17/18 discovery remain unchanged. The serialized candidate was rechecked after correcting generated CRLF line endings;original legal HTML/body JSON/catalog records and11774 protected files remained unchanged. Every HTML retains GA4,GTM plus noscript,Cloudflare Web Analytics,AdSense,central book banner andlocal preview protection. Cards,dates,order,18 directory HTML,apps.json,259 source rows,296 sitemap addresses,1488 main URL records androbots remain byte-identical. Existing US03 leaf now has5986 URLs;new fixed Appendix sitemap has103. No extra card or sitemap address is needed. No completeness,current-force,human-review,indexing orad-delivery certification.

## 2026-12-15 — Verified Title 19 original code extension

Refreshed the existing US03 repository group to 4a3287c78e9c845fd82a17ad291fd90570dc90d7 after exact child and portal Pages and full public HTTP checks. Added 873 original English Title19 code snapshots,870 distinct retained bodies and869 wordings new to the prior US directory. US03 now holds6,835 source snapshots:6,736 code sections,26 compiled-Act sections and73 court rules,with6,864 HTML pages. The three US repositories hold20,969 source snapshots,20,966 source identifiers and20,857 body hashes;20,870 are code-section snapshots. Nineteen code-title packages andone Appendix package remain distinct. Title19 is a non-positive-law compilation; no title-wide1930enactment or individual commencement is inferred.14literal R.S. source credits preserve their wording without invented dates. Six exact official-index URL aliases retain original en-dash source identifiers and section numbers. Sixteen short factual repeal-reference comparisons preserve all original characters and operative hierarchy.14normative tables in5records are omitted at source positions and explicitly partial.237empty status blocks,oneexternal HTS reference and497note-contained sections are not own body pages. Actual HTS data,WCO instruments,private standards,testing methods,photographs,samples and creative works are not copied or licensed. Three same-prose groups andonecross-old severability group preserve distinct credits/contexts. All873own bodies/headings/credits matched official sources;427 source corruptions and81 actual public-body corruptions were rejected. Previous source bodies,builders,renderers,pins,templates,history,fixed Title16/17/18/Appendix discovery and11987protected files remain unchanged. Every HTML retains GA4,GTM plus noscript,Cloudflare Web Analytics,AdSense,central book banner andlocalhost network protection. Cards,dates,order,18directoryHTML,apps.json,259source rows,296sitemap addresses,1488mainURL records androbots remain byte-identical. The existing US03 leaf now has6864URLs; the new fixed Title19map has877. No extra app card or sitemap-index address is needed. No national completeness,current-force,human-review,indexing orad-delivery guarantee.

## 2026-12-15 — Verified Title 20 standalone source shard

Connected world-law-us-04 at 71220f4c690c90a9dc9fe7fce2d52c495043e83b after exact source/portal Pages commits and full release HTTP readbacks. Added1,564 original English non-positive-law Title20 snapshots;1,556 body hashes and1,555 exact wordings new to the prior US directory. Four US repositories now hold22,533 snapshots:22,434 code-section snapshots,26 compiled-Act sections and73 court rules,with22,530 source identifiers and22,412 retained body hashes. Nine tables in four records are omitted at marked positions and explicitly partial. Original en-dash identities,credits,fiscal periods and the operative5510(c)proviso remain unchanged. All four publisher integrations,GTM noscript,central book loader and local network guard remain on every HTML. Existing originals,historical editions,templates and old source repositories are preserved. Added one storage group under the existing world-law card,one source row,one sitemap leaf andone robots sitemap hint. Prior source ordering,rows,mapaddresses,robotsrules/hints,mainURLs,cards,dates,order,apps.json and18directoryHTML remain preserved. Current260source rows/297indexaddresses/1492mainURLs. No extra card,national completeness,current-force,current appropriation,human-review,indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title 21 original code extension

Refreshed the existing US04 group to e96272de0e3ea489ed9cab636bd815362fad7706 after exact source and portal Pages deployments and complete release HTTP verification. Added 664 original English Title 21 snapshots, 662 body hashes and 660 wordings new to the prior US directory. US04 now contains 2,228 code snapshots, 2,218 body hashes and 2,242 HTML pages. All four US source repositories contain 23,197 mixed snapshots: 23,098 code sections, 26 compiled-Act sections and 73 court rules, with 23,194 source identifiers and 23,072 body hashes. The 21 code-title packages and one Appendix package remain distinct.

Title 21 is a non-positive-law compilation. Two omitted tables make two pages partial reproductions, including one source-bound table footer relocated in official HTML. Original words, 94 address aliases, 19 factual fields with 20 comparison references, 11 level containers and two operative provisos remain. Actual private compendia, ISO standards, master files, submissions, trade secrets, trademarks and underlying private works are not copied or licensed. No title-wide enactment, individual commencement, current medical or regulatory applicability, or current funding is certified.

Every HTML page retains GA4, GTM plus noscript, Cloudflare Web Analytics, AdSense, the central book banner and local preview protection. Original Title 20 bodies, fixed discovery, templates, renderer, pins, guards and 3,143 protected files remain unchanged. Existing cards, dates, order, 18 directory HTML pages, apps.json, 260 source rows, 297 sitemap addresses, 1,492 main URL records and robots remain byte-identical. The existing US04 leaf now contains 2,242 URLs; its new fixed Title 21 map contains 668. No additional app card or sitemap-index address is needed. No national completeness, current force, human review, indexing or advertising-delivery guarantee.

## 2026-12-15 — Verified Title 22 original code extension

Verified US04 commit: 41d283f1694b0dde2f909400e67aa483eec91921

Added 2,984 original English Title 22 snapshots after exact child and portal Pages deployments and full release HTTP verification. The US04 shard now has 5,212 code snapshots, 5,193 retained body hashes and 5,231 HTML pages. The four US source repositories contain 26,181 mixed snapshots: 26,082 code sections, 26 compiled-Act sections and 73 court rules. They have 26,178 source identifiers and 26,044 retained body hashes across 22 code-title packages plus one Appendix package. Title 22 is a non-positive-law compilation. Five tables omitted from three new pages are explicitly marked as partial reproduction. Preserve the 339 original address aliases, 72 factual fields, 73 comparison references, 15 Revised Statutes credits, ten level containers and one operative proviso. Preserve 19 older 2024 chapter editions and link 251 new sections with explicit differences in dates and source units. All 4,488 protected old source files, original bodies, fixed discovery pages, templates, renderers and guards remain unchanged. All four publisher integrations, GTM noscript, the shared book banner and local preview guard remain. Existing app cards, dates, order, 18 HTML pages, apps.json, 260 sitemap source rows, 297 sitemap addresses, 1,492 main URLs and robots remain byte-identical. The existing US04 sitemap now has 5,231 URLs; its new fixed Title 22 map has 2,988. No additional app card or sitemap-index address is required. No completeness, current-force, human-review, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title 23 original code extension

Verified US04 commit: 3e3bd3b3ae0a33f6c01410aa2b24637a06d69b24

Added 149 original English positive-law Title 23 snapshots after exact child and portal Pages deployments and full release HTTP verification. US04 now contains 5,361 code snapshots, 5,342 retained body hashes and 5,385 HTML pages. The four US source repositories contain 26,330 mixed snapshots: 26,231 code sections, 26 compiled-Act sections and 73 court rules, with 26,327 source identifiers and 26,193 retained body hashes. The 23 code-title packages and one Appendix package remain distinct. Title 23 was codified under Public Law 85-767, section 1, 1958-08-27, 72 Stat. 885; later individual enactments, amendments, XML creation, release, retrieval and individual commencement are separate facts. Do not assign all current provisions to 1958. The 149 new bodies omit no normative media; preserve 117 items and four subitems. Nine incorporation contexts and 35 broader references do not license actual underlying plans, reports, private standards, licenses, personal data or confidential material. All 10,473 old protected source files and 5,227 immutable HTML pages, source headers, fixed discovery, templates, renderers, pins and guards remain unchanged or byte-exactly reconstructable. The current mixed-family label and identifier count accurately describe the four-title shard. All publisher integrations, GTM noscript, the shared book banner and local preview protection remain. Existing cards, dates, order, 18 HTML pages, apps.json, 260 source rows, 297 sitemap addresses, 1,492 main URLs and robots remain byte-identical. The existing US04 map now has 5,385 URLs; the new fixed Title 23 map has 153. No additional app card or sitemap-index address is needed. No completeness, individual current-force, current-funding, human-review, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title 24 original code extension

Verified US04 commit: 2bd7f4058a034d3dce8548b15106d6d3a9ef11da

Added 59 original English non-positive-law Title 24 snapshots after exact source and portal Pages deployments and all-file child HTTP verification. US04 now contains 5,420 code snapshots, 5,401 retained body hashes and 5,449 HTML pages from five packages. Titles 20, 21, 22 and 24 are non-positive-law compilations; Title 23 remains positive law. The four US source repositories contain 26,389 mixed snapshots: 26,290 code sections, 26 compiled-Act sections and 73 court rules, with 26,386 source identifiers and 26,252 retained body hashes. Preserve 24 code-title packages plus one Appendix. No Title 24 whole-title enactment is asserted. Preserve three pure Revised Statutes credits and two composite credits without inferred undated enactment dates. All 59 bodies matched actual official HTML; 103 empty status blocks are not body pages. The accreditation-reference statute does not reproduce or license private standards, clinical records or patient data. No normative media is omitted from new bodies. All 10,788 old protected files, 5,381 immutable HTML pages, old source headers, catalogs, fixed maps, templates, renderers, pins and guards remain unchanged or byte-exactly reconstructable. All four publisher integrations, GTM noscript, central book banner and local preview guards remain. Existing cards, dates, order, 18 HTML pages, apps.json, 260 source rows, 297 sitemap addresses, 1,492 main URLs and robots remain byte-identical. Existing US04 map: 5,449 URLs; new fixed Title 24 map: 63 URLs. No additional app card or sitemap-index address. No completeness, individual current-force, medical applicability, funding, human-review, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title 25 original code extension

Verified US04 commit: b9cc9ccb3d121a8c5d63dd111b128eedf15cb1ec

Added 1,184 original English non-positive-law Title 25 snapshots after exact source and portal Pages deployments and all-file child HTTP verification. US04 now contains 6,604 code snapshots, 6,583 retained body hashes and 6,638 HTML pages from six packages. Titles 20, 21, 22, 24 and 25 are non-positive-law compilations; Title 23 remains a positive-law title. Four US source repositories contain 27,573 mixed snapshots: 27,474 code sections, 26 compiled-Act sections and 73 court rules, with 27,570 source identifiers and 27,433 retained body hashes. Preserve 25 code-title packages and one Appendix. New Title 25 has 1,182 hashes and 1,181 exact wordings new to the old US directory. The statutory model in 5329 is retained inside that section; its internal SECTION 1 is not another Code page. Section 5807 has no original own credit in official XML/HTML: no credit is invented or restored, and verified Public Law 116-174 section 8 evidence is explicitly separate. Historical fiscal years 2020 through 2024 remain distinct from current appropriations. All 1,184 own bodies/headings and 1,183 provided credits matched actual official HTML. Same-URL transport retries succeeded for eight bodies and one empty-status page. All 1,215 empty blocks and 95 note-contained sections remain excluded from body counts. One matched whole table in 5502 is omitted at the source position and that page is partial. Preserve 99 reviewed structural nodes, 36 pure R.S. credits and nine composite citations including one Reorganization Plan; no original dates are invented. References do not license actual images, designs, marks, private contracts, attachments, tribal regulations, medical/personal records, confidential mineral data or other underlying works. All 10,923 old protected files, 5,445 immutable HTML pages, old source headers, catalogs, fixed maps, renderers, pins, templates and guards remain unchanged or byte-exactly reconstructable. All four publisher integrations, GTM noscript, the stable book banner and local guard remain on every HTML page. Existing cards, dates, order, 18 HTML pages, apps.json, 260 source rows, 297 sitemap addresses, 1,492 main URLs and robots remain byte-identical. Existing US04 map: 6,638 URLs; new fixed Title 25 map: 1,188 URLs. No extra app card or index address. No completeness, current-force, current-funding, human-review, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title 26 standalone source shard

Connected world-law-us-05 at 37e6f88a0f66d8cbdaf6611bf51cc41b0d9b5c74 after exact child and portal Pages commits and full release HTTP readbacks. Added 1,900 original English Title 26 code snapshots and 1,899 retained wordings new to the preceding US directory. Five US source repositories now hold 29,473 snapshots: 29,374 code sections, 26 compiled-Act sections and 73 court rules; 29,470 source identifiers and 29,332 retained body hashes. Non-positive-law compilation metadata does not deny underlying Internal Revenue Code enactment or assign all current provisions to 1954. Seventy-five whole tables in 46 partial pages are omitted at marked source positions. Preserve 217 structures, original words, factual citations and distinct number footnotes in 9815 and 9822. No private standards, market-index data, software, tax records, personal data or underlying private works are copied or licensed. All 19,000 private corruption cases and 1,900 public raw-source reprojections passed. All four publisher integrations, GTM noscript, stable book loader and local-host guard remain on all 1,909 HTML pages. Previous originals, history, source shards, cards, dates, order, apps.json and 18 directory HTML remain. One new storage group, source row, sitemap leaf and robots sitemap hint; 261 sources, 298 sitemap addresses and 1,496 main URLs. All previous source order, rows, map addresses, robots rules/hints and main URLs are preserved. No duplicate app card, national completeness, current-force, tax applicability, human review, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title 27 original source extension

Verified US05 commit: edfdecbfa950c837e0f7327907a762fd886b0fa0

Added 22 original English Title 27 Code snapshots after exact source/portal Pages commits and full HTTP readbacks. US05 now holds 1,922 original snapshots, 1,921 body hashes and 1,936 HTML pages from Titles 26 and 27. Five US source repositories contain 29,495 mixed snapshots: 29,396 code sections, 26 compiled-Act sections and 73 court rules, with 29,492 source identifiers and 29,354 retained body hashes. Preserve all previous originals, historical editions, source catalogs, renderers, pins, source-unit boundaries, publisher templates and strict validation. The new Title 27 package has no normative media omissions; 23 empty status blocks are not reconstructed. Preserve original Acts, renumbering and the 1940 Reorganization Plans III/IV as distinct components, without a universal 1935 enactment or current-force inference. All 22 actual bodies/headings/credits matched official HTML, all 220 private corruption cases passed, and all 1,922 raw XML projections and previous strict 1,909-HTML/38,098-link assertions passed. All four publisher integrations, GTM noscript, stable book loader and local-host guards remain on every HTML page. Update only the existing US05 verified commit/date and this log. Existing cards, dates, order, 18 HTML pages, apps.json, 261 source rows, 298 sitemap addresses, 1,496 main URLs and robots remain byte-identical. Existing US05 map now has 1,936 URLs; the new fixed Title 27 map has 26 URLs. No new app card or map address. No completeness, current-force, human-review, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title28 original source extension

Verified US05 commit: ebd87425b8347fb681daebc537033f46ed20f454

Added767 original English positive-law Title28 snapshots,766 original identifiers and767 new retained wordings after exact source/portal Pages and full HTTP verification. US05 now has2689 snapshots,2688 identifiers,2688 body hashes and2708HTML across Titles26–28. Five US source repositories contain30262 mixed snapshots:30163 Code sections,26 compiled-Act sections and73 court rules;30258 original source identifiers,30121 body hashes and30352HTML. Two original1932 sections are separate1996 enactments with individual routes/credits/source-bound notes/peer links, not replacement editions or renamed sections. Nine new pages omit normative tables and are explicitly partial;39 empty status blocks and101 note-contained nodes are not reconstructed bodies. The1948 title codification does not give a universal enactment or commencement date. All767 actual bodies/headings/credits,7670 private corruption cases,2689 rawXML projections,48 actual public corruptions,43248 current links and previous1936HTML/30914strict links passed. Preserve every old original/history/catalog/renderer/pin/template/validator and the historical completed Japanese translation-menu metadata. All four publisher integrations,GTM noscript,stable book loader and local-host guards remain. Only existing US05 verified commit/date and this log change. Cards,dates,order,18HTML,apps.json,261 source rows,298map addresses,1496mainURLs androbots remain byte-identical. US05 map2708URLs;new fixed Title28 map771URLs. No new card or map address. No completeness/current-force/human-review/indexing/ad-delivery guarantee.

## 2026-12-15 — Verified Title 29 original source extension

Verified US05 commit: b906cb6795cec3d487b2366c648c870035e46709

Added 715 original English non-positive-law Title 29 snapshots, 715 original identifiers, 714 body hashes and 713 wordings new to the preceding US directory after exact source/portal Pages and full HTTP verification. US05 now holds 3,404 snapshots, 3,403 source identifiers, 3,402 body hashes and 3,428 HTML pages across Titles 26–29. Five US source repositories contain 30,977 mixed snapshots: 30,878 Code sections, 26 compiled-Act sections and 73 court rules; 30,973 source identifiers, 30,834 body hashes and 31,072 HTML pages. Identical separability wording preserves distinct 1933/1947/1970 enactments and chapter contexts with peer/cross-source links. Ten whole tables are omitted in six explicitly partial pages; 130 empty statuses and 33 note-contained nodes are not reconstructed bodies. All 715 bodies/headings/credits, 7,150 private corruptions, 3,404 raw XML projections, 64 actual public corruptions, 54,750 current links and previous strict 2,708 HTML/43,248 links passed. Preserve all earlier originals, history, catalogs, renderers, pins, templates and validators. Plans, Executive Orders, Acts and original dates remain distinct, including the printed 1952 source557 date and no invented plan effective date for source216. All four publisher integrations, GTM noscript, stable book loader and local-host guards remain. Only existing US05 verified commit/date and this log change. Cards, dates, order, 18 HTML pages, apps.json, 261 source rows, 298 map addresses, 1,496 main URLs and robots remain byte-identical. US05 map has 3,428 URLs; new fixed Title 29 map has 719 URLs. No new card or map address. No completeness, current-force, human-review, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title30 original source extension

Verified US05 commit: ee20edcf44aba30cd4ee41ff2fc5e9d056fa65d4

Added580original English non-positive-law Title30snapshots,580identifiers and579bodyhashes/newwordings after exact source/portal Pages and fullHTTP verification. US05 now3984snapshots/3983sourceIDs/3981hashes/4013HTML acrossTitles26–30. FiveUSrepositories now31557mixedsnapshots:31458Code,26compiled-Act,73court rules;31553sourceIDs/31454CodeIDs/31413hashes/31657HTML. Identical severability1297/1757preserves distinct1977/1983Acts,chaptercontexts andpeerlinks. All580official bodies/headings/credits,5800private corruptions,3984rawXMLprojections,80actual public corruptions,64092currentlinks and original3428HTML/54750links passed. Twenty literal R.S. credits retain printed source with no invented date/link;33containers include sixsubsubitems.46emptyblocks/9note-containednodes not reconstructed bodies;source-taggedmedia0. Preserve all earlier originals,history,catalogs,renderers,pins,templates and strictvalidators. Allfourpublisher tags,GTMnoscript,stablebookloader/localguards retained. OnlyexistingUS05verifiedcommit/date andUPDATE change. Cards,dates,order,18HTML,apps.json,261source rows,298mapaddresses,1496mainURLs/robotsbyte-identical. US05map4013URLs,newfixedTitle30map584URLs. No newcard/mapaddress. No completeness,currentforce,humanreview,indexing/ad-delivery guarantee.

## 2026-12-15 — Verified Title 31 original source extension

Verified US05 commit: 76508bf9744c063b2d5923be12e67fc36dc0043d

Added 489 original English positive-law Title 31 Code snapshots, 489 identifiers, 488 body hashes and 487 wordings new to the previous US directory after exact source/portal Pages and full HTTP verification. US05 holds 4,473 snapshots, 4,472 identifiers, 4,469 body hashes and 4,507 HTML pages across Titles 26–31. The five US source repositories contain 32,046 mixed snapshots: 31,947 Code sections, 26 compiled-Act sections and 73 court rules; 32,042 source identifiers, 31,943 Code identifiers, 31,900 body hashes and 32,151 HTML pages. The 1982 codification is distinct from present individual enactment/commencement. The original section 101 credit does not print section 1, and none is inserted. Identical 701/1101 definitions retain different chapters of the same codification. Section 793 retains distinct authorization contexts and seven older source links; it does not certify current funding. Two tables are omitted in two explicitly partial pages. Nine empty statuses and 83 note-contained nodes are not reconstructed bodies. All 489 bodies/headings/credits, 4,890 private corruptions, 4,473 raw XML projections, 96 public corruptions, 71,978 current links and the original 4,013 HTML/64,092-link regression passed. All previous originals, history, catalogs, renderers, pins, templates and strict assertions remain. All four publisher integrations, GTM noscript, the stable book loader and local guards remain. Only the existing US05 verified commit/date and this log change. Cards, dates, order, nine-language home/app directory HTML (18 pages), apps.json, 261 source rows, 298 map addresses, 1,496 main URLs and robots remain byte-identical. The US05 general map has 4,507 URLs; the new fixed Title 31 map has 493 URLs. No new card or map address. No completeness, current-force, human-review, actual funding, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title32 original source extension

Verified US05 commit: a98195050ab732154e669136c129a93541618a9c

Added 73 original English positive-law Title32 Code snapshots,73 identifiers and73 body hashes/wordings new to the preceding US directory after exact source/portal Pages and full HTTP verification. US05:4,546snapshots,4,545identifiers,4,542body hashes,4,585HTML,7Code titles26–32. Five US repositories:32,119mixed snapshots=32,020Code sections+26compiled-Act sections+73court rules;32,115source identifiers,32,016Code identifiers,31,973body hashes,80,286,730nonwhite body characters and32,229HTML. Code32titles+oneAppendix are not whole-Act counts. The1956chapter1041section2 codification is distinct from individual present enactment/commencement. Initial101credit omits section2;none is inserted;later amendment section numbers stay exact. Five empty statuses excluded;no normative media omission,new aliases,same-prose or cross-old overlap. All73bodies/headings/credits,730private corruptions,4,546raw XML reprojections,112public corruptions and original4,507HTML/71,978link regression passed. All previous originals,history,catalogs,renderers,pins,templates and strict assertions remain. Four publisher integrations,GTM noscript,stable book loader and local guards remain. Only existingUS05verified commit/date and this log change. Cards,dates,order,nine-language home/app18HTML,apps.json,261source rows,298map addresses,1,496main URLs and robots remain byte-identical. GeneralUS05map4,585URLs,newfixedTitle32map77URLs. No new card/map address. No completeness,current-force,human-review,funding,indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title33 original source extension

Verified US05 commit: a0ac63353311daba3c3f089719bef9cbb718fe5b

Added 1,322 original English Title 33 Code snapshots from the official non-positive-law compilation, with 1,322 source identifiers, 1,321 body hashes and 1,319 wordings new to the preceding US directory. US05 now has 5,868 snapshots, 5,867 identifiers, 5,863 body hashes and 5,912 HTML pages across Titles 26–33. Five US source repositories contain 33,441 mixed snapshots: 33,342 Code sections, 26 compiled-Act sections and 73 court rules; 33,437 source identifiers, 33,338 Code identifiers, 33,292 body hashes, 83,104,411 nonwhite body characters and 33,556 HTML pages. There are 33 Code titles and one Appendix, not 33,441 whole Acts. All own headings and supplied credits were compared with official HTML; 1,315 bodies matched directly. Six repeal-citation references and one Act-identifier reference have exact display-only comparisons. Original source and rendered words remain unchanged. One partial page omits two tables. A different original Code source already omits five boundary descriptions: its original XML labels are preserved, the source omission and original Statutes link are explicit, and no missing wording is reconstructed. One same-enactment Code-classification pair and two overlaps with different older Acts retain their contexts and previous links; no extra unique wording or present funding is claimed. All 13,220 private corruption cases, 5,868 raw XML reprojections, 128 public corruption cases, 94,420 current links and previous 4,585 HTML/73,206-link regression passed. All earlier originals, history, fixed discovery, catalogs, renderers, pins, templates and assertions remain. All four publisher integrations, GTM noscript, the stable book loader and local guards remain. Only the existing US05 verified commit/date and this log change. Cards, dates, order, 18 home/app HTML pages, apps.json, 261 source rows, 298 map addresses, 1,496 main URLs and robots remain byte-identical. US05 general map: 5,912 URLs; new fixed Title 33 map: 1,326 URLs. No new card or map address. No completeness, current-force, human-review, funding, indexing or ad-delivery guarantee.

## 2026-12-15 — Verified Title34 standalone source shard

Verified child commit: 0ff00ad1fe574e01bc0a6b1ad9dc887e1551a107

Connected world-law-us-06 after exact child and portal Pages and HTTP checks. Added787originalEnglish Title34Code snapshots/786body hashes/786wordings new to the old USdirectory; six source repositories now contain34228mixed snapshots,34129Code sections,26compiled-Act sections,73court rules,34224source IDs,34125Code IDs,34078bodyhashes,84947912nonwhite body characters,34CodeTitles plusoneAppendix and34352HTML. Actual sourceUS06 has796HTML/791fixedsitemapURLs; all787rawXMLreprojections,7870privatecorruptions,16publiccorruptions and15838localLinks passed. Non-positive-law compilation, not whole-title enactment/currentforce certification. Three exact repeal-reference display comparisons preserve original words. Same-baseAct separate sections10447/10465retain their own subchapter scope/credits/peerlinks. Previous originals/history/source shards untouched. GA4,GTM+noscript,CWA,AdSense,centralbookloader and localguard preserved on every HTML. Newstorage group/source row/sitemapleaf/robotshint and4landingURLs added;262sources,299mapaddresses,1500mainURLs. Existingcards/order/dates/apps.json/18directoryHTML/source rows/mapaddresses/robots rules preserved. No extraappcard,completeness,currentforce,humanlegalreview,indexing orad-delivery guarantee.

## 2026-12-15 — Verified Title35 original source extension

Verified child commit: cb248387970f57dcad078789d539f26105c69caa

Added 168 original English Title35 Code snapshots,168 body hashes and167 wordings new to the preceding US directory. US06 now has955 snapshots,955 identifiers,954 body hashes and969 HTML pages from Titles34–35. Six US source repositories hold34396 mixed snapshots:34297 Code sections,26 compiled-Act sections and73 court rules;34392 source identifiers,34293 Code identifiers,34245 body hashes,85214909 nonwhite characters,35 Code titles and one Appendix,34525 HTML pages. Actual1952title codification was independently located;historical1953Act commencement/savings is not every present provision’s commencement. Own1initial unprinted section1is not invented;later amendment sections remain exact. Original168 bodies/headings/credits independently matched;one exact repeal-reference display comparison,526 factual sourceCredit maps,no original normalization. Attorney-fee285and olderPlantVarietyProtection2565retain separate1952/1970Acts and remedy contexts and old links,not extra unique wording or an actual award. Seven empty status blocks and16note-contained units excluded from body counts. No normative media omitted. All1680private corruptions,955raw XML reprojections,32public corruptions,969HTML/15442links and prior796HTML/15838links passed. Preserve1589protected files,792immutableHTML,all older originals/history/fixed discovery/catalogs/renderers/pins/templates/guards. All four publisher integrations,GTMnoscript,stable central book loader and local guard remain on all HTML. Exact child/root/main Pages and HTTP readbacks passed. Only existingUS06verifiedcommit/date and this log change. Cards,dates,order,apps.json,18home/appsHTML,262source rows,299mapaddresses,1500mainURLs and robots remain byte-identical. GeneralUS06map969URLs,new fixedTitle35map172URLs. No new card/map address or completeness,currentforce,humanreview,indexing/ad-delivery guarantees.

## 2026-12-15 — Verified Title36 original source extension

Verified child commit: e5a918476da8aaaad0743bb6800ae5e8a442cddf

Added 1,172original English Title36Code snapshots/827bodywordings. US06now holds2,127snapshots/1,781bodywordings/2,146HTML. SixUSsource repositories hold35,568mixed snapshots:35,469Code sections,26compiled-Act sections,73court rules;35,564source IDs/35,465Code IDs/35,072bodyhashes/85,781,252nonwhitecharacters/36CodeTitles+oneAppendix/35,702HTML. Source IDs and wordings are not wholeActcounts. All1,172own bodies,headings and credits matched actual officialHTML;1359SourceCredit display comparisons never normalize source words. PL105-225section1,1998-08-12,112Stat1253codification and section5restatement/supersession/savings are distinct from individual commencement. Own101credit112Stat1254and unprinted sectionnumber stay exact.66same-prose groups/411snapshots retain distinct Codechapter/organisation contexts,credits and reciprocal links;underlying enactment genealogy is notcertified.1empty status and123note-contained units not admitted as bodies. Twoitemnodes preserved.43,243foreign XHTMLnodes occur only inside1,068omitted editorial-notes boundaries;retainedforeign0,normative media0.11,720privatecorruptions rejected;2,127rawXMLprojections/90,636leaves/4,412omissions/48publiccorruptions/2,146HTML/43,036links passed. Allold969HTML/15,442links,1,942protected files/965immutableHTML and older guards preserved. Allfourpublisher integrations,GTMnoscript,central stablebookloader andlocalguard on everyHTML. Exactchild/root/mainPages andHTTP readbacks passed. GeneralUS06map2,146URLs,newfixedTitle36map1,176URLs. Existingcards,dates,ordering,apps.json,18home/appsHTML,262source rows,299mapaddresses,1,500mainURLs androbots remain byteidentical;only existingUS06verifiedcommit/date andthislog change. No completeness,currentforce,humanlegalreview,indexing orad-delivery guarantees.
