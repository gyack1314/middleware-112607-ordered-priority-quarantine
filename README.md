# 按数据集保序的优先队列与故障隔离

seq 从 1 起按 dataset 增长。priority 越大越急。claim 为一次领取标识，lease 为预计秒数，skill 为消费能力。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **worker**　worker、skills 和 slots。
- **put**　id/dataset/seq/priority/skill/body。 retries 表示首试之外最多再派次数，backoff 为首次明确失败后等待秒数。
- **poll**　worker 请求领取，可引用期望的本地 claim 标识。 lease 是预计处理的持续秒数。
- **result**　claim 对应 ack、failed（确知无效果）或 unknown。
- **clock**　推进调度时钟。
- **repair**　dataset/seq 的 replace 或 gap，带 operation 和 reason，replace 附 body。
- **restart**　代理重启。
- **inspect**　查询 dataset 或 worker。

## 示例

- urgent-predecessor-and-unknown.jsonl
- poison-replacement-and-old-ack.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
