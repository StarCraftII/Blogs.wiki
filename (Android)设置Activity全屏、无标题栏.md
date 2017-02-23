Welcome to the Blogs wiki!

设置Activity全屏、无标题栏（代码实现）

requestWindowFeature(Window.FEATURE_NO_TITLE);

getWindow().setFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN,WindowManager.LayoutParams.FLAG_FULLSCREEN);

设置Activity全屏、无标题栏（XML实现、Theme）

   <style name="AppTheme" parent="AppBaseTheme">

        <!-- All customizations that are NOT specific to a particular API-level can go here. -->

        <!-- 设置无标题 -->

        <item name="android:windowNoTitle">true</item>

        <!-- 设置全屏 -->

        <item name="android:windowFullscreen">true</item>

        <item name="android:windowActionBar">false</item> 

        <item name="android:windowContentOverlay">@null</item>

        <item name="android:windowBackground">@android:color/transparent</item>

        <item name="android:colorBackgroundCacheHint">@null</item>

        <!-- <item name="android:windowShowWallpaper">true</item> -->

    </style>