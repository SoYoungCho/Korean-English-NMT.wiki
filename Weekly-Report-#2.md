## 2월 3째 주 주간보고서

### 2월 19일 (수)

* 기계번역 흐름에 대한 파이프라인이 kh-kim님이 정리해 놓으신 [여기](https://kh-kim.gitbook.io/natural-language-processing-with-pytorch/00-cover-13/01-pipeline)에 잘 정리 되어 있다.

![](https://blobscdn.gitbook.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-LFzjkZt6ljMBd4YGVCn%2F-LX4NCwvtTXyg_vzXhF0%2F-LX4NFYcg61C-wCuPYkP%2F14-01-01.png?generation=1548425966124467&alt=media)

  + 위 사진의 **4. 미니배치 구성**에서 배치 내 문장 길이를 통일해주는 것이 시간을 최소화할 수 있는 방법이라고 하는데,
그럼 1 에폭이 끝난 후 데이터를 랜덤으로 shuffle 할 때 길이에 제한을 두고 비슷한 길이 내에서 shuffle 하는 걸까?
 