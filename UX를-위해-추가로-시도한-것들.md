## Optimistic update

상품 찜하기 버튼의 경우 서버에 요청을 전송하고 결과를 응답 받아야하긴 하지만 그 결과가 쉽게 예측이 가능합니다.    
뻔히 예측이 가능한 결과를 사용자에게 응답하지 않는 것은 느린 네트워크 환경의 사용자에게는 특히 나쁜 UX가 될 수 있습니다. 

낙관적 업데이트란, 이러한 상황에서 우선 사용자에게 성공한 화면으로 피드백을 주고 만약 실패한다면 되돌리는 방식을 말합니다.
React-query의 useMutate를 활용하면 구현이 간단합니다.

![image](https://user-images.githubusercontent.com/95538993/190123023-97ff1e27-2341-4c9a-a5a4-46a697e3a01d.png)

onMutate는 mutation 함수가 실행되기 직전에 실행됩니다. 서버에 요청보내기 전 현재 상태를 저장해두고(snapshot) 우선 예측되는 결과로 화면을 업데이트합니다.
이후 만약 실패한다면 onError에 등록한 함수가 실행되어 이전 상태로 되돌려 줍니다.

낙관적 업데이트를 적용하기 전 후를 비교한 영상입니다. [영상링크](https://youtube.com/clip/UgkxZsZ_hsNs1qjjBoQ1cwhPeDwZgs5JNuDi)

## Toast UI

위 Optimistic update의 실패한 상황과 같이 사용자에게 안에서 일어난 일에 대해 별도로 피드백을 주는 것이 좋을 때가 있습니다.    
만약 어떤 이유로 찜하기가 실패했다고 그냥 roll-back만 한다면 사용자는 당황스러울 수 있기 때문입니다.

에러처리를 조용히 하는 것이 좋을 때도 있지만, 에러가 있었음을 알려야할 때 Toast ui를 사용하면 UX적으로 좋다고 생각합니다.
에러 뿐 아니라 제대로 사용자의 동작이 반영되었는지 알려주고 싶을 때 사용할 수도 있습니다. (ex 새글 등록, 수정 등)

Context API를 이용하여 토스트 상태를 전역으로 두고 사용하고 싶은 곳에서는 토스트 호출 함수에 내용만 넣으면 토스트를 띄울 수 있게 구현했습니다.    
현재 개선해야할 점은 여러 토스트가 중첩되지 않기 때문에 토스트가 띄워져야할 상황이 동시에 일어난다면 제대로 처리되지 않습니다.
흔치 않은 상황이라 판단해 후순위로 미룬 작업이었습니다.

<table>
  <tr>
    <td align="center">
<img width="375" alt="스크린샷 2022-09-14 오후 7 11 02" src="https://user-images.githubusercontent.com/95538993/190127244-c5c716e3-7535-4646-bb17-00c991cfacd4.png">
       <br/> <sub><b>성공 토스트</b><br></sub>
      </a>
    </td>
    <td align="center">
<img width="376" alt="스크린샷 2022-09-14 오후 7 05 48" src="https://user-images.githubusercontent.com/95538993/190127286-e658bb9c-9beb-45af-8b59-34293a7869c1.png">
       <br/> <sub><b>에러 토스트</b><br></sub>
      </a>
    </td>
  </tr>
</table>