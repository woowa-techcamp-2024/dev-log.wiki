## 4주차 회고
### 느리더라도 확실하게
제가 캠프에서 이루고자 했던 목표는 '모르는 것은 빠짐 없이 학습하고 요구사항을 모두 완성하자'였던것 같습니다. 요구사항이 상대적으로 간단했던 1~2주차에는 공부와 구조를 고민하면서 미션을 수행할 수 있었습니다. 하지만 요구사항이 복잡했던 3주차에는 기능 구현에만 급급해졌고 코드의 퀄리티가 무너졌을 뿐만아니라 학습한 내용도 별로 없었습니다. 미션을 다 한 순간에는 미션 완료라는 목표를 이뤘다는 점에서는 성취감을 느꼈지만, 돌이켜봤을 때 허무감을 느꼈던 것 같습니다.

앞으로 남은 미션은 1개 뿐이지만 


## 학습 내용
### `ContentType: multipart/form-data`
`multipart/form-data` ContentType은 파일과 텍스트를 혼합해서 요청할 수 있는 형식의 요청입니다. 
`multipart/form-data` 의 ContentType 헤더에는 다음과 같은 boundary 인자가 존재합니다.
`Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW`
`boundary`의 역할은 텍스트와 파일 필드를 


### `BufferedReader/InputStream 의 성능`
#### Buffer에서 한글자씩 읽으면 계속 I/O를 통해 읽고 남은 부분의 버퍼를 채우는가?
그렇지 않습니다. Buffered 구현체는

#### Buffered 구현체를 사용할 때 버퍼 이상의 크기를 사용하면 왜 좋지 않은가?
