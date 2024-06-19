## opengl流程图

```mermaid
flowchart TB
A[初始化窗口]-->opengl[创建以及激活opengl上下文]
opengl-->game[进入游戏主循环]-->quit{是否退出}
game-->renderer[渲染] --> input[处理输入] --> swap[交换缓冲区] -->game
quit-->|Yes| B[结束]
quit-->|No| game
```

