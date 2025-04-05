* 需要使用v5.2.0及以上版本的GalTransl   
1. 打开GalTransl，载入项目
2. 选择dump-name（倒数第二行）
![image](https://github.com/user-attachments/assets/92401e19-7ea7-42ab-8b04-58b5b71f4127)

3. 运行结束后会在项目目录导出'人名替换表.csv' 。其中'JP_Name'列为所有的日文name，count为出现次数   
4. 使用emeditor编辑（office会转成gbk编码导致错误），在‘人名替换表.csv’中的'CN_Name'列填入中文名   
![image](https://github.com/xd2333/GalTransl/assets/99069487/c7e56693-a2b7-4ad4-850c-edb52a59f3c3)


可以了。项目目录内有'人名替换表.csv'时，   
GalTransl会自动把结果文件（gt_output或json_cn）内文件的name字段按表格进行统一替换，避免大模型翻译导致的不统一
   
---
* 使用GPT翻译JP_Name到CN_Name的prompt（建议使用gpt4o或deepseek v3）
```
将下面的人名从日文翻译到中文，直接输出中文，每行一个放到code box中：

{日文名列表}

```