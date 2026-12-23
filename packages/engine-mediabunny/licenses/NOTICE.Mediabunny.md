# Mediabunny

ShimWeave 分发以下未经修改的 Mediabunny 组件，其源码形式按 Mozilla Public License 2.0（MPL-2.0）授权，
许可全文见同目录的 COPYING.MPL-2.0。

- 组件：mediabunny、@mediabunny/aac-encoder、@mediabunny/ac3、@mediabunny/dts
- 版本：1.55.5
- 上游出处与对应源码：https://github.com/Vanilagy/mediabunny（1.55.5 对应源码亦可在 npm 同名同版本发行包中免费获取）
- 版权：Copyright (c) 2026-present, Vanilagy and contributors
- 许可证：Mozilla Public License 2.0（MPL-2.0），全文见同目录的 COPYING.MPL-2.0
- 使用状态：未经修改

## 扩展包内含的 FFmpeg 组件

上述 @mediabunny/aac-encoder、@mediabunny/ac3 与 @mediabunny/dts 发行包各自内含基于 FFmpeg 编译的
libavcodec 与 libavutil 组件，随上游包未经修改地一同分发。

- 组件：FFmpeg（libavcodec、libavutil）
- 版本：随上述 1.55.5 扩展包分发，@mediabunny/aac-encoder 含 Lavc62.23.103，上游包未另行标注对应的 FFmpeg 发行版本
- 上游出处与对应源码：https://ffmpeg.org 与 https://github.com/FFmpeg/FFmpeg（桥接代码见上述 Mediabunny 仓库及 1.55.5 发行包）
- 版权：the FFmpeg developers
- 许可证：GNU Lesser General Public License 2.1 或更高版本（LGPL-2.1-or-later），全文见同目录的 COPYING.LGPLv2.1
- 使用状态：未经修改
