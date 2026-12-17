# Bicycle Models

같은 **Pure Pursuit** 제어기로 타원형 트랙을 주행할 때, 차량 모델과 타이어 특성이 횡방향 추종 오차에 미치는 영향을 비교합니다.

![주행 속도에 따른 세 차량 모델의 횡방향 오차](docs/baseline_rms.png)

가로축은 마찰 한계 대비 요구 횡가속도 $v^2 \max|\kappa|/(\mu g)$, 세로축은 원호 구간의 횡오차 RMS(cm)입니다. 같은 가로축 위치에서 세 모델의 오차를 비교하세요.

## 기본 실험

기본 실험에는 NumPy와 Matplotlib만 필요합니다.

```bash
git clone https://github.com/Kim-todd77/Bicycle_Models.git
cd Bicycle_Models
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run_baseline.py
```

Windows PowerShell에서는 가상환경을 `.\.venv\Scripts\Activate.ps1`로 활성화합니다. 화면이 없는 환경에서는 `MPLBACKEND=Agg`를 설정하면 그림을 파일로 확인할 수 있습니다.

### 결과 읽기

[기본 실험](run_baseline.py)은 2.0~3.8 m/s 사이의 8개 속도에서 기구학 모델, 선형 타이어 동역학 모델, Pacejka 타이어 동역학 모델을 비교합니다. 각 조건에서 세 바퀴에 해당하는 시간을 시뮬레이션하고 첫 바퀴에 해당하는 구간은 평가에서 제외합니다.

| 지표 | 확인할 내용 |
| --- | --- |
| 원호 구간 RMS | 곡선에서 기준 경로를 얼마나 벗어나는가 |
| 전체 RMS | 직선과 곡선을 합친 추종 오차는 얼마나 큰가 |
| 최대 절대 횡오차 | 가장 크게 벗어난 순간의 오차는 얼마인가 |
| 조향 포화 비율 | 조향각이 한계에 도달한 시간이 얼마나 되는가 |

주행 궤적은 `sanity_check.png`, 속도별 비교는 `baseline_rms.png`에 저장됩니다.

## 조향 보정 실험

[보정 모델](correctors.py)은 수식, 다항식, 룩업 테이블(LUT), 신경망(MLP) 방식을 제공합니다. 아래 명령은 같은 폴더에서 순서대로 실행하세요. 데이터 생성과 반복 실험에는 시간이 걸립니다.

```bash
python -m pip install -r requirements-experiments.txt
python collect_data.py
python fit_correctors.py
python run_experiments.py
python find_boundary.py
python plot_dominance.py
```

| 단계 | 생성 파일과 용도 |
| --- | --- |
| [데이터 수집](collect_data.py) | 타이어와 마찰 조건별 `data_*.npz` |
| [보정기 비교](fit_correctors.py) | `correctors.png`로 피팅 결과 확인 |
| [경로 추종 실험](run_experiments.py) | 수집 데이터로 보정기를 학습하고 `experiment_results.npz` 저장 |
| [경계 탐색](find_boundary.py) | `boundary_results.npz`와 `boundary_results_mu08.npz` 생성 |
| [결과 시각화](plot_dominance.py) | 앞선 실험과 경계 탐색 결과로 비교 그래프 생성 |

## 코드 안내

- [차량 모델과 수치 적분](bicycle_models.py) → [타원 경로](paths.py) → [Pure Pursuit 제어기](pure_pursuit.py)
- [보정 부호 확인](check_sign.py) · [슬립 진단](diag_slip.py) · [선형 슬립 예측](slip_linear_pred.py)
- ROS 2에서 Pure Pursuit와 Stanley를 비교하려면 [pp_tracker](https://github.com/Kim-todd77/pp_tracker)를 참고하세요.
