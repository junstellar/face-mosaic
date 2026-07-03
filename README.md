# face-mosaic

**사진 속 얼굴, 서버 없이 브라우저에서 모자이크하기**
*Blur/mosaic faces in photos entirely in your browser — photos never leave your device.*

👉 **바로 써보기: https://junstellar.github.io/tools/face-mosaic/**

사진을 SNS나 블로그에 올릴 때 같이 찍힌 사람의 얼굴을 가려야 할 때가 있다. 보통은 앱을 깔거나 얼굴 사진을 모르는 웹사이트에 업로드해야 하는데, **얼굴 사진을 남의 서버에 올린다는 게** 영 찜찜하다. 그래서 **사진이 아예 브라우저 밖으로 나가지 않는** 도구를 만들었다.

> 제작 배경은 블로그 글 참고: [사진 속 얼굴, 서버 없이 브라우저에서 모자이크하기](https://junstellar.github.io/p/face-mosaic/)

## 동작 원리

서버 없이 얼굴을 찾는 핵심은 **온디바이스 AI**다. 구글 [MediaPipe Face Detector](https://developers.google.com/mediapipe) 모델(~200KB)을 브라우저에서 직접 돌린다.

1. 사진을 캔버스에 올리고
2. 브라우저 안에서 얼굴 위치를 찾고
3. 그 영역에 효과를 입힌다

이 모든 게 내 컴퓨터 안에서 일어난다. **사진은 단 한 번도 서버로 전송되지 않는다.**

## 기능

- 가리기 방식 4가지: **모자이크 · 블러 · 검은 박스 · 이모지(😀🐱⭐)**
- 강도·가리는 범위 슬라이더 조절
- 검출이 놓친 얼굴은 **마우스 드래그로 직접 추가**, 잘못 잡힌 영역은 클릭해서 삭제
- 결과 PNG 다운로드

## 사용/배포

빌드 과정 없음 — [`index.html`](index.html) 파일 하나가 전부다.

```
# 로컬에서 열기: index.html을 브라우저로 열면 끝
# (MediaPipe 모델은 CDN에서 최초 1회 로드)

# 내 사이트에 올리기: 정적 호스팅 아무 곳에나 파일 하나 복사
```

## 만든 방법

이 도구는 **Claude Code로 개발했다.** "사진 얼굴을 모자이크하는 웹페이지를 만들어줘"라고 대화하듯 시키면 이 정도는 만들어진다. 보안 관점에서는 직접 만들어 쓰는 게 가장 확실하다.

## License

MIT
