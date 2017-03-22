Welcome to the tranning wiki!
1.3.   兼容不同的设备:
   ①   适配不同的语言
   ②   适配不同的屏幕
1.4.   把可选的资源放在不同的文件中,这样可以针对不同的屏幕进行适配     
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
                        
         
1.5    