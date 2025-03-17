# Tanstack Query의 isLoading VS SuspenseQuery를 이용한 로딩 상태 처리

## 문제 상황
리스트를 보여주는 로딩 상태를 처리할 때 TanstackQuery의 isLoading을 이용한 스켈레톤 처리와 SuspenseQuery를 이용한 스켈레톤 처리를 고민중에 있었습니다.

## 차이점
두 접근 방식은 각각 다른 데이터 페칭 패턴을 사용합니다:

### 1. useQuery와 isLoading을 사용한 방식 (Fetch-on-render)
- 컴포넌트가 렌더링된 후 데이터를 요청합니다.
- 로딩 상태를 컴포넌트 내부에서 직접 처리합니다.
- 세밀한 로딩 UI 제어가 가능합니다.
- 컴포넌트마다 독립적인 로딩 상태를 표시할 수 있습니다.

```javascript
function MeetingList({ menuTab, activityTab }) {
 const { data, isLoading, error } = useQuery({
   queryKey: ['meetings', menuTab, activityTab],
   queryFn: () => fetchMyPageMeetings({ type: menuTab, category: activityTab }),
 });

 if (isLoading) {
   return <GridSkeleton />;
 }

 if (error) {
   return <ErrorComponent />;
 }

 return <DataComponent data={data} />;
}
```

### 2. useSuspenseQuery를 사용한 방식 (Render-as-you-fetch)
- Suspense 경계를 사용하여 로딩 상태를 선언적으로 처리합니다.
- 로딩 로직과 UI 렌더링 로직을 분리할 수 있습니다.
- 여러 비동기 작업을 병렬로 처리할 수 있습니다.
```javascript
// useMyPageMeetings 훅
export const useMyPageMeetings = (params: FetchMyPageMeetingsParams) => {
  return useSuspenseQuery({
    queryKey: ['meetings', params.type, params.category],
    queryFn: () => fetchMyPageMeetings(params),
    staleTime: 5 * 60 * 1000,
    retry: 1,
  });
};

// 부모 컴포넌트에서 Suspense 사용
<Suspense fallback={<MeetingCardLoading />}>
  <MeetingTabs menuTab={selectedMenuTab} activityTab={selectedActivityTab} />
</Suspense>
```

## tanstackQuery의 isLoading 채택. 이유는?
### 1. 컴포넌트별 독립적인 로딩 처리에 적합함
- 각 카테고리나 탭마다 독립적인 API 요청을 수행하는 구조입니다.
- 각 컴포넌트에서 자체적으로 로딩 상태를 처리하면 UI/UX 흐름을 더 세밀하게 제어할 수 있습니다.
- 사용자가 탭을 전환할 때마다 개별 컴포넌트의 로딩 상태만 보여줄 수 있어 더 나은 사용자 경험을 제공합니다.