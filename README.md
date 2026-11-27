# 多相机分检线的实物去向核定

fixtures/equipment.json 登记本地试验台设备和业务资料。fixtures/shift.ndjson 是合成班次消息，消息中的实物编号只用于演练。无需连接现场控制器。

## 班次资料

控制端从 feed 取得在用检验单、托位入线、相机触发和选路截止读点。epoch 由编码器开机段生成，pocket 只标明物理托位，piece 标明实物，pass 是该件第几次通过。recipe 生效值约束其后新入线的工件。trigger 的相机开机段与判断消息中的 boot 相同，tick 均指编码器读点。相机版本是实际推理版本。judgment 的 result 为 ok 或 defect。
diverter 的 ack、connect 和 passage 来自不同读口。ack 表示收到当地命令号 intent。passage 的 order 是该支路装箱扫描前的过岔次序。只有范围时，from_tick、to_tick 都包含在可能读点内。packing 的 bin_span 给出该支路装箱的过岔次序边界，physical_count 是班组重新清点的件号清单。

## 读取与回放

使用 Python 3.11 或更新版本，依赖均为标准库。在仓库根目录执行 `python -m unittest -v` 检查资料引用、两段读取及设备回环重连。执行 `python wire.py inspect` 查看当前输入涉及的设备和消息数。`python wire.py serve` 在 127.0.0.1:9040 提供本机回放，可用 --port 改端口和 --capture 指定外发消息记录。回放入口用 --trace 指定另一份兼容的班次文件，参数放在动作名之前。

每行 UTF-8 JSON 含 offset、peer、kind、body。offset 自 0 起连续递增，表示回放接收顺序。设备正文保留自己的观测时刻、动作号或参考读点，可能晚到或重传。行偏移可用于重新接续读取。

回放端接受逐行 JSON 请求。`read` 的请求字段是 op、from、limit，回复中的 events 是对应的连续消息片段。读取超出已有范围时返回空数组。`write` 的请求带 message，其内有 peer 和 body。工具将外发信封原样记到捕获文件，返回 recorded。这个回执来自本地记录器，设备的接收、读回及动作来自各自的设备消息。每次连接可执行多条请求。
