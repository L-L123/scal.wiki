## 1.计算器的ui上有什么？用什么来画？
  ###  （1）ui上有的：
      窗口标题、窗口大小、布局、组件颜色大小和关闭显示、显示输入和输出的文本框、功能按钮（0-9的数字、+-*/操作、清零、小数点、开方、平方、逐位清除、等于号、正负号）
   ### （2）用的swing中的类：
      1、JFrame:GUI的基础，屏幕上window的对象，能够最大化、最小化、关闭。
      2、JPanel:Java的GUI工具包swing中的面板容器类，包含在javax.swing包中，可以进行嵌套，功能是对窗体中具有相同逻辑功能的组件进行组合，轻量级容器，可以加入到JFrame窗体中，用于放各种按钮
      3、JTextField：轻量级组件，允许编辑单行文本
      4、JButton:JButton类的实例，用于创建按钮

## 2.实现的功能有什么？背后的大概逻辑是什么？
### (1)各部分实现的具体功能：
     （1）文本框：上面显示计算过程下面显示输入的数字和运算结果
     （2）+-*/操作：对输入的数做+-*/操作， 当操作符被重复按下或者转换按下时，在文本框的上一行显示最后一次按下的，并且做相应的计算。
     （3）清零：清除文本框的所有内容
     （4）小数点：做浮点数运算
     （5）逐位清除：逐位清除输入的操作数
     （6）开方、平方：对输入的数做开方、平方操作
     （7）正负号：在任何时候按下都会将计算器文本框中的数字置饭反，做有符号数的运算
      
### (2)功能键处理的逻辑：
    
       将各种按钮添加到面板中，注册按钮事件监听器，在监听器中的事件处理方法中完成主要的按钮事件的处理，事件的处理逻辑如下：
       在输入数据之后判断输入的数据是否符合要求，符合要求以后将判断点击的运算符，执行相应的操作；对于单运算操作要进一步判断是否符合要求，
如果是就开始计算，操作要遵循的原则有：负数不能开根号，除数不能为零；有异常的运算则中止运算。对于加减乘除等双运算操作，每个功能由一个模块来实现，
当按下操作符时进行相应的操作，然后把得到的结果显示在文本框中，做除法运算时，当被除数为零时，采取异常处理。


 
## 3.事件监听的方法有哪些？
    
    事件监听实现的方法有四种：

    (1)自身类实现ActionListener接口，作为事件监听器 ：监听处理部分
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
     事件响应模块：用于实现数据输入、保存、运算及显示。
     具体过程：将主窗口作为窗口中所有组件的监视器，链表/数组存储输入的数字以及操作符以便运算时提取出来，监视器汇总分数字按钮、小数点按钮、运算符按钮、清零按钮、正负转换按钮以及逐位清除按钮6种情况进行相应的处理。
