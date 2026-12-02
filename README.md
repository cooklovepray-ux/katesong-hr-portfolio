# Kate Shin-Ae Song | HR & AI Talent Partner — 포트폴리오 웹사이트

- 공개 사이트 (GitHub Pages): https://cooklovepray-ux.github.io/katesong-hr-portfolio/
- 라이브 링크 (Claude Artifact, 비공개 → Share 메뉴에서 공유): https://claude.ai/artifact/8TdE4LgtxbrognQhx8gm7c
- 단독 TalentMatch AI 툴: https://claude.ai/artifact/PqbC8VVeHT98wgZjgDEkmF (소스: ../TalentMatch AI/)
- 로컬 실행: `index.html`을 브라우저로 열기 (인터넷 연결 필요: React / Tailwind / 폰트 CDN)

## 구성
- 상단 탭 4개: 경력 · 성과 (기본 첫 화면) / AI 채용 툴 (LIVE 강조) / 비즈니스 · CX / 연락처, KR·EN 토글
- KR·EN 토글은 사이트 전체 문구와 AI 툴의 입력 샘플·결과 언어를 함께 바꿈
- 경력 · 성과: 원형 프로필 사진(저장소에 profile.jpg를 올리면 표시, 없으면 KS 이니셜), 이름·포지셔닝, 헤드라인·소개·배지, 핵심 숫자, 핵심 역량 카드, 상세 경력(카테고리 필터), AI 툴로 이동하는 CTA
- AI 채용 툴: TalentMatch AI 엔진·결과 컴포넌트 재사용 (API 키 없음, PDF·Word(.docx)·TXT 파일 업로드 지원)
- 비즈니스 · CX: Anmok Stay 지표 카드 3개
- 연락처: 학력·자격, 이메일·전화 원클릭 복사, LinkedIn 링크
- 탭별 주소: #experience, #ai-tool, #business, #contact

## 기술
React 18 (UMD) + htm, Tailwind CSS (Play CDN), 단일 HTML 파일, 라이트·다크 모드, 모바일 대응
