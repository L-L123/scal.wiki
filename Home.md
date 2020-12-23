## 1.计算器的ui上有什么？用什么来画？
  ###  （1）ui上有的：
      窗口标题、窗口大小和关闭显示、显示输入和输出的文本框、功能按钮（0-9的数字、+-*/操作、清零、小数点、开方、平方、逐位清除、等于号）
   ### （2）用的swing中的类：
      1、JFrame:GUI的基础，屏幕上window的对象，能够最大化、最小化、关闭。
      2、JPanel:Java的GUI工具包swing中的面板容器类，包含在javax.swing包中，可以进行嵌套，功能是对窗体中具有相同逻辑功能的组件进行组合，轻量级容器，可以加入到JFrame窗体中
      3、JTextField：轻量级组件，允许编辑单行文本
      4、JButton:JButton类的实例，用于创建按钮

## 2.实现的功能有什么？背后的大概逻辑是什么？
### (1)各部分实现的具体功能：
     （1）文本框：
     （2）+-*/操作
     （3）清零
     （4）小数点
     （5）逐位清除
     （6）开方、平方
### (2)功能键处理的逻辑：
       判断文本框中的
## 3.事件监听的方法有哪些？
   （1）自身类实现ActionListener接口，作为事件监听器 ：监听处理部分
       例： 
         class EventListener1 extends JFrame implements ActionListener {
              public EventListener1() {
                 bt = new JButton("**");
                 bt.addActionListener(this);
            }  //事件处理
               public void actionPerformed(ActionEvent e) {
                    .....
               }
          }
           
    (2) 通过匿名类处理 ：程序的监听事件较少时很适合
       例：public EventListener2() {
           bt = new JButton("**");
           //添加事件监听器(此处即为匿名类)
           btBlue.addActionListener(new ActionListener() {
                //事件处理
                public void actionPerformed(ActionEvent e) {
                    ......
                }
            });
           }          
    (3) 通过内部类处理 ：符合面向对象编程，可以设置内部类只提供自身类使用，方便使用自身类的资源，很适合多个监听事件的处理
       例： //构造方法
            public EventListener3() {
            bt = new JButton("**");
             //添加事件监听器对象(面向对象思想)
            btDialog.addActionListener(new DialogEventListener());
           }
           //内部类DialogEventListener，实现ActionListener接口
           class DialogEventListener implements ActionListener {
                 @Override
                 public void actionPerformed(ActionEvent e) {
                     .......
                 }
             }
    (4) 通过外部类处理 ：监听事件相同时很适合
     例：public EventListener4() {
            btBlue = new JButton("**");
           // 将按钮添加事件监听器
           btBlue.addActionListener(new ColorEventListener(this));
           add(btBlue);
          }
           // 外部类ColorEventListener，实现ActionListener接口
         class ColorEventListener implements ActionListener {
            ColorEventListener(EventListener4 el) {
                  this.el = el;
             }
             @Override
            public void actionPerformed(ActionEvent e) {
               ......
             }
         }
