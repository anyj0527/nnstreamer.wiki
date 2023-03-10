창의적통합설계 NNStreamer 프로젝트 진행 가이드

- NNStreamer란?
  - 소개 PPT 참고
  - GStreamer의 plugin set
    - GStreamer: 20년을 훌쩍 넘게 개발되고 있는 프레임워크 / 멀티미디어 파이프라인 처리를 위한 훌륭한 오픈소스
    - "gstreamer pipeline examples" 검색해서 실행해보기
  - github.com/nnstreamer/nnstreamer
    - [Ubuntu] 직접 빌드 및 설치/사용 하기
      - https://github.com/nnstreamer/nnstreamer/blob/main/Documentation/getting-started-meson-build.md
      - https://github.com/nnstreamer/nnstreamer-example/tree/main/bash_script/example_yolov5


- 프로젝트 주제 제안

1. tensor_decoder 및 예제 개발
  - 유명한 TFLite 예제 모델을 찾아서 tensor_decoder 구현
    - nnstreamer 의 decoder 중에 현재 없는 유형의 모델의 경우 새로운 decoder를 만들어야함.
    - 현재 있는 유형의 경우라도 모델 아웃풋의 레이아웃이 다를 수 있음. 이를 지원하게끔 추가 구현.
    - https://google.github.io/mediapipe/#ml-solutions-in-mediapipe
    - https://www.tensorflow.org/lite/examples
    - 위 tflite 에제들 중 custom operator를 쓰는 등의 이유로 nnstreamer에서 동작하지 않는 모델이 있을 수 있음
      -> 간단한 pipeline으로 먼저 동작하는지 확인하기

2. tensor_filter 구현
  - 
