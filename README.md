# 응급구조사 아카데미 - 초기 MVP

## 현재 구현된 기능
- 반응형 홈페이지 기본 화면
- 국가고시 연습문제 및 객관식 선택
- 정답 확인, 해설 표시, 자동 채점
- 브라우저 로컬 저장 방식의 풀이 수/정답 수/정답률 관리
- Supabase 연결 시 이메일 회원가입·로그인 및 사용자별 풀이 기록 저장 기능

## 아직 필요한 설정
회원가입과 클라우드 학습기록은 Supabase 프로젝트를 연결해야 실제 작동합니다.

1. https://supabase.com 에서 무료 프로젝트 생성
2. Project Settings > API에서 Project URL과 anon/public key 확인
3. `config.js`의 빈 문자열 두 곳에 값 입력
4. Supabase SQL Editor에서 `supabase-schema.sql` 실행
5. Authentication 설정에서 이메일 확인 정책과 허용 URL을 배포 주소에 맞게 설정

주의: `service_role` 비밀키는 절대로 `config.js` 또는 공개 저장소에 넣지 마세요.

## 무료 배포 시작
정적 파일은 GitHub 저장소에 올린 뒤 GitHub Pages 또는 Vercel의 무료 플랜으로 배포할 수 있습니다.
권장 초기 조합: GitHub(코드 관리) + Vercel(웹 배포) + Supabase(인증·데이터베이스).
각 서비스의 무료 제공 범위와 한도는 변경될 수 있으므로 가입 전 공식 요금표를 확인하세요.

## 폴더 구성
- index.html: 페이지 구조
- styles.css: 디자인 및 모바일 반응형
- app.js: 문제풀이, 채점, 로그인 연동
- config.js: Supabase 공개 설정값
- supabase-schema.sql: 학습기록 테이블 및 보안정책

## 중요
현재 포함된 문항은 기능 확인을 위한 자체 작성 예시 문항 2개입니다. 실제 시험 기출문제·교재 문항을 게시하기 전에는 저작권과 이용허락을 확인하고, 의학·응급처치 콘텐츠는 최신 공식 지침과 출처를 검증해야 합니다.
