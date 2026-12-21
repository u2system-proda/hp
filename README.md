# PRODA Soft (프로다소프트) 홈페이지

**"보이지 않는 디테일의 차이가 프로의 기준을 만듭니다."**  
맞춤형 개발(SI) 및 ITSM 솔루션 전문 기업 **PRODA Soft (프로다소프트)** 의 원페이지 스타트업 스타일 홈페이지입니다.

## 주요 구성
- **딥 다크 엔지니어링 & 대담한 타이포그래피**: Pretendard + Space Grotesk + JetBrains Mono 조합
- **전용 SVG 로고 제작 포함**:
  - `public/logo-proda.svg` (가로형 워드마크 락업 SVG)
  - `public/favicon.svg` (기하학적 `P` 모노그램 파비콘 SVG)
  - `src/components/BrandLogo.tsx` (앱 내 재사용 컴포넌트)
- **인터랙티브 ITSM 콘솔 프리뷰**: 티켓 필터·상태 전환, SLA 모니터·자동화 규칙 토글, 변경관리(CAB) 승인 단계 체험
- **포트폴리오 상세 모달**: 카테고리 필터 및 `Escape` 키 지원 접근성 모달
- **정적 배포 친화형 문의 폼**: 기본 검증 + `u2system@gmail.com` 메일 앱 연동 및 원클릭 복사 (환경변수 설정 시 외부 폼 엔드포인트 즉시 연결)

## 실행 및 빌드

```bash
# 개발 서버 실행
npm run dev

# 타입 체크
npm run typecheck

# 정적 배포 빌드 (dist/ 폴더 생성)
npm run build

# 빌드 결과 미리보기
npm run preview
```

## 콘텐츠 수정 안내
회사 정보, 슬로건, 서비스, ITSM 데모 데이터, 포트폴리오 사례, 개발 프로세스 등 모든 문구는 아래 파일 한 곳에서 수정할 수 있습니다.

- `src/data/siteContent.ts`

## 프로젝트 문의 폼 외부 연동 (선택)
Formspree, Web3Forms 등 외부 폼 엔드포인트를 연결하려면 프로젝트 루트에 `.env` 파일을 만들고 아래 값을 입력하세요. (비워두면 내장 `mailto:u2system@gmail.com` 및 복사 안내 모드로 동작합니다.)

```env
VITE_CONTACT_FORM_ENDPOINT=https://formspree.io/f/your-form-id
```
