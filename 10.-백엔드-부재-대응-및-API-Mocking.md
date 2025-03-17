# 📂 MSW + JSON-Server 활용
	•	Mock API를 활용한 프론트엔드 개발 속도 유지
	•	Railway 배포를 통한 SSR 환경 대응

# 📂 PWA & MSW 충돌 해결 과정
	•	운영 서버에서 Mock API 사용을 위한 수정 사항

# 이 아래는 옛날 내용

# Next.js 프로젝트에서 이미지 및 SVG 관리 개선

우리 팀은 Next.js 프로젝트에서 이미지와 SVG 파일을 보다 효율적으로 관리하기 위해 최적화 작업을 진행했습니다. 프로젝트의 확장성, 성능 최적화, 유지보수 용이성을 고려하여 다양한 방법을 적용했습니다.

---

## **1. 이미지 관리 개선 과정**

### **기존 문제점**
- 이미지 로딩 속도가 느림
- 여러 방식으로 이미지가 사용되면서 관리가 복잡함
- SVG 스타일 적용 및 재사용이 어려움

이를 해결하기 위해 **Next.js의 `next/image`, React 컴포넌트 기반 SVG 관리, Webpack 설정을 활용한 SVG import 방식**을 도입했습니다.

---

## **2. 적용한 이미지 관리 방식**

### **✅ `next/image`를 활용한 정적 이미지 최적화**

Next.js의 `next/image`를 사용하면 자동 최적화 기능(WebP 변환, Lazy Loading 등)을 활용할 수 있어 성능이 개선되었습니다.

📌 **적용한 방식**
- `public/` 폴더에 저장된 이미지를 `next/image`로 불러와 최적화
- 중요한 이미지는 `priority` 속성을 적용하여 우선 로딩

✅ **결과:** 
- **이미지 로딩 속도 개선**
- **WebP 변환으로 파일 크기 최적화**

---

### **✅ SVG 아이콘을 React 컴포넌트로 변환하여 재사용성 증가**

SVG를 React 컴포넌트로 변환하여 Tailwind 스타일 적용 및 동적 크기·색상 변경이 가능하도록 했습니다.

📌 **적용한 방식**
- `/components/icons/` 폴더에 SVG 아이콘을 React 컴포넌트 형태로 저장
- Tailwind 스타일 적용 가능하도록 `className`을 활용
- Props를 사용하여 크기 및 색상 변경 가능하도록 개선

✅ **결과:** 
- **SVG 재사용성 증가 (컴포넌트화하여 관리 용이)**
- **Tailwind 스타일 적용 가능 → 유지보수성 향상**

---

### **✅ `@svgr/webpack`을 활용한 SVG 최적화**

Webpack 설정을 적용하여 **SVG 파일을 import하여 직접 사용할 수 있도록 변경**했습니다.

📌 **적용한 방식**
- `@svgr/webpack`을 설치하여 Webpack 설정 추가
- JavaScript 파일에서 SVG를 import하여 바로 사용
- Tailwind 스타일을 적용할 수 있도록 설정

✅ **결과:**
- **SVG 파일을 JS 코드에서 직접 import 가능 → 코드 간결화**
- **Tailwind 스타일 적용 가능 → 디자인 일관성 유지**

---

## **3. 최적화된 프로젝트 구조**

위 작업을 적용한 후, **이미지 및 아이콘 파일을 보다 체계적으로 관리**할 수 있도록 프로젝트 구조를 정리했습니다.

```
/public/              # 정적 파일 (로고, 큰 SVG)
  ├── logo.svg
  ├── banner.svg

/components/icons/    # 재사용 가능한 React 아이콘 컴포넌트
  ├── CheckIcon.tsx
  ├── ArrowIcon.tsx
  ├── CloseIcon.tsx
```
✅ **결과:** 
- **정적 이미지(`public/`)와 동적 SVG(`components/icons/`)를 분리하여 가독성 향상**
- **공통 아이콘을 컴포넌트화하여 유지보수 용이**

