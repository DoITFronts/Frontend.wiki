## **🚀 SEO 최적화 [정목]**

**초기 개발 단계에서 SEO 성능이 낮고 첫 로딩 속도가 김.**

> 검색 엔진 최적화를 위해 메타데이터 설정, SSR 적용, 캐싱 전략등을 고민
> 
- 서버 사이드 렌더링 적용
    - 초기 **10개**의 데이터를 서버 사이드에서 렌더링
        - 사용자가 처음 보는 이미지 (`Above-the-fold images`)에 `lazy-loading`을 적용하면 페이지 로딩 성능에 영향을 미침!
            
            → `index`를 기반으로 초기 10개의 이미지에만 `priority` 적용 
            
            > (priority 적용 전, 적용 후 배포 페이지에서 lighthouse 돌려보고 사진 첨부 있으면 좋을듯)
            > 
- 이미지 캐싱 전략 적용
    - `cache-control: no-cache, no-store, max-age=0, must-revalidate`
        - 기본적으로 이미지가 캐싱되지 않고, 항상 새로 다운로드 받고 있는 상황
            
            → `minimumCacheTTL: 86400` 를 추가함으로써 재사용이 가능하게 함