## opengl流程图

```mermaid
flowchart TB
game[游戏主循环]-->Screen[更新窗口大小]-->shader[编译Shader]-->glProgaram[创建或者绑定gpu程序]
glProgaram-->textures[纹理操作--创建/删除/更新]-->vao[创建vao并绑定vbo]-->vbo[更新vbo]
vbo-->state[状态设置 开启或关闭]
state-->blendstate[设置混合状态]
blendstate-->martirx[设置摄像机矩阵]
martirx-->activetextures[激活并且绑定纹理]
activetextures-->uniform[设置Shader程序从纹理单元读取颜色数据]
uniform-->bindvao[绑定VAO并绘制]-->endframe[帧结束]
clearflag[设置clear_flag并且清除颜色缓冲]-->stencilfunc[设置模板测试函数]-->stencilop设置模板操作-->clearstate[设置清除模板缓冲值]
```

