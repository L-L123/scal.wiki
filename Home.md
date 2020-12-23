## 1.计算器的ui上有什么？用什么来画？
  ###  （1）ui上有的：
      窗口标题、窗口大小、布局、组件颜色大小和关闭显示、显示输入和输出的文本框、功能按钮（0-9的数字、+-*/操作、
      清零、小数点、开方、平方、逐位清除、等于号、正负号）
   ### （2）基于swing组件的图形用户界面，采用JFrame框架作为主窗口：
      1、JFrame:GUI的基础，屏幕上window的对象，能够最大化、最小化、关闭。
      2、JPanel:Java的GUI工具包swing中的面板容器类，包含在javax.swing包中，可以进行嵌套，功能是对窗体中具有相同逻辑功能的组件进行组合，
     轻量级容器，可以加入到JFrame窗体中，用于放各种按钮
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
       点击按钮之后判断是否是数据，如果是数据则调用数字按钮事件监听，在如果不是数字，判断是否是双目运算符，
       如果是则进行如下操作：
          1、创建一个数栈和一个符号栈，数栈用于存放数字，符号栈用于存放符号
          2、创建一个索引index，用于遍历表达式
          3、扫描表达式，如果是数字直接进入数栈，如果是符号，则需要进行判断。分两种情况，一是当符号栈如果为空，直接将符号入栈。
         二是不为空，先比较当前栈顶的符号与将要进栈的符号的优先级大小，如果将要进栈的操作符的优先级小，则将数栈的两个数弹出，
         符号栈的操作符弹出一个，并进行计算，计算之后的结果直接进入数栈，如果优先级大，就直接进栈。
          4、扫描完表达式之后，就顺序的从数栈和符号栈顺序的弹出相应的数字和操作符，并进行计算。
          5、当符号栈为空时，说明已经计算完了，此时留在数栈的只有一个数字，就是表达式计算之后的结果。
      如果不是则调用单目运算函数的方法对当前数字进行计算，并将结果覆盖原数字，对于单运算操作要进一步判断是否符合要求，
       操作要遵循的原则有：负数不能开根号，除数不能为零；有异常的运算则中止运算。
 ![](https://github.com/L-L123/image/blob/main/%E8%AE%A1%E7%AE%97%E5%99%A8%E6%B5%81%E7%A8%8B.png)
 
## 3.事件监听的方法有哪些？
    ![](https://github.com/L-L123/image/blob/main/%E8%AE%A1%E7%AE%97%E5%99%A8%E6%B5%81%E7%A8%8B.png)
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
     