<img src="assets/cover-zh.png" width="100%" alt="EvolveKB · 买了 45 天，已拆封。还能退吗？" />

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#how-it-works">怎么做</a> ·
  <a href="#quick-start">亲手试试</a> ·
  <a href="#build-together"><strong>一起长期共建</strong></a>
</p>

**EvolveKB** 帮你把一份业务规定写成 AI 智能体可以执行的步骤。你能看到它查了哪条规定、怎么做的决定，也能在采用新规则前审查改动。

> “买了 45 天，盒子已经拆了，还能退钱吗？”

[这家店的规定](examples/customer_support_refund_policy.md)里，普通退款期限是 30 天，特殊情况可以到 60 天。你会同意、拒绝，还是先请人复核？

<details>
<summary><strong>看看这次判了什么，为什么</strong></summary>

**`needs_review`，需要人工复核。** 60 天的例外适用于有照片和订单号的破损或瑕疵商品。顾客只说拆过包装。按规定，承诺退款前要先找客服主管和财务复核。

样例只给决定和依据，不会真的联系审核人或退款。

</details>

<a id="how-it-works"></a>

## 它怎么做出判断？

1. **找到规定。** 程序从店铺的 Markdown 文件里拆出六条陈述，每段引文都能回到原文核对。
2. **执行步骤。** [退款流程](examples/customer_support_refund_agent.md)取回相关依据，再调用一小段[人工编写的 Python 规则](evolvekb/procedures/refund_decision.py)。只改文档，代码里的判断不会自动跟着变。
3. **回看过程。** 用执行编号查步骤，用证据编号找出处。运行期间，临时目录里还会生成一份[待审查的更新提案](docs/PROPOSAL_REVIEW.md)。

<a id="quick-start"></a>

## 亲手试试

Python 3.11+ · 虚构店铺 · 无需 API 密钥

```bash
git clone https://github.com/2sao7sao/EvolveKB.git
cd EvolveKB
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python examples/customer_support_refund_agent.py
```

在输出里找 `Decision: needs_review`、证据编号和执行编号。脚本结束时会自动清理临时目录。

**有个结果值得先讲。** 在[十道文档查找题](docs/code-review-2026-11-27.md)里，普通 BM25 更常找对证据。我更想继续追问，AI 找到规则之后，真的会照着做吗？

<a id="build-together"></a>

## 一起把它做下去

换个说法试试。“90 天前收到的商品有破损，我没拍照片。”

```bash
python - <<'PY'
from evolvekb.procedures.refund_decision import _decide
print(_decide("My order arrived damaged 90 days ago. I have no photo."))
PY
```

现在这段规则看到 “damaged” 就会返回 `eligible`，错过了时间和凭证限制。我想找愿意长期一起研究这个问题的人。规定明明写清楚了，AI 为什么还会做错？

[带来一个虚构的例外和你的预期判断](https://github.com/2sao7sao/EvolveKB/issues/new?template=eval_case.yml)，我们一起把它做成测试，看看下次规定变了还能不能过。

[执行记录](docs/RUNTIME_TRACE.md) · [实验结果](docs/experiment-log.zh.md) · [适合上手的小任务](docs/STARTER_ISSUES.md) · [参与贡献](CONTRIBUTING.md) · [Apache 2.0](LICENSE)

---

[7SAO](https://github.com/2sao7sao) 的另外两个独立实验 · [EvolveMemory](https://github.com/2sao7sao/EvolveMemory) · [Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval)
