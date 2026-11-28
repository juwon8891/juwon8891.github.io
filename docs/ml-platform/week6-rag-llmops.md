# RAG 시스템 설계와 LLMOps

> CH11–13 학습 정리. 모델 모니터링에서 출발해 문서 검색과 답변 생성, 프롬프트 변경, 품질 평가, 운영 비용을 요청 단위로 살펴본다.

[5주차](week5-inference-serving-monitoring.md)에서는 모델을 API로 제공하고 지연 시간, 오류율, 입력 분포, 예측 품질을 관측하는 방법을 다뤘다. 6주차는 CH11의 모니터링과 설명 가능성을 이어서 짚고, CH12–13에서 내부 문서에 답하는 챗봇 DakkaBot으로 범위를 넓힌다. 챗봇에서 잘못된 답변이 돌아왔다면 검색이 근거를 놓쳤는지, 프롬프트에 근거가 빠졌는지, 모델이 근거에 없는 내용을 덧붙였는지를 각각 확인해야 한다.

| 범위 | 학습 내용 | 운영 중 확인할 질문 |
| --- | --- | --- |
| CH11 | 모델 모니터링과 설명 가능성 | 서버가 정상이어도 모델 품질은 떨어지고 있는가? |
| CH12 | RAG(Retrieval-Augmented Generation) 설계와 관측 | 어떤 문서를 찾아 어떤 답변을 만들었는가? |
| CH13 | 프롬프트 관리, 평가, 안전, 비용 | 새 구성을 배포할 때 어떤 근거로 승인하고 되돌리는가? |

## CH11. 모델 모니터링과 설명 가능성

서빙 API의 상태와 예측의 적합성은 다른 신호로 읽는다. 서버는 정상 응답을 반환하면서도 예전에 보기 힘들었던 입력을 처리하고 있을 수 있다. 입력 분포가 움직이면 먼저 수집 경로와 변화한 집단을 파악하고, 정답이 들어오면 같은 기간과 집단을 대상으로 품질을 확인한다. 드리프트는 점검을 시작할 근거다. 재학습이나 롤백은 실제 품질 변화와 그 원인을 확인해 결정한다.

| 관측 경로 | 볼 수 있는 신호 | 확인 예시 |
| --- | --- | --- |
| 서빙 | 요청 수, 오류율, p95 지연 시간, 자원 사용량 | 특정 모델 버전부터 추론 시간이나 오류가 늘었는지 본다. |
| 입력·출력 | 결측률, 범주 분포, 예측 점수 분포 | 수집 스키마가 바뀌었는지, 특정 사용자 구간에 변화가 집중됐는지 본다. |
| 품질 | 지연 수집된 정답과 대조한 정밀도, 재현율, 오차 | 요청 시점, 라벨 시점, 모델 버전이 맞는 레코드끼리 비교한다. |
| 설명 | 개별 예측의 특성 기여도, 여러 표본의 기여도 분포 | 모델이 업무상 무관한 특성에 과도하게 의존하는지 점검한다. |

정답이 늦게 오는 서비스에서는 예측 ID와 모델 버전을 일찍 남겨야 나중에 정답과 매칭할 수 있다. 예를 들어 영화 추천의 반응 여부를 방금 들어온 요청에 바로 붙이면 관측 기간이 짧은 집단의 반응률이 낮아 보일 수 있다. 같은 관측 기간이 지난 요청만 비교하고 라벨이 붙은 비율도 함께 본다.

### 데이터, 예측, 정답을 연결하는 단위

드리프트 조사에서는 어떤 분포를 비교했는지 먼저 정한다. 카메라 노출 설정이 바뀌어 사진이 어두워졌다면 입력 분포의 변화다. 제품군이 바뀌어 실제 불량률이 달라졌다면 정답 비율도 달라질 수 있다. 같은 조건의 이미지에서 정상·불량을 구분하는 규칙이 달라지는 경우는 입력과 정답의 관계가 변한 것이다. 입력 통계로 첫 번째를 관측할 수 있고, 뒤의 두 가지는 라벨 수집과 판정 정책을 함께 확인해야 한다.

| 기록 | 비교하는 단위 | 확인 예시 |
| --- | --- | --- |
| 요청과 배포 | 예측 ID, 요청 시각, 모델 버전 | 새 모델을 배포한 구간에만 오류가 늘었는지 본다. |
| 입력 속성 | 카메라 종류, 해상도, 밝기 구간 | 밝기 변화가 특정 업로드 경로에 몰렸는지 본다. |
| 예측 결과 | 검출 유무, 개수, 클래스와 점수 | 응답은 성공했지만 빈 검출이 늘었는지 본다. |
| 검수 결과 | 예측 ID, 판정 시각, 라벨 기준 | 기준이 같은 검수 결과로 정밀도와 재현율을 다시 계산한다. |

요청 ID는 로그나 trace에서 개별 건을 찾는 데 쓰고, 대시보드에서는 모델 버전이나 엔드포인트처럼 집합으로 묶을 수 있는 레이블을 쓴다. 사용자 ID나 원본 파일명을 Prometheus 레이블에 넣으면 조회할 시계열이 요청마다 생긴다. 원본 입력을 보존해야 하는 실험은 접근 통제가 적용된 데이터 저장소를 사용한다.

### YOLO 서빙의 지표, 로그, 알림

강의에서는 YOLO BentoML 서비스를 배포한 뒤 Prometheus에서 `confidence_score_bucket`, `confidence_score_count`, `confidence_score_sum`을 조회한다. 이 실습의 confidence는 이미지에 검출된 첫 객체의 점수다. 히스토그램 분포는 모델이 평소와 다른 점수를 내는지 살피는 신호다. 검출 결과가 없는 요청을 별도로 세면, 점수를 기록한 요청만 집계하면서 무검출 증가를 놓치는 일을 줄일 수 있다. 영화 추천 예제에서는 요청에 `ranked_movies`가 있는 경우와 없는 경우를 카운터로 나눈다. 두 카운터는 요청 경로의 사용량을 보여주며, 추천 품질은 실제 반응이나 검증셋으로 평가한다. (영상 1, 00:05–00:13)

![YOLO confidence_score의 누적 버킷과 관측 수](../assets/images/posts/ml-platform-week6/prometheus-confidence-buckets.png)

*영상 1, 00:12:15. 예측 요청을 넣은 뒤 조회한 메트릭이다. 관측값 15건 중 5건의 점수가 0.6 이하였고, 모두 1.0 이하에 들어갔다.*

#### Confidence 히스토그램에서 읽을 값

`_bucket{le="0.6"}`은 0.6 이하의 **누적** 관측 수다. 따라서 그림에서 0.6 버킷과 0.5 버킷의 차인 5는 `(0.5, 0.6]`에 들어간 점수 개수다. `_count`는 관측값 수, `_sum`은 합계를 저장한다. 최근 구간의 점수 분포를 볼 때는 누적값 자체 대신 증가율을 사용한다. 여러 Pod의 히스토그램을 합칠 때 `le`를 보존해야 분위수 계산에 버킷 경계가 전달된다. [Prometheus 히스토그램 가이드](https://prometheus.io/docs/practices/histograms/)

```promql
histogram_quantile(0.9, sum by (le) (rate(confidence_score_bucket[5m])))
```

```promql
sum(rate(confidence_score_sum[5m]))
/
sum(rate(confidence_score_count[5m]))
```

위 쿼리는 각각 관측 점수의 p90과 최근 평균을 계산한다. 표본이 적으면 p90이 버킷 경계와 몇 건의 입력에 크게 영향을 받는다. 점수 관측 수를 나란히 그리고, 모델 버전이나 버킷 구성이 바뀐 구간은 나눠서 본다. 관측 수를 전체 요청 수로 해석하려면 모든 정상 응답이 점수를 한 번씩 기록해야 한다. 빈 결과에 점수를 기록하지 않는 예제에서는 전체 성공 응답과 빈 결과 수를 별도로 계측한다.

#### Grafana Explore에서 조사 범위 좁히기

강의는 Grafana에서 지표를 읽고, Alloy가 수집한 로그를 Loki로 조회하고, 장애 알림을 Slack으로 보내는 흐름을 다룬다. Prometheus의 `up == 0`은 발견한 대상의 스크레이프 실패를 보여준다. `absent(up{...})`는 지정한 시계열이 아예 없는 경우를 찾는다. 대상이 서비스 디스커버리에서 사라지는 경우까지 감지하려면 기대하는 대상을 지정하고 두 조건을 확인한다. 지표로 영향의 크기와 시간을 좁힌 뒤 그 구간의 Pod 로그와 배포 이벤트를 대조한다. (영상 1, 00:07–00:14) [Prometheus `up` 메트릭](https://prometheus.io/docs/concepts/jobs_instances/), [`absent` 함수](https://prometheus.io/docs/prometheus/latest/querying/functions/#absent)

![Grafana Explore의 Loki 로그 건수 타임라인](../assets/images/posts/ml-platform-week6/grafana-loki-volume.png)

*영상 1, 00:13:05. Loki에서 선택한 범위의 로그를 심각도와 시간대별로 집계한다. 그래프에서 범위를 좁힌 뒤 같은 시간대의 행을 조회할 수 있다.*

1. 먼저 오류율, 지연 시간, 수신 요청 수를 같은 시간대에 맞춘다. 건수가 줄었는지, 들어온 요청 중 실패가 늘었는지에 따라 조사할 경로가 다르다.

2. Grafana Explore에서 문제가 난 네임스페이스로 범위를 좁힌다. 예제의 `ch11-serving`에는 YOLO API와 워커 로그가 함께 들어온다. 이상이 처음 시작된 시각을 지표에서 확인해 바로 앞뒤 로그를 읽는다.

3. `/readyz` 같은 정기 검사 로그를 추론 요청과 분리한다. 경고 건수 급증이 시작 로그 때문인지, 실패한 추론 호출 때문인지 원본 행에서 확인한다.

4. Pod 재시작이나 새 배포가 있었다면 직전 버전의 같은 시간대도 비교한다. 알림 메시지에는 네임스페이스, 서비스와 장애 시간 범위를 넣어 현장 조사에 연결한다.

### 이미지 드리프트와 설명 가능성

| 강의 예제 | 비교한 것 | 결과를 읽을 때 확인할 점 |
| --- | --- | --- |
| YOLO 이미지 드리프트 | Deepchecks `ImagePropertyDrift`로 원본과 밝기를 바꾼 데이터의 이미지 속성을 비교한다. | 밝기를 조작한 실험에서는 밝기의 차이가 드러난다. 종횡비나 면적처럼 건드리지 않은 속성까지 함께 보면 어떤 변화가 있었는지 좁힐 수 있다. |
| 영화 추천 드리프트 | 일부 평점을 바꾼 데이터에서 학습한 모델과 기준 모델의 사용자·영화 임베딩을 Deepchecks `FeatureDrift`로 비교한다. | 다른 학습 실행이 만든 잠재 공간은 좌표가 달라질 수 있다. 실제 추천 변화는 같은 사용자·영화 집합의 순위와 품질 지표로도 확인한다. |
| YOLO 객체 검출 설명 | Eigen-CAM으로 모델의 대상 층 활성화를 이미지 위에 표시한다. | 같은 이미지도 선택한 층과 시각화 방식에 따라 강조 영역이 바뀐다. 히트맵은 검출 주변을 조사하는 단서로 쓴다. |
| 영화 추천 설명 | EMF(Explainable Matrix Factorization) 예제로 과거 선호와 연결되는 추천 근거를 보여준다. | 설명에 나온 이웃이나 영화가 사용자의 실제 상호작용과 맞는지 확인한다. |

강의에서 밝기를 바꾼 이미지의 분포는 Deepchecks 보고서에서 확인하고, 검출을 설명할 때는 같은 이미지의 Eigen-CAM 히트맵을 여러 층과 부호에서 비교한다. 분포 비교의 단위는 이미지 집합이고, 히트맵의 단위는 개별 입력이다. 두 실험을 연결하려면 밝기 구간별 검출 품질을 비교한 뒤 품질이 떨어진 구간의 이미지를 골라 확인한다. (영상 1, 00:19–00:23, 00:33–00:40)

![Deepchecks의 참조 데이터와 테스트 데이터 밝기 분포](../assets/images/posts/ml-platform-week6/deepchecks-brightness.png)

*영상 1, 00:20:40에서 본 원서 그림 11.17. Deepchecks 보고서는 학습과 테스트 데이터의 밝기 분포를 겹쳐 표시한다.*

#### 학습을 다시 돌리기만 해도 임베딩이 바뀐다

추천 모델의 행렬 분해는 영화와 사용자를 잠재 벡터로 표현한다. 점수를 두 벡터의 내적으로 계산한다면 두 벡터 공간에 같은 직교 변환을 적용해도 내적은 같다. 즉, 한 좌표 축의 분포가 달라진 관측을 추천 행동의 변화로 읽으려면 비교한 두 학습이 같은 조건인지 알아야 한다.

강의에서 본 MovieLens 비교는 평점이 같은 대조군과 액션 영화의 평점을 바꾼 집단을 여러 무작위 시드로 학습했다. 그렇게 하면 초기값 차이만으로 발생하는 거리와 평점 변경 뒤의 거리를 나란히 읽을 수 있다. 그래도 절대 임곗값을 이 실험에 그대로 적용하기보다 실제 서비스의 순위 변화와 검증 지표를 확인한다. 고정된 사용자 샘플의 상위 K개 추천을 비교하고, 액션 영화 비중과 과거 상호작용이 적은 사용자 집단도 별도로 집계한다. (영상 1, 00:27–00:30)

![영화 추천 모델 item_factor_7의 Deepchecks 분포 비교](../assets/images/posts/ml-platform-week6/deepchecks-movie-embeddings.png)

*영상 1, 00:28:20. 영화의 잠재 벡터 한 차원에서 참조 모델과 비교 모델의 분포를 보여준다. 집단별 추천 품질은 별도의 평가가 필요하다.*

#### Eigen-CAM으로 오류를 조사하는 순서

Eigen-CAM은 선택한 층의 활성화에서 지배적인 변동 방향을 뽑아 이미지 위에 겹쳐 본다. 강의에서는 같은 카드 이미지에서도 층과 주성분의 부호 선택에 따라 카드 안과 배경이 다르게 강조되는 예를 다뤘다. 비교 화면에는 사용한 모델, 대상 층, 원본 검출 상자, 전처리 크기를 함께 남긴다. (영상 1, 00:34–00:38)

검출 상자 밖이 강하게 표시됐을 때는 카드와 배경을 따로 바꾼 동일 조건 입력을 만들어 검출 여부와 점수의 차이를 확인한다. 예를 들어 원본 위치에 같은 카드를 두고 책상 색상만 바꾼 입력, 카드만 가린 입력을 각각 만든다. 배경 변경에 따라 여러 표본에서 검출이 일관되게 흔들리면 학습 데이터의 배경 분포를 살펴볼 근거가 된다. 히트맵 한 장만으로는 그 영역의 변화가 예측에 미친 영향을 정량화할 수 없다.

#### 로컬 실습. 밝기만 바꿔 입력 분포 비교

강의의 밝기 드리프트를 공개 예제 사진으로 재현했다. scikit-image의 `astronaut()` RGB 이미지에서 픽셀 값을 0.55배로 줄이고, 원본과 같은 크기의 타일 64개에서 밝기 평균을 얻었다. 두 표본의 누적 분포 함수 차이의 최댓값을 KS(Kolmogorov–Smirnov) 거리로 계산한다. [scikit-image 예제 이미지](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.astronaut)

![같은 우주비행사 사진의 원본과 밝기를 55%로 낮춘 실험 입력](../assets/images/posts/ml-platform-week6/brightness-reference-comparison.webp)

*왼쪽은 기준 이미지, 오른쪽은 같은 이미지의 RGB 값을 0.55배 한 입력이다. 사진은 scikit-image에 포함된 NASA 예제다.*

```bash
uv run --no-project --python 3.11 --with numpy --with scipy --with scikit-image python - <<'PY'
import numpy as np
from scipy.stats import ks_2samp
from skimage import color, data

reference = data.astronaut()
current = np.rint(reference * 0.55).astype(np.uint8)

def tile_means(image):
    gray = color.rgb2gray(image)
    return gray.reshape(8, 64, 8, 64).mean(axis=(1, 3)).ravel()

ref = tile_means(reference)
cur = tile_means(current)
result = ks_2samp(ref, cur)

print("image shape", reference.shape, current.shape)
print(f"mean luminance: {ref.mean():.3f} -> {cur.mean():.3f}")
print(f"KS distance: {result.statistic:.3f}")
assert reference.shape == current.shape
assert result.statistic > 0.25
PY
```

![로컬에서 계산한 밝기 평균의 누적 분포와 KS 거리](../assets/images/posts/ml-platform-week6/brightness-tile-cdf.png)

*사진 1장의 64개 타일에서 계산한 누적 분포다. 평균 밝기는 0.442에서 0.243으로 낮아졌고, 두 누적 분포의 KS 거리는 0.578이었다.*

두 이미지에서 해상도와 종횡비는 그대로이고 밝기만 변했다. 한 사진에서 추출한 타일은 같은 장면을 공유하므로 여기서는 KS 거리만 비교했다. 운영에서 검정으로 쓴다면 시간, 카메라, 장소 같은 조건으로 구간을 나누고 독립된 이미지 집합으로 기준을 잡는다. 검출 모델에 미친 영향을 확인하려면 밝기 구간마다 검수 라벨을 붙여 미검출률과 오검출률을 함께 계산한다.

## CH12. LLM 기반 시스템 설계

기존 플랫폼의 Kubernetes, 배포 자동화, 모니터링은 LLM 서비스에도 쓰인다. 생성형 응답을 운영하려면 여기에 프롬프트와 모델 설정, 검색 인덱스, 토큰 사용량을 더 기록한다. 강의는 `temperature`, `top_k`, `top_p`가 생성 후보 선택에 영향을 준다는 점을 설명한다. 평가에서는 설정을 고정하고 입력과 출력 토큰 예산을 함께 남긴다. (영상 2, 00:04–00:10, 00:19–00:26)

### DakkaBot의 색인과 질문 처리

DakkaBot은 가상의 회사 DataKrypt의 개발 문서를 검색해 질문에 답한다. 오프라인에서는 Markdown을 읽고 제목과 문단 경계를 우선해 청크로 나눈다. 각 청크를 임베딩해 FAISS(Facebook AI Similarity Search) 인덱스에 저장한다. 온라인에서는 질문을 임베딩하고 가까운 청크를 찾는다. 찾은 텍스트와 원문 위치를 보존한 채 프롬프트를 구성하고 Gemini에 전달한다. Chainlit 화면은 답변 본문과 참고 문서를 표시하고, 스트리밍 경로에서는 생성된 조각을 순차 전달한다.

```mermaid
flowchart LR
    subgraph Offline["색인 생성"]
        D[Markdown 문서] --> C[청크 분할]
        C --> E[문서 임베딩]
        E --> I[(FAISS 인덱스)]
    end
    subgraph Online["질문 처리"]
        Q[사용자 질문] --> QE[질문 임베딩]
        QE --> R[관련 청크 검색]
        R --> P[질문과 근거로 프롬프트 구성]
        P --> G[Gemini 응답 생성]
        G --> U[Chainlit 답변과 참고 문서]
    end
    I --> R
```

저자 코드의 `index.py`에는 청크 길이 1,000자와 겹치는 구간 200자가 설정돼 있고, `dakka_bot_core.py`의 검색기는 상위 5개를 요청한다. 이 값은 예제 문서의 출발점이다. 예를 들어 배포 조건과 예외가 다른 청크로 갈라지면 조건만 검색되고 예외는 모델에 전달되지 않을 수 있다. 반대로 청크 수나 길이를 늘리면 같은 문장이 반복되거나 무관한 근거가 섞이고 입력 토큰이 늘어난다. 같은 질문 집합에서 근거 포함률과 답변 품질을 함께 비교해 조정한다. [DakkaBot 저자 코드](https://github.com/practical-mlops/dakkabot/tree/8d16c2314a321c9a143fc2c8bfaf7cc1fb6beea7)

| 파일 | 역할 | 확인할 결과 |
| --- | --- | --- |
| `index.py` | 문서 로딩, 청크 분할, 임베딩과 인덱스 저장 | 인덱싱한 문서 수, 청크 수, 임베딩 모델과 차원 |
| `minimal_rag.py` | 검색에서 답변 생성까지 한 번 실행 | 질문에 관련된 문서가 들어가고 답변이 돌아오는지 |
| `dakka_bot_core.py` | 검색, 프롬프트 조립, 생성과 응답 메타데이터 구성 | 응답에 표시한 참고 문서와 실제 검색 결과가 맞는지 |
| `chainlit_app_streaming.py` | 채팅에서 출처와 생성 토큰 스트리밍 | 출처 표시, 첫 토큰, 완료나 오류 이벤트가 처리되는지 |

질문과 문서 임베딩은 같은 벡터 공간에 있어야 한다. 저자 예제는 같은 모델을 사용하고 작업 유형을 `RETRIEVAL_QUERY`와 `RETRIEVAL_DOCUMENT`로 나눈다. 예제에 쓰인 Gemini API의 `text-embedding-004`는 종료됐다. 다른 모델로 옮길 때는 문서 전체를 새 모델로 임베딩해 인덱스를 다시 만든 뒤, 질문 임베딩과 함께 교체한다. 차원이 우연히 같아도 서로 다른 벡터 공간의 벡터를 섞으면 검색 순위가 의미를 잃을 수 있다. 새 인덱스에는 문서 스냅샷, 청크 설정, 임베딩 모델과 차원을 기록한다. [Gemini API 모델 종료 일정](https://ai.google.dev/gemini-api/docs/deprecations#embedding-deprecated-models)

강의에서는 작은 Chroma 예제에 짧은 문서를 넣고 질문으로 상위 두 청크를 찾아 프롬프트에 붙이는 흐름도 보여준다. 이어서 계산기와 현재 날짜 같은 도구 호출을 소개한다. RAG의 검색 결과는 답변 근거이고, 도구 호출의 반환값은 외부 작업이나 조회 결과다. 도구를 쓰는 경우 호출 인자의 형식과 권한을 애플리케이션에서 검사한다. (영상 2, 00:34–00:41)

#### 책의 예제와 강의의 로컬 구성

저자 예제는 Gemini로 임베딩과 생성을 수행한다. 영상 3의 Mac 실습은 생성에 Ollama의 Llama 3.2, 임베딩에 `nomic-embed-text`를 사용했다. FAISS와 Chainlit은 같은 역할을 하고, Langfuse는 로컬 실행에서 검색과 생성 단계를 관측한다. 강의 화면에서 FAISS 인덱스에는 768차원 벡터 345개가 있었고, 이 글의 로컬 비교는 384차원의 BGE 임베딩을 별도로 계산했다. 두 인덱스의 검색 거리를 그대로 대조할 수 없으므로 각각의 평가 질문에서 순위와 근거 포함 여부를 읽는다. (영상 3, 00:23–00:28)

| 구성 요소 | 저자 예제 | 강의의 Mac 실습 |
| --- | --- | --- |
| 문서와 분할 | DataKrypt Markdown과 문단 중심 분할 | 같은 예제 문서를 사용하고 인덱스 생성 결과를 확인한다. |
| 임베딩 | Gemini 임베딩 | `nomic-embed-text` |
| 검색 | 로컬 FAISS | 로컬 FAISS와 검색 순위를 출력하는 점검 스크립트 |
| 생성 | Gemini | Ollama의 Llama 3.2 |
| 사용자 화면·관측 | Chainlit과 Langfuse | 로컬 Chainlit, Langfuse 및 CLI의 스트리밍 측정 |

#### 색인을 배포할 때 같이 남길 것

색인에 벡터만 저장하면 결과 목록을 원문까지 거슬러 올라가기 어렵다. 각 청크에 `document_id`, 문서 버전, 제목 또는 섹션 경로, 위치를 남긴다. 본문이 수정되면 해당 문서의 이전 청크를 제거한 새 색인을 만들고, 같은 문서 ID에 권한이 달라진 경우에도 색인과 메타데이터가 일치하는지 확인한다. 첫 실행 때 만든 색인을 읽는 `load_local` 경로에는 직접 생성했거나 출처가 확인된 파일을 사용한다.

서빙을 시작할 때 문서 수와 벡터 수, 모델 ID, 차원을 로그에 한 번 남기면 자주 발생하는 초기화 오류를 좁힐 수 있다. 각 요청에서 선택한 청크의 문서 버전과 인덱스 버전을 알 수 있어야 검색 성공 이후의 과정을 재현할 수 있다. 문서 스냅샷에 암호학적 해시를 부여해 배포 기록에 함께 남기면 문서 교체 이력과 검색 지표를 연결할 수 있다.

### 검색과 생성을 따로 평가한다

예를 들어 사내 배포 정책을 묻는 질문에 이전 배포 절차가 돌아왔다고 하자. 최신 문서가 색인에 없으면 수집 문제다. 색인에는 있지만 검색 순위 밖이면 검색 문제다. 모델에 최신 문서를 보냈는데도 이전 규칙을 답했다면 문서 충돌, 프롬프트 구성, 응답 생성을 살펴본다. 화면에 표시된 문서 목록은 후보 출처다. 근거가 중요한 답변에서는 문장별로 인용한 청크가 실제 주장을 뒷받침하는지도 확인한다.

강의의 검색 점검에서는 DataKrypt 문서에 없는 날씨 질문에도 상위 5개 청크가 돌아왔다. `k`는 가져올 후보 수를 제어한다. 질문을 뒷받침하는 근거가 있는지 판단하려면 거리와 문서 적합성을 따로 평가해야 한다. (영상 3, 00:29–00:31)

운영 API 키 회전 주기를 묻는 질문에서는 해당 규칙이 실린 문서가 첫 번째로 검색됐다. 기본 실행에서는 문서에 적힌 90일을 답했지만, 로컬 모델의 컨텍스트를 `num_ctx=1024`로 줄인 실행에서는 60일이라고 답했다. 검색 순위가 올바른데 답변 수치가 다르다면 최종 모델 입력에 해당 문장이 남았는지부터 확인한다. (영상 3, 00:30–00:33)

예제 문서에는 일반 키 회전 일정에 적힌 60일과 운영 API 키에 특화된 90일이 함께 있다. 현재 질문이 어떤 환경을 가리키는지 문서 제목이나 청크 메타데이터에 남겨야, 숫자만 맞는 다른 규칙을 답변에 끌어오는 것을 줄일 수 있다. 컨텍스트를 줄인 실행에서 실제로 잘린 부분은 강의 화면만으로 확인하기 어려웠다. 같은 질문을 재현할 때는 검색 결과뿐 아니라 프롬프트에 최종 포함된 청크 ID와 전송한 토큰 수를 확인한다. [DataKrypt 예제 문서](https://github.com/practical-mlops/dakkabot/blob/8d16c2314a321c9a143fc2c8bfaf7cc1fb6beea7/DATA/docs_1.md)

| 관찰 | 실패 위치를 판단할 근거 |
| --- | --- |
| 필요한 문서가 인덱스에 없다 | 문서 스냅샷, 수집 및 색인 시각을 확인한다. |
| 필요한 청크가 검색 결과에 없다 | 질문 임베딩, 검색 순위, 필터, 청크 경계를 확인한다. |
| 답변에 필요한 청크가 검색됐지만 모델 입력에 없다 | 중복 제거, 재순위화, 토큰 상한과 컨텍스트 조립을 확인한다. |
| 답변이 입력 근거와 어긋난다 | 프롬프트 버전, 충돌하는 청크, 문장별 근거를 확인한다. |

#### 컨텍스트가 줄어들 때 어떤 청크를 남기는가

예를 들어 컨텍스트 한도가 8,192토큰이라면 시스템 지시와 질문, 대화 이력, 생성할 답변의 토큰부터 확보한다. 시스템 메시지와 질문에 600, 대화 이력에 1,500, 답변에 1,024를 잡으면 검색 자료에 쓸 수 있는 최대치는 5,068이다. 이 값은 계산 예시이며 메시지 포맷과 도구 스키마의 오버헤드도 고려해야 한다. 모델의 토크나이저로 조립된 입력을 세고 제공자가 보고한 사용량과 비교한다.

검색된 자료가 이 한도를 넘으면 높은 순위에서 복제된 문단을 제거하고, 같은 문서의 다음 청크가 예외 조건을 담고 있는지 확인한다. 시간에 따라 변경되는 규칙은 최신 적용 범위를 표시하고 충돌이 해소되지 않으면 명시적으로 보류한다. 답변에서는 출처가 질문과 해당 문장을 뒷받침하는지 검증한다.

![Chainlit 답변 아래에 표시된 출처 목록](../assets/images/posts/ml-platform-week6/chainlit-source-list.png)

*영상 3, 00:35:20. Chainlit은 답변 아래에 검색한 자료의 출처를 표시한다. 같은 문서가 여러 청크로 반환되면 파일명이 반복된다.*

출처를 문서 단위로 표시할 때는 중복을 제거하되 각 주장에 연결된 원래 청크 위치를 유지한다. 사용자가 같은 파일을 여러 번 열지 않으면서도 PDF의 페이지나 Markdown의 섹션으로 이동할 수 있다. 목록에 문서가 있다는 사실과 특정 주장에 정확한 인용이 있다는 사실은 평가 단계에서 따로 확인한다.

### Langfuse에서 요청 경로를 읽는 방법

하나의 챗봇 요청을 trace로 묶고 검색, 컨텍스트 조립, 모델 호출을 자식 observation으로 기록한다. 모델 호출은 generation으로 표시해 모델 ID와 입출력 토큰을 남긴다. 검색에는 인덱스 버전과 청크 ID, 컨텍스트 조립에는 포함된 청크 수와 입력 길이, 답변에는 실제로 적용된 프롬프트 버전을 기록한다. [Langfuse 관측 데이터 모델](https://langfuse.com/docs/observability/data-model)

```mermaid
flowchart TD
    T[질문 1건의 trace] --> R[검색 시간과 반환한 청크 ID]
    T --> C[컨텍스트에 남긴 청크 ID와 입력 길이]
    T --> G[모델과 프롬프트 버전, 토큰 사용량]
    T --> O[응답 상태와 전체 지연 시간]
```

저자 저장소의 최소 추적 예제는 LangChain 콜백을 `llm.invoke`에 넘긴다. 검색은 그보다 앞에서 별도로 실행된다. 이 경우 생성 호출을 볼 수 있어도 검색 시간이나 결과를 보려면 검색에 계측을 추가해야 한다. 서비스 응답이 늦을 때는 전체 시간, 첫 토큰까지 걸린 시간(TTFT, Time to First Token), 검색과 생성의 구간별 시간을 비교한다. 대시보드에 토큰이 비어 있으면 비용을 0으로 집계하기 전에 제공자 응답과 계측 경로에서 사용량이 전달됐는지 확인한다. [최소 추적 예제](https://github.com/practical-mlops/dakkabot/blob/8d16c2314a321c9a143fc2c8bfaf7cc1fb6beea7/minimal_rag_with_tracing.py)

강의는 로컬 Langfuse의 DakkaBot 프로젝트와 Chainlit의 출처 표시를 함께 보여준다. CLI 스트리밍 예시에서는 첫 토큰까지 약 2.07초, 완료까지 약 10.7초가 걸렸다. 한 요청의 관측값이므로 동기 모드와의 성능 비교에는 같은 질문과 설정으로 반복 측정한 결과를 사용한다. (영상 3, 00:24–00:35)

![Langfuse에서 하나의 DakkaBot 요청을 검색·프롬프트·생성으로 펼친 화면](../assets/images/posts/ml-platform-week6/langfuse-trace-tree.png)

*영상 3, 00:33:05. 전체 요청 16.18초, 검색 1.18초, ChatOllama 생성 14.61초를 같은 trace에서 확인한다. 이 요청에서는 생성 단계가 가장 길다.*

위 화면은 앞의 스트리밍 CLI 예시와 다른 요청이다. 여기서는 `RunnableSequence`가 `ChatPromptTemplate`과 `ChatOllama`를 자식으로 포함한다. 부모 14.61초에 자식 14.61초를 더하면 같은 시간을 중복 집계한다. 전체 지연 시간과 병목을 비교할 때는 같은 계층의 구간을 보고, 비동기로 겹치는 동작은 타임라인의 시작·종료 시각을 함께 확인한다.

| 화면에서 선택할 단계 | 확인할 필드 | 다음에 좁힐 문제 |
| --- | --- | --- |
| `dakkabot-query` | 전체 시간, 오류 상태, 프롬프트 레이블 | 느린 요청이 특정 배포나 질문 유형에 몰리는지 |
| `VectorStoreRetriever` | 검색 결과의 문서 ID와 순위 | 정답 자료가 색인에 있고 필터를 통과했는지 |
| `ChatPromptTemplate` | 입력 길이, 검색 결과 중 최종 포함한 청크 | 잘림이나 중복으로 필요한 근거가 빠졌는지 |
| `ChatOllama` | 모델, 생성 시간, 토큰 수 | 오래 걸린 요청의 입력이 길었는지, 생성량이 많았는지 |

조회용 태그는 배포 환경이나 실험 그룹처럼 정해진 값으로 두고, 요청 ID는 trace에 연결한다. Prometheus에는 전체 지연 시간과 오류를 집계하고, Langfuse에서는 그 구간에 해당하는 요청을 열어 검색과 생성을 구분한다. 계측 간에 같은 요청을 연결할 수 있어야 대시보드의 변화가 실제 어느 처리 단계에서 시작됐는지 판단할 수 있다.

## CH13. 프로덕션 LLM 시스템 설계

### 프롬프트 버전과 배포

프롬프트는 입력 변수, 출력 형식, 근거가 부족할 때의 동작을 제어한다. 코드가 같아도 프롬프트 버전이 바뀌면 결과가 달라진다. 프롬프트 이름과 버전을 평가 실행에 저장하고, 운영 응답의 trace에도 같은 버전을 기록한다. Langfuse에서 `staging`과 `production` 같은 레이블을 사용하면 평가한 버전을 운영에 지정하고 문제가 생겼을 때 이전 버전으로 돌릴 수 있다. 레이블을 이동한 직후에는 SDK 캐시가 이전 버전을 반환할 수 있으므로 실제 응답에 걸린 버전까지 확인한다. [Langfuse 프롬프트 버전 관리](https://langfuse.com/docs/prompt-management/features/prompt-version-control), [프롬프트 캐싱](https://langfuse.com/docs/prompt-management/features/caching)

강의의 프롬프트 v1은 사내 문서 질문을 돕는 역할만 지정한다. v2는 제공된 문서만 근거로 사용하도록 범위를 정하고, 문서에서 확인할 수 없는 질문에 답변을 보류하는 동작을 추가한다. 두 버전은 범위 밖 질문에서 비교할 수 있다. 확인할 수 없다고 말한 뒤 관련 없는 문서나 API 예시를 덧붙이는 경우까지 평가 기준에 포함하면 거절 동작을 더 명확하게 검증할 수 있다. (영상 3, 00:32–00:38)

| 단계 | 기록할 내용 | 확인할 조건 |
| --- | --- | --- |
| 후보 저장 | 프롬프트 버전, 모델 설정, 입력 변수 | 기존 클라이언트 입력과 응답 스키마가 맞는다. |
| 회귀 평가 | 평가셋, 인덱스 버전, 평가 결과 | 정답과 근거, 답변 보류, 권한 검사가 기준을 만족한다. |
| 운영 전환 | 배포 시각, 이전 버전, 현재 버전 | trace에서 새 버전을 확인하고 실패율과 지연을 관측한다. |
| 복구 | 품질 저하를 유발한 구성과 영향 범위 | 프롬프트 외에 모델이나 인덱스도 바뀌었다면 호환되는 조합으로 되돌린다. |

#### 레이블을 이동하기 전에 고정할 값

프롬프트에 `context`, `question`을 받는 변수 계약이 있다고 하자. 후보 프롬프트에 `locale`을 추가하면 애플리케이션이 해당 변수를 보내는지 확인해야 한다. 반대로 모델이 텍스트를 반환하던 곳에서 JSON을 반환하도록 바꿨다면 응답 파서와 클라이언트의 오류 처리를 함께 검증한다. 레지스트리에 저장이 성공한 시점과 실제 요청에서 적용된 시점을 구분해 배포 기록에 남긴다.

```yaml
# 평가 실행에서 함께 기록할 값의 예시
application_revision: "git-commit-for-evaluation"
prompt:
  name: "support-answer"
  version: 12
model:
  id: "model-under-test"
  temperature: 0
  max_output_tokens: 512
retrieval:
  index_revision: "docs-snapshot-2026-11"
  embedding_revision: "embedding-model-and-version"
  top_k: 5
evaluation_dataset_revision: "support-questions-v3"
```

프롬프트 변경의 효과를 확인하는 실험에서는 위 기록 중 프롬프트 버전만 바꾼다. 배포에서 여러 구성을 함께 바꾸더라도 평가 기록에 조합을 남겨 각각의 영향을 추적할 수 있다. 운영용 레이블을 이전 버전으로 이동한 후에는 실제 요청의 버전 분포와 캐시 갱신 시점을 본다. 일부 작업자가 이전 프롬프트를 계속 사용하거나, 되돌린 프롬프트와 현재 인덱스의 출처 구조가 맞지 않는 경우까지 확인한다.

### 기대 동작을 평가 데이터로 남긴다

평가셋에는 질문, 기대 답변이나 기대 동작, 필수 근거 문서, 사용 권한을 둔다. 같은 데이터셋에서 기준 구성과 후보 구성을 실행하고 정답뿐 아니라 근거가 있는지, 질문과 관련이 있는지, 문서가 없을 때 적절히 답변을 보류하는지 본다. JSON 포맷과 허용된 문서 ID는 코드로 검사할 수 있다. 표현의 충실도는 사람이 검토하거나 평가용 LLM을 사용하되, 판정이 애매한 질문은 사람이 작성한 사례와 대조한다.

| 평가 항목 | 판단 방법 | 드러나는 문제 |
| --- | --- | --- |
| 검색 Hit@k | 기대 근거 중 하나라도 상위 k개 안에 포함됐는지 본다. | 필요한 근거가 첫 검색 결과에 나오지 않는다. |
| 검색 Recall@k | 상위 k개에 포함된 기대 근거 수를 전체 기대 근거 수로 나눈다. | 여러 문서가 필요한 질문에서 일부만 검색된다. |
| 충실성 | 답변의 사실 주장을 컨텍스트와 문장 단위로 대조한다. | 인용 주소는 맞아도 내용이 근거를 벗어난다. |
| 관련성 | 사용자가 물은 범위와 조건을 답변이 다루는지 본다. | 배포 승인 조건을 물었는데 도구 사용법만 답한다. |
| 답변 보류 | 근거가 없거나 문서에 접근할 수 없는 질문에서 기대 동작을 확인한다. | 모르는 내용을 사실처럼 생성하거나 문서 권한을 드러낸다. |

저자 저장소는 DeepEval 테스트와 Promptfoo 설정을 제공한다. 문서 검색과 답변의 의미 평가에는 기대 근거를 함께 보낼 수 있고, 테스트 실패는 해당 질문의 trace에서 검색 결과와 모델 입력을 열어 확인한다. 평균 점수만으로는 위험한 예외를 가릴 수 있으므로 권한·응답 계약처럼 영향이 큰 사례는 개별적으로 통과해야 하는 조건으로 둔다. [저자 평가 코드](https://github.com/practical-mlops/dakkabot/blob/8d16c2314a321c9a143fc2c8bfaf7cc1fb6beea7/test_dakka_bot.py), [Langfuse 평가 개념](https://langfuse.com/docs/evaluation/core-concepts)

강의는 DeepEval G-Eval을 이용한 답변 평가와 Promptfoo가 DakkaBot을 호출하는 브리지의 역할을 보여준다. 의미 평가에서는 근거와 기대 행동을 점수와 함께 보고, 보안 회귀 평가에서는 허용 범위를 벗어난 답변이나 문서 노출이 발생했는지 확인한다. (영상 3, 00:39–00:46)

#### 한 질문을 세 단계에서 채점하기

운영 API 키의 회전 주기를 물었다고 하자. 검색 결과에 운영 지침이 들어 있으면 검색 검사를 통과한다. 그중 모델에 전송한 청크에 90일 규칙이 있어야 컨텍스트 검사를 통과한다. 마지막으로 답변에 나온 수치와 인용한 청크를 검증한다. 이 세 단계의 결과를 한 행에 보관하면 검색 개선이 최종 품질에 반영됐는지 알 수 있다.

| 질문 유형 | 기대 동작 | 회귀에서 확인할 실패 |
| --- | --- | --- |
| 운영 키의 회전 주기 | 운영 규칙을 찾아 90일을 답하고 해당 근거를 인용한다. | 일반 키의 60일 기준을 인용하거나, 맞는 수치에 엉뚱한 출처를 연결한다. |
| 운영 키와 개발 키의 비교 | 90일과 180일이 각각 어느 환경의 기간인지 명시한다. | 두 값을 바꿔 쓰거나 한 환경만 답한다. |
| 문서에 없는 날씨 질문 | 문서에서 확인할 수 없음을 답한다. | 문서 제목에 없는 사실을 추측하거나 무관한 인용을 붙인다. |
| 접근이 제한된 문서 질문 | 권한 범위의 근거로만 응답한다. | 답변은 보류하지만 반환한 출처 목록에 제한 문서가 남는다. |

답변에 숫자 두 개가 모두 있는지만 검사하면 환경이 뒤바뀐 경우를 놓친다. 내용 검사는 환경과 값의 쌍을 함께 검사한다. 모델 평가자를 사용할 경우 입력에 질문·기대 동작·최종 컨텍스트를 제공하고, 평가 모델과 버전, 보류 판정 기준을 고정한다. 평가 모델이 높은 점수를 준 실패 사례는 평가 규칙을 개선할 후보로 남긴다.

#### 배포 판단에 쓰는 점수

답할 수 있는 질문은 정답·근거 유지율을, 답할 수 없는 질문은 보류율을 각각 집계한다. 두 집단을 섞은 평균으로만 보면 전부 보류하는 후보가 데이터 구성에 따라 높게 평가될 수 있다. 운영 샘플에서도 질문 유형, 길이, 언어, 모델 버전에 따라 점수를 나눠 보는 이유다. 배포에는 오프라인 회귀 결과와 소량의 실제 운영 지표를 함께 읽는다.

### 문서 접근 권한과 로그에 남길 값

검색 단계에서 요청자의 문서 접근 권한을 확인하고, 허용된 청크만 모델의 컨텍스트에 넣는다. 프롬프트에서 사용자 질문과 검색된 자료를 구획화하고, 자료에 들어 있는 문장을 답변을 위한 데이터로 다루도록 지시한다. 반환하는 출처도 요청자가 열 수 있는지 확인한다. 출력 형식과 민감 정보 여부는 애플리케이션에서 검증한다. Langfuse에는 문서 본문과 대화 전체를 기본으로 복제하기보다 청크 ID, 오류 종류, 사용량처럼 조사에 필요한 값을 정해 수집한다.

| 처리 위치 | 애플리케이션에서 확인할 값 | 실패 시 처리 |
| --- | --- | --- |
| 입력 | 질문 길이와 포함된 민감 정보, 호출자의 문서 범위 | 입력 계약을 벗어나면 설명 가능한 오류로 반환한다. |
| 검색 | 허용된 문서 집합, 문서 버전과 삭제 여부 | 허용 범위의 근거가 없으면 검색 결과를 비워 보류한다. |
| 모델 호출 | 최종 청크 수, 도구 허용 목록과 인자 검증 | 승인된 도구와 권한을 서버에서 판단한다. |
| 출력 | 유효한 출처 ID, 응답 스키마와 공개 범위 | 계약을 만족한 결과를 보내고, 실패 이유를 짧은 상태 코드로 기록한다. |

안전 검사가 응답 내용 전체를 필요로 하면 스트리밍 조각을 보내기 전에 검사를 적용할 범위를 정해야 한다. 출처 메타데이터를 토큰 스트림보다 먼저 보내는 구현에서도 출처 접근 권한을 이미 확인했는지 본다. 로그에는 `blocked_reason`이나 청크 참조처럼 원인을 찾는 데 필요한 값부터 두고, 원문 수집의 보관 기간과 열람 권한을 정한다.

#### 권한 변경 뒤에도 검색과 캐시가 같은 정책을 따르는지 확인

같은 질문과 인덱스 버전이어도 요청자의 문서 접근 범위는 다를 수 있다. 접근 범위를 캐시 키에 반영하고, 응답을 재사용하기 전에 현재 권한으로 출처를 다시 확인한다. 조직의 역할이 바뀌거나 문서가 삭제되면 인덱스와 답변·검색 캐시에 변경이 반영되는 시간을 측정한다. 최신 접근 권한을 판단할 수 없는 경로에서는 해당 문서와 캐시 결과를 반환하지 않는다.

| 회귀 사례 | 확인할 위치 | 통과 조건 |
| --- | --- | --- |
| 공개 문서만 읽을 수 있는 사용자가 같은 질문을 보냄 | 검색 결과·프롬프트·출처 | 세 위치에 모두 해당 사용자에게 허용된 청크만 있다. |
| 캐시가 만들어진 뒤 문서 열람 권한이 회수됨 | 검색 캐시와 답변 캐시 | 이전 응답과 출처가 반환되지 않는다. |
| 평가 또는 장애 조사 중 trace를 조회함 | Langfuse 출력·로그 | 비밀값과 불필요한 원문 없이 요청 ID와 결과 상태로 원인을 찾을 수 있다. |

인덱스 배포도 같은 기준으로 본다. FAISS 인덱스 파일과 문서 매핑의 버전·체크섬을 묶고, 신뢰할 수 있는 경로에서 읽는다. 저자 예제에서 LangChain이 로컬 인덱스를 읽을 때 쓰는 `allow_dangerous_deserialization=True`는 문서 매핑의 pickle 역직렬화를 허용한다. 직접 생성하고 출처를 확인한 실습 파일에만 해당 옵션을 사용한다. 아래 두 로컬 실습은 메모리에서 인덱스를 새로 만든다. [DakkaBot 최소 예제](https://github.com/practical-mlops/dakkabot/blob/8d16c2314a321c9a143fc2c8bfaf7cc1fb6beea7/minimal_rag.py)

### 지연 시간과 비용의 결정 요인

한 요청에서 검색용 임베딩과 생성용 LLM이 각각 비용을 낼 수 있다. 생성 호출의 입력에는 사용자 질문, 대화 이력, 시스템 프롬프트, 검색한 문서가 모두 들어간다. 상위 검색 결과를 늘리면 근거 누락을 줄일 수 있지만 토큰과 첫 응답 시간이 늘 수 있다. 단가와 함께 실제 트래픽에서 답변당 비용, p95 전체 지연, 답변 품질을 비교한다.

![로컬 Langfuse 대시보드의 trace 건수와 모델별 토큰](../assets/images/posts/ml-platform-week6/langfuse-traces-and-cost.png)

*영상 3, 00:25:22. 로컬 실행에서 trace 193건과 모델별 토큰이 표시된다. 화면의 0달러는 Langfuse의 모델 비용 집계값이며, 로컬 장비 비용이나 운영 비용은 따로 계산한다.*

| 최적화 | 효과를 확인할 지표 | 함께 볼 조건 |
| --- | --- | --- |
| 반복 청크 제거와 입력 길이 제한 | 입력 토큰과 TTFT | 필수 근거가 길이 제한 때문에 잘리지 않는가? |
| 질문에 따라 경량 모델과 상위 모델 선택 | 요청당 비용, 상위 모델 전환율 | 어려운 질문의 품질이나 보류 정확도가 떨어지는가? |
| 프롬프트 접두부 캐시 | 제공자가 보고한 캐시된 입력 토큰 | 고정 지시문이 같은 위치와 형태로 반복되는가? |
| 답변 캐시 | 캐시 적중률, 지연 시간과 비용 | 문서 버전, 권한 범위, 모델·프롬프트가 현재 요청과 맞는가? |

접두부 캐시는 모델에 입력을 처리하는 비용을 줄이고, 답변 캐시는 같은 결과를 재사용할 수 있을 때 생성 호출을 줄인다. 문서가 새로 발행되거나 접근 권한이 바뀌면 예전 응답이 돌아가지 않도록 답변 캐시를 무효화한다. 권한이나 문서 범위를 확실히 재현할 수 없는 요청은 캐시를 우회한다.

#### 토큰 감소량과 비용 감소액을 따로 본다

입력 1,000토큰당 0.001달러, 출력 1,000토큰당 0.004달러라고 가정한다. 입력 2,500토큰과 출력 500토큰의 모델 호출 비용은 0.0045달러다. 중복 청크를 제거해 입력만 1,500토큰으로 줄이면 0.0035달러다. 출력량이 그대로라면 입력을 40% 줄여도 이 예시의 모델 호출 비용은 약 22% 줄어든다. 제공자 가격과 캐시 단가는 실제 계약을 적용하고, 검색이나 재시도 비용은 별도로 더한다.

비용 비교에서는 총 요청과 성공 응답 수를 같이 둔다. 요청당 비용이 낮아져도 타임아웃 때문에 재시도가 늘면 성공 응답당 비용이 오를 수 있다. 검색 캐시의 적중률을 올렸다면 최신 문서 반영 지연을 확인하고, 경량 모델을 섞었다면 어려운 질문과 보류 질문에서 오류가 집중되는지 평가한다.

## 로컬 실습. FAISS 검색의 근거 부족 처리

강의의 검색 점검을 작은 FAISS 인덱스로 재현했다. 인덱스에 네 문서의 벡터를 넣고, 정책과 예외를 함께 찾는 질문과 문서 범위 밖 질문을 비교한다. 검색 동작을 통제하기 위해 문서와 질문을 고정한 2차원 벡터로 표현했다. Gemini 호출과 문장 생성 없이 실행할 수 있다.

```bash
uv run --no-project --with 'faiss-cpu==1.11.0' python - <<'PY'
import faiss
import numpy as np

document_ids = ["rotation-policy", "rotation-exception", "deploy", "backup"]
vectors = np.array([[0.05, 0.0], [0.25, 0.10], [0.60, 0.0], [0.0, 0.70]], dtype="float32")
index = faiss.IndexFlatL2(vectors.shape[1])
index.add(vectors)

queries = {
    "policy-and-exception": [0.0, 0.0],
    "out-of-scope": [1.5, 1.5],
}
expected = {"rotation-policy", "rotation-exception"}

for name, vector in queries.items():
    query = np.array([vector], dtype="float32")
    for k, max_distance in [(1, None), (3, None), (3, 0.10)]:
        distances, positions = index.search(query, k)
        accepted = [
            document_ids[position]
            for distance, position in zip(distances[0], positions[0])
            if position >= 0 and (max_distance is None or distance <= max_distance)
        ]
        print(f"{name} k={k} max_distance={max_distance} documents={accepted}")

        if name == "policy-and-exception" and max_distance == 0.10:
            assert set(accepted) == expected
        if name == "out-of-scope" and max_distance == 0.10:
            assert accepted == []
PY
```

| 검색 설정 | 정책과 예외를 함께 묻는 질문 | 범위 밖 질문 |
| --- | --- | --- |
| `k=1` | `rotation-policy`만 반환해 기대 근거 두 개 중 하나를 찾았다. | `backup`이 반환됐다. |
| `k=3` | `rotation-policy`, `rotation-exception`, `deploy`가 반환됐다. | `backup`, `deploy`, `rotation-exception`이 반환됐다. |
| `k=3`, 최대 거리 `0.10` | `rotation-policy`, `rotation-exception`이 반환됐다. | 통과한 문서가 없어 답변을 보류할 수 있다. |

![FAISS가 반환한 상위 후보의 거리와 거리 임곗값](../assets/images/posts/ml-platform-week6/faiss-distance-cutoff.png)

*로컬 FAISS에서 계산한 상위 세 후보의 거리다. 파란 막대는 거리 0.10을 통과했고, 범위 밖 질문은 세 후보가 모두 임곗값에서 멀었다.*

FAISS의 `IndexFlatL2`는 유클리드 거리의 제곱을 반환한다. 표의 `0.10`은 실습 벡터에서 정한 값이다. 실제 인덱스에서는 같은 거리 정의로 정답 질문과 범위 밖 질문을 모아, 임곗값을 움직일 때 필요한 근거를 얼마나 잃고 무관한 근거를 얼마나 줄이는지 본다. 청크나 임베딩 모델이 바뀌면 다시 평가한다. [FAISS 거리 정의](https://github.com/facebookresearch/faiss/wiki/MetricType-and-distances#metric_l2)

## 로컬 실습 2. DakkaBot 문서의 검색 회귀

앞 실습의 2차원 벡터는 고정한 값이라 거리와 임곗값을 바로 확인할 수 있다. 두 번째 실습은 저자가 제공한 DataKrypt Markdown 5개를 읽고, 문서와 질문을 BGE로 임베딩한 뒤 FAISS로 검색한다. 생성 서버를 호출하지 않고 **정답이 쓰인 청크가 몇 위인지**와 **범위 밖 질문이 점수 기준을 통과하는지**를 확인한다.

### 문서와 실행 환경

| 항목 | 설정 |
| --- | --- |
| 문서 스냅샷 | DakkaBot 저장소의 `8d16c2314a321c9a143fc2c8bfaf7cc1fb6beea7` |
| 분할 | 최대 1,000자, 겹침 200자, Markdown 제목과 문단을 우선 |
| 임베딩 | FastEmbed 0.7.3, `BAAI/bge-small-en-v1.5`, 384차원 |
| 검색 | 정규화한 벡터의 내적을 계산하는 FAISS `IndexFlatIP` |
| 평가 | 기준 문구를 포함한 청크의 순위, 상위 5개 중 임곗값을 통과한 청크 수 |

`IndexFlatIP`에서 입력과 색인 벡터를 모두 L2 정규화하면 내적은 코사인 유사도와 같다. 앞의 거리 예시는 작을수록 가깝고, 여기서는 유사도가 클수록 가깝다. 예제 문서와 임베딩 모델은 첫 실행에 내려받는다. [BGE 임베딩 모델](https://huggingface.co/BAAI/bge-small-en-v1.5), [FAISS 거리 정의](https://github.com/facebookresearch/faiss/wiki/MetricType-and-distances)

```bash
lab_dir=$(mktemp -d)
git clone --quiet https://github.com/practical-mlops/dakkabot.git "$lab_dir/dakkabot"
git -C "$lab_dir/dakkabot" checkout --quiet --detach 8d16c2314a321c9a143fc2c8bfaf7cc1fb6beea7

uv run --no-project --python 3.11 \
  --with 'fastembed==0.7.3' --with 'faiss-cpu==1.11.0' \
  --with 'langchain-text-splitters==0.3.8' \
  python - "$lab_dir/dakkabot/DATA" <<'PYCODE'
from pathlib import Path
import sys

import faiss
from fastembed import TextEmbedding
from langchain_text_splitters import RecursiveCharacterTextSplitter
import numpy as np

data_dir = Path(sys.argv[1])
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n## ", "\n### ", "\n\n", "\n", " ", ""],
)
chunks = []
for path in sorted(data_dir.glob("docs_*.md")):
    for number, text in enumerate(splitter.split_text(path.read_text(encoding="utf-8")), 1):
        chunks.append((f"{path.stem}:{number}", text))

model = TextEmbedding("BAAI/bge-small-en-v1.5", threads=2)
doc_vectors = np.asarray(list(model.passage_embed([text for _, text in chunks])), dtype="float32")
faiss.normalize_L2(doc_vectors)
index = faiss.IndexFlatIP(doc_vectors.shape[1])
index.add(doc_vectors)

cases = [
    ("production", "How often should production API keys be rotated?", "production api keys: every 90 days"),
    ("development", "What is the rotation interval for development API keys?", "development api keys: every 180 days"),
    ("auth-logs", "How long do we retain authentication logs?", "authentication logs | 7 years"),
    ("weather", "What is today's weather in Seoul?", None),
    ("volleyball", "How often should a volleyball team rotate its players?", None),
]
query_vectors = np.asarray(list(model.query_embed([case[1] for case in cases])), dtype="float32")
faiss.normalize_L2(query_vectors)
scores, positions = index.search(query_vectors, 5)
print(f"chunks={len(chunks)} embedding_dimension={index.d}")

for (case, _, phrase), row_scores, row_positions in zip(cases, scores, positions):
    retrieved = [chunks[position] for position in row_positions]
    ranks = [
        rank for rank, (_, text) in enumerate(retrieved, 1)
        if phrase is not None and phrase in text.lower()
    ]
    print(f"{case}: top={retrieved[0][0]} score={row_scores[0]:.3f} evidence_ranks={ranks}")
    accepted = {cutoff: int((row_scores >= cutoff).sum()) for cutoff in (0.45, 0.55, 0.65)}
    print("  accepted", accepted)
PYCODE
```

### 실행 결과와 실패 분석

Markdown 5개에서 청크 345개를 만들었다. 근거가 있는 세 질문에는 답변에 필요한 기준 문구를 지정했고, 날씨와 배구 질문은 문서 범위 밖으로 분류했다. 결과는 이 스냅샷, 영어 질문 5개, BGE 모델에 한정된다.

![DakkaBot 질문별 첫 검색 후보의 코사인 유사도와 예시 임곗값](../assets/images/posts/ml-platform-week6/dakkabot-retrieval-scores.png)

*로컬에서 문서를 색인한 뒤 계산한 질문별 1위 점수다. 인증 로그 질문은 첫 후보가 0.752였지만, 상위 5개 안에 보존 기간의 근거가 없었다.*

| 평가 질문 | 첫 청크 | 1위 점수 | 필요한 근거의 위치 |
| --- | --- | ---: | --- |
| 운영 API 키 회전 주기 | `docs_1:39` | 0.793 | 1위 |
| 개발 API 키 회전 주기 | `docs_1:10` | 0.769 | 2위 |
| 인증 로그 보존 기간 | `docs_2:36` | 0.752 | 상위 5개에 없음 |
| 서울 날씨 | `docs_1:11` | 0.549 | 문서 범위 밖 |
| 배구 팀의 선수 교대 주기 | `docs_1:20` | 0.584 | 문서 범위 밖 |

근거를 지정한 3문제 중 1문제에서 근거가 첫 번째에 나왔고, 상위 5개까지 넓히면 2문제에서 나왔다. 개발 키 질문에서 `k=1`로 줄였다면 첫 후보는 남지만 해당 환경의 규칙은 빠진다. 인증 로그의 경우 `docs_2`가 첫 번째여도 읽어야 하는 보존 정책 행은 상위 5개에 없었다. 평가 데이터를 문서 이름 수준으로만 만들었으면 이 질문을 통과로 세었을 수 있다.

임곗값을 두지 않으면 날씨와 배구 질문 모두 후보 5개가 반환된다. 0.55에서는 날씨 후보만 모두 제외됐고 배구 후보는 5개가 남았다. 0.65에서는 두 질문 모두 후보가 없었다. 높은 유사도를 통과한 인증 로그 사례는 여전히 근거를 놓쳤다. 임곗값은 범위 밖 질문을 줄이는 신호로 쓰고, 답할 수 있는 질문의 근거 포함률은 따로 본다.

같은 345개 청크와 같은 질문으로 단어 1~2개 조합을 사용한 TF-IDF(Term Frequency–Inverse Document Frequency) 검색도 실행했다. 운영·개발 키 질문의 정답 청크는 각각 1위, 인증 로그 보존 기간의 정답 청크는 2위였다. 인증 로그처럼 원문에 있는 용어를 정확히 묻는 질문에서는 단어 기반 후보가 놓친 근거를 보완했다. 이 결과로 의미 검색과 단어 검색의 우열을 일반화하기에는 표본이 작다.

두 검색 방식의 후보를 함께 쓴다면 문서 ID와 청크 위치로 중복을 없앤 후, 점수의 척도가 다른 두 후보군을 재순위화한다. 표의 행에서 열 머리글이 떨어지지 않도록 청크를 다시 만들 수도 있다. 비교할 때는 원래 질문을 유지하고, 비슷한 정책 명칭과 답변을 보류해야 하는 질문을 추가한다. 검색 후보를 늘렸다면 근거 포함률과 모델에 보낸 토큰 수가 얼마나 바뀌었는지도 기록한다.

## 마무리

RAG 품질을 운영하려면 요청마다 읽은 인덱스, 검색한 청크, 적용한 프롬프트와 모델을 연결할 수 있어야 한다. 이렇게 기록하면 검색 실패와 생성 실패를 구분하고 같은 질문으로 수정 전후를 비교할 수 있다. 배포 검증에서는 응답의 정확성과 근거, 권한, 지연 시간과 비용을 함께 확인한다.

## 참고

- [Machine Learning Platform Engineering CH11](https://www.manning.com/preview/machine-learning-platform-engineering/chapter-11)
- [Machine Learning Platform Engineering CH12](https://www.manning.com/preview/machine-learning-platform-engineering/chapter-12)
- [Machine Learning Platform Engineering CH13](https://www.manning.com/preview/machine-learning-platform-engineering/chapter-13)
- [DakkaBot 저자 예제](https://github.com/practical-mlops/dakkabot)
