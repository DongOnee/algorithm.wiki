# 신장 트리 (Spanning Tree)
1. 루프가 없음
2. 모든 정점 (Vertex) 를 포함
3. 한 정점에서 다른 정점까지 이르는 경로가 오직 하나.
4. N 개의 정점을 N-1 개의 간선으로 연결

# 최소 신장 트리 (Minimum Spanning Tree, MST)
1. 그래프에서 그릴 수있는 신장 트리 중 모든 간선의 가중치 합이 최소

## 최소 신장 트리 생성
1. Prim Algorithm
 : 하나의 정점을 시작으로 트리를 점차 확장시켜 나가며 신장트리 그래프를 만들어감
    - Min-Heap Algorithm
2. Kruskal Algorithm
 : 간선을 가중치로 정렬한 후 싸이클이 생기지 않도록 하나씩 선택 혹은 삭제하여 신장트리를 만들어감
    - Union-Find Algorithm