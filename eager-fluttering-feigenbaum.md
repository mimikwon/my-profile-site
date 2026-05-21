# Jessica 프로필 웹사이트 구현 계획

## Context
Jessica님의 개인 프로필 웹사이트를 처음부터 만드는 작업입니다.
농협정보시스템 AI빅데이터연구소 IT 기획자로서의 전문성을 보여주는 모던하고 깔끔한 1페이지 포트폴리오 사이트입니다.

## 기술 스택
- HTML5 (단일 파일)
- Tailwind CSS (CDN)
- Vanilla JavaScript (인터랙션)
- 색상 테마: 화이트 + 퍼플/인디고 그라디언트

## 파일 구조
```
my-profile-site/
└── index.html   (단일 파일로 구성)
```

## 섹션 구성

### 1. Hero Section (최상단)
- 이름: Jessica
- 역할: IT 기획자
- 소개 문구 (타이핑 애니메이션 효과)
- CTA 버튼: "프로젝트 보기" / "연락하기"
- 배경: 퍼플→인디고 그라디언트 + 패턴 오버레이

### 2. About Section
- 소개 텍스트 전문
- 키워드 태그: #AI기획 #디지털혁신 #사람과기술
- 아이콘 + 역할 카드

### 3. Skills Section
- HTML / CSS / JavaScript 스킬 배지
- 시각적인 프로그레스 바 또는 배지 스타일

### 4. Projects Section (플레이스홀더 3개)
- 카드 레이아웃 (3열 그리드)
- 각 카드: 제목, 설명, 태그, 링크 버튼
- 예시 프로젝트명: "AI 서비스 기획", "디지털 혁신 로드맵", "데이터 분석 기획"

### 5. Contact Section
- 이메일: superlong1004@gmail.com
- GitHub 링크 (플레이스홀더)
- 연락 폼 (간단한 UI)

### 6. Footer
- 저작권 표기

## 디자인 시스템
- Primary: purple-600 (#9333ea)
- Secondary: indigo-600 (#4f46e5)
- Gradient: `from-purple-600 to-indigo-600`
- 배경: white / gray-50
- 텍스트: gray-900 / gray-600
- 카드: white + shadow-lg + rounded-xl

## 인터랙션 (JavaScript)
- Smooth scroll (네비게이션 클릭)
- Scroll reveal 애니메이션 (섹션 진입 시 페이드인)
- 모바일 햄버거 메뉴
- 타이핑 효과 (Hero 서브타이틀)
- Sticky 네비게이션바 (스크롤 시 배경 변경)

## 구현 순서
1. index.html 파일 생성
2. Tailwind CDN + 메타태그 설정
3. 네비게이션 바 구현
4. Hero 섹션 구현
5. About 섹션 구현
6. Skills 섹션 구현
7. Projects 섹션 구현 (플레이스홀더)
8. Contact 섹션 구현
9. Footer 구현
10. JavaScript 인터랙션 추가

## 검증
- 브라우저에서 index.html 직접 열기
- 모바일 반응형 확인 (Chrome DevTools)
- 각 섹션 스크롤 동작 확인
- 링크 동작 확인
