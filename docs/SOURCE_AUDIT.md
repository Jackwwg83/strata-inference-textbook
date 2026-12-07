# 源码研究范围与关键复核

研究日期：2026-12-07（v0.2.28 重新锚定；此前为 2026-11-02 的 v0.2.9）。固定 SHA：`e654c31512de7dce66cd767c210ffb28d8e26fb9`。

## 阅读范围

通过 GitHub 连接读取下表文档、接口与实现窗口，并读取仓库树定位模块。没有在本容器取得可构建的完整仓库或权重；未运行 C++/CUDA/HIP 主引擎。没有用测试数量冒称上游覆盖率。

| 来源 | 文件 / 窗口 | 关注点 |
| --- | --- | --- |
| [S01](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/README.md#L1-L196) | `README.md` L1–L196 | 项目宣称的模型（Qwen4-35B-A3B、Qwen3.8-Flash-Next 的几家量化包、Tencent Hy4-Flash、Qwen3.6-35B-A3B / Ornith-1.5-35B-A3B、Inkling 2 Mini）、硬件（含 Intel Arc、Apple Silicon Mac、DGX Spark、Strix Halo）与安装方式（桌面应用、终端、源码）；DeepSeek-V4.1-Flash 已在 v0.2.14 移除，此页不再列出；并非独立实测。 |
| [S02](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/docs/HOW_IT_WORKS.md#L1-L77) | `docs/HOW_IT_WORKS.md` L1–L77 | GPU 热专家、CPU 缺失专家、SSD n-gram，及 MTP / prompt lookup。 |
| [S03](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/docs/DETAILS.md#L42-L407) | `docs/DETAILS.md` L42–L407 | 版本混合的性能表、KV 缓存、低内存模式、Linux 文件层、草稿层与输出确定性；本教材未复测。 |
| [S04](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/core/geometry.hpp#L1-L92) | `engine/include/strata/core/geometry.hpp` L1–L92 | 48 层、36 GDN / 12 QSA、512 专家等字段与各自的 GGUF 键（这些是默认值，即 Qwen3.8-Flash-Next 的形状）；内核按 kCompiledGeometry 编译，形状不同的模型文件在加载时被拒绝。kCompiledGeometry 现在由构建时选定的头文件给出（-DSTRATA_GEOMETRY 选 geometries/ 下的头，默认 flash_next.hpp），通用约束在 geometry_checks.hpp。逐层的 check_layer / check_all 在 layout.hpp。 |
| [S05](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/core/expert_cache.hpp#L1-L255) | `engine/include/strata/core/expert_cache.hpp` L1–L255 | 槽位、分层准入、异步填充、字节校验；开头含历史阶段注释。 |
| [S06](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/core/expert_source.hpp#L1-L318) | `engine/include/strata/core/expert_source.hpp` L1–L318 | 固定地址不等于固定内容；路由权重仅应用一次；RAM 补集与临时指针。 |
| [S07](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/core/coupled_draft.hpp#L1-L106) | `engine/include/strata/core/coupled_draft.hpp` L1–L106 | 默认与目标采样结果精确匹配；位置计数器与惩罚历史；耦合开关默认关闭；可选的 STRATA_SPEC_PROB 改为按概率接受。 |
| [S08](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/core/verify.hpp#L1-L443) | `engine/include/strata/core/verify.hpp` L1–L443 | run / commit / wait_commit；GDN、indexer、PLE 与 KV 的不同提交方式；批槽位的前缀提交与流水线窗口；可选的概率接受；非有限 logits 检查。头注释的逐位承诺不覆盖路由尾部跳过（v0.1.42 到 v0.2.16 默认开，v0.2.17 起默认关；开启时答案会略有不同）。 |
| [S09](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/src/spec/controller.cpp#L1-L73) | `engine/src/spec/controller.cpp` L1–L73 | 期望产出 / 成本决策、条件接受率与 EMA；未审计所有调用分支。 |
| [S10](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/core/conversation_cache.hpp#L1-L457) | `engine/include/strata/core/conversation_cache.hpp` L1–L457 | token 前缀、图像身份、steering 模式、容量、可选的钉住共享前缀；不是多租户安全契约。 |
| [S11](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/src/ngram/ple_reader.cpp#L1-L136) | `engine/src/ngram/ple_reader.cpp` L1–L136 | 八路组相联、组内轮换替换、页对齐及 I/O 线程。 |
| [S12](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/prefill/prefill.hpp#L1-L446) | `engine/include/strata/prefill/prefill.hpp` L1–L446 | 按专家分组、DMA 环、借用缓存空间、多 GPU chunk 流水；短块的 CPU 分担（CUDA 单卡或两卡层拆分、无批槽位时默认开，块小于 3072 个 token；HIP 只有单张 gfx12 或 gfx1100 到 1102 的独立卡默认开；内存紧张时跳过，单卡且专家全在显存时不开；算出的行与 GPU 不逐位相同）。 |
| [S13](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/core/session.hpp#L1-L166) | `engine/include/strata/core/session.hpp` L1–L166 | k=10、各层状态、共享 scratch、分层范围、图捕获与残差依赖。 |
| [S14](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/src/core/layer.cpp#L1-L179) | `engine/src/core/layer.cpp` L1–L179 | 量化代码 / scale / offset 字节核验；权重类型而非名称决定计算分派。 |
| [S15](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/terminal/serve/server.py#L1-L553) | `terminal/serve/server.py` L1–L553 | FIFO 单序列、Engine.generate、驻留子进程、context 拒绝、MockEngine；头注释也列出可选的图片生成端点。文件后来被拆分：Engine 接口与各异常类在 server_parts/engines.py，ContextOverflow 在 server_parts/base.py，StrataEngine 在 server.py 第 825 行起。 |
| [S16](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/terminal/serve/frontend.py#L1-L299) | `terminal/serve/frontend.py` L1–L299 | 消息归一化（已完成的空助手回合不渲染）、Jinja 模板、reasoning / content / tool 增量解析。 |
| [S17](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/kernels/gdn.hpp#L1-L97) | `engine/include/strata/kernels/gdn.hpp` L1–L97 | 衰减先于秩一更新；模运算头映射；L2 与 RMS 区别。开头层数注释过时。 |
| [S18](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/engine/include/strata/kernels/qsa.hpp#L1-L149) | `engine/include/strata/kernels/qsa.hpp` L1–L149 | GQA、页表、indexer、2051 宽度上界、动态 step buffer。旧 MiB 注释有单位错误（仍在）。默认形状现在取自 kCompiledGeometry，不再写死。 |
| [S19](https://github.com/Niko1221/Strata/blob/e654c31512de7dce66cd767c210ffb28d8e26fb9/LICENSE#L1-L21) | `LICENSE` L1–L21 | 仓库代码许可；不能代替模型权重及其他第三方许可。 |

## 关键复核与教学用途

**层数与路由计数。** geometry.hpp 给出 48 层、每四层的末层为 QSA，因此是 36 GDN + 12 QSA。gdn.hpp 的旧说明出现“48 GDN”不能覆盖当前几何。每层 512 个路由专家、每 token 每层选择 10 个，整次前向是 480 次路由选择，另有共享专家。用于讲循环层次、几何契约和量纲。

**字节单位。** 12 × 32768 × 2 × 256 × 2 × 2 = 805,306,368 B = 768 MiB，不是 805 MiB。该值仅主 QSA K/V 载荷；108 MiB 是主 GDN 递归矩阵状态，仍不含卷积、PLE、索引、对齐及 scratch。用于讲内存预算与独立复算。

**缓存算法。** ple_reader.cpp 的 RowCache 是八路组相联，每组轮换指针；不可称为 LRU。专家缓存的旧阶段注释不能代替当前调用链。地址、驻留表和拷贝完成是不同条件。用于讲替换、工作集、异步可见性。

**数值契约。** expert_source.hpp 明确固定输入缓冲每层重写，不能按指针缓存量化；CPU 专家不重复乘路由权重。GDN 中先衰减再更新、L2 与 RMS、头映射和输出门都需要分别验证。用于讲接口契约和“有限的错误数值”。

**投机语义。** coupled_draft.hpp 描述目标采样与精确匹配验证，不能直接套经典拒绝采样的 p/q 规则。verify.hpp 区分 run、commit、wait_commit 和各类状态；丢弃后缀不是只回退 token 计数。用于讲条件概率、事务、异步完成与 off-by-one。

**服务层并发。** serve/server.py 所读入口明确 FIFO 下单个驻留序列；HTTP 线程、多 GPU、会话停放与连续批处理是不同能力。第 25 章提供扩展设计课，不声称用户 fork 已通过审计。

## 不做出的推断

不从 README 的性能表推断其他 GPU 速度；不把函数声明当作所有配置实跑；不把纯数学实验当成设备基准；不把 toy 引擎测试当作 Strata 正确性证据；不把“支持一个 API”当作全协议/全安全审查完成。

## 下一次实证工作的入口

按第 26–28 章与 labs/benchmark_protocol.md 进行真实构建、算子差分、前后缀恢复和负载测试。保留本版来源，不让后续 main 的变化反向改写旧版课程结论。
