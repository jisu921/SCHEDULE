# WITH ‘모래’ · MV TEAM 일정 조율 페이지

## 포함 파일
- `index.html`: 팀원들이 접속해 응답하는 일정 조율 페이지
- `schema.sql`: Supabase 응답 테이블 및 권한 설정 SQL

## 1. Supabase 연결하기 (무료 플랜으로 시작 가능)
1. https://supabase.com 에서 로그인하고 New project를 만듭니다.
2. 프로젝트가 생성되면 왼쪽 메뉴의 **SQL Editor**를 엽니다.
3. 이 폴더의 `schema.sql` 내용을 붙여넣고 **Run**을 누릅니다.
4. 왼쪽 메뉴의 **Project Settings → API** (또는 API Keys)로 이동합니다.
5. **Project URL**과 **anon / publishable public key**를 복사합니다.
   - `service_role` 또는 secret key는 절대 사용하지 마세요.
6. `index.html`을 텍스트 편집기로 열고 아래 두 값을 교체합니다.
   - `YOUR_SUPABASE_URL` → Project URL
   - `YOUR_SUPABASE_ANON_KEY` → anon/public key

## 2. GitHub Pages로 공개하기
1. GitHub에서 새 Public repository를 만듭니다. 예: `morae-mv-schedule`
2. 수정한 `index.html`을 저장소 최상위에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. Build and deployment에서 **Deploy from a branch** 선택
5. Branch는 `main`, folder는 `/ (root)`로 설정하고 Save를 누릅니다.
6. 잠시 후 표시되는 `https://계정명.github.io/morae-mv-schedule/` 주소를 팀원들에게 공유합니다.

## 3. 동작 방식
- 날짜: 2026년 12월 9일(수), 10일(목), 12일(토)
- 날짜별 오전/오후 복수 선택
- 온라인 / 오프라인 / 둘 다 가능 선택
- 제출 응답은 Supabase에 저장되고 다른 접속자 화면에도 실시간 반영됩니다.
- 같은 브라우저/기기에서는 다시 제출해 응답을 수정할 수 있습니다.

## 공개 범위 안내
이 페이지는 링크를 가진 사람이 누구나 응답 현황을 보고 제출할 수 있도록 만든 간편 투표입니다. 별도 로그인은 없습니다. 편의를 위해 공개 읽기/쓰기 권한을 사용하므로 민감한 개인정보나 비공개 정보를 입력하지 마세요. 팀 내부에서만 사용하고 싶다면 별도 로그인/접근제어를 추가해야 합니다.

## 참고
- GitHub Pages는 정적 페이지 호스팅이며 응답 저장소는 Supabase가 담당합니다.
- Supabase의 anon/public key는 브라우저에 노출되는 것을 전제로 하며, 데이터 접근은 RLS 정책으로 제한해야 합니다. 이 예제는 누구나 응답을 읽고 제출/수정할 수 있는 일정 조율용 공개 설문으로 설정되어 있습니다.
