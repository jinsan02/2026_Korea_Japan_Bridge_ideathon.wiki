# AI Door · 설계와 검증

## 데이터 구조

요청 메모리의 사진 → 구조화된 분석 응답 → 근거와 행동 카드. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["요청 메모리의 사진"] --> N1["구조화된 분석 응답"] --> N2["근거와 행동 카드"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["문서 사진"] --> N1["분석 응답"] --> N2["근거 검사"] --> N3["행동 안내"]
```

사진은 요청을 처리하는 동안 메모리에 둡니다. 구조화된 응답에서 원문 근거를 확인하고 근거가 부족하면 사람 확인으로 넘깁니다. 학습 진도와 원본 사진은 별개입니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 분석 응답 계약 | [src/lib/analysis/schema.ts](https://github.com/jinsan02/2026_Korea_Japan_Bridge_ideathon/blob/97e418998b202302c5d78ff4479da4409198ce3b/src/lib/analysis/schema.ts) |
| 처리 흐름 검사 | [tests/flow.test.ts](https://github.com/jinsan02/2026_Korea_Japan_Bridge_ideathon/blob/97e418998b202302c5d78ff4479da4409198ce3b/tests/flow.test.ts) |
| 개인정보 검사 | [tests/privacy.test.ts](https://github.com/jinsan02/2026_Korea_Japan_Bridge_ideathon/blob/97e418998b202302c5d78ff4479da4409198ce3b/tests/privacy.test.ts) |

## 검증 결과와 범위

한일 브릿지 아이디어톤 최우수상. 2026-09-02 기준 자동 테스트 80/80 통과. 문서 추출 정확도와 사용자 이해도는 별도 평가가 필요합니다.

[웹 시연](https://2026-korea-japan-bridge-ideathon.vercel.app/) · [기존 상세 문서](https://github.com/jinsan02/2026_Korea_Japan_Bridge_ideathon/blob/97e418998b202302c5d78ff4479da4409198ce3b/README.md)

## 결과를 다시 확인하는 방법

날짜나 연락처가 원문에 없는 입력으로 안전 규칙을 확인하고, 저장 스키마에 문서 이미지·원문이 들어갈 수 있는지는 개인정보 테스트에서 별도로 확인합니다.
