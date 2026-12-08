---
title: "제조 시계열 이상탐지 0편: 기초 통계와 평가 지표 용어 정리"
description: "시계열 이상탐지 본문을 읽을 때 자주 마주치는 평균, 중앙값, 표준편차, MAD, 분위수, 잔차, MAE, RMSE, Z-score, 공분산, 제곱합(SS), 에타 제곱(η²), 혼동행렬 4대 지표를 암산 예시와 NumPy 1줄 코드로 정리한다."
pubDate: "2026-12-07 08:00:00"
tags: ["PHM", "FDC", "Statistics", "MAD", "MAE", "RMSE", "SS", "FAR", "ZScore", "Glossary", "Python"]
categories: ["AI", "Data"]
draft: false
---

ADsP나 기초 머신러닝을 공부했더라도 막상 시계열 이상탐지 수식과 코드를 읽다 보면 `MAD`, `MAE`, `RMSE`, `SS`, `FAR` 같은 약어에서 자꾸 멈칫하게 된다. 이 글은 교과서식 증명 대신, [제조 시계열 이상탐지 1편](/posts/phm-series-part1-timeseries-collection-and-control-loop/)부터 이어지는 본문을 읽다가 헷갈릴 때 10분 안에 바로 찾아볼 수 있도록 정리한 **기초 통계 단어장**이다.

모든 용어는 **한 줄 직관 → 수식과 기호 풀이 → 암산되는 숫자 3개에서 5개 손계산 → NumPy 1줄 코드** 순서로 통일해 정리한다.

---

## 1. 중심과 퍼짐

### 평균(Mean) vs 중앙값(Median)

- **한 줄 직관**: 평균은 모든 값을 똑같이 나누어 가졌을 때의 중심이고, 중앙값은 크기순으로 줄을 세웠을 때 정확히 한가운데 선 값이다. 극단치 하나가 섞이면 평균은 크게 끌려가지만 중앙값은 거의 움직이지 않는다.
- **수식**:
  $$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i, \qquad \text{median}(x) = \text{정렬했을 때 가운데 값}$$
  여기서 $x_i$는 $i$번째 관측값, $n$은 전체 데이터 개수, $\bar{x}$는 표본 평균이다.
- **손계산 예시**: 5개 숫자 `[10, 10, 11, 12, 27]`에서 합은 `70`이므로 **평균은 `70 / 5 = 14.0`**이다. 반면 크기순 정렬 시 3번째 값인 **중앙값은 `11.0`**으로 극단치 `27`의 영향을 받지 않는다.
- **NumPy 1줄 코드**:
  ```python
  import numpy as np

  x = np.array([10.0, 10.0, 11.0, 12.0, 27.0])
  mean_val = np.mean(x)      # 전체 합 / n -> 14.0
  med_val = np.median(x)     # 정렬 후 가운데 값 -> 11.0
  ```

### 분산(Var, Variance), 표준편차(Std, Standard Deviation) vs MAD(Median Absolute Deviation, 중앙값 절대편차)

- **한 줄 직관**: 분산과 표준편차는 평균에서 떨어진 거리를 **제곱**해 평균 낸 퍼짐이라 극단치 하나에 크게 부풀어 오른다. 반면 **`MAD`(Median Absolute Deviation, 중앙값 절대편차)**는 중앙값에서 떨어진 절대 거리의 중앙값이므로 극단치에 강하다. 앞에 `1.4826`을 곱하면 정규분포일 때 표준편차와 같은 눈금으로 환산된다.
- **수식**:
  $$\sigma^2 = \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2, \qquad \sigma = \sqrt{\sigma^2}$$
  $$\text{MAD} = \text{median}\!\left(\lvert x_i - \text{median}(x) \rvert\right), \qquad \hat{\sigma}_{\text{MAD}} = 1.4826 \times \text{MAD}$$
  여기서 $\sigma^2$는 분산, $\sigma$는 표준편차, $\lvert \cdot \rvert$는 절댓값이다. $\hat{\sigma}_{\text{MAD}}$는 `MAD`를 표준편차와 같은 눈금으로 맞춘 **극단치에 덜 흔들리는 퍼짐 크기 추정값(강건 산포 추정치)**이다.
  - **표본 분산과 표준편차의 분모에 왜 `n - 1`을 쓰는가**: 실제로 `n - 1`은 분산 식의 분모에 들어가며, 거기에 루트를 씌우면 표본 표준편차($s = \sqrt{\frac{1}{n-1}\sum(x_i - \bar{x})^2}$)가 된다. 모집단의 진짜 평균 $\mu$를 몰라 표본 평균 $\bar{x}$를 대신 쓰면, 표본 점들은 진짜 평균보다 자기 표본 평균에 항상 조금 더 가까이 몰려 편차 제곱합이 실제보다 작게 나온다. 분모를 `n` 대신 `n - 1`(자유도)로 나누어 값을 살짝 키워 주어야 실제 모분산 크기를 치우침 없이 추정할 수 있다.
  - **왜 `MAD`를 그냥 쓰지 않고 `1.4826`을 곱해 표준편차 눈금으로 맞추는가**: 이상탐지에서 흔히 쓰는 Z-score(`3σ` 이상이면 이상치 등)는 모두 **표준편차($1\sigma$) 눈금**을 기준으로 정해져 있다. 정규분포에서 평균 기준 $\pm 1.00\sigma$ 안에는 전체의 약 `68%`가 들어오지만, `MAD`는 정의상 중앙 `50%`(왼쪽 25% + 오른쪽 25%)가 들어오는 반폭을 재므로 $\pm 0.6745\sigma$ 크기로 작게 나온다($\text{MAD} \approx 0.6745\sigma$). 만약 `MAD`를 그대로 분모에 넣으면 눈금이 짧아 정상 점수도 `1.48배` 부풀려져 오탐이 늘어난다. 따라서 양변을 `0.6745`로 나눈 역수($1 / 0.6745 \approx 1.4826$)를 곱해 `1σ`와 같은 길이로 맞추면, 기존 `3σ` 기준을 그대로 쓰면서도 극단치에 망가지지 않는 대체 지표가 된다.
- **손계산 예시**: `[10, 10, 11, 12, 27]`(평균 `14`, 중앙값 `11`)에서
  - 평균 편차는 `[-4, -4, -3, -2, +13]`, 제곱은 `[16, 16, 9, 4, 169]`(합 `214`)이다. 모분산은 `214 / 5 = 42.8`, **모표준편차는 $\sqrt{42.8} \approx 6.54$**다(분산 분모에 `n - 1 = 4`를 넣은 표본분산은 `53.5`, 표본표준편차는 $\sqrt{53.5} \approx 7.31$).
  - 중앙값 `11`과의 절댓값 거리는 `[1, 1, 0, 1, 16]`이고 정렬하면 `[0, 1, 1, 1, 16]`이다. 가운데 값인 **`MAD = 1.0`**, **`1.4826 × MAD = 1.48`**로 극단치 `27`에 흔들리지 않는다.
- **NumPy 1줄 코드**:
  ```python
  # ddof=0은 모표준편차(분산 분모 n), ddof=1은 표본표준편차(분산 분모 n-1)
  std_val = np.std(x, ddof=0)                                # 6.54
  mad_scaled = 1.4826 * np.median(np.abs(x - np.median(x)))  # 1.48
  ```

### 분위수(Quantile / Percentile: `p05`, `p95`, `p99.5`)

- **한 줄 직관**: 데이터를 작은 값부터 큰 값까지 100등분으로 줄 세웠을 때, 하위 몇 `%` 위치에 걸리는 경계값이다. 이상탐지에서는 정상 분포의 상위 경계(`p95`, `p99.5`)를 임계값으로 삼을 때 자주 쓴다.
- **수식**:
  $$p_q = \text{정렬된 데이터에서 누적 비율 } q\% \text{ 지점의 값}$$
  여기서 $q$는 `0`에서 `100` 사이의 백분위 숫자다(`p05`는 하위 5%, `p50`은 중앙값, `p99.5`는 상위 0.5% 경계).
- **손계산 예시**: `1`부터 `20`까지 20개 정수 `[1, 2, ..., 20]`에서 하위 5% 경계인 `p05`는 약 `1.95`, 상위 5% 경계인 `p95`는 약 `19.05`, 상위 0.5% 경계인 `p99.5`는 약 `19.91`이다.
- **NumPy 1줄 코드**:
  ```python
  arr20 = np.arange(1.0, 21.0)
  p05, p95, p995 = np.percentile(arr20, [5, 95, 99.5])  # 1.95, 19.05, 19.91
  ```

![극단치 1개가 중심과 퍼짐에 미치는 영향과 혼동행렬 4대 지표 분모 위치](/images/phm-series/part0_metrics_cheatsheet.png)

---

## 2. 오차와 거리

### 잔차(Residual)

- **한 줄 직관**: 실제 관측된 값에서 모델 예측값(또는 설비 설정값)을 뺀 **남은 차이**다. 양수이면 실제값이 기준보다 높고, 음수이면 낮다.
- **수식**:
  $$r_i = y_i - \hat{y}_i$$
  여기서 $y_i$는 $i$번째 실제 관측값, $\hat{y}_i$는 예측값(또는 설정값), $r_i$는 잔차(추종 오차)다.
- **손계산 예시**: 실측값 `[10, 12, 15]`, 설정값 `[10, 10, 11]`이면 **잔차는 `[0, +2, +4]`**다.
- **NumPy 1줄 코드**:
  ```python
  y_true = np.array([10.0, 12.0, 15.0])
  y_pred = np.array([10.0, 10.0, 11.0])
  residual = y_true - y_pred  # [0., 2., 4.]
  ```

### MAE(Mean Absolute Error) vs RMSE(Root Mean Squared Error) vs RMS(Root Mean Square)

- **한 줄 직관**: **MAE(Mean Absolute Error, 평균 절대 오차)**와 **RMSE(Root Mean Squared Error, 제곱근 평균제곱오차)**는 둘 다 "기준값($\hat{y}$)에서 얼마나 틀렸는가(오차)"를 재는 지표다. MAE는 오차의 절댓값을 고르게 평균 내고, RMSE는 오차를 제곱해 평균 낸 뒤 루트를 씌워 **큰 오차 하나에 더 강한 벌점**을 준다. 반면 **RMS(Root Mean Square, 제곱평균제곱근)**는 오차가 아니라 **진동이나 교류 전류처럼 `+`와 `-`를 오가는 신호 $x$ 자체의 크기(에너지)**를 재는 지표다. 위아래로 흔들리는 신호를 그냥 평균 내면 `+`와 `-`가 상쇄되어 `0`이 되므로, 제곱으로 부호를 없앤 뒤 평균과 루트를 취해 실제 진폭 크기를 구한다. 즉 **RMSE는 잔차($y - \hat{y}$)에 RMS를 적용한 것**이다.
- **수식**:
  $$\text{MAE} = \frac{1}{n} \sum_{i=1}^{n} \lvert y_i - \hat{y}_i \rvert, \qquad \text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}, \qquad \text{RMS}(x) = \sqrt{\frac{1}{n} \sum_{i=1}^{n} x_i^2}$$
  여기서 $n$은 시점(표본) 개수, $y_i - \hat{y}_i$는 각 시점의 잔차(오차), $x_i$는 기준값 없이 신호 자체를 측정한 값이다.
- **손계산 예시**:
  - 오차 비교(잔차 `[0, +2, +4]`): **`MAE`** = `(0 + 2 + 4) / 3 = 2.00`, **`RMSE`** = $\sqrt{(0^2 + 2^2 + 4^2) / 3} = \sqrt{20 / 3} \approx 2.58$ (큰 오차 `4`가 제곱 `16`으로 커져 `MAE`보다 크다).
  - 신호 크기 비교(진동 신호 `x = [-2, +2, -2, +2]`): 단순 평균은 `0.0`이지만, 제곱 `[4, 4, 4, 4]`의 평균(`4`)에 루트를 씌운 **`RMS(x) = 2.00`**으로 흔들림의 세기를 정확히 포착한다.
- **NumPy 1줄 코드**:
  ```python
  mae = np.mean(np.abs(residual))                 # 오차 절댓값 평균 -> 2.00
  rmse = np.sqrt(np.mean(residual ** 2))          # 오차의 제곱평균제곱근 -> 2.58
  vib = np.array([-2.0, 2.0, -2.0, 2.0])
  rms_sig = np.sqrt(np.mean(vib ** 2))            # 진동 신호 자체 크기 -> 2.00 (단순 평균은 0.0)
  ```

### OLS(Ordinary Least Squares, 최소제곱법)

- **한 줄 직관**: 잔차의 제곱합 $\sum_{i=1}^{n} (y_i - \hat{y}_i)^2$을 가장 작게 만드는 기본 선형회귀 직선을 찾는 방법이다. `RMSE`와 마찬가지로 오차를 제곱해 줄이려 하므로, **단 한 점만 크게 튀어도 직선 기울기 전체가 그쪽으로 끌려가는 성질**이 있다(6편에서 이상치에 강한 `Theil-Sen` 추세선을 대신 쓰는 이유다).
- **NumPy 1줄 코드**:
  ```python
  t_idx = np.array([1.0, 2.0, 3.0, 4.0])
  y_ols = np.array([10.0, 11.0, 12.0, 25.0])  # 마지막 1점만 크게 튐
  slope, intercept = np.polyfit(t_idx, y_ols, deg=1)  # 잔차 제곱합 최소 직선 -> 기울기 4.60
  ```

### 표준화(Z-score, Standardization)

- **한 줄 직관**: 단위가 다른 센서(초, kPa, RPM)에서 단위를 지우고, **"평균에서 표준편차 몇 칸만큼 떨어져 있는가"**라는 공통 눈금으로 바꾸는 연산이다.
- **수식**:
  $$z_i = \frac{x_i - \mu}{\sigma}$$
  여기서 $x_i$는 원래 값, $\mu$는 평균, $\sigma$는 표준편차, $z_i$는 표준화된 값(Z-score)이다.
- **손계산 예시**: `[10, 12, 14]`에서 평균은 `12.0`, 모표준편차는 $\sqrt{8/3} \approx 1.63$이다. 각 값의 Z-score는 `[-1.22, 0.00, +1.22]`가 된다. (평균 `10`, 표준편차 `2`인 분포라면 값 `14`는 `(14 - 10) / 2 = +2.0`으로 "평균보다 표준편차 2칸 위"임을 바로 읽을 수 있다.)
- **NumPy 1줄 코드**:
  ```python
  vals = np.array([10.0, 12.0, 14.0])
  z_scores = (vals - np.mean(vals)) / np.std(vals)  # [-1.22, 0.0, 1.22]
  ```

### 유클리드 거리(Euclidean Distance) vs 마할라노비스 거리(Mahalanobis Distance) 맛보기

- **한 줄 직관**: **유클리드 거리**는 피타고라스 정리를 $p$차원으로 확장한 직선 거리라 모든 변수의 흔들림 크기를 똑같이 취급한다. **마할라노비스 거리**는 각 방향의 분산(공분산 행렬 $\Sigma$)으로 나누어 거리를 잰다. 정상 데이터가 넓게 퍼진 축(분산이 큰 방향)은 많이 나누어 거리가 작게 나오고, 좁게 모여 있는 축(분산이 작은 방향)은 덜 나누어 조금만 벗어나도 거리가 크게 나온다. 수식에 나오는 역행렬 $\Sigma^{-1}$는 다차원 공간에서 **"분산으로 나눈다"**는 뜻으로 이해하면 충분하다.
- **수식**:
  $$d_{\text{Euclid}} = \sqrt{\sum_{j=1}^{p} (x_j - \mu_j)^2}, \qquad d_{\text{Maha}} = \sqrt{(x - \mu)^\top \Sigma^{-1} (x - \mu)}$$
  여기서 $x$는 관측 벡터($p$개 특징), $\mu$는 중심 벡터, $\Sigma$는 공분산 행렬, $\Sigma^{-1}$는 그 역행렬이다. 특징끼리 독립이면 $d_{\text{Maha}} = \sqrt{\sum_j \bigl((x_j - \mu_j)/\sigma_j\bigr)^2}$로 각 축 Z-score 제곱합의 루트와 같다.
- **손계산 예시**: 2개 독립 센서(축 1 표준편차 `1`, 축 2 표준편차 `10`)에서 중심 대비 편차가 똑같이 `(2, 2)`라고 하자.
  - **유클리드 거리**: $\sqrt{2^2 + 2^2} = \sqrt{8} \approx 2.83$ (두 축 이탈을 똑같이 취급)
  - **마할라노비스 거리**: $\sqrt{(2 / 1)^2 + (2 / 10)^2} = \sqrt{4 + 0.04} \approx 2.01$ (평소 좁은 축 1의 이탈 `4`가 대부분을 결정하고, 원래 출렁이는 축 2의 이탈 `0.04`는 작게 반영)
- **NumPy 1줄 코드**:
  ```python
  diff = np.array([2.0, 2.0])
  stds = np.array([1.0, 10.0])
  d_euclid = np.linalg.norm(diff)                # 2.83
  d_maha_indep = np.sqrt(np.sum((diff / stds) ** 2))  # 2.01 (축 독립 시)
  ```

---

## 3. 관계와 변동 분해

### 공분산(Cov, Covariance) vs 피어슨 상관계수(r, Pearson Correlation Coefficient)

- **한 줄 직관**: **공분산**은 두 변수가 같은 방향으로 함께 움직이는지(`+`) 반대로 움직이는지(`-`) 보여 주지만, 센서 단위를 바꾸면 숫자 크기가 같이 커진다. **피어슨 상관계수($r$)**는 공분산을 두 변수의 표준편차로 나누어 **단위만 깔끔하게 지운 값**이며 항상 `-1`과 `+1` 사이에 놓인다.
- **수식**:
  $$\text{Cov}(X, Y) = \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}), \qquad r = \frac{\text{Cov}(X, Y)}{\sigma_X \, \sigma_Y}$$
  여기서 $n$은 두 변수를 합친 개수가 아니라 관측 쌍(표본)의 개수이고, $\bar{x}, \bar{y}$는 두 변수의 평균, $\sigma_X, \sigma_Y$는 두 변수의 표준편차, $r$은 피어슨 상관계수다. 자기 자신과의 공분산은 그대로 분산($\text{Cov}(X, X) = \text{Var}(X)$)이 되며, 피어슨 상관계수 식을 정리하면 두 변수의 Z-score를 곱해 평균 낸 값($\frac{1}{n}\sum_{i=1}^{n} z_{x, i}\,z_{y, i}$)과 같다.
- **손계산 예시**: `x = [1, 2, 3]`일 때 `y1 = [2, 4, 6]`(단위 `A`)과 이를 10배 환산한 `y2 = [20, 40, 60]`(단위 `mA`)를 비교해 보자.
  - 평균 편차 곱 평균인 **공분산**은 `Cov(x, y1) = 1.33`, `Cov(x, y2) = 13.33`으로 단위에 따라 10배 변한다.
  - 반면 표준편차 곱으로 나눈 **피어슨 상관계수**는 둘 다 정확히 **`r = +1.00`**이다.
- **NumPy 1줄 코드**:
  ```python
  a = np.array([1.0, 2.0, 3.0])
  b1, b2 = np.array([2.0, 4.0, 6.0]), np.array([20.0, 40.0, 60.0])
  cov_val = np.cov(a, b2, ddof=0)[0, 1]  # 단위 영향 받음 -> 13.33
  corr_val = np.corrcoef(a, b2)[0, 1]    # 단위 제거 -> 1.00
  ```

### 자기상관(Autocorrelation)

- **한 줄 직관**: 서로 다른 두 변수가 아니라, **같은 시계열 안에서 앞 시점($x_t$)과 바로 뒤 시점($x_{t+1}$) 사이의 피어슨 상관계수**다. 자기상관이 높으면 앞 작업물의 점수가 높을 때 다음 작업물도 높게 이어지는 시간적 연속성이 크다는 뜻이다(6편의 시나리오 검증에서 한 장씩 무작위로 뽑지 않고 연속 블록째로 뽑는 이유다).
- **NumPy 1줄 코드**:
  ```python
  series = np.array([10.0, 12.0, 15.0, 17.0, 20.0])
  autocorr_lag1 = np.corrcoef(series[:-1], series[1:])[0, 1]  # 1시점 시차 상관계수 -> 0.99
  ```

### 제곱합(SS, Sum of Squares: `SS_total`, `SS_between`)과 설명력($\eta^2$, Eta-Squared)

- **한 줄 직관**: **`SS`(Sum of Squares, 제곱합)**는 분산에서 $n$으로 나누기 전의 흩어짐 총량이다. 제곱합 상태에서는 전체 흩어짐이 그룹 간 차이와 그룹 안 흔들림의 합($SS_{\text{total}} = SS_{\text{between}} + SS_{\text{within}}$)으로 정확히 나뉜다. 전체 흩어짐(`SS_total`) 중에서 그룹(유닛, 레시피) 평균 차이만으로 설명되는 몫(`SS_between`)의 비율이 **에타 제곱($\eta^2$, Eta-Squared)**이다. 예를 들어 $\eta^2 > 0.5$이면 전체 흩어짐의 절반 이상이 그룹 차이 때문이라는 뜻이다.
- **수식**:
  $$SS_{\text{total}} = \sum_{i=1}^{n} (x_i - \bar{x})^2, \qquad SS_{\text{between}} = \sum_{g} n_g (\bar{x}_g - \bar{x})^2, \qquad \eta^2 = \frac{SS_{\text{between}}}{SS_{\text{total}}}$$
  여기서 $x_i$는 개별 관측값, $\bar{x}$는 전체 평균, $g$는 그룹 번호, $n_g$는 그룹 $g$의 표본 개수, $\bar{x}_g$는 그룹 $g$의 평균이다.
- **손계산 예시**: 그룹 A `[2, 4]`(평균 `3`, `2개`)와 그룹 B `[6, 8]`(평균 `7`, `2개`)이 합쳐지면 전체 평균은 `5`다.
  - **`SS_total`**: $(2-5)^2 + (4-5)^2 + (6-5)^2 + (8-5)^2 = 9 + 1 + 1 + 9 = 20$
  - **`SS_between`**: 각 데이터를 자기 그룹 평균으로 대체한 `[3, 3, 7, 7]`의 제곱합이므로 그룹별 표본 개수 $n_g$를 곱해 $2 \times (3-5)^2 + 2 \times (7-5)^2 = 8 + 8 = 16$이 된다(그룹마다 표본 개수가 달라도 각 그룹의 $n_g$를 그대로 곱한다).
  - **$\eta^2$**: `16 / 20 = 0.80` (전체 흩어짐의 `80%`가 그룹 차이에서 온다는 뜻)
- **NumPy 1줄 코드**:
  ```python
  g1, g2 = np.array([2.0, 4.0]), np.array([6.0, 8.0])
  all_g = np.concatenate([g1, g2])
  gm = np.mean(all_g)
  ss_total = np.sum((all_g - gm) ** 2)                                      # 20.0
  ss_between = sum(len(g) * (np.mean(g) - gm) ** 2 for g in (g1, g2))       # 16.0
  eta_sq = ss_between / ss_total                                            # 0.80
  ```

---

## 4. 평가 지표와 분모

### 혼동행렬(Confusion Matrix) 기반 4개 지표: 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), 오탐률(FAR, False Alarm Rate)

- **한 줄 직관**: 이상탐지 지표가 헷갈리는 이유는 단 하나, **네 지표의 분모가 모두 다르기 때문**이다. 특히 고장이 드문 설비에서는 전부 정상이라고 찍어도 `Accuracy`가 90% 넘게 나오므로, 실제 고장 중 몇 %를 잡았는지(**`Recall`**)와 실제 정상 중 몇 %를 잘못 울렸는지(**`FAR`**)를 반드시 분리해 본다.
- **수식 및 분모 비교표**:

| 지표 | 한 줄 직관 | 수식 | 분모가 의미하는 집합 |
| --- | --- | --- | --- |
| **정확도(Accuracy)** | 전체 중 맞게 판정한 비율 | $\dfrac{TP + TN}{TP + TN + FP + FN}$ | **전체 표본** |
| **정밀도(Precision)** | 모델이 고장이라 울린 것 중 진짜 고장 비율 | $\dfrac{TP}{TP + FP}$ | **모델이 고장으로 예측한 표본** |
| **재현율(Recall)** | 실제 고장 중 모델이 놓치지 않고 잡은 비율 | $\dfrac{TP}{TP + FN}$ | **실제 고장 표본** |
| **오탐률(FAR, False Alarm Rate)** | 실제 정상인데 모델이 고장으로 잘못 울린 비율 | $\dfrac{FP}{FP + TN}$ | **실제 정상 표본** |

이상탐지에서는 탐지하려는 고장(이상 사건)을 `Positive(P)`, 정상 상태를 `Negative(N)`으로 둔다. 각 약어는 **앞글자(`T`/`F`)가 예측이 맞았는지 여부**, **뒷글자(`P`/`N`)가 모델이 무엇으로 예측했는지**를 뜻한다. 즉 $TP$(True Positive)는 고장 예측 적중, $FN$(False Negative)은 정상 예측 오답(고장 놓침), $FP$(False Positive)는 고장 예측 오답(정상 오탐), $TN$(True Negative)은 정상 예측 적중이다. `Recall`($\frac{TP}{TP + FN}$)과 `FAR`($\frac{FP}{FP + TN}$)은 각각 실제 고장과 실제 정상을 분모로 두는 대칭 구조다.

- **손계산 예시**: 총 `100장`(실제 고장 `10장`, 실제 정상 `90장`)에서 `TP = 8`, `FN = 2`, `FP = 5`, `TN = 85`라면
  - **`Accuracy`** = `(8 + 85) / 100 = 93.0%`
  - **`Precision`** = `8 / (8 + 5) = 8 / 13 = 61.5%`
  - **`Recall`** = `8 / (8 + 2) = 8 / 10 = 80.0%`
  - **`FAR`** = `5 / (5 + 85) = 5 / 90 = 5.6%`
- **NumPy 1줄 코드**:
  ```python
  tp, fn, fp, tn = 8, 2, 5, 85
  acc  = (tp + tn) / (tp + tn + fp + fn) * 100  # 전체 100건 기준 -> 93.0%
  prec = tp / (tp + fp) * 100                   # 모델 경보 13건 기준 -> 61.5%
  rec  = tp / (tp + fn) * 100                   # 실제 고장 10건 기준 -> 80.0%
  far  = fp / (fp + tn) * 100                   # 실제 정상 90건 기준 -> 5.6%
  ```

---

## 5. 심화 용어 한 줄 찾아보기

위 1절에서 4절의 기초 개념을 넘어서는 중급과 고급 용어들은 각 본문 편에서 그림과 함께 자세히 다룬다. 복습 중 뜻이 가물가물할 때 빠르게 위치만 찾을 수 있도록 한 줄 요약으로 정리한다.

| 용어 | 한 줄 의미 | 자세히 다루는 편 |
| --- | --- | --- |
| **층화(Stratification)** | 평소 값이 다른 운전 조건을 섞지 않고 그룹별로 나누어 기준을 잡는 것 | [기초 4편](/posts/phm-series-part4-operating-regime-and-density-clustering/) |
| **OOD(Out-of-Distribution, 분포 밖 입력)** | 학습 때 보지 못한 신규 조건 입력을 억지로 점수화하지 않고 판정 보류(`Not Matched`)하는 것 | [기초 4편](/posts/phm-series-part4-operating-regime-and-density-clustering/) |
| **고윳값(Eigenvalue)과 공분산 수축(Covariance Shrinkage)** | 표본이 적을 때 공분산의 최소 방향 분산이 `0`에 가까워지는 현상을 대각 수축으로 안정화하는 기법 | [기초 5편](/posts/phm-series-part5-one-class-learning-and-deviation-index/) |
| **Clopper-Pearson CI(Confidence Interval, 신뢰구간)** | 고장 표본이 `3~5건`뿐일 때 재현율의 불확실성 폭을 보여 주는 95% 신뢰구간 | [기초 6편](/posts/phm-series-part6-trend-alerting-and-scenario-validation/) |
| **경험 베이즈 수축(Empirical Bayes Shrinkage)** | 표본이 적은 희귀 레시피의 평균을 전체 평균 쪽으로 당겨 안정화하는 추정법 | [심화 3편](/posts/dicing-fdc-part3-confounding-control-and-rmd-shrinkage/) |
| **EWMA(Exponentially Weighted Moving Average, 지수가중이동평균)** | 최근 값에 더 큰 가중치를 두어 블레이드 마모 같은 완만한 드리프트를 추적하는 이동평균 | [심화 3편](/posts/dicing-fdc-part3-confounding-control-and-rmd-shrinkage/) |
| **특이 행렬(Singular Matrix)과 Comedian** | 소표본에서 역행렬 계산이 깨지는 문제를 막기 위해 중앙값 기반으로 공분산을 추정하는 방법 | [심화 3편](/posts/dicing-fdc-part3-confounding-control-and-rmd-shrinkage/) |
| **EVT(Extreme Value Theory) / POT(Peaks-Over-Threshold) / GPD(Generalized Pareto Distribution)** | 비대칭 꼬리 분포에서 기준 초과 구간만 적합해 목표 오탐률 임계값을 계산하는 극단값 이론 | [심화 5편](/posts/dicing-fdc-part5-evt-spot-and-label-free-validation/) |
| **PHM(Prognostics and Health Management) 3대 척도와 `precision@k`** | 정답 라벨이 부족할 때 열화 지표의 단조성, 추세성, 예지성과 상위 `k`건 경보 적중률로 검증하는 지표 | [심화 5편](/posts/dicing-fdc-part5-evt-spot-and-label-free-validation/) |

이제 이 단어장을 옆에 두고 [1편: 설비 데이터 수집 품질과 제어 루프](/posts/phm-series-part1-timeseries-collection-and-control-loop/)부터 차례대로 읽으면, 수식과 코드가 등장할 때마다 기호의 의미를 바로 연결하며 읽을 수 있다.
