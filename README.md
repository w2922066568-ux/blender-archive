# Blender 作品存档

所有 ZIP 都可以单独解压。恢复完整项目时，把同一前缀的所有编号包解压到同一空目录，合并同名文件夹，保持子目录结构。不要在 ZIP 内直接打开工程。建议使用 Blender 5.2.2。原始文件未改动。

| 作品 | 包名前缀 | 推荐入口 |
| --- | --- | --- |
| 故宫 · 太和初曦 | Taihe | 紫禁城_太和晨光/project/Taihe_Hall.blend，外朝用 OuterCourt.blend，屋脊用 Taihe_Ridge.blend。放映页在 film/放映与进度.html |
| 太空电梯 SEV02 | SEV02 | 太空电梯_SEV02/scene/SEV02.blend，新版在 Astra/scene/Astra.blend，放映页为看片室.html |
| 天索 · 升轨 | Tiansuo | 天索_升轨/Qingbai/scene/Tiansuo07.blend，剪辑用 Tiansuo07_Edit.blend，成片为 Qingbai/film/Tiansuo07_4K.mp4 |
| 地球源素材 | Earth | earth_sources/SOURCES.md |

## 换机恢复

- 故宫正式剪辑用 project/Taihe_Edit.blend。1080p 预览素材随项目保存。4K 时间线另需 F:/Taihe_Cycles_20261212 中引用的 1696 个原始帧文件，约 16 GiB，未包含在编号包中。请保留原帧目录。换盘时按 external.sha256 的相对层级恢复，并在 Blender 的「文件 → 外部数据 → 查找缺失的文件」中指定对应镜头的文件夹。多个镜头的帧重名，请逐镜头核对。
- 可选包 Relink.zip 将故宫早期剪辑副本放在正式 project 目录，名为 Taihe_Edit_initial.blend，沿用正式版相对路径以找到 1733 个文件。早期素材内容可能与正式版有差异。
- SEV02_Edit.blend 的 mix.wav、score.wav、sev_fx.wav 如提示缺失，重连到太空电梯_SEV02/assets，三个文件均与原引用的 F 盘版本哈希一致。
- 系统字体不随包分发。各工程引用详见 dependencies.jsonl，其中 missing 为原始检查结果。打开后请先报告缺失文件，再另存副本。
- SHA256SUMS.txt 记录编号包的 SHA-256。files.jsonl 每行依次为包名、相对路径、文件 SHA-256。external.sha256 只记录外部文件的校验值，无法从校验值恢复文件。

## 工程索引

| 所在压缩包 | 工程相对路径 |
| --- | --- |
| Tiansuo-01.zip | 天索_升轨/Qingbai/scene/Tiansuo07.blend |
| Tiansuo-01.zip | 天索_升轨/Qingbai/scene/Tiansuo07_Edit.blend |
| Tiansuo-01.zip | 天索_升轨/scene/Tiansuo_Review.blend |
| Tiansuo-01.zip | 天索_升轨/scene/test.blend |
| Tiansuo-01.zip | 天索_升轨/scene/test2.blend |
| Tiansuo-01.zip | 天索_升轨/scene/try3.blend |
| Taihe-01.zip | 紫禁城_太和晨光/lookdev/initial/project/Study_animals.blend |
| Taihe-01.zip | 紫禁城_太和晨光/lookdev/initial/project/Taihe_Edit.blend |
| Taihe-01.zip | 紫禁城_太和晨光/lookdev/test-edit.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Chair.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/OuterCourt.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Previs.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/RevA.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Stage.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Study_animals.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Study_assembly.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Study_throne.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Taihe.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Taihe_Edit.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Taihe_Hall.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Taihe_Master.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Taihe_Release.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Taihe_Ridge.blend |
| Taihe-01.zip | 紫禁城_太和晨光/project/Terraces.blend |
| SEV02-01.zip | 太空电梯_SEV02/Astra/scene/Astra.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/Bench.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/BlockA.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/CheckC.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/OrbitB.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/Rehearsal.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/SEV02.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/SEV02_A.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/SEV02_Candidate.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/SEV02_Edit.blend |
| SEV02-01.zip | 太空电梯_SEV02/scene/SEV02_Model.blend |
| SEV02-01.zip | 太空电梯_SEV02/temp/before_cloud/scene/SEV02.blend |
| SEV02-01.zip | 太空电梯_SEV02/temp/test_edit.blend |
