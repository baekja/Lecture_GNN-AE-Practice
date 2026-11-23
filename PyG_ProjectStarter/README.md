# 프로젝트 출발 노트북 — 내 CSV를 그래프로

건설빅데이터분석(2026-2) · 그래프 신경망 — 프로젝트 ①–③(11/25–12/09)의 출발점

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baekja/Lecture_GNN-AE-Practice/blob/main/PyG_ProjectStarter/project_starter.ipynb)

## 하는 일
1. `nodes.csv`(노드 id · 숫자 피처 · 라벨)와 `edges.csv`(`src` · `dst` · 선택 엣지 피처)를 PyG `Data`로 바꿉니다.
2. 학습 60% · 검증 20% · 시험 20%로 나누고, 피처 표준화는 학습 노드로만 맞춥니다(누수 방지).
3. 기준선 MLP(그래프를 보지 않음)와 GCN · GraphSAGE · GAT · GIN을 시드 0 · 1 · 2로 돌려 평균 ± 표준편차 표를 만듭니다.

## 예제 결과
가상의 건물 공간 그래프입니다. 노드는 400개, 구역은 4개이고, 엣지 동질성은 0.77입니다.

| 모델 | 시험 정확도 (평균 ± 표준편차, 시드 3개) |
|---|:-:|
| MLP (기준선) | 0.617 ± 0.007 |
| GCN | 0.921 ± 0.007 |
| GraphSAGE | 0.913 ± 0.013 |
| GAT | 0.938 ± 0.012 |
| GIN | 0.946 ± 0.014 |

예제는 같은 구역끼리 이어지도록 만든 **합성 데이터**라서 GNN이 이기도록 되어 있습니다. 내 데이터에서는 결과가 다를 수 있고, 그것도 결과입니다.

## 내 데이터로 바꾸기
- 노트북 **2. 설정** 셀의 `NODES_CSV` · `EDGES_CSV` · `ID_COL` · `LABEL_COL` · `TASK`만 바꿉니다.
- 회귀(`TASK = "regression"`)는 MAE(원래 단위)로 표를 냅니다.
- 노드 수준 과제용입니다. 엣지 수준은 [`PyG_LinkPred_Truss`](../PyG_LinkPred_Truss/README.md), 그래프 수준은 `PyG_FiveGNN_PROTEINS`를 출발점으로 쓰세요.

## 실행 환경
- Colab과 같은 버전 조합(Python 3.13 · torch 2.14.1 CPU · PyG 2.8.1)의 가상환경에서 "모두 실행"이 약 10초 걸렸습니다(설치 제외).
- 회귀 경로도 같은 환경에서 확인했습니다.
- 실제 Colab 화면 실행은 아직 확인하지 않았습니다.
