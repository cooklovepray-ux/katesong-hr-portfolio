# Kate Shin-Ae Song | HR & AI Talent Partner — 포트폴리오 웹사이트

- 공개 사이트 (GitHub Pages): https://cooklovepray-ux.github.io/katesong-hr-portfolio/
- 라이브 링크 (Claude Artifact, 비공개 → Share 메뉴에서 공유): https://claude.ai/artifact/8TdE4LgtxbrognQhx8gm7c
- 단독 TalentMatch AI 툴: https://claude.ai/artifact/PqbC8VVeHT98wgZjgDEkmF (소스: ../TalentMatch AI/)
- 로컬 실행: `index.html`을 브라우저로 열기 (인터넷 연결 필요: React / Tailwind / 폰트 CDN)

## 구성
- 상단 고정 네비게이션: 개요 / AI 채용 툴 (LIVE) / 경력·성과 / 비즈니스·CX / 연락처, KR·EN 토글
- KR·EN 토글은 사이트 전체 문구와 AI 툴의 입력 샘플·결과 언어를 함께 바꿈
- Hero: 헤드라인, 소개, 태그 배지, CTA 2개, 핵심 숫자 4개
- Interactive AI Lab: TalentMatch AI 엔진·결과 컴포넌트를 그대로 재사용 (API 키 없음, PDF·Word(.docx)·TXT 파일 업로드 지원)
- Track Record: 카테고리 필터 (헤드헌팅·서치 / 인하우스 HR·C&B / 금융권 / 글로벌·영문)
- Entrepreneurship & CX: Anmok Stay 지표 카드 3개
- 학력·자격, 연락처 (이메일·전화 원클릭 복사, LinkedIn 링크)

## 기술
React 18 (UMD) + htm, Tailwind CSS (Play CDN), 단일 HTML 파일, 라이트·다크 모드, 모바일 대응
