Welcome to the tranning wiki!
1.3.   兼容不同的设备:
   ①   适配不同的语言
   ②   适配不同的屏幕
  把可选的资源放在不同的文件中,这样可以针对不同的屏幕进行适配     
       ① 对于layout的适配
         安卓以screen-size的形式对屏幕进行适配,eg:  layout-large layout-land      
       ② 对bitmap的适配
         安卓手机有很多的屏幕密度,ldpi0.75  mdpi1.0 hdpi1.5  xhdpi2
         将他们放在不同的文件夹中会自动进行适配.比较简单,不在赘述.
       ③ 对系统的适配
         谷歌会定期访问,访问googleplay的手机的版本,然互画出手机系统分布图.
         minSDKVersion 适配最小的系统
         targetSdkVersion 适配最高的系统
         在build常量中,对于安卓每一个版本都有为一个版本号,可以在运行时进行测试,是否符合当前版本.
         还有可以设置系统不同的风格,来设置风格. eg : android:theme="@style/Theme.AppCompat.Dialog 使得activity祥哥对话框.
         ------------------------insert--------------------------------------------------------------------------------               
1.5    使用fargemnt建立动态的ui
       ① 创建fragment 是用xml文件可以将fragment加入到activity当中,但是如果用xml文件加入那么就不可以动态的添加移除
       ② 如果你要在运行时添加fragmnet,那么如果你没有为你的fragmnet提供容器的话,fragment是添加不上的.可以在运行时添加fragmnet,就是onCreate中动态添加的好处是动态的删除.  如果你移除或者替换fragmnet并向返回堆栈中添加事务时,你移除或者添加的的fragmnet就只是会停止,但是如果你没有向堆栈添加 ,那么fragmnet就会销毁.而那个name是只要执行高级fragmnet操作时才会使用.
       ③ 把fragment构建成一个自包含的,模块化的组件.通过逻辑把它加入到activity当中,然后可以实现复合的ui.两个fragment不应该直接交互.
         
        
       
               