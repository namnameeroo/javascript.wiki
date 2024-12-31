



# Debounce

Debounce란, 입력이 연달아 들어올 때 여러 입력을 그룹으로 묶어서 처리하는 것이다.
예를 들어 1ms 단위로 10번 들어오고 10초 쉬었다가 1ms 단위로 100번 들어왔다면 각각을 단 두번의 입력으로 그룹지어서 처리한다.
검색창 input 입력시 매 입력 이벤트마다 조회 요청을 하는 것이 아니라, input 단위를 시간(interval)을 기준으로 그룹지어서 조회 요청을 줄일 수 있다.

# 핵심
debounce의 핵심은 "마지막 호출로부터 일정 시간이 지난 후 실행"

# 구현 ([PR](https://github.com/namnameeroo/javascript/pull/1))

## setTimeout
setTimeout으로 함수 호출할 때 시간 지연을 걸어두고, 시간 지연이 진행중일 때는 함수 호출을 취소한다. (clearTimeout)
시간지연이 끝난 요청에 대해서만 함수가 실행된다.

## this
반환 함수를 호출할 때 클로저를 활용해 객체의 context를 바인딩해주었다. 이를 통해 객체 메서드로도 사용할 수 있게 되고, UI 컴포넌트에서의 활용도도 높일 수 있게 된다. 결과적으로, this 컨텍스트 처리를 통해 debounce된 함수가 원래 함수의 문맥(context)을 그대로 유지하게 해주어, 객체 지향 프로그래밍에서 더 자연스럽고 예측 가능한 동작을 보장할 수 있다.

`호출할 함수.apply(context, args)`


- 이미지화
처음 전기가 통하면서 전구가 들어올 때, 파사사삭 하고 쨍 켜지는 것처럼, 무수한 요청이 빠른 시간 안에 들어왔을 때 가장 처음 요청이나 가장 마지막 요청에 대해서만 진행한다.

![Kapture 2024-12-31 at 13 50 01](https://github.com/user-attachments/assets/92bf83b7-28d2-4c1c-abf9-804ee3e30d72)


```javascript
const searchInput = {
    value: "",
    name: "검색창",
    
    search() {
        console.log(`${this.name}에서 "${this.value}" 검색 중...`);
    }
};

// debounce 적용
searchInput.debouncedSearch = debounce(searchInput.search, 1000);

// 이렇게 실행하면:
searchInput.value = "자바스크립트";
searchInput.debouncedSearch();  
// "검색창에서 '자바스크립트' 검색 중..." 출력
// 왜? debouncedSearch 호출 시 this가 searchInput을 가리키므로!

// 하지만 이렇게 하면:
const justSearch = searchInput.debouncedSearch;
justSearch();  
// "undefined에서 'undefined' 검색 중..." 출력
// 왜? 일반 함수로 호출되어 this가 window를 가리키므로!
```


# 참고
[Debouncing and Throttling Explained Through Examples](https://css-tricks.com/debouncing-throttling-explained-examples/)

[javascript 문제](https://leetcode.com/problems/debounce/description/?envType=study-plan-v2&envId=30-days-of-javascript)