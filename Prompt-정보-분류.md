# WIP
<img width="1511" height="937" alt="image" src="https://github.com/user-attachments/assets/b9d7bf7f-2ecc-4c9d-9bc6-18de28d67bd5" />
- 타겟 HTML 코드의 경우 Modal 내부 표에 대한 Div 영역별 코드가 반복적으로 구성되어 있음. sonnet4로도 HTML을 React로 한번에 변환하지 못하는 것으로 확인됨
- 영역별 표에 대한 레이아웃을 구분하고, Style 정보를 분리하여 Mutli-turn으로 구성된 Prompt로 작업을 지시하는 실험 진행 예정.

## 250828, modal_title_inputplace-A_qwen3_coder_prompt, sonnet4로 구현 시도
1. ModalTitleInputplaceA.tsx에서 Modal TableBody 구현 완료 실패
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/f4ada4cf-5dc4-40a2-bbc1-61cda24ea961" />
Model Context 이슈로 파일을 한번에 구현하지 못함. 프롬프트에 파일 작성관련 상세 제약사항이 필요할 것으로 예상됨
<img width="1792" height="428" alt="image" src="https://github.com/user-attachments/assets/a2ce8f71-1e48-4cd1-959b-1aca89b04621" />

2.Sonnet의 프로젝트 현황 정리
1. Primary Request and Intent
- Request conversion of a complex HTML modal structure into a complete shadcn/ui-based React component. 
- The specific requirements include: - Create "Modal Title Inputplace-A" component with exact 1200px x 744px dimensions - 
- Pixel-perfect recreation of the provided HTML structure using shadcn/ui components 
- Full TypeScript implementation with state management for forms and tables 
- Samsung design system compliance with SamsungOneKoreanNoF font integration 
- Windows PowerShell environment compatibility using `;` for command chaining 
- Complex form with multiple input fields, select dropdowns, checkboxes 
- Two data tables with sample data and checkbox selections 
- Proper accessibility implementation (DialogTitle, VisuallyHidden, ARIA attributes) 
- Position absolute/relative layouts matching the original HTML exactly 

2. Key Technical Concepts
-Next.js with App Router and "use client" directive for client-side components 
- shadcn/ui component library (Dialog, Button, Checkbox, Input, Select, Table, Sonner) 
- TypeScript React functional components with state management - CSS variables for Samsung design system colors and theming 
- Custom accessibility CSS classes (.a11y-hidden, .visually-hidden) 
- Samsung font integration in Tailwind CSS v4 @theme inline configuration 
- Complex modal layout with fixed dimensions and overflow handling
- Form state management using React hooks (useState) 
- Table data structures and rendering with interactive checkboxes 

3. Files and Code Sections:
- my-project/ (cloned from Next.js template)
- Project directory established with Next.js 14+ structure 
- Contains pre-configured shadcn/ui setup (components.json exists) 
- my-project/app/globals.css (successfully modified) 
- Updated font configuration: `--font-sans: var(--font-geist-sans), SamsungOneKoreanNoF, Samsung Sharp Sans, NotoSans, sans-serif;` 
- Added CSS variables for modal styling in :root section: 
```css --modal-font-family: 'SamsungOneKoreanNoF', 'Samsung Sharp Sans', 'NotoSans', sans-serif; --modal-overlay-bg: rgba(0, 0, 0, 0.3); 
--modal-border-color: #f0f0f1; --modal-title-color: #2c3036; --modal-text-color: #000000; --modal-error-color: #ff4337; --modal-link-color: #515e94; 
--modal-copy-bg: #edf2f4; --modal-button-border: #dadfe4; --modal-button-hover: #b2b6bb; --modal-focus-color: #0077c8; ``` 
- Added accessibility classes for screen readers: 
```css .a11y-hidden, .visually-hidden { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0; } ``` 
- my-project/components/ui/ (successfully created)  
- dialog.tsx, button.tsx, sonner.tsx, table.tsx, select.tsx, input.tsx, checkbox.tsx all created by shadcn 
- my-project/app/page.tsx (just read, needs "use client" directive) - Current content shows standard Next.js template with Image components and layout 
- Must add "use client"; at top for React hooks usage in the modal component 
1. 주석을 //로 달아서 오류 발생
<img width="901" height="722" alt="image" src="https://github.com/user-attachments/assets/7c4a8749-f40d-40fb-8f60-c06f8dfa5d2f" />
<img width="1058" height="489" alt="image" src="https://github.com/user-attachments/assets/3f7e5bf9-c47b-496d-adb3-bca0f05ade59" />
<img width="1049" height="516" alt="image" src="https://github.com/user-attachments/assets/104b956d-ab3e-4cdb-b3d2-a509a9a45bb5" />
<img width="964" height="332" alt="image" src="https://github.com/user-attachments/assets/c45d02fe-a236-46a3-a04c-6b7e50a3cd00" />
<img width="1217" height="634" alt="image" src="https://github.com/user-attachments/assets/587bd079-7451-44f1-8760-558dea50cc7a" />
2. 주석 오류 해결했으나 root Home에서 Modal 렌더링 실패
<img width="761" height="553" alt="image" src="https://github.com/user-attachments/assets/9584ef83-6b4e-4fb7-aa6f-0869c9b4f8ef" />
- Next.js root home (page.tsx)에 modal 관련 업데이트가 안되어 있음
- dialog.tsx에 Radix UI를 사용한 dialog/modal 컴포넌트가 구현되어 있으나, page.tsx에서 Dialog 컴포넌트를 import하지 못함
<img width="2045" height="519" alt="image" src="https://github.com/user-attachments/assets/e098f35b-e353-4110-973d-6995ac8dd28b" />
3. Modal 컴포넌트를 올바르게 불러오지 못함
<img width="1889" height="847" alt="image" src="https://github.com/user-attachments/assets/2866ad15-e583-4320-81f7-9fdd1c12b545" />
- 확인해 보니 global.css에 Samsung 폰트 외에 정확한 정보가 업데이트 된게 없음
<img width="1054" height="790" alt="image" src="https://github.com/user-attachments/assets/a2d7f75e-2c3d-45dc-b4c1-eb65a41a7164" />
- 최종적으로 global.css에 정확한 내용 업데이트 하지 못함. main modal.tsx 생성 실패. sonnet으로 재시도 진행

***


## 참고) React 프로젝트 구조
### Next.js Router 구조의 React App 렌더링 흐름
목표: 'creating a React modal component using shadcn/ui'
1. Next.js 앱 시작
2. layout.tsx 실행 (루트 레이아웃, 모든 페이지의 공통 레이아웃과 구조)
3. globals.css 로드 (전역 스타일 적용, 애플리케이션 전체에 적용되는 스타일)
4. page.tsx 렌더링 (홈페이지 내용, 루트 경로(/)에서 보여지는 페이지 컴포넌트)
5. children 위치에 page.tsx 내용 삽입

### Qwen3-Coder 프롬프트에 반드시 포함되야 하는 정보 (250821)
#### global.css
- 타겟 HTML과 지정된 스타일 코드 전체 포함 필요
- Samsung 폰트관련 세팅 globals.css의 @theme` 섹션에 하도록 지시 (환경설정 프롬프트에 포함), Tailwind v4 부터는 tailwind.config.*을 별도로 생성하지 않음
#### page.tsx: 
- function Home() 구현 지시, 누락시 루트 경로에서 page.tsx 렌더링 이루어지지 않음
- "use client" directive 사용 지시, 누락시 컴파일 과정에서 React Hooks관련 에러 발생
- shareUrl에 assistant.samsungds.net 주소 정확히 지시, 원본 HTML에 주소가 있더라도 임의 주소를 넣는 현상 발생
#### layout.tsx
- Sonner Toaster component 구현 지시 필요, shadcn/ui에서 Toast 컴포넌트가 공식적으로 deprecated되고 Sonner로 대체됨
#### ShareModal.tsx
DialogTitle관련 qwen3-coder-prompt.md에 ShareModal.tsx 관련 지시사항이 TypeScript로 있는데도   DialogTitle 누락 가끔씩 발생

***

## 1. 구체적인 디자인 스펙 (Visual Specifications)
- 정확한 크기: 400px 너비, 높이 자동 조정
- 색상 코드: rgba(0,0,0,0.3), #ffffff, #2c3036, #ff4337 등 구체적 색상값
- 타이포그래피: 16px, 14px, 12px 등 폰트 크기와 line-height
- 간격: 12px, 20px, 16px 등 구체적인 패딩/마진 값
- 테두리: 4px 둥근 모서리, 1px 보더 등

## 2. 기술적 구현 세부사항 (Technical Implementation)
- 사용할 라이브러리: shadcn/ui, lucide-react 아이콘
- 컴포넌트 명시: Dialog, DialogContent, Button 등
- 개발 언어: TypeScript React 명시
- 스타일링 방법: Tailwind CSS + style 속성 조합

## 3. 기능적 요구사항 (Functional Requirements)
- 클립보드 복사: navigator.clipboard.writeText 구체적 API
- 토스트 알림: 복사 성공 피드백
- 상태 관리: 모달 열기/닫기, 복사 상태
- 접근성: a11y 고려사항

## 4. 실행 환경 및 제약사항 (Environment & Constraints)
- 운영체제: Windows PowerShell 환경
- 명령어 구분자: `;` 사용
- 작업 경로: 구체적 디렉토리 지정
- 반응형: 모바일 대응

## 5. 완성도 요구사항 (Completeness Requirements)
- 즉시 실행 가능: "바로 사용할 수 있는 완성된 코드"
- 설치 가이드: 필요한 패키지 설치 명령어
- 실제 데이터: 예시 URL 포함

## 6. 품질 보증 (Quality Assurance)
- 정확성: "원본 HTML과 정확히 일치"
- 일관성: 색상, 크기 등의 일관된 적용
- 완전성: 누락 없는 모든 기능 구현

## 7. 구현 제약사항 (Implementation Constraints)
- 중요한 정렬 제약사항 : shadcn/ui Dialog 컴포넌트는 기본적으로 중앙 정렬을 적용
    - 예시
        - 모든 텍스트는 기본적으로 좌측 정렬 (중앙 정렬 금지)
        - 설정 링크와 URL 텍스트는 반드시 좌측 정렬 (`text-align: left`)
        - 푸터는 우측 정렬 (`justify-content: flex-end`)
        - 버튼 내부 텍스트만 중앙 정렬
        - Dialog 컴포넌트의 기본 중앙 정렬을 무시하고 원본과 동일하게 좌측 정렬 적용
- 기존 스펙의 정렬 정보 보강
    - 예시
        - 설정 링크: #515e94 (파란색), 밑줄 → #515e94 (파란색), 밑줄, 좌측 정렬
        - URL 텍스트: #515e94, 밑줄, 말줄임 처리 → #515e94, 밑줄, 말줄임 처리, 좌측 정렬
        - 닫기 버튼: 28px 높이, line-height 28px, 14px 텍스트, #384047 색상 → 28px 높이, line-height 28px, 14px 텍스트, #384047 색상, 중앙 정렬

## 8. 환경 호환성 및 문제 해결 (Environment Compatibility & Troubleshooting)
- 패키지 버전 충돌 해결
- 설정 파일 템플릿 제공
- 단계별 환경 구성 가이드
- 일반적인 오류 예방 및 해결책
- 베타/실험적 기능 사용 시 주의사항
<details>
<summary>추가된 필수 개선 요소</summary>

1. 환경 호환성 문제 진단 및 해결 (Environment Compatibility)
    ```markdown
    **중요: Tailwind CSS v4 호환성 문제 해결**

    현재 프로젝트에 Tailwind CSS v4가 설치되어 있어 PostCSS 에러가 발생합니다.
    ```
2. 단계별 문제 해결 가이드 (Step-by-step Troubleshooting
    - 1단계: 문제가 되는 패키지 제거 및 안정 버전 설치
    - 2단계: 의존성 컴포넌트 설치
    - 3단계: 설정 파일 검증
    - 4단계: CSS 파일 검증
3. 구체적인 설정 파일 내용 제공 (Configuration Templates)
    - tailwind.config.js 전체 내용
    - postcss.config.js 전체 내용
    - src/index.css 또는 src/globals.css 전체 내용
4. 버전 호환성 명시 (Version Compatibility)
    ```bash
    # 안정적인 Tailwind v3 설치
    npm install -D tailwindcss@^3.4.0 postcss autoprefixer

    **중요: 반드시 Tailwind CSS v4를 v3로 다운그레이드한 후 작업을 시작해주세요. 
    v4는 아직 베타 버전이며 PostCSS 호환성 문제가 있습니다.**
    ```
5. 추가 컴포넌트 요구사항 (Additional Component Requirements)
    ```markdown
    **사용할 shadcn/ui 컴포넌트:**
    - Toast (복사 성공 알림용) ← 새로 추가
    ```

</details>

## 9. 완전한 재현성 보장 (Complete Reproducibility Assurance)
- 포함 내용:
    - 빈 프로젝트부터 시작하는 전체 워크플로우
    - 실제 데이터 (아이콘, 이미지, 설정 파일 등) 제공
    - 검증 단계 포함
    - 픽셀 퍼펙트 구현을 위한 구체적 데이터
- 예시:
    - "Base64 인코딩된 실제 이미지 데이터 제공"
    - "프로젝트 생성부터 실행까지 전체 명령어 시퀀스"
    - "각 단계별 검증 방법 제시"

---

HTML 구조 차이

현재 HTML은 **모달 다이얼로그**
- 모달의 특징
    - 중앙 정렬된 다이얼로그 박스 - 화면 중앙에 떠있는 형태
    - 배경 오버레이 - 뒤쪽을 어둡게 처리하는 반투명 배경
    - 제한된 크기 - 전체 화면이 아닌 고정된 크기 (400px width)
    - 계층적 구조 - 배경 위에 떠있는 레이어 구조