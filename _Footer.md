## [Qwen-3-Coder] 환경설정 프롬프트 분리
### 환경설정: 총 비용: $0.0925
1. React Project 생성: O
2. Tailwind CSS v4 설치: O
3. shadcn/ui 설치: O
#### The project structure includes:
- Next.js 15.4.7 with React 19.1.0
- TypeScript support
- Tailwind CSS v4
- shadcn/ui components (dialog, button, sonner)
- ESLint configuration
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/b910b052-0205-4cad-a1ba-e43b7cc75fa3" />
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/2573f0e6-c7c3-43c5-9e65-3cf549046d20" />
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/68e20216-00c9-4f28-9f31-5c8a67ca06c7" />

### 실제 코딩
- 1단계: 설정 확인 및 커스터마이징
- A. 기본 설정 파일 확인
- B. 삼성 폰트 추가
- 2단계: CSS 파일 설정
- 3단계: 개발 서버 실행 테스트
- A. React 컴포넌트 구현 

1) CSS 파일 설정시 에러:
<img width="1299" height="589" alt="image" src="https://github.com/user-attachments/assets/f2343f73-84b3-466a-a506-ad41bceb55d5" />
`tailwindcss-animate` 플러그인이 설치되어 있지 않은 것 같습니다. 이 플러그인을 설치하겠습니다. 또한, `outline-ring/50` 클래스 관련 오류도 있습니다. 이 부분도 수정하겠습니다.
Cline wants to execute this command:
```shell
cd my-project; npm install tailwindcss-animate
```

outline-ring/50 클래스 관련 오류는 수정되었지만, 이제 bg-background 클래스 관련 오류가 발생하고 있습니다. 이는 Tailwind CSS v4에서 사용자 정의 유틸리티를 사용할 때 @reference 지시문이 필요하기 때문입니다. globals.css 파일에 @reference 지시문을 추가하겠습니다.

2) 3단계에서 에러
Next.js App Router에서 React Hook을 사용하려면 "use client" 지시문을 추가해야 합니다.
shared-link-modal.tsx 파일과 page.tsx 파일에 이 지시문을 추가하겠습니다.
이제 page.tsx 파일에도 이 지시문을 추가하겠습니다.

3) Run에서 에러
<img width="1253" height="846" alt="image" src="https://github.com/user-attachments/assets/bb295034-a0d9-4a1e-a574-d1ccec4b655f" />
접근성 문제를 해결하기 위해 DialogTitle 컴포넌트를 추가해야 합니다. shadcn/ui Dialog 컴포넌트에서 DialogTitle을 사용하여 모달 제목을 스크린 리더 사용자에게 제공해야 합니다. 먼저 Dialog 컴포넌트에서 DialogTitle을 가져오고, 모달 제목을 추가하겠습니다.

모든 작업이 완료되었습니다. 다음과 같은 내용을 구현했습니다:

1. __설정 확인 및 커스터마이징__:

   - `postcss.config.js` 파일 확인
   - `tailwind.config.js` 파일 업데이트 및 Samsung 폰트 추가

2. __CSS 파일 설정__:

   - `src/app/globals.css` 파일을 요청된 내용으로 교체
   - Tailwind CSS v4 호환성을 위한 수정사항 적용

3. __React 컴포넌트 구현__:

   - `SharedLinkModal` 컴포넌트 구현 (shadcn/ui Dialog 컴포넌트 사용)
   - 모든 요구사항에 맞춘 스타일 및 클래스 적용
   - 클립보드 복사 기능 구현 (navigator.clipboard.writeText 사용)
   - Toast 알림 구현 (sonner 사용)
   - 접근성 고려 (a11y-hidden 클래스, aria-label 등)

4. __페이지 구현__:

   - `page.tsx` 파일에 모달을 사용하는 예제 페이지 추가

5. __Next.js App Router 호환성__:

   - "use client" 지시문을 추가하여 클라이언트 컴포넌트로 설정

6. __접근성 개선__:

   - DialogTitle 컴포넌트를 추가하여 스크린 리더 사용자에게 제목 제공
   - 시각적으로는 기존 제목을 유지하고, 스크린 리더용 제목은 숨김 처리

## [Qwen-3-Coder] qwen3-coder_prompt_based_on_sonnet4
### 총 비용: $1.0747
1. React Project 생성: O
2. Tailwind CSS v4 설치: O
3. shadcn/ui 설치: O
4. npm run dev: Console Error 발생
<img width="1229" height="812" alt="image" src="https://github.com/user-attachments/assets/d79dfd73-eea2-406a-a48d-c1df0fca24df" />
4-1. Cline에서 이슈 파악
1) A Tailwind CSS error about an unknown utility class `border-border`
2) An accessibility warning about DialogContent requiring a DialogTitle
4-2. Cline에서 에러 수정 진행
1) globals.css file to fix the Tailwind CSS issue
2) update the share-modal.tsx file to add a DialogTitle for accessibility.
4-3. 최초 에러 수정후에도 유사 에러 발생. Tailwind CSS v4에 맞는 globals.css file 수정 필요하다고 판단
 ✓ Ready in 1187ms
 ○ Compiling / ...
Error: Cannot apply unknown utility class `border-border`. Are you using CSS modules or similar and missing `@reference`e
I see that the Tailwind CSS issue is still persisting. The error message indicates that the `border-border` utility class cannot be applied. This is because in Tailwind CSS v4, the way custom utilities are defined has changed. Let me fix this by updating the globals.css file to use the correct syntax for Tailwind CSS v4.

4-4.다음 에러 추가 발생 후 수정 진행
1) Now I see a new error about `outline-ring/50`. 
This is another Tailwind CSS v4 issue. Let me fix this by updating the globals.css file to properly define the outline-ring color.
Let me fix the outline-ring/50 issue by updating the globals.css file to properly define the outline-ring color.
2) Now I see additional errors about `bg-background` and other utility classes. This is because in Tailwind CSS v4, the way custom colors are defined has changed. Let me update the globals.css file to properly define all the custom colors.
Let me update the globals.css file to properly define all the custom colors for Tailwind CSS v4.

5. 결과 화면
<img width="518" height="380" alt="image" src="https://github.com/user-attachments/assets/f8e9da92-1fb3-472b-b3e8-0eaa6560b2ff" />

## [Qwen-3-Coder] prompt-v7
### 총 비용: $0.7988
1. React Project 생성: O
2. Tailwind CSS v3 설치: O
3. shadcn/ui 설치: X
* cline이 shadcn/ui를 수동 설치함

> `PS C:\qwen_agent> cd my-project; npx shadcn@latest init`
> `✔ Preflight checks.`
> `✖ Verifying framework.`

> `We could not detect a supported framework at C:\qwen_agent\my-project.`
> `Visit https://ui.shadcn.com/docs/installation/manual to manually configure your project.`
> `Once configured, you can use the cli to add components.`

> `PS C:\qwen_agent\my-project> cd "c:\qwen_agent"`
> `PS C:\qwen_agent> cd my-project; npm install @radix-ui/react-dialog @radix-ui/react-toast`

> `added 28 packages, and audited 1372 packages in 5s`

> `269 packages are looking for funding`
>   `run `npm fund` for details`

> `9 vulnerabilities (3 moderate, 6 high)`

> `To address all issues (including breaking changes), run:`
>   `npm audit fix --force`

> `Run `npm audit` for details.`
> `PS C:\qwen_agent\my-project> cd "c:\qwen_agent"`
> `PS C:\qwen_agent> ^C`
> `PS C:\qwen_agent> cd my-project; npx shadcn@latest add dialog button toast`
> `√ You need to create a components.json file to add components. Proceed? ... yes`

> `We could not detect a supported framework at C:\qwen_agent\my-project.`
> `Visit https://ui.shadcn.com/docs/installation/manual to manually configure your project.`
> `Once configured, you can use the cli to add components.`

4. npm start시 Failed to compile.
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/ee4c651d-c783-4496-a46d-3ea262430bcc" />

5. cline이 해당 에러 수정 실행
1) 누락된 항목 재설치 진행
`Cline wants to execute this command:`

````shell`
`cd my-project; npm install tailwindcss-animate clsx tailwind-merge`
`````
2) dialog.tsx와 toast.tsx 파일의 import 경로 수정

`------- SEARCH`
`import { cn } from "../lib/utils";`
`=======`
`import { cn } from "../../lib/utils";`
`+++++++ REPLACE`

3) toast.tsx 파일의 import 경로 수정

`------- SEARCH`
`import { cn } from "../lib/utils";`
`=======`
`import { cn } from "../../lib/utils";`
`+++++++ REPLACE`

6. 결과 생성 완료

<img width="576" height="419" alt="image" src="https://github.com/user-attachments/assets/7ccc4ba1-f6d2-45d3-9e9e-65877135967c"/>

7. QWen용 prompt에 다음 내용 추가

* 누락된 종속성 설치 단계 추가: `tailwindcss-animate`, `clsx`, `tailwind-merge`, `@radix-ui/react-icons`를 설치하는 명령어를 포함
* shadcn/ui 컴포넌트 경로 수정 지침 추가: `src/components/ui/button.tsx`, `src/components/ui/dialog.tsx`, `src/components/ui/toast.tsx` 파일에서 `@/lib/utils` 경로를 사용하도록 안내
* TypeScript 경로 매핑 설정: `tsconfig.json`에 baseUrl과 paths 설정을 추가하여 절대 경로를 사용할 수 있도록 함

8. 수정된 Prompt로 재실행
