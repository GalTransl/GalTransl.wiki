1. 下载最新的[exe一键包](https://github.com/cx2333-gt/GalTransl/releases)

2. 将sampleProject下的config.inc.yaml改名为config.yaml，使用文本编辑器打开config.yaml

3. 将插件设置下的`filePlugin: file_galtransl_json`改为`filePlugin: file_subtitle_srt_lrc_vtt`

4. 选择一个希望使用的翻译后端，填写对应的token和endpoint

5. 将待翻译的srt放入sampleProject/gt_input文件夹内

6. 双击run_GalTransl.exe，将sampleProject文件夹或sampleProject下的config.yaml拖入程序，回车

7. 选择设置好的翻译后端，开始翻译。翻译结果在gt_output内。