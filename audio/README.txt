将您的本地音频文件（.mp3 / .wav）放入此目录即可直接播放。
请在 src/data/artistConfig.js 的 tracks 数组中配置对应的 audioFile 路径，例如：
audioFile: "/audio/dixiayeshou.mp3"

当对应文件尚未放置时，官网播放器会自动启用内置 Web Audio API 合成的暗黑地下说唱节拍（808 + 鼓组 + 合成器）并驱动实时声波可视化，确保页面开箱即可试听。
