# F88
weapp-frontend
后端（Flask）：提供 /matches 和 /matches/:id/prediction 等 API，内置 Dixon–Coles 计算和示例数据
前端（微信小程序）：列表页 + 详情页，调用后端展示 1X2、Top3 比分、让球、总进球、半全场
仓库 A：predictor-api-flask（后端）
目录结构

app.py
requirements.txt
Dockerfile
.env.example
README.md
model/dixon_coles.py
services/
predictor.py
elo.py
jczq.py
data/
sample_matches.json
elo.json
aliases.json
tests/test_dc.py
