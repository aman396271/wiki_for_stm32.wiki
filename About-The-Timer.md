内容来自于ST DS9405 CN
# 1.定时器作为时基发生器
![image](https://github.com/user-attachments/assets/9094c28a-fbd5-46f2-aecf-673efc94bd9e)
还能通过外部时钟和内部出发时钟(ITRx)产生，具体转换公式参考DS9405 2.2章节

# 2.定时器输入捕捉

# 3.定时器输出比较
![image](https://github.com/user-attachments/assets/b55ec24b-aed8-4838-af85-3989330212d1)

# 4.定时器PWM模式
![image](https://github.com/user-attachments/assets/9a4d80f1-958c-4a5a-80ed-ca6afa6a3ab9)

# 5.电机控制相关功能
## 5.1 信号生成
## 5.2 死区时长设置
![image](https://github.com/user-attachments/assets/488f7503-eaef-402e-b24f-88dccc299144)
高三位7：5决定着步进时间长度(Dead Time Step)
比如在stm32f405中配置1us(1000ns)的死区延时，f_TDTS = 84 MHz ⇒ T_DTS = 1 / 84 MHz ≈ 11.9 ns（保留到约 12 ns）
可配置为16倍步长，T_DTS=192，11100101，即0xE5
t_DTS的确定
![image](https://github.com/user-attachments/assets/8df18a21-59e2-4e07-8a46-5b7ba4e7c182)
## 5.3 自动重装载预装载功能
![image](https://github.com/user-attachments/assets/bd91c2f6-db73-44f2-acbe-62c09b3520be)

# 6.解析ABZ编码器
![image](https://github.com/user-attachments/assets/af8ed2b4-06f3-4ad6-b982-b267485b0404)











# End