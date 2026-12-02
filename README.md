# Grand Coulee 单库滚动调度协作仓库

本批固定使用 WY2026 规则和 NWRFC 逐日预报，以累计发电量最大为目标。四个底座各自求解 12 个历史窗口，每窗执行 30 次逐日滚动决策。48 项独立记录，包括失败和不完整窗口。

## 服务器与中转电脑

1. 复用此前交付的主包。核对 batch-v3/inputs.sha256 中的版本指纹。主包按原交接方式交付。
2. 在主包根目录确认 prepare.py 的输出已存在。解压仓库中的 V3 补丁，执行 python <补丁目录>/install_v3.py .，在计算节点做一次 V3 预检，然后用 sbatch --array=0-47 <补丁目录>/run_array_v3.sh 提交。并发、分区和时间按本组服务器配额设置。
3. 将逐窗指标汇总放在 summaries/v3/，每条记录保留模型、窗口、实际完成天数、失败原因、总发电量和各条约束适用及超限天数。部分窗口的发电量按实际天数标记。把汇总表用 git add 显式加入并提交，在同一仓库 push。
4. 原始 results_v3、作业状态与本批求解日志打包后作为私有 GitHub Release 附件，标签首批使用 v3-results-01。解包前用随附 SHA256SUMS 验证。大附件可按窗口拆包或分卷，单个附件控制在 1 GiB 左右。仅打包本次求解输出，密钥、环境和登录配置留在各自机器上。
5. 可在连接服务器的另一台电脑中转上传，计算节点无需 GitHub 凭据。上传侧在仓库内执行 gh release create v3-results-01 --target main --title "V3 results 01" --notes "48 个窗口的本批结果" <待上传文件路径...>。如网络中断，用 gh release view 检查已上传附件，再用 gh release upload 续传缺项。后续修订用新标签。
6. 本机从仓库执行 git pull --ff-only 获取汇总，再执行 gh release download v3-results-01 --dir downloads/v3-results-01 获取附件。比较四组时保留每组 12 个窗口的分母，区分未完成与无解。
