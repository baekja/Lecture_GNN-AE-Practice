# 건설빅데이터분석 · 그래프 신경망 — 실습 노트북

경희대학교 건축공학과 대학원 · PyTorch Geometric(PyG) 실습 노트북 저장소
강의 영상: e-campus(Canvas) 과목 모듈

## 실습 목록

| 실습 | 주제 | 실습본 (빈칸 채우기) | 완성본 (정답 · 실행결과) |
|:-:|---|:-:|:-:|
| PyG GNN 네 모델 · Cora | Cora 논문 인용 그래프에서 VanillaGNN·GCN·GAT·GraphSAGE를 직접 구현하고 비교 (전이·귀납) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_FourGNN_Cora/cora_gnn4_practice.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_FourGNN_Cora/cora_gnn4_complete.ipynb) |
| PyG GNN 네 모델 · 골조 | 손으로 계산할 수 있는 전단빌딩 골조 400동으로 절점 변위 예측과 층간변위 검토 (전이·귀납) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_FourGNN_Frame/frame_gnn4_practice.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_FourGNN_Frame/frame_gnn4_complete.ipynb) |
| PyG GNN 다섯 모델 · Cora·PROTEINS | Cora 노드 분류와 PROTEINS 그래프 분류에서 VanillaGNN·GCN·GAT·GraphSAGE·GIN을 비교 (표현력과 정확도, mean/sum 리드아웃) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_FiveGNN_PROTEINS/gnn5_practice.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_FiveGNN_PROTEINS/gnn5_complete.ipynb) |
| PyG 이종 그래프 · 골조 | 같은 골조 400동을 기둥 · 보 · 힘의 방향(아래→위 · 위→아래)으로 나눈 이종 그래프로 다시 풀고(`to_hetero` · RGCN), 동종 MLP · GCN · GAT · GraphSAGE와 비교 (W11 이종 그래프) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_Hetero_Frame/frame_hetero_practice.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_Hetero_Frame/frame_hetero_complete.ipynb) |
| PyG 시간 그래프 · 골조 | 같은 골조 120동을 합성 지진파로 흔들고 0.05초 뒤 절점 변위를 예측 — 직전 값 · 선형 회귀 · MLP · GraphSAGE · GRU · GraphSAGE + GRU · 선형 회귀 + GraphSAGE 보정, 귀납 · 시간순 분할 (W12 시간 그래프) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_Temporal_Frame/frame_temporal_practice.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_Temporal_Frame/frame_temporal_complete.ipynb) |
| PyG 설명 · 골조 | 골조 GraphSAGE · GAT의 변위 예측을 기울기 · 통합기울기 · 가림 · GNNExplainer · 어텐션으로 설명하고 유연도(역학 정답)로 채점 (W13 설명가능성) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_Explain_Frame/frame_explain_practice.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_Explain_Frame/frame_explain_complete.ipynb) |
| PyG 응용 · 골조 | 교재 Ch15–16을 골조로 — 지진 응답의 0.05–0.8초 뒤 변위를 직전 값 · 평균 · 선형 회귀 · A3T-GCN 세 판으로 예측하고, 골조 400동의 손상 기둥을 절점 ↔ 기둥 이종 그래프(`HeteroConv`)로 찾아 macro-F1 · 혼동행렬 · 건물 분할 대 무작위 분할로 채점 (W14 응용 I) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_ForecastDamage_Frame/frame_forecast_damage_practice.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_ForecastDamage_Frame/frame_forecast_damage_complete.ipynb) |

## 예제 (강의노트 연계)

| 예제 | 주제 | 노트북 (설명 · 실행 결과 포함) |
|:-:|---|:-:|
| 링크 예측 · 트러스 | 직접 만든 Pratt · Howe 트러스 60동에서 가린 부재를 휴리스틱 6종 · GAE · VGAE · MLP 디코더 · SEAL 간이판으로 찾고, 복원한 트러스를 직접강성법으로 검증 (W09 링크 예측) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_LinkPred_Truss/truss_linkpred_example.ipynb) · [README](PyG_LinkPred_Truss/README.md) |
| 링크 가중치 · 트러스 | 같은 트러스 60동에서 하중 · 계측 변위로 부재 강성(손상)을 엣지 회귀로 찾고(지도학습형 · 물리결합형 · 혼합), 존재와 강성을 합친 뒤 직접강성법으로 검증 (W09 링크 예측 → 링크 가중치) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_LinkPred_Truss/truss_linkweight_example.ipynb) |

## 프로젝트 (11/25–12/16)

| 노트북 | 하는 일 | 노트북 (설명 · 실행 결과 포함) |
|:-:|---|:-:|
| 프로젝트 출발 · 내 CSV | 노드 · 엣지 CSV를 PyG `Data`로 바꾸고, 기준선 MLP와 GCN · GraphSAGE · GAT · GIN을 시드 3개로 비교 (노드 분류 · 회귀) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_ProjectStarter/project_starter.ipynb) · [README](PyG_ProjectStarter/README.md) |

## 사용법
1. 위 표의 **Open in Colab** 배지를 누릅니다.
2. Colab 메뉴 **파일 → Drive에 사본 저장** 을 누른 뒤, 사본에서 작업합니다.
3. 위에서부터 차례대로 셀을 실행합니다(`Shift + Enter`). 첫 셀이 PyG가 없으면 설치합니다. GPU는 필요 없습니다.

## 라이선스
- 코드: [MIT](LICENSE)
- 노트북의 설명 글(마크다운): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko)
