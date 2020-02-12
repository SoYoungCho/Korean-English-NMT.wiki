## 2월 2째 주 주간보고서

### 2월 10일 (월)

* 한영 번역 데모 제작하신 분께 메일로 문의한 결과 다음과 같이 답변 해주심.

    1) 코드 : Fairseq , Tensor2Tensor 보는 것 추천
    2) 데이터 단위 : Subword Tokenization - BPE, SentencePiece
    3) 전처리 : Parallel Corpus Filtering 모듈(박찬준), 글자수 80 글자 미만 이런 제한

---
### 2월 11일 (화)

* 전처리 공부 팀 / 코드 수정 팀 나누었다.
* [Pytorch seq2seq + attention translation tutorial](https://tutorials.pytorch.kr/beginner/torchtext_translation_tutorial.html) 수정 (문장 입력 파트) 
  + 띄어쓰기 단위로 split, 문장의 단어 개수를 제한하여 인코더, 디코더에 사용 
  + AI Hub 데이터셋 일부 돌려보았으나 성능은 낮은 편. (특히 앞 부분 번역은 잘하다가 뒤에 잘 못하는 경우 있었음)
 
* tatoeba 데이터셋 추가 다운로드 ([tatoeba](https://www.manythings.org/anki/)) -> 약 3300 문장, 대체로 짧은 구어체.
  * tatoeba 데이터셋 간단 전처리하여 AI HUB 데이터셋과 결합
  
* 데이터셋 EDA 진행

  1. 중복 여부 파악, 제거
    + 중복 제거 전 : 1,606,026 문장
    + 중복 제거 후 : 1,603,529 문장 (2497개 중복 제거) 
       * AI Hub 데이터셋, tatoeba 데이터셋 합치고 중복 제거한 파일을 'datalist.csv'로 저장.
       <br>
  2. 문장 별 단어 길이 파악
    + 한글 문장 중 가장 많은 단어 개수 가진 문장 : 89개, 영어 문장 중 가장 많은 단어 개수 가진 문장 : 993개의 단어 가지고 있었음.
    + boxplot 그려본 결과 다음과 같음. (좌 : 한글 문장에서의 단어 개수 , 우 : 영어 문장에서의 단어 개수)
    <img src="https://postfiles.pstatic.net/MjAyMDAyMTJfOTQg/MDAxNTgxNDQxOTkyMjQ3.NEh0tc23WgWDioZCOyfqoFaHHieialwnZTD-AV7iTfQg.M9tCUlNLFkQ7A9ws6jmRDdbJM7OKu2SlZeRIKknGDOwg.PNG.wazoskee/image.png?type=w773" width="300" height="200">
    <img src="https://postfiles.pstatic.net/MjAyMDAyMTJfNTEg/MDAxNTgxNDQxODg3MzU0.o2uv_ryt81C1aL-4CISPuPgbBy9fjl8NjR8AUZY_JsMg.0AkUWJEKcUATLwuvlIqILzt9jZDrJVOv5-ZHbQWqaR0g.PNG.wazoskee/image.png?type=w773" width="300" height="200">
    
    + 아웃라이어 처리 고민 필요.
    
* subword tokenization 공부하기 좋아보이는 [링크](https://medium.com/@makcedward/how-subword-helps-on-your-nlp-model-83dd1b836f46)
  + BPE, SentencePiece 내용 있음.

#### 논의 사항

1. 새로운 데이터셋 사용 여부 ? 대화체. 사용하기로 함

2. 여러 문장이 같이 묶여 있는 경우, : 와 ; 로 연결된 긴 문장의 경우 처리 방법?
  ==> 코드로 구분하기에 예외사항이 많기에 단어 / 글자 수로 제한을 두어 전처리 할 듯.
---
### 2월 12일 (수)

* 데이터 10만개, Pytorch tutorial 로 돌린 결과 약 10시간 소요, but 성능 아예 안 나옴. 
-> 코드의 한계 같음. loss 약 7, 하지만 BLEU와 같은 다른 평가 지표 사용 필요할듯.

* BLEU 구현방식에 관한 [링크](https://donghwa-kim.github.io/BLEU.html)
* NMT 구현 코드가 있다는 [링크](https://kh-kim.gitbooks.io/pytorch-natural-language-understanding/content/neural-machine-translation/code.html)

* [위키독스 링크](https://wikidocs.net/22592)

단어 분리(Subword segmenation) 작업은 하나의 단어는 의미있는 여러 내부 단어들(subwords)의 조합으로 구성된 경우가 많기 때문에, 단어를 여러 단어로 분리해서 단어를 이해해보겠다는 의도를 가진 전처리 작업이다. 단어 분리는 기계가 아직 배운 적이 없는 단어에 대해 어느 정도 대처할 수 있도록 하며, 기계 번역 등에서 주요 전처리로 사용되고 있다. 대표적인 단어 분리 토크나이저로 BPE(Byte Pair Encoding) 알고리즘과 실무에서 사용할 수 있는 단어 분리 토크나이저 구현체인 센텐스피스(Sentencepiece)가 있다.

*BPE  
BPE을 요약하면, 글자(charcter) 단위에서 점차적으로 단어 집합(vocabulary)을 만들어 내는 Bottom up 방식의 접근을 사용한다.
우선 훈련 데이터에 있는 단어들을 모든 글자(chracters) 또는 유니코드(unicode) 단위로 단어 집합(vocabulary)를 만들고, 가장 많이 등장하는 유니그램을 하나의 유니그램으로 통합한다.

*Sentencepiece  
결론적으로 실무에서 단어 분리를 위해서 어떤 구현체를 사용해야 하냐고 묻는다면, 구글의 센텐스피스(Sentencepiece)를 사용한다.센텐스피스는 사전 토큰화 작업없이 단어 분리 토큰화를 수행하므로 언어에 종속되지 않는다.

* BPE 코드 돌린 결과 데이터셋 크면 어느정도 성능 나옴.
* location base attention이 긴 문장에 대해서도 성능이 좋다고 함.

* 데이터셋 EDA 추가 진행  
  1. 띄어쓰기 대신 이상한 문자 있었음 -> 제거 후 다시 저장 datalist_modified.csv
  2. 한글 문장 단어 개수 정렬
    + 가장 긴 문장 (89개 단어)는 여러 문장으로 이루어져 있음
    + 그 외 긴 문장들은 법 조항 관련 문장
    + 가장 짧은 문장들 (1개 단어) 중 띄어쓰기가 안된 문장들 있음
  3. 영어 문장 단어 개수 정렬
    + 긴 문장들의 경우 띄어쓰기 / 공백이 지나치게 많음
    + 짧은 문장들의 경우 번역이 안되어 있음 (. 혹은 x)

위 사항 논의 필요.